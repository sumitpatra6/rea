# API specification (PROPOSED)

This is a proposed public API for a comparable platform. **It is not Duet's API.** Duet's endpoints, paths and payloads were not observed (no traffic was inspected). Resource shapes are designed to support the behaviors in [evidence-ledger.md](evidence-ledger.md); the fact IDs in each section show which behavior each endpoint serves.

## Conventions

| Item | Rule |
|---|---|
| Base | `https://api.example.com/v1` |
| Auth | Web: session cookie + `X-CSRF-Token`. Native: `Authorization: Bearer <access JWT>`. |
| IDs | Prefixed opaque strings: `usr_`, `thr_`, `itm_`, `tsk_`, `stp_`, `apr_`, `rul_`, `art_`, `int_`, `brs_`, `sch_`, `mem_`, `ntf_`, `upl_`. |
| Time | RFC 3339 UTC. |
| Pagination | Cursor: `?limit=50&cursor=...` → `{ "data": [...], "next_cursor": "..." }`. |
| Idempotency | `Idempotency-Key` header on every mutating `POST`. |
| Errors | RFC 9457 problem details (see [backend-architecture.md](backend-architecture.md#error-model)). |
| Streams | SSE; `id:` is the per-stream `seq`; resume with `Last-Event-ID`. |
| Versioning | Path `/v1`; additive changes only within a version. |

Schemas below use Pydantic-style pseudo-types.

## Threads

Serves F-010, F-018, F-092.

| Method | Path | Purpose |
|---|---|---|
| GET | `/threads?kind=main\|channel` | List threads (the main thread always exists) |
| POST | `/threads` | Create a channel |
| GET | `/threads/{thread_id}` | Thread metadata |
| PATCH | `/threads/{thread_id}` | Rename/archive a channel |
| GET | `/threads/{thread_id}/items?before=&limit=` | Page history (snapshot) |
| POST | `/threads/{thread_id}/messages` | Send a message |
| GET | `/threads/{thread_id}/stream` | SSE stream |
| GET | `/search/conversations?q=` | Search past chats (respects user setting) |

```python
class SendMessageRequest(BaseModel):
    client_message_id: str            # client UUID; idempotency for this send
    content: list[ContentBlock]       # text | upload_ref | voice_ref
    reply_to_item_id: str | None = None

class ContentBlock(BaseModel):
    type: Literal["text", "upload", "voice"]
    text: str | None = None
    upload_id: str | None = None

class SendMessageResponse(BaseModel):   # 202 Accepted
    item_id: str
    seq: int
    thread_id: str

class ThreadItem(BaseModel):
    id: str
    thread_id: str
    seq: int
    kind: Literal["user_message", "agent_message", "task_card", "approval_card",
                  "brief", "suggestion", "system_notice", "file"]
    author: Literal["user", "agent", "system"]
    content: list[ContentBlock]
    task_id: str | None
    approval_id: str | None
    created_at: datetime
```

**Stream events** (`thread:{id}`): `user.message`, `agent.message.started`, `agent.message.delta`, `agent.message.completed`, `task.card.updated`, `approval.requested`, `approval.resolved`, `thread.item.deleted`.

## Tasks

Serves F-012, F-013, F-014, F-081, F-111.

| Method | Path | Purpose |
|---|---|---|
| GET | `/tasks?view=active\|saved\|history&needs_input=true` | List |
| POST | `/tasks` | Create (user-added task) |
| POST | `/tasks/{task_id}/accept` | Accept a suggested task (starts it) |
| POST | `/tasks/{task_id}/save-for-later` | Move to saved |
| GET | `/tasks/{task_id}` | Detail with current step and pending approvals |
| GET | `/tasks/{task_id}/events?after_seq=` | Full activity log |
| POST | `/tasks/{task_id}/messages` | Steer mid-task |
| POST | `/tasks/{task_id}/pause` , `/resume` | Pause/resume |
| POST | `/tasks/{task_id}/cancel` | Cancel (graceful) |
| POST | `/tasks/{task_id}/complete` , `/reopen` | User marks done / reopens |
| POST | `/tasks/{task_id}/retry` | Retry from last checkpoint after failure |
| GET | `/tasks/{task_id}/stream` | SSE |

```python
TaskStatus = Literal[
    "suggested", "saved", "queued", "planning", "running",
    "waiting_approval", "waiting_user", "waiting_external",
    "paused", "paused_limit", "completing",
    "completed", "failed", "cancelled",
]

class CreateTaskRequest(BaseModel):
    title: str
    instructions: str
    thread_id: str | None = None         # where updates are posted; default main
    schedule_id: str | None = None
    priority: Literal["low", "normal", "high"] = "normal"

class Task(BaseModel):
    id: str
    title: str
    status: TaskStatus
    origin: Literal["user", "agent_suggested", "routine", "proactive"]
    needs_input: bool
    progress_summary: str | None          # one-line, written by the agent
    current_step: TaskStepSummary | None
    pending_approval_ids: list[str]
    artifact_ids: list[str]
    created_at: datetime
    updated_at: datetime
    completed_at: datetime | None
    error: TaskError | None

class TaskStepSummary(BaseModel):
    id: str
    kind: Literal["plan", "model", "tool", "approval", "browser", "subtask"]
    title: str
    status: Literal["running", "succeeded", "failed", "skipped", "waiting"]
    started_at: datetime
```

**Stream events** (`task:{id}`): `task.status_changed`, `task.step.started`, `task.step.completed`, `task.tool.called` (redacted summary), `task.message`, `approval.requested`, `approval.resolved`, `browser.session.available`, `artifact.created`, `task.completed`, `task.failed`.

## Approvals

Serves F-017, F-080, F-081, F-083.

| Method | Path | Purpose |
|---|---|---|
| GET | `/approvals?status=pending` | Pending approvals across tasks |
| GET | `/approvals/{approval_id}` | Detail |
| POST | `/approvals/{approval_id}/decision` | Decide |

```python
class Approval(BaseModel):
    id: str
    task_id: str
    status: Literal["pending", "approved", "denied", "expired", "superseded"]
    action: CanonicalAction             # server-built, not model prose
    recommendation: str | None          # the agent's suggested choice and why
    risk: Literal["low", "medium", "high"]
    ruleable: bool                      # false for payments, deleting orders, creating accounts
    expires_at: datetime | None
    created_at: datetime

class CanonicalAction(BaseModel):
    tool: str                           # e.g. "gmail.send_message"
    target: str                         # e.g. account / site / channel
    recipients: list[str]               # every recipient (F-080)
    content_preview: str                # full content as it will be sent
    amount: Money | None
    arguments_hash: str                 # hash of exact tool arguments to execute

class DecisionRequest(BaseModel):
    decision: Literal["allow_once", "always_allow", "deny", "edit"]
    edited_arguments: dict | None = None   # with decision="edit"
    rule_scope: RuleScope | None = None    # with "always_allow"
    note: str | None = None                # reason passed back to agent on deny
```

`always_allow` on a non-`ruleable` approval returns `422`. On `edit`, the server rebuilds `CanonicalAction`, re-runs policy, and executes only that exact argument set (`arguments_hash`).

## Rules

Serves F-083.

| Method | Path | Purpose |
|---|---|---|
| GET | `/rules` | List standing rules |
| POST | `/rules` | Create (requires step-up if it removes approvals for high-risk tools) |
| PATCH | `/rules/{rule_id}` , DELETE | Edit, delete |

```python
class Rule(BaseModel):
    id: str
    effect: Literal["allow", "ask", "deny"]
    tool_pattern: str                    # "slack.post_message"
    conditions: dict                     # {"channel": "#team-updates"}
    source: Literal["settings", "chat"]  # created by telling Duet in chat or in settings
    created_at: datetime
```

## Artifacts

Serves F-015, F-113.

| Method | Path | Purpose |
|---|---|---|
| GET | `/artifacts?kind=&task_id=` | List (Make tab) |
| GET | `/artifacts/{artifact_id}` | Metadata + versions |
| GET | `/artifacts/{artifact_id}/versions/{n}/download` | `302` to signed URL (5 min) |
| GET | `/artifacts/{artifact_id}/preview` | Rendered preview (HTML/PDF/image) |
| POST | `/artifacts/{artifact_id}/share` | Create share link (opt-in) |
| DELETE | `/artifacts/{artifact_id}` | Delete |

```python
class Artifact(BaseModel):
    id: str
    title: str
    kind: Literal["document", "spreadsheet", "presentation", "pdf", "dashboard", "image", "other"]
    mime_type: str
    latest_version: int
    size_bytes: int
    task_id: str | None
    sources: list[SourceRef]            # links back to emails/files used (F-015)
    created_at: datetime
```

## Connectors

Serves F-070 to F-074, F-096.

| Method | Path | Purpose |
|---|---|---|
| GET | `/connectors/catalog?q=` | Available connectors |
| GET | `/integrations` | User's connected apps |
| POST | `/integrations` | Start connection → `{ "authorize_url": ... }` |
| GET | `/integrations/oauth/callback` | OAuth redirect target |
| PATCH | `/integrations/{integration_id}` | Enable/disable individual tools |
| DELETE | `/integrations/{integration_id}` | Disconnect (revokes and deletes token) |

```python
class Integration(BaseModel):
    id: str
    connector_id: str                    # "gmail"
    account_label: str                   # "pat@example.com"
    status: Literal["active", "auth_required", "error", "revoked"]
    scopes: list[str]
    tools: list[ToolToggle]
    last_synced_at: datetime | None
```

## Browser sessions

Serves F-052 to F-056, F-062.

| Method | Path | Purpose |
|---|---|---|
| GET | `/browser-sessions/{id}` | Status, owner of control, current URL |
| POST | `/browser-sessions/{id}/take-control` | Request control lease |
| POST | `/browser-sessions/{id}/hand-back` | Return control |
| POST | `/browser-sessions/{id}/live-token` | Short-lived token for the live-view WebSocket |
| POST | `/browser-sessions/{id}/credential-requests/{req_id}/form-token` | Token to open the isolated password form |

```python
class BrowserSession(BaseModel):
    id: str
    task_id: str
    status: Literal["starting", "ready", "user_control", "closed"]
    controller: Literal["agent", "user", "none"]
    lease_expires_at: datetime | None
    current_url: str | None
```

Live view: `wss://live.example.com/v1/browser-sessions/{id}?token=...` carries JPEG/WebP screencast frames down and, only while `controller=user`, input events up.

## Schedules

Serves F-034, F-036.

| Method | Path | Purpose |
|---|---|---|
| GET/POST | `/schedules` | List/create routines |
| PATCH/DELETE | `/schedules/{id}` | Edit/delete |
| POST | `/proactive/pause` , `/proactive/resume` | Pause all scheduled work |
| GET/PUT | `/proactive/settings` | Brief time, check frequency, topics |

```python
class Schedule(BaseModel):
    id: str
    title: str
    instructions: str
    rrule: str                           # RFC 5545, e.g. "FREQ=WEEKLY;BYDAY=FR;BYHOUR=15"
    timezone: str
    next_run_at: datetime
    paused: bool
    created_via: Literal["chat", "settings"]
```

## Memory

Serves F-090, F-091, F-095.

| Method | Path | Purpose |
|---|---|---|
| GET | `/memory?kind=` | List memories (profile, preference, fact) |
| PATCH | `/memory/{id}` | Correct |
| DELETE | `/memory/{id}` | Delete one |
| POST | `/memory/reset` | Reset all (step-up) |
| GET | `/memory/working-notes` | Agent's working notes (proposed: visible, unlike Duet, see F-095) |

## Notifications

| Method | Path | Purpose |
|---|---|---|
| GET | `/notifications?unread=true` | In-app list |
| POST | `/notifications/{id}/read` | Mark read |
| GET/PUT | `/notifications/preferences` | Channels, quiet hours, topics |
| POST | `/devices` , DELETE `/devices/{id}` | Register push token |
| GET | `/streams/user` | User-level SSE |

## Account

| Method | Path | Purpose |
|---|---|---|
| GET | `/usage` | Current windows, remaining, reset times |
| POST | `/account/turn-off` | Stop all agent activity |
| POST | `/account/delete-data` | Start deletion workflow (step-up); returns job ID |
| GET | `/account/delete-data/{job_id}` | Progress |

## Internal APIs (not public)

| Caller → callee | Endpoint | Auth |
|---|---|---|
| Tool gateway → egress proxy | Outbound HTTP via proxy with `X-Vault-Ref` | mTLS + signed request |
| Worker → compute-cp | `POST /sandboxes`, `POST /browsers`, `POST /browsers/{id}/commands` | mTLS |
| SaaS → ingest | `POST /webhooks/{connector}/{integration_id}` | Provider signature verification |
| API → vault | `POST /credentials` (write-only), `DELETE /credentials/{id}` | mTLS, no read API reachable from Z2 |
