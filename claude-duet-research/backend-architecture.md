# Backend architecture

## What is known

Duet's backend is not observable from public sources. These findings bound the design:

| ID | Finding | Label | Evidence | Confidence |
|---|---|---|---|---|
| BE-1 | Duet runs on the Claude account: identity, plan, usage limits, memory, connectors and artifacts are account-level and shared with other Claude apps. | OBSERVED | F-002, F-040, F-090, F-096, F-113 | High |
| BE-2 | Usage is metered per user against a five-hour and a weekly limit; background work is charged to the weekly limit only. | OBSERVED | F-040, F-041 | High |
| BE-3 | Team plans add org-level switches (enable Duet, delete org data, memory off) restricted to owners. | OBSERVED | F-006, F-097, F-095 | High |
| BE-4 | Credentials and approvals are processed on machines the model can't access. | OBSERVED | F-060 | High |
| BE-5 | Duet services are therefore *tenants of a shared account platform*, not a standalone stack: they consume identity, billing, memory and connector services owned elsewhere. | INFERRED | BE-1 to BE-3 | High |
| BE-6 | Duet likely has its own services for: thread/task state, scheduling/proactive checks, the cloud computer and browser, and approvals. | INFERRED | Features absent from the regular Claude app (F-012, F-030, F-051, F-017) | Medium |

**Unknowns:** service boundaries, language, data stores, gateway, how Duet calls Managed Agents (if at all). See [open-questions.md](open-questions.md).

## Proposed backend (PROPOSED)

### Process types

| Process | Runs | Scales on | Notes |
|---|---|---|---|
| `api` | FastAPI app: REST + SSE | Requests, open streams | Stateless; SSE fan-out via Redis. |
| `worker` | Temporal workers: workflows and activities (agent loop, tool gateway, proactive planner, notifier) | Task queue depth | Separate task queues: `interactive`, `background`, `browser`, `sync`. |
| `ingest` | Webhook receiver + pollers + normalizer | Event rate | Writes `external_events`, emits to proactive engine. |
| `egress-proxy` | Credential substitution proxy | Outbound request rate | Secrets zone; small codebase, separate deploy and review. |
| `vault` | Credential storage API | Low | Secrets zone; KMS envelope encryption. |
| `compute-cp` | Sandbox/browser VM lifecycle | VM count | Talks to the VM fleet (Firecracker hosts). |
| `secure-form` | Password-form endpoint | Low | Secrets zone; separate origin. |

The first three are one Python codebase (`platform/`). The last four are deliberately separate even in the MVP: they hold secrets or control isolation, and their small size makes them reviewable.

### Code layout (modular monolith)

```
platform/
  app/                  # FastAPI app factory, middleware, routers mounted per module
  modules/
    identity/           # users, tenants, sessions, devices, step-up
    threads/            # threads, items, message events
    tasks/              # tasks, steps, task events, state machine
    agent/              # agent loop, context builder, model client, prompts
    tools/              # tool registry, tool gateway, tool schemas
    policy/             # rules, action classifier, DLP classifier, approvals
    memory/             # memory store, retrieval, consolidation
    proactive/          # schedules, triage, briefs, suggestions
    connectors/         # connector registry, MCP client, sync, normalizers
    compute/            # client for compute-cp: sandboxes, browser sessions
    artifacts/          # storage, versions, signed URLs
    notifications/      # generation, preferences, delivery
    usage/              # metering, limits, credits
    audit/              # append-only audit log
  workflows/            # Temporal workflow definitions (thin; call module services)
  events/               # event schemas (pydantic), outbox, stream publisher
  infra/                # db session, redis, s3, temporal client, otel
```

Rules that keep it splittable:

1. Modules talk to each other through a public `service.py` interface, never through each other's tables.
2. Each table belongs to one module.
3. Cross-module side effects go through domain events (outbox), not direct calls, where ordering allows.
4. No module imports `app/` (HTTP) code.

### Request path

```mermaid
flowchart LR
  C["Client"] --> LB["LB / WAF"] --> MW["Middleware:<br/>request id, OTel span,<br/>session auth, CSRF,<br/>tenant context,<br/>rate limit"]
  MW --> R["Router (module)"]
  R --> S["Module service"]
  S --> DB[("Postgres<br/>(row-level tenant filter)")]
  S --> T["Temporal client<br/>(start / signal workflow)"]
  S --> OB["Outbox insert<br/>(same transaction)"]
  OB --> PUB["Outbox relay"] --> REDIS[("Redis pub/sub")] & BUS[("Event stream")]
```

### Authentication and session management

| Concern | Design |
|---|---|
| Identity | Shared account service (OIDC). The platform stores `users` keyed by the account's subject ID. |
| Web sessions | Opaque session ID in an `HttpOnly` cookie; session row in Postgres, cached in Redis (TTL 10 min). Idle timeout 30 days, absolute 90 days. |
| Native apps | OAuth 2.0 authorization code + PKCE; 15-minute access JWT, rotating refresh token bound to device. |
| Step-up | Passkey (WebAuthn) assertion within the last 5 minutes for: enabling "Always allow" on a saved login, changing rules that remove approvals, deleting data, enabling remote computer control. |
| Trusted devices | `devices` table with attestation; some chats can be restricted to trusted devices (S-05 describes this for remote Mac control). |
| Log out of all devices | Revoke all sessions and refresh tokens; also downgrades every "Always allow" credential to require re-approval (F-065, S-03). |

### Authorization and tenant isolation

- Every row carries `tenant_id` (personal accounts are a tenant of one). Every query runs with a `tenant_id` from the authenticated session.
- Enforce in two layers: application repository filters **and** PostgreSQL row-level security (`SET app.tenant_id` per transaction; RLS policies on every tenant table). A missing filter then fails closed.
- Object IDs are opaque, prefixed, random (`tsk_`, `thr_`, `apr_`): no enumeration.
- Workers act with the identity of the task's owner. A workflow's activities receive `(tenant_id, user_id)` from the workflow input and set the same RLS context.
- Org policy (Team): `org_policies` table read by the policy engine (Duet enabled, memory allowed, connectors allowed, computer use allowed).

### Usage metering

| Step | Design |
|---|---|
| Measure | Every model call records input, cached, output tokens and model in `usage_records`, with `task_id` and `origin` (`interactive` or `background`). |
| Convert | A pricing function converts tokens to "usage units" per model. Plan limits are expressed in units. |
| Windows | Rolling five-hour and weekly counters in Redis (sorted sets or fixed buckets), reconciled hourly from Postgres. |
| Enforce | Before each model call the agent runtime calls `usage.check(user, origin)`. Background origin checks only the weekly window (BE-2). On exceed: interactive → `usage.limit_reached` to user; background → workflow pauses (`paused_limit`) and resumes when the window resets or credits are enabled (F-042). |
| Budget per task | Optional per-task ceiling (like Managed Agents budgets) to stop runaway loops. |

### Background execution

Everything that outlives a request runs in Temporal workflows:

| Workflow | Started by | Lifetime |
|---|---|---|
| `ThreadWorkflow(thread_id)` | First message in a thread | Long-lived; continues-as-new every N events |
| `TaskWorkflow(task_id)` | Task created | Until completed/failed/cancelled; may wait days |
| `RoutineWorkflow(schedule_id)` | Temporal Schedule | One run per fire |
| `ProactiveCheckWorkflow(user_id)` | Temporal Schedule (every few hours, per user, jittered) | Minutes |
| `MorningBriefWorkflow(user_id)` | Schedule at user's local brief time | Minutes |
| `ConnectorSyncWorkflow(integration_id)` | Schedule or webhook | Minutes |
| `DeleteUserDataWorkflow(user_id)` | User or org owner | Hours; delayed 7 days for org deletion (F-093) |

See [agent-runtime.md](agent-runtime.md) and [distributed-systems.md](distributed-systems.md).

### API boundaries

| API group | Purpose | Spec |
|---|---|---|
| Threads | Main thread, channels, messages, items, stream | [api-specification.md#threads](api-specification.md#threads) |
| Tasks | Create, list, get, steer, pause, cancel, stream | [api-specification.md#tasks](api-specification.md#tasks) |
| Approvals | List pending, decide | [api-specification.md#approvals](api-specification.md#approvals) |
| Rules | Standing permissions | [api-specification.md#rules](api-specification.md#rules) |
| Artifacts | List, get, versions, download, share | [api-specification.md#artifacts](api-specification.md#artifacts) |
| Connectors | Catalog, connect (OAuth), disconnect, tool toggles | [api-specification.md#connectors](api-specification.md#connectors) |
| Browser sessions | Live view, take control, hand back, secure form | [api-specification.md#browser-sessions](api-specification.md#browser-sessions) |
| Schedules | Routines, pause all | [api-specification.md#schedules](api-specification.md#schedules) |
| Memory | View, edit, delete, reset | [api-specification.md#memory](api-specification.md#memory) |
| Notifications | List, read, preferences, devices | [api-specification.md#notifications](api-specification.md#notifications) |
| Account | Turn off, delete data, usage | [api-specification.md#account](api-specification.md#account) |
| Internal | Webhook intake, egress proxy control, compute-cp | Not public; mTLS service identities |

### Error model

All errors use RFC 9457 problem details:

```json
{
  "type": "https://errors.example.com/usage_limit_reached",
  "title": "Usage limit reached",
  "status": 429,
  "code": "usage_limit_reached",
  "detail": "Your weekly limit resets on 2026-12-24T09:00:00Z.",
  "retry_after": "2026-12-24T09:00:00Z",
  "request_id": "req_01J..."
}
```

Stable `code` values: `not_found`, `forbidden`, `step_up_required`, `conflict`, `idempotency_key_reused`, `usage_limit_reached`, `rate_limited`, `resync_required`, `validation_error`, `connector_auth_required`, `action_blocked_by_policy`.

### Idempotency

All `POST` endpoints that create or act accept `Idempotency-Key`. The API stores `(tenant_id, key) → response` for 24 h in Postgres (`idempotency_keys`). Repeat with same body returns the stored response; same key with a different body returns `409 idempotency_key_reused`.

## Notification system (PROPOSED)

What is known: Duet posts in the main thread when a task finishes or needs a decision (F-018), notifies only when something needs attention with user-set topics and frequency (F-111), times notifications to wait for a pause (F-035), and asks users to turn on notifications (S-07). Delivery transport, aggregation and preferences are not documented.

### Pipeline

```mermaid
flowchart LR
  SRC["Producers:<br/>approval.requested,<br/>task.completed/failed,<br/>brief.ready, attention,<br/>reminder, auth_required"] --> GEN["Generate notification<br/>(kind, priority, group_key,<br/>deep link)"]
  GEN --> PREF{"User preferences<br/>+ org policy"}
  PREF --> SUP{"Suppression:<br/>quiet hours, active in app,<br/>duplicate group in window,<br/>daily cap, wait-for-pause"}
  SUP -- suppressed --> INAPP["In-app only<br/>(+ next brief)"]
  SUP -- deliver --> AGG["Aggregate:<br/>group_key within 10 min<br/>-> one summary push"]
  AGG --> CH{"Channels"}
  CH --> PUSH["APNs / FCM"]
  CH --> MAIL["Email (security,<br/>account, digest)"]
  CH --> WEB["In-app SSE"]
  PUSH & MAIL --> RETRY["Retry 5x with backoff;<br/>invalid token -> disable device"]
```

### Priority classes

| Priority | Kinds | Default channels | Quiet hours |
|---|---|---|---|
| P0 security | New device, "Always allow" enabled, credential removed, log out all | Email + push | Ignored |
| P1 action needed | Approval requested, task waiting on user, auth required | Push + in-app | Held unless user allowed breakthrough |
| P2 result | Task completed, brief ready | Push + in-app | Held |
| P3 info | FYI, suggestions | In-app; included in brief | N/A |

Security emails mirror the published saved-login notifications (F-066).

### Preferences

`notification_preferences(user_id, kind, channels[], enabled)`, plus `quiet_hours_start/end`, `timezone`, `max_proactive_push_per_day`, `topics_muted[]`. Users can change them in settings or by telling the agent ("don't ping me about newsletters"); the agent writes them through a `set_notification_preference` tool, which shows a confirmation.

### Delivery

- Push payloads contain no sensitive content by default: title + generic body ("Duet needs your decision on an email to 3 people"); full content loads in-app after authentication.
- Device tokens refreshed on app start; APNs `410` / FCM `UNREGISTERED` disables the token.
- Delivery attempts recorded in `notification_deliveries`; SLO in [infrastructure-and-scaling.md](infrastructure-and-scaling.md#slos).

## Artifact management (PROPOSED)

What is known: larger jobs produce editable files (briefs, financial models, decks, dashboards) shown in the Make tab (F-015); numbers link back to sources (F-015, press); artifacts are shared with the Claude account (F-113); deleting Duet data may keep some artifacts (F-093). Storage, versioning and sharing are not documented.

### Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Drafting: agent writes to /outputs in sandbox
  Drafting --> Ingested: artifact service copies, hashes, detects type
  Ingested --> Available: preview rendered, row created (version 1)
  Available --> Available: new version (agent revision or user edit)
  Available --> Shared: user creates share link
  Shared --> Available: link revoked / expired
  Available --> Deleted: user deletes
  Deleted --> [*]: purged after 30 days
```

### Design

| Concern | Design |
|---|---|
| Creation | Agent tools `create_document`, `create_spreadsheet`, `create_presentation`, `create_pdf` generate files in the sandbox (python-docx, openpyxl, python-pptx, reportlab/LibreOffice) and write to `/outputs`; `publish_artifact(path, title, sources)` ingests. |
| Storage | `s3://artifacts/{tenant}/{artifact_id}/v{n}/{filename}`, SSE-KMS with tenant key. Content hash dedupes identical versions. |
| Versioning | Immutable versions; `latest_version` pointer. User edits in a viewer create a new version authored by `user`. Agent revisions read the latest version first (feedback carries over, F-113). |
| Source links | `sources` JSON: list of `{type: email|file|sheet|url, ref, label}`; cells or paragraphs can carry source anchors (e.g. spreadsheet cell comments or a sources sheet). |
| Previews | Async render to PDF/PNG thumbnails (LibreOffice in a sandbox) for the gallery. |
| Retrieval | `GET /artifacts/{id}`; download via 5-minute signed URL; `Content-Disposition: attachment`; served from a separate download domain so a malicious file can't run in the app origin. |
| Sharing | Opt-in share link: random token (only hash stored), expiry default 30 days, view-only, revocable; access logged. Org policy can disable external sharing. |
| Access control | Owner only by default; RLS on `artifacts`; signed URLs bound to user session at issue time. |
| Expiration | Artifacts kept until deleted; draft/intermediate files in sandboxes expire with sandbox snapshots (7 days). |
| Formats | DOCX, XLSX, PPTX, PDF, CSV, Markdown, HTML dashboards (served sandboxed with CSP, no network). |
