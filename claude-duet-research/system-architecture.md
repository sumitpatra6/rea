# System architecture

This document gives the whole system on one page: what Claude Duet visibly is, how its parts appear to divide, and the proposed architecture for a comparable platform. Every other document zooms into one part of it.

## How to read the labels

| Label | Meaning |
|---|---|
| **OBSERVED** | Stated in an official Anthropic source or visible product behavior described there. Cites a fact ID from [evidence-ledger.md](evidence-ledger.md). |
| **INFERRED** | A conclusion drawn from several observations. Not stated by Anthropic. |
| **PROPOSED** | This report's recommended design. Not a claim about Anthropic's internals. |

Nothing here comes from Duet's code or network traffic. That was ruled out (see [investigation-plan.md](investigation-plan.md)). So any statement about Duet's *internal* structure is at most INFERRED.

## 1. What Duet is, from the outside

| # | Finding | Label | Evidence | Confidence |
|---|---|---|---|---|
| A-1 | A proactive agent app on the Claude account: one ongoing thread, Tasks, Make (finished work), optional Channels. | OBSERVED | F-002, F-010, F-011, F-012, F-015 | High |
| A-2 | Work runs server-side on a cloud computer and continues when every client is closed. | OBSERVED | F-050, F-111 | High |
| A-3 | The browser runs on its own VM, separate from the model and from the agent's cloud computers; the agent drives it through a fixed command set. | OBSERVED | F-051, F-052 | High |
| A-4 | Credentials and approvals run on separate machines the model can't reach; tokens are injected by an egress proxy (Managed Agents design). | OBSERVED | F-060, F-061, P-001 | High |
| A-5 | Proactivity is periodic ("every few hours"), not continuous, and budgeted against plan limits. | OBSERVED | F-031, F-041 | High |
| A-6 | Duet shares memory, skills, connectors and artifacts with the Claude account, and keeps its own working notes. | OBSERVED | F-090, F-095, F-113 | High |
| A-7 | Safety is layered: model training, an intent classifier on important actions, an outbound information classifier, deterministic hard blocks, user approvals. | OBSERVED | F-083 to F-087 | High |
| A-8 | Duet is built on the same agent infrastructure as Claude Managed Agents and Claude Code: same credential pattern, same auto-mode classifier lineage, can drive Claude Code sessions. | INFERRED | F-061, F-085, F-100, S-02 statement "safeguards from Claude Code and Claude Managed Agents" | Medium-high. Anthropic names the shared safeguards; whether the *runtime* is shared is not stated. |
| A-9 | The four clients are thin: all state (thread, tasks, approvals, memory, browser sessions) lives server-side and is synchronized to whichever client is open. | INFERRED | F-001, F-050, F-081 (approval brought back later on any device), F-056 (browser state across chats/tasks) | High |
| A-10 | Task state is durable and event-based: tasks wait days for approvals, pause on limits, resume after app closes. | INFERRED | F-081, F-042, F-111, P-002 to P-004 | High |

**Architectural implication.** The system is a *server-resident agent* with a durable event log per task, a scheduler that wakes it, and isolated execution environments. Clients are views onto that log. The design below follows that shape.

**Remaining unknowns** (details in [open-questions.md](open-questions.md)): how Duet's own services are split, which workflow engine it uses, how tasks map onto Managed Agents sessions if at all, VM technology and lifetime, notification transport, data stores.

## 2. Proposed architecture: overview (PROPOSED)

Design principles:

1. **Modular monolith first.** One Python codebase (`platform/`) with strict internal module boundaries, deployed as a few process types: `api`, `worker`, `ingest`, plus separately deployed security-critical services. Split into services only when scaling or isolation demands it.
2. **The task event log is the source of truth.** Every message, model call, tool call, approval and status change is an append-only event. UI, recovery, audit and billing all read from it.
3. **Durable orchestration** (Temporal) owns *time*: waiting for approvals, retries, schedules, timeouts. The agent loop runs inside it as activities.
4. **The model never holds secrets and never acts directly.** It proposes tool calls. A tool gateway checks policy, may require approval, and executes through components that hold credentials in a different trust zone.
5. **Untrusted execution is isolated.** Code sandboxes and browsers run in per-user microVMs with controlled egress.

### Diagram 1: Complete system architecture

```mermaid
flowchart TB
  subgraph Clients["Clients (Z0)"]
    WEB["Web SPA"]
    IOS["iOS app"]
    AND["Android app"]
    MAC["Mac app"]
  end

  subgraph Edge["Edge (Z1)"]
    CDN["CDN / static assets"]
    WAF["WAF + load balancer"]
  end

  subgraph Control["Control plane (Z2) - Python modular monolith"]
    API["API service (FastAPI)<br/>REST + SSE"]
    STREAM["Stream fan-out<br/>(SSE, Redis pub/sub)"]
    ORCH["Orchestrator<br/>(Temporal workflows)"]
    AGENT["Agent runtime workers<br/>(model calls, context builder)"]
    TOOLGW["Tool gateway<br/>(dispatch + policy check)"]
    POLICY["Policy & approval engine<br/>(rules, intent classifier, DLP)"]
    MEM["Memory & context engine"]
    PRO["Proactive engine<br/>(triage, planner, briefs)"]
    NOTIF["Notification service"]
    ART["Artifact service"]
    CONN["Connector service<br/>(MCP clients, sync)"]
  end

  subgraph Ingest["Event ingestion"]
    WH["Webhook receiver"]
    POLL["Sync pollers"]
    BUS[("Event stream<br/>PG outbox -> Redpanda at scale")]
  end

  subgraph Exec["Execution plane (Z4) - untrusted"]
    CCP["Compute control plane"]
    SBX["Sandbox microVMs<br/>(Python, files)"]
    BRW["Browser microVMs<br/>(Chromium, CDP)"]
    LIVE["Live-view gateway"]
  end

  subgraph Secrets["Secrets zone (Z5)"]
    VAULT["Credential vault<br/>(KMS envelope)"]
    EGRESS["Egress proxy<br/>(placeholder substitution)"]
    PWF["Secure password form<br/>endpoint"]
  end

  subgraph Data["Data (Z6)"]
    PG[("PostgreSQL<br/>+ pgvector")]
    REDIS[("Redis")]
    S3[("Object storage")]
    TEMP[("Temporal persistence")]
  end

  LLM["Model API<br/>(Claude)"]
  SAAS["SaaS APIs / MCP servers<br/>Gmail, Calendar, Slack..."]
  WEBSITES["Public websites"]
  PUSH["APNs / FCM / email"]

  WEB & IOS & AND & MAC --> CDN
  WEB & IOS & AND & MAC --> WAF --> API
  API <--> STREAM
  API --> ORCH
  ORCH --> AGENT
  AGENT --> LLM
  AGENT --> MEM
  AGENT --> TOOLGW
  TOOLGW --> POLICY
  TOOLGW --> CONN
  TOOLGW --> CCP
  TOOLGW --> ART
  CONN --> EGRESS --> SAAS
  CCP --> SBX & BRW
  SBX --> EGRESS
  BRW --> WEBSITES
  PWF --> BRW
  LIVE <--> BRW
  WAF --> LIVE
  EGRESS --> VAULT
  SAAS --> WH --> BUS
  POLL --> CONN
  POLL --> BUS
  BUS --> PRO --> ORCH
  ORCH --> NOTIF --> PUSH
  API & ORCH & AGENT & MEM & PRO & ART & NOTIF & CONN --> PG
  API & STREAM & TOOLGW --> REDIS
  ART & CCP --> S3
  ORCH --> TEMP
```

### Diagram 2: Service dependency diagram

Arrows mean "calls or depends on". Modules in the same box share a deployable in the MVP.

```mermaid
flowchart LR
  subgraph api_proc["process: api"]
    auth["auth"]
    conv["conversations"]
    tasks["tasks"]
    appr["approvals"]
    arts["artifacts"]
    notif_api["notifications (read)"]
    sse["stream"]
  end
  subgraph worker_proc["process: worker (Temporal)"]
    wf["workflows"]
    runtime["agent runtime"]
    ctx["context builder"]
    toolgw["tool gateway"]
    policy["policy engine"]
    proactive["proactive planner"]
    notifier["notifier"]
  end
  subgraph ingest_proc["process: ingest"]
    webhooks["webhook receiver"]
    pollers["sync pollers"]
    normalize["normalizer + dedupe"]
  end
  subgraph separate["separately deployed (security)"]
    vault["credential vault"]
    egress["egress proxy"]
    ccp["compute control plane"]
  end

  conv --> wf
  tasks --> wf
  appr --> wf
  wf --> runtime
  runtime --> ctx
  runtime --> toolgw
  toolgw --> policy
  toolgw --> ccp
  toolgw --> egress
  egress --> vault
  pollers --> egress
  webhooks --> normalize
  pollers --> normalize
  normalize --> proactive
  proactive --> wf
  wf --> notifier
  sse --> wf
  ctx --> memory["memory store"]
  auth --> vault
```

## 3. Subsystem map

| Subsystem | What Duet visibly does (OBSERVED) | Proposed component | Document |
|---|---|---|---|
| Clients | Web, iOS, Android, Mac; Chat/Tasks/Make/Channels; decision cards; browser watch and takeover | SPA + native apps over one REST/SSE API | [frontend-architecture.md](frontend-architecture.md) |
| API | Not observable | FastAPI service, cookie sessions, SSE streams | [backend-architecture.md](backend-architecture.md), [api-specification.md](api-specification.md) |
| Agent runtime | Plans, uses tools, produces files, asks for decisions, continues while away | Temporal `TaskWorkflow` running a tool-use loop | [agent-runtime.md](agent-runtime.md) |
| Proactive engine | Brief, checks every few hours, task suggestions, routines | Scheduler + sync + deterministic triage + LLM planner | [proactive-engine.md](proactive-engine.md) |
| Memory | Shared account memory + Duet working notes; chat search | Typed memory store, hybrid retrieval, budgeted context builder | [memory-engine.md](memory-engine.md) |
| Cloud computer and browser | Separate browser VM, command set, takeover, 7-day sign-in persistence | Compute control plane, Firecracker microVMs, CDP command proxy | [browser-execution.md](browser-execution.md) |
| Connectors | Account-level connectors, 15,000+ marketplace, revoke deletes token | MCP-based connector framework + vault + egress injection | [connector-platform.md](connector-platform.md) |
| Safety | Hard blocks, rules, intent classifier, DLP classifier, approvals | Policy engine outside the model, trust zones | [safety-and-security.md](safety-and-security.md) |
| Data | Not observable | PostgreSQL, Redis, S3, event stream | [database-design.md](database-design.md) |
| Reliability | Not observable | Idempotency, outbox, DLQs, recovery workflows | [distributed-systems.md](distributed-systems.md) |
| Scale | Not observable | Three-stage capacity model | [infrastructure-and-scaling.md](infrastructure-and-scaling.md) |

## 4. Trust zones (PROPOSED)

| Zone | Contents | Trusts | Never holds |
|---|---|---|---|
| Z0 Clients | Apps, browsers | Nothing server-side beyond its session | Other users' data |
| Z1 Edge | CDN, WAF, LB | TLS termination only | Application secrets |
| Z2 Control plane | API, orchestrator, agent runtime, policy, memory | Authenticated user identity | Raw third-party credentials, cookies |
| Z3 Model context | Everything placed in the prompt | Nothing: treated as possibly attacker-influenced | Credentials, cookies, raw secrets |
| Z4 Execution | Sandbox and browser VMs | Nothing; assumed compromisable | Long-lived credentials, other users' VMs |
| Z5 Secrets | Vault, egress proxy, password-form endpoint, KMS | Signed requests from Z2 | Model prompts |
| Z6 Data | Postgres, Redis, S3 | Service identities | Plaintext secrets (only ciphertext) |

Z3 is not a network zone but a *data* zone: anything that enters a prompt is assumed attacker-influenced. That assumption drives the safety design ([safety-and-security.md](safety-and-security.md)).

## 5. Key end-to-end flows

Full diagrams are in [sequence-diagrams.md](sequence-diagrams.md). In short:

1. **User message:** client `POST /threads/{id}/messages` → API appends `user.message` event, signals `ThreadWorkflow` → agent loop builds context, calls the model, streams `agent.message.delta` events → SSE to every open client.
2. **Task:** model calls `create_task` (or user adds one) → `TaskWorkflow` starts → plan → tool loop → artifacts → `task.completed` → thread post + notification.
3. **Approval:** tool gateway rates the action `ask` → `approval.requested` event, decision card on all clients, push notification → workflow waits on a signal (no timeout shorter than days) while non-dependent steps continue → user decides → workflow resumes.
4. **Proactive check:** schedule fires → sync connectors → normalize and dedupe events → deterministic filters → LLM triage of the remainder → nothing / thread post / suggested task / started task.

## 6. What to build first

The minimum viable shape is four deployables: `api`, `worker`, `ingest`, `egress-proxy`, plus Postgres, Redis, object storage and Temporal. Browser VMs can start as hardened containers and move to microVMs before any external users. See [implementation-roadmap.md](implementation-roadmap.md).
