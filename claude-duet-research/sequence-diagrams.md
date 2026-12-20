# Sequence diagrams (PROPOSED)

These show how the **proposed** platform handles each flow. They are designed to reproduce Duet's observed behavior (fact IDs noted), but they are not traces of Duet; no Duet traffic was observed.

Participants used throughout:

| Name | Component |
|---|---|
| U | User's client (any device) |
| API | API service |
| WF | Temporal workflow (`ThreadWorkflow` / `TaskWorkflow`) |
| RT | Agent runtime activities (context builder, model call) |
| LLM | Model API |
| GW | Tool gateway + policy engine |
| CON | Connector + egress proxy (credential injected) |
| CCP | Compute control plane |
| BVM | Browser microVM |
| AP | Approval service |
| N | Notifier |
| DB | Postgres |

## Diagram index (all required diagrams)

| # | Diagram | Location |
|---|---|---|
| 1 | Complete system architecture | [system-architecture.md](system-architecture.md#diagram-1-complete-system-architecture) |
| 2 | Service dependency diagram | [system-architecture.md](system-architecture.md#diagram-2-service-dependency-diagram) |
| 3 | Agent runtime sequence | This file, §1–§7 |
| 4 | Proactive event processing | [proactive-engine.md](proactive-engine.md#diagram-proactive-event-processing) |
| 5 | Memory retrieval pipeline | [memory-engine.md](memory-engine.md#read-path-retrieval-and-ranking) |
| 6 | Connector synchronization | This file, §9, and [connector-platform.md](connector-platform.md#webhooks) |
| 7 | Browser execution infrastructure | [browser-execution.md](browser-execution.md#diagram-browser-execution-infrastructure) |
| 8 | Approval workflow | This file, §8 |
| 9 | Database ER diagram | [database-design.md](database-design.md#er-diagram) |
| 10 | Task state machine | [agent-runtime.md](agent-runtime.md#lifecycle) |
| 11 | Failure recovery workflow | [distributed-systems.md](distributed-systems.md#workflow-recovery) and §7 below |
| 12 | Deployment architecture | [infrastructure-and-scaling.md](infrastructure-and-scaling.md#diagram-deployment) |

## 1. Simple user request

"What's on my calendar tomorrow?" Answered inline, no task (AR-2).

```mermaid
sequenceDiagram
  participant U
  participant API
  participant DB
  participant WF as WF (ThreadWorkflow)
  participant RT
  participant LLM
  participant GW
  participant CON as CON (Calendar)

  U->>API: POST /threads/main/messages {client_message_id, text}
  API->>DB: insert user.message (seq n)
  API->>WF: signal new_message
  API-->>U: 202 {seq n}
  WF->>RT: build_context (profile, rules, recent items, memories)
  RT->>LLM: messages + tools (stream)
  LLM-->>RT: tool_use calendar.list_events(tomorrow)
  RT->>GW: authorize(read) -> allow
  GW->>CON: list events (token injected at egress)
  CON-->>GW: events
  GW-->>RT: tool_result
  RT->>LLM: continue
  LLM-->>RT: text deltas
  RT->>DB: agent.message.delta events (batched)
  DB-->>U: SSE deltas (via Redis fan-out)
  RT->>DB: agent.message.completed
  WF->>WF: idle, wait for next signal
```

## 2. Complex multi-step task

"Build a Q1 board deck from the finance sheet and last month's update emails." (F-015)

```mermaid
sequenceDiagram
  participant U
  participant WF0 as ThreadWorkflow
  participant WF as TaskWorkflow
  participant RT
  participant LLM
  participant GW
  participant SUB as Subagent TaskWorkflow(s)
  participant CCP
  participant ART as Artifact service

  U->>WF0: message
  WF0->>LLM: front agent decides
  LLM-->>WF0: create_task(title, instructions, success_criteria)
  WF0->>WF: start TaskWorkflow (task_id)
  WF0-->>U: "Started: Q1 board deck" (task card)
  WF->>RT: make_plan
  RT->>LLM: plan request
  LLM-->>RT: plan: gather metrics, gather narrative, draft slides, validate
  RT-->>U: task.plan event (task page shows steps)
  par gather metrics
    WF->>SUB: child task (Drive + Sheets read tools)
    SUB-->>WF: metrics summary + source refs
  and gather narrative
    WF->>SUB: child task (Gmail read tools)
    SUB-->>WF: narrative summary + source refs
  end
  WF->>CCP: acquire sandbox
  loop until slides built
    WF->>RT: call_model (context: summaries, plan)
    RT->>LLM: request
    LLM-->>RT: tool_use sandbox.exec(python-pptx script)
    RT->>GW: authorize(draft) -> allow
    GW->>CCP: exec in sandbox
    CCP-->>GW: stdout, /outputs/deck.pptx
  end
  WF->>ART: publish_artifact(deck.pptx, sources)
  ART-->>U: artifact.created (Make tab)
  WF->>RT: validate_result(success_criteria)
  RT-->>WF: met
  WF-->>U: task.completed + thread post "Deck ready for review"
```

## 3. Task requiring multiple connectors

"Find unpaid invoices in QuickBooks and draft reminders in Gmail; post a summary in #finance." (F-070, F-112)

```mermaid
sequenceDiagram
  participant WF as TaskWorkflow
  participant LLM
  participant GW
  participant QB as CON (QuickBooks MCP)
  participant GM as CON (Gmail)
  participant SL as CON (Slack)
  participant AP

  WF->>LLM: context with QB, Gmail, Slack tools
  LLM-->>WF: quickbooks.list_invoices(status=overdue)
  WF->>GW: authorize(read) -> allow
  GW->>QB: call (OAuth token injected)
  QB-->>WF: 4 invoices
  LLM-->>WF: gmail.create_draft x4 (parallel)
  WF->>GW: authorize(draft) -> allow
  GW->>GM: create drafts (idempotency stamp per step)
  GM-->>WF: draft ids
  LLM-->>WF: slack.post_message(finance channel, summary)
  WF->>GW: authorize(external_send)
  GW->>GW: rule allows posts to finance channel, intent check ok, DLP ok
  GW->>SL: post
  SL-->>WF: ts
  WF-->>WF: complete: "4 drafts ready to send" (sending them would need approval)
```

## 4. Task requiring browser automation

"Book a table for 4 at Luca on Friday 7pm." Site has no connector; needs sign-in. (F-052 to F-056, F-062)

```mermaid
sequenceDiagram
  participant U
  participant WF as TaskWorkflow
  participant LLM
  participant GW
  participant CCP
  participant BVM
  participant SF as Secure form service
  participant AP

  WF->>LLM: plan uses browser
  LLM-->>WF: browser.open("luca.example")
  WF->>GW: authorize(read) -> allow
  GW->>CCP: acquire browser VM for user (attach profile)
  CCP->>BVM: boot from warm pool, mount profile
  CCP-->>U: browser.session.available (live view)
  GW->>BVM: open(url)
  BVM-->>WF: a11y snapshot (masked)
  LLM-->>WF: browser.click(ref "Sign in")
  BVM-->>WF: login page, password field detected
  LLM-->>WF: browser.request_credential("luca.example")
  WF-->>U: credential card "Sign in to luca.example"
  U->>SF: open isolated form, enter password
  BVM->>SF: (earlier) registered one-time public key
  SF->>BVM: ciphertext
  BVM->>BVM: decrypt, type into field, wipe key
  BVM-->>WF: credential_entered: true (no secret)
  LLM-->>WF: select date/time, click "Reserve"
  WF->>GW: authorize(click on "Reserve") -> classified external_send
  GW->>AP: create approval (site, party size, time, name)
  AP-->>U: decision card + push
  U->>AP: Allow once
  AP->>WF: signed decision
  WF->>BVM: click(ref Reserve)
  BVM-->>WF: confirmation page
  WF-->>U: task.completed "Booked, confirmation A12"
  CCP->>BVM: stop after idle 10 min (profile kept, sign-in valid 7 days)
```

## 5. Task requiring user approval (with work continuing)

Approval pending while independent work continues (F-081).

```mermaid
sequenceDiagram
  participant U
  participant WF as TaskWorkflow
  participant LLM
  participant GW
  participant AP
  participant N
  participant GM as CON (Gmail)

  LLM-->>WF: gmail.send_message(to: client, ...) AND docs.create(summary)
  WF->>GW: authorize(send) -> ask
  GW->>AP: create approval (canonical action, arguments_hash)
  AP->>N: P1 notification
  N-->>U: push "Duet needs your decision"
  WF->>LLM: tool_result {status: pending_approval, approval_id}
  WF->>GW: authorize(docs.create) -> allow
  GW-->>WF: doc created
  LLM-->>WF: continues other steps
  Note over WF: hours later
  U->>AP: POST /approvals/{id}/decision {edit: subject changed}
  AP->>AP: rebuild canonical action, re-run policy, sign(new hash)
  AP->>WF: signal approval_decided(signed)
  WF->>GM: send exactly the approved arguments (idempotency key)
  GM-->>WF: message id
  WF->>LLM: tool_result {status: sent, edited: true}
```

## 6. Long-running background task

Weekly routine "Every Friday 3pm, summarize pipeline changes in HubSpot." Runs while all clients are closed; hits usage limit midway. (F-034, F-042, F-111)

```mermaid
sequenceDiagram
  participant SCH as Temporal Schedule
  participant RW as RoutineWorkflow
  participant WF as TaskWorkflow
  participant USE as Usage service
  participant LLM
  participant N
  participant U

  SCH->>RW: fire (Fri 15:00 user tz)
  RW->>RW: check paused? no
  RW->>WF: start task (origin=routine)
  loop agent loop
    WF->>USE: check(user, background)
    USE-->>WF: ok
    WF->>LLM: step
  end
  WF->>USE: check(user, background)
  USE-->>WF: weekly limit reached
  WF->>WF: status paused_limit, timer until reset or credits on
  WF-->>N: P3 "Routine paused: weekly limit"
  Note over WF: days later, window resets
  WF->>WF: timer fires, re-check usage ok
  WF->>LLM: resume from last checkpoint
  WF->>WF: artifact published, task completed
  WF->>N: P2 "Pipeline summary ready"
  N-->>U: push (user opens app any time later)
```

## 7. Failed task recovery

Worker crash during a send, then a provider outage. (Recovery design: [distributed-systems.md](distributed-systems.md))

```mermaid
sequenceDiagram
  participant WF as TaskWorkflow
  participant W1 as Worker 1
  participant W2 as Worker 2
  participant DB
  participant GM as CON (Gmail)
  participant U

  WF->>W1: activity execute_tool(step 12: send)
  W1->>DB: insert tool_executions(step 12, started, key K)
  W1->>GM: send with X-Idempotency-Key K
  Note over W1: worker crashes before recording result
  WF->>W2: activity retried (heartbeat timeout)
  W2->>DB: tool_executions(step 12) = started
  W2->>GM: search sent mail header K
  GM-->>W2: found message id
  W2->>DB: update succeeded(provider_ref)
  W2-->>WF: result (no duplicate send)
  WF->>W2: step 13: gmail.list (read)
  W2->>GM: 503 x6 (circuit opens)
  W2-->>WF: failure: dependency_unavailable
  WF->>WF: status waiting_external, timer 10 min
  WF->>U: task note "Gmail unavailable, retrying"
  WF->>W2: retry step 13 after timer
  W2->>GM: ok
  W2-->>WF: result, task continues
```

## 8. Approval workflow

```mermaid
sequenceDiagram
  participant RT as Agent runtime
  participant GW as Tool gateway
  participant POL as Policy engine
  participant IC as Intent classifier
  participant DLP
  participant AP as Approval service
  participant U as User (any device)
  participant EX as Executor (secrets zone)
  participant AUD as Audit log

  RT->>GW: tool_call(name, args, step_id)
  GW->>GW: canonicalize (recipients, amount, target, content)
  GW->>POL: hard blocks? class? rules? org policy?
  POL-->>GW: class=external_send, rule: none -> ask
  GW->>IC: user requests + canonical action
  IC-->>GW: consistent=true
  GW->>DLP: scan outbound content
  DLP-->>GW: tier2 match (health info) -> ask (already ask)
  GW->>AP: create approval(action, arguments_hash, ruleable, risk)
  AP->>AUD: approval.requested
  AP-->>U: card on all devices + push
  alt allow once
    U->>AP: decision allow_once (session, step-up if money)
  else always allow (ruleable only)
    U->>AP: decision always_allow + rule scope
    AP->>POL: create rule
  else edit
    U->>AP: edited args
    AP->>POL: re-evaluate edited action
  else deny
    U->>AP: deny + note
  end
  AP->>AUD: approval.decided
  AP->>EX: signed(approval_id, arguments_hash, decision)
  EX->>EX: verify signature and hash match exact args
  EX->>AUD: action.executed
  EX-->>RT: tool_result
```

## 9. Connector synchronization

```mermaid
sequenceDiagram
  participant G as Gmail (Pub/Sub push)
  participant RX as Webhook receiver
  participant DB
  participant SW as ConnectorSyncWorkflow
  participant EG as Egress proxy
  participant V as Vault
  participant PE as Proactive engine

  G->>RX: push {emailAddress, historyId}
  RX->>RX: verify JWT from Pub/Sub
  RX->>DB: raw_webhooks insert (dedupe message id)
  RX-->>G: 204
  RX->>SW: signal/start sync:{integration_id}
  SW->>DB: load cursor (last historyId)
  SW->>EG: GET history.list?startHistoryId=cursor (placeholder auth)
  EG->>V: resolve credential for gmail.googleapis.com
  V-->>EG: access token (refreshed if expiring)
  EG->>G: request with real token
  G-->>SW: changes
  SW->>EG: fetch message metadata/snippets
  SW->>DB: upsert external_events (dedupe), update cursor (same txn)
  SW->>PE: outbox event external_events.added(user)
  PE->>PE: features + score, urgent ones trigger early check
```
