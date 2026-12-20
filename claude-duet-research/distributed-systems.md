# Distributed systems design (PROPOSED)

Duet's orchestration technology is not public. Observed behavior sets the requirements:

| Requirement | Observed behavior | Evidence |
|---|---|---|
| Work survives client disconnects | Keeps working after the app closes | F-050, F-111 |
| Waits of hours to days | Approvals brought back later; tasks waiting on the user | F-081, F-012 |
| Time-based triggers at per-user times | Morning brief, checks every few hours, routines, reminders | F-030, F-031, F-034 |
| Pause/resume by policy | Pause all scheduled work; pause at usage limit and resume | F-036, F-042 |
| No duplicate external actions | Implied by safety model (one-time cards, approvals per action) | F-073, F-080 |

## 1. Orchestration technology comparison

| Criterion | **Temporal** | **Celery** (+ Redis/RabbitMQ) | **LangGraph** checkpointing | **Postgres job queue** (e.g. procrastinate, custom `SKIP LOCKED`) | **AWS Step Functions / Restate / DBOS** |
|---|---|---|---|---|---|
| Durable multi-step state | Yes: event-sourced history, deterministic replay | No: tasks are independent messages; you build state yourself | Yes for graph state at node boundaries; checkpointer in Postgres/Redis | Only what you build | Yes (varies) |
| Waits for days (signals, timers) | Native, cheap | Workarounds (ETA tasks, polling) | `interrupt()` + resume by thread ID; no timers | Build with scheduled jobs | Native (Step Functions: waits up to 1 yr) |
| Schedules / cron per user | Temporal Schedules (pause, backfill, jitter) | celery beat (single scheduler, not per-user at scale) | None | pg_cron / custom | EventBridge Scheduler / native |
| Retries with backoff per step | Per activity policy | Per task | Per node (with retry policy) | Build | Native |
| Exactly-once *workflow* progress | Yes (activities at-least-once) | No | Node-level, if checkpointer is consistent | Build | Yes |
| Cancellation propagation | Native, to activities via heartbeats | Revoke (unreliable for running tasks) | Manual | Build | Native |
| Visibility / debugging | Web UI, history per workflow | Flower (task-level) | LangSmith / Studio | SQL | Console |
| Python support | Official SDK (asyncio) | Native | Native | Native | Varies (DBOS/Restate have Python SDKs) |
| Ops burden | Medium (self-host: server + DB) or Temporal Cloud | Low–medium | Low (library) | Low | Low (managed) but vendor lock-in |
| Fit for agent loops | Good: each model/tool call = activity | Poor for long tasks | Good for in-process agent graphs; weak for days-long waits, schedules, fleet-wide retries | OK for MVP | Good; Step Functions awkward for high-frequency LLM loops (cost per transition) |

### Recommendation

**Temporal for orchestration, a custom agent loop as Temporal activities, Postgres as the system of record. No LangGraph in the core runtime.**

Justification:

1. The hard problems here are *time* and *failure*: waiting days for approvals, per-user schedules, resuming after crashes, cancelling running work. Temporal solves exactly these and is the only option in the table that does all of them natively in Python.
2. The agent loop itself is simple (model call → tool calls → repeat). LangGraph adds a graph abstraction we don't need; its checkpointing overlaps with Temporal's history and our own `task_events`. Using both creates two sources of truth. LangGraph remains an option *inside* an activity for complex sub-agents, but it is not required.
3. Celery is fine for fire-and-forget jobs but would force us to rebuild durable state, timers and cancellation.
4. MVP alternative: if the team must avoid Temporal initially, use a Postgres job queue + `task_events` as state + a scheduler table. Design the agent loop as "load state → do one step → persist → enqueue next step" so migrating to Temporal later is mechanical. This report's roadmap uses Temporal from Phase 3.

## 2. Failure handling by scenario

### Multiple concurrent agent tasks

- Each task is its own workflow; no shared mutable state between tasks.
- Task queues: `interactive` (thread replies, user-started tasks), `background` (proactive, routines), `sync`, `browser`. Separate worker pools so a flood of background work can't starve interactive latency.
- Per-user concurrency caps: max 5 running tasks (others `queued`), max 1 browser VM, max 3 sandboxes. Enforced by a semaphore in Redis with lease expiry, re-checked by the workflow.
- Fair scheduling: background queue workers pull with per-user rate limits so one user's 100 routines don't block others.

### Worker crashes

- Temporal reschedules activities whose worker stops heartbeating (heartbeat timeout 30 s for long activities, start-to-close timeouts per activity type).
- Workflow code is deterministic; on a new worker it replays history and continues at the same point.
- Activities must be idempotent or guarded (below).

### LLM API timeouts

| Setting | Value |
|---|---|
| Streaming request timeout | 10 min (long outputs), idle-chunk timeout 60 s |
| Retry policy | Initial 2 s, ×2, max 60 s, max 6 attempts, non-retryable on 400 validation |
| Overload (529) | Retry with jitter; after 3 attempts fall back to a secondary region/provider endpoint |
| Partial stream lost | Discard partial output (deltas already shown get a "retrying" marker), retry the call |

### Duplicate events

- External events: unique `(integration_id, provider_object_id, provider_version)`; `INSERT ... ON CONFLICT DO NOTHING`.
- Webhooks: dedupe by provider event ID; treated as hints, the fetch by cursor is authoritative.
- Domain events: consumers keep `processed_events(consumer, event_id)` or are naturally idempotent (upserts).
- Client sends: `client_message_id` unique per thread.

### Duplicate tool execution

```mermaid
flowchart TB
  A["Activity: execute_tool(step_id)"] --> B{"tool_executions row<br/>for step_id?"}
  B -- "succeeded" --> R["Return stored result"]
  B -- "started / unknown" --> C{"Tool idempotency"}
  C -- native --> D["Re-call provider with same<br/>idempotency key<br/>(e.g. Stripe Idempotency-Key)"]
  C -- emulated --> E["Look up effect at provider<br/>(search sent mail by<br/>X-Platform-Idem header,<br/>event by extendedProperty)"]
  C -- none --> F["Mark unknown,<br/>ask user to confirm<br/>before retrying"]
  B -- none --> G["INSERT started (unique step_id)"] --> H["Call provider with key<br/>embedded where possible"] --> I["UPDATE succeeded + provider_ref"]
  E -- found --> R
  E -- "not found" --> H
```

Emulated idempotency: stamp created objects with the key (email header `X-Idempotency-Key`, calendar `extendedProperties.private.idem`, Slack `client_msg_id`, Notion property) so a retry can find the earlier effect.

### External API failures

Per-provider circuit breakers and token buckets (see [connector-platform.md](connector-platform.md#rate-limits-and-retries)). Tasks hitting an open circuit go to `waiting_external` with a timer, not `failed`.

### Network interruptions

- Client ↔ API: SSE resume via `Last-Event-ID`; sends idempotent.
- Worker ↔ provider: retries as above; ambiguous outcomes resolved via idempotency lookups.
- Worker ↔ Temporal: SDK reconnects; activity results are re-reported.

### Long-running workflows

- `continue_as_new` every ~1,000 history events (Temporal history limit hygiene).
- Workflow state kept small (IDs, counters); data lives in Postgres.
- Versioning: `workflow.patched()` for code changes affecting running workflows; long waits mean old versions must be supported for at least the max approval expiry (7 days) plus margin.

### Retry storms

- Exponential backoff with full jitter everywhere.
- Retry budgets: per provider, retries ≤ 20% of requests over a 1-min window; beyond that fail fast.
- Circuit breakers stop retries against a down dependency.
- Schedules jittered (±20 min for checks) to avoid top-of-hour stampedes.

### Rate limiting

| Layer | Limit |
|---|---|
| Edge | Per IP and per session request rates (WAF) |
| API | Per user: 10 messages/min, 60 mutating requests/min |
| Model | Org-level token-per-minute pool split across queues; interactive reserved 60% |
| Providers | Token buckets per integration/app |
| Execution | VM quotas per user and global admission |

### Backpressure

- Temporal task queue depth and schedule-to-start latency are the primary signals.
- When `background` schedule-to-start latency > 5 min: delay proactive checks (skip a cycle rather than pile up), reduce triage batch frequency, never delay interactive.
- Browser pool exhausted: new browser tasks wait in `waiting_external` with position shown; user-started tasks get priority over proactive ones.
- Ingestion: webhook receiver always accepts (fast 2xx), writes to durable queue; sync workers consume at their rate.

### Dead-letter queues

| Pipeline | DLQ |
|---|---|
| Outbox relay | `outbox` rows failing 10 times → `outbox_dead` + alert |
| Webhook processing | `raw_webhooks.status='dead'` after 8 attempts |
| Notification delivery | `notification_deliveries` failed → retried 5×, then dead + in-app only |
| Workflows | Activities exhausting retries fail the *step*; workflow decides (re-plan, ask user, fail task). No silent drops. |

DLQ items are visible in an ops console and replayable.

### Eventual consistency

- Within a module: strong consistency (single Postgres transaction).
- Across modules: outbox pattern: business write + `outbox` insert in one transaction; relay publishes. Consumers converge.
- Client views: snapshot + event stream; the `seq` per stream guarantees order and gap detection.
- Accepted lag: memory extraction (minutes), search indexes (seconds), usage counters (seconds; hard limits re-checked against Postgres before expensive calls).

### Distributed locking

Prefer to avoid locks:

| Need | Mechanism |
|---|---|
| One workflow per task | Temporal workflow ID = `task:{task_id}` (uniqueness enforced by Temporal) |
| One sync per integration at a time | Workflow ID `sync:{integration_id}` with `WorkflowIdReusePolicy` |
| Token refresh single-flight | Postgres advisory lock on credential ID in the vault |
| Browser control | Lease row with `controller`, `lease_expires_at`, compare-and-set update |
| Per-user concurrency | Redis semaphore with TTL; correctness re-checked in Postgres |

### Idempotency summary

| Operation | Key |
|---|---|
| API mutations | `Idempotency-Key` header, 24 h |
| Message send | `client_message_id` |
| Task creation from proactive planner | `hash(user_id, source_signal_ids, proposal_kind)` |
| Tool execution | `hash(task_id, step_id)` |
| Notifications | `group_key` + time bucket |
| Approval decisions | `approval_id` state machine (only `pending` → decided) |

### Workflow recovery

```mermaid
flowchart TB
  F["Step failed after retries"] --> C{"Failure class"}
  C -- "transient dependency<br/>(circuit open, rate limit)" --> W["waiting_external<br/>timer + retry later"]
  C -- "auth required" --> U["waiting_user<br/>reconnect prompt"]
  C -- "bad plan / tool error" --> RP["Re-plan with error context<br/>(max 2 re-plans)"]
  C -- "unknown side-effect outcome" --> Q["Ask user to confirm<br/>before any retry"]
  C -- "budget / limit" --> P["paused_limit"]
  C -- "bug / invariant violated" --> FAIL["failed<br/>+ alert + keep checkpoint"]
  RP --> OK{"Recovered?"}
  OK -- yes --> RUN["running"]
  OK -- no --> FAIL
  FAIL --> RETRY["User: Retry from here<br/>(new agent run from last<br/>good checkpoint)"]
```
