# Claude Duet: architecture research

An evidence-labeled reconstruction of Claude Duet's architecture from public sources, and a proposed blueprint for building a comparable proactive-agent platform in Python.

**Important scope note.** Duet's frontend code and network traffic were not analyzed: Anthropic's Consumer Terms (Section 3) prohibit reverse engineering, scraping and automated access. Evidence comes from Anthropic's published documentation and press coverage. See [investigation-plan.md](investigation-plan.md).

## Labels used everywhere

| Label | Meaning |
|---|---|
| **OBSERVED** | Stated in an official source (cited by fact ID, e.g. F-052) |
| **INFERRED** | Concluded from several observations; not stated by Anthropic |
| **PROPOSED** | This report's recommended design; not a claim about Anthropic's internals |

## Reading order

| If you are… | Read |
|---|---|
| Deciding whether to build | [executive-summary.md](executive-summary.md) → [infrastructure-and-scaling.md](infrastructure-and-scaling.md) (costs) → [open-questions.md](open-questions.md) |
| Architect | [system-architecture.md](system-architecture.md) → [agent-runtime.md](agent-runtime.md) → [safety-and-security.md](safety-and-security.md) → [distributed-systems.md](distributed-systems.md) |
| Backend engineer | [backend-architecture.md](backend-architecture.md) → [api-specification.md](api-specification.md) → [database-design.md](database-design.md) → [implementation-roadmap.md](implementation-roadmap.md) |
| Checking a claim | [evidence-ledger.md](evidence-ledger.md) (sources and fact IDs) → [evidence-and-confidence.md](evidence-and-confidence.md) (finding register) |

## Documents

### Evidence

| File | Content |
|---|---|
| [investigation-plan.md](investigation-plan.md) | Tools available, rules followed, terms-of-service check, what was and wasn't done |
| [evidence-ledger.md](evidence-ledger.md) | Every source (S-) and fact (F-, P-) with dates; source conflicts |
| [evidence-and-confidence.md](evidence-and-confidence.md) | Method, confidence scale, register of every OBSERVED/INFERRED finding |
| [open-questions.md](open-questions.md) | What remains unknown and how it could legitimately be answered |

### Architecture

| File | Content |
|---|---|
| [executive-summary.md](executive-summary.md) | Two-page summary of findings, recommendation, costs, unknowns |
| [system-architecture.md](system-architecture.md) | Whole-system view, trust zones, diagrams 1–2, subsystem map |
| [frontend-architecture.md](frontend-architecture.md) | Observed UI behavior; proposed client, routes, state, streaming, decision cards, live view, secure form |
| [backend-architecture.md](backend-architecture.md) | Process types, modular monolith layout, auth, tenancy, metering, error model; notification system; artifact management |
| [api-specification.md](api-specification.md) | Proposed REST/SSE endpoints and schemas |
| [agent-runtime.md](agent-runtime.md) | Task lifecycle and state machine, agent loop, planning, tools, context, models, validation, recovery, cancellation, human-in-the-loop |
| [proactive-engine.md](proactive-engine.md) | Deterministic vs. LLM stages, event pipeline, scheduled checks, brief, suppression, routines |
| [memory-engine.md](memory-engine.md) | Memory types, extraction, retrieval and ranking, budgets, expiry, correction and deletion |
| [browser-execution.md](browser-execution.md) | Sandbox and browser microVMs, command set, takeover, credentials, downloads, limits, isolation |
| [connector-platform.md](connector-platform.md) | Connector/tool/policy separation, OAuth, vault and egress injection, sync, webhooks, rate limits |
| [safety-and-security.md](safety-and-security.md) | Why prompts aren't enough, policy engine, classification, intent check, DLP, injection defenses, threat model |
| [database-design.md](database-design.md) | Store placement, ER diagram, every table with columns, keys, indexes, retention |
| [distributed-systems.md](distributed-systems.md) | Temporal vs. Celery vs. LangGraph vs. others; failure handling, idempotency, backpressure, recovery |
| [infrastructure-and-scaling.md](infrastructure-and-scaling.md) | Stack evaluation, deployment diagram, capacity and cost at 10 / 10k / 1M users, observability, SLOs, alerts |
| [sequence-diagrams.md](sequence-diagrams.md) | Seven required flows, approval workflow, connector sync, index of all 12 diagrams |
| [implementation-roadmap.md](implementation-roadmap.md) | Ten phases with components, migrations, APIs, tests, acceptance criteria |

## How the documents fit together

```mermaid
flowchart LR
  EV["evidence-ledger<br/>(sources, facts)"] --> EC["evidence-and-confidence<br/>(finding register)"]
  EV --> SA["system-architecture"]
  SA --> FE["frontend"] & BE["backend"] & AR["agent-runtime"] & PE["proactive-engine"] & ME["memory-engine"] & BX["browser-execution"] & CP["connector-platform"] & SS["safety-and-security"]
  BE --> API["api-specification"]
  BE & AR & PE & ME & CP --> DB["database-design"]
  AR & PE & CP --> DS["distributed-systems"]
  DS & DB & BX --> IS["infrastructure-and-scaling"]
  AR & BX & SS & CP --> SD["sequence-diagrams"]
  IS & SD & API --> RM["implementation-roadmap"]
  EC & SA --> OQ["open-questions"]
  RM & IS & OQ --> EX["executive-summary"]
```

The evidence files are the foundation; each architecture document starts with an OBSERVED/INFERRED table citing them, then gives the PROPOSED design. The roadmap and scaling documents turn the design into a plan; the executive summary condenses everything.

## Rendering

Diagrams are Mermaid. They render on GitHub, GitLab, VS Code (with a Mermaid extension) and most Markdown viewers.
