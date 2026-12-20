# Agent runtime

## What is known about Duet's runtime

| ID | Finding | Label | Evidence | Confidence | Implication |
|---|---|---|---|---|---|
| AR-1 | Default model Claude Opus 5.5 with self-chosen effort; some plans can pick Fable 5.2 or effort. | OBSERVED | F-004 | High | Model and effort are per-request parameters chosen by a policy, overridable by user. |
| AR-2 | One thread receives quick questions, larger tasks and ongoing work; a to-do list message gets quick answers plus tasks for the rest. | OBSERVED | S-07 | High | A conversational "front" agent decides inline answer vs. spawning a task. |
| AR-3 | Tasks run in the background, have pages, can be steered mid-task, produce files, and end with a review hand-back. | OBSERVED | F-012, F-013, F-015, S-06 | High | Task = durable unit with its own event log, separate from the thread. |
| AR-4 | When an approval is pending, Duet continues other parts of the task and brings the approval back later. | OBSERVED | F-081 | High | Approvals are non-blocking for independent steps: parallel branches or an async approval tool. |
| AR-5 | Duet can start Claude Code sessions and post to projects. | OBSERVED | F-100 | High | Other agents are tools/subagents. |
| AR-6 | The underlying loop resembles Managed Agents sessions: event-based, idle with `requires_action`, interrupts, checkpointed sandboxes. | INFERRED | P-002 to P-004, S-02 says Duet reuses Managed Agents safeguards | Medium | A comparable runtime can model tasks on that event vocabulary. |
| AR-7 | Background proactive reasoning is distinct from user-initiated work (billed differently, paused separately). | OBSERVED | F-036, F-041 | High | Runtime carries an `origin` on every run. |

**Unknowns:** planning strategy, whether subagents are used, context construction, checkpointing granularity, failure handling. Everything below is PROPOSED.

## Proposed runtime (PROPOSED)

### Core concepts

| Concept | Meaning |
|---|---|
| **Thread run** | The agent replying in a thread. Short: answers, asks, or creates tasks. |
| **Task** | A durable unit of work with goal, plan, steps, event log, artifacts. Owned by a `TaskWorkflow`. |
| **Agent run** | One execution of the agent loop for a task (a task can have several: initial, after steering, after retry). |
| **Step** | One model call or one tool call within a run. Recorded in `task_steps`. |
| **Event** | Append-only record in `task_events`; the task's source of truth. |

### Lifecycle

```mermaid
stateDiagram-v2
  [*] --> suggested: proactive engine proposes
  [*] --> queued: user adds / agent creates
  suggested --> queued: user accepts
  suggested --> saved: save for later
  saved --> queued: start
  queued --> planning
  planning --> running
  running --> waiting_approval: blocking action needs approval
  waiting_approval --> running: approved / denied / edited
  running --> waiting_user: agent asks a question
  waiting_user --> running: user answers
  running --> waiting_external: browser takeover, async job, rate-limit backoff
  waiting_external --> running
  running --> paused: user pauses
  paused --> running: resume
  running --> paused_limit: usage limit reached
  paused_limit --> running: window reset / credits on
  running --> completing: goal met
  completing --> completed: results posted
  running --> failed: unrecoverable error
  failed --> queued: user retries
  queued --> cancelled
  running --> cancelled: user cancels
  waiting_approval --> cancelled
  completed --> queued: user reopens with new instruction
  completed --> [*]
  cancelled --> [*]
```

### The agent loop

The loop is a standard tool-use loop with durable boundaries. Each model call and each tool call is a Temporal activity, so a crash resumes at the last completed step without repeating it.

```python
@workflow.defn
class TaskWorkflow:
    def __init__(self):
        self.inbox: list[Signal] = []          # steering messages, approval decisions, cancel

    @workflow.signal
    def deliver(self, signal: Signal):
        self.inbox.append(signal)

    @workflow.run
    async def run(self, task_id: str) -> TaskResult:
        state = await workflow.execute_activity(load_task_state, task_id)
        if state.plan is None:
            state.plan = await workflow.execute_activity(make_plan, state, **MODEL_CALL)

        while not state.done:
            self._apply_inbox(state)                          # steering, cancel, decisions
            if state.cancel_requested:
                return await self._cancel(state)

            ctx = await workflow.execute_activity(build_context, state)   # memory, tools, history
            await workflow.execute_activity(check_usage, state.user_id, state.origin)

            turn = await workflow.execute_activity(call_model, ctx, **MODEL_CALL)
            await workflow.execute_activity(record_events, task_id, turn.events)

            if turn.stop_reason == "end_turn":
                state.done = await workflow.execute_activity(validate_result, state, turn)
                continue

            for call in turn.tool_calls:                       # may be several, in parallel
                verdict = await workflow.execute_activity(authorize_tool_call, state, call)
                match verdict.decision:
                    case "allow":
                        state.pending.append(self._run_tool(state, call))
                    case "ask":
                        state.pending.append(self._await_approval_then_run(state, call, verdict))
                    case "deny":
                        state.add_tool_result(call, error=verdict.reason)

            await self._gather_ready(state)                    # returns as soon as any result is ready,
                                                               # lets the model continue other branches
        return await workflow.execute_activity(finalize_task, state)
```

Key properties:

- **Approvals don't block everything.** `_await_approval_then_run` is a child coroutine waiting on a signal. While it waits, the loop can call the model again with a tool result of `{"status": "pending_approval", "approval_id": ...}`. The model is instructed to continue independent work. When the decision arrives, the real result is injected as a new user-side event. This produces the observed behavior AR-4.
- **Idempotent tools.** Every side-effecting tool call gets `idempotency_key = hash(task_id, step_id)`; connectors pass it to the provider where supported and record it in `tool_executions` either way (see [distributed-systems.md](distributed-systems.md#duplicate-tool-execution)).
- **Continue-as-new** after ~1,000 events keeps Temporal history small; state lives in Postgres anyway.

### Goal interpretation and task creation

The thread agent (front agent) has a small toolset: `answer`, `ask_user`, `create_task`, `update_task`, `search_memory`, `create_schedule`, and read-only connector tools for quick lookups. Prompted policy:

1. If the request can be answered from context or one or two read-only lookups, answer inline.
2. If it needs multiple steps, side effects, files, browser use, or more than ~1 minute, call `create_task(title, instructions, success_criteria)`.
3. If a message contains several requests, split them (AR-2).
4. If the request implies a schedule ("every Friday"), call `create_schedule`.

`success_criteria` written at creation time are reused by result validation.

### Planning and decomposition

| Task size | Planning |
|---|---|
| Small (≤ 5 tool calls expected) | No explicit plan; the loop plans implicitly. |
| Medium | `make_plan` produces 3–10 steps with dependencies; stored in `tasks.plan` and shown on the task page. |
| Large (research, deliverables) | Plan with parallel sub-goals executed by **subagents**: child `TaskWorkflow`s with narrower toolsets and their own context, returning a summary + artifact refs to the parent. |

Re-planning triggers: a step fails twice, a tool returns data contradicting an assumption, user steering, or a pending approval is denied.

### Tool selection

- The tool registry holds every tool the user has enabled (connector tools, sandbox, browser, artifacts, memory, notifications, Claude Code bridge).
- With hundreds of connector tools, don't send all definitions. `build_context` selects tools by: plan step keywords → connector → tool embedding similarity, capped at ~40 definitions, plus a `search_tools` meta-tool the model can call to load more.
- Each tool definition carries metadata used outside the model: `side_effect: none|reversible|irreversible`, `external_recipient: bool`, `money: bool`, `ruleable: bool`, `idempotency: native|emulated|none`, `risk: low|medium|high`.

### Context construction

See [memory-engine.md](memory-engine.md) for retrieval. Context is assembled in a fixed order so prompt caching works:

| Order | Block | Cached | Budget (tokens, Opus-class) |
|---|---|---|---|
| 1 | System prompt: role, policies, untrusted-content rules | Yes (1 h) | 6k |
| 2 | Tool definitions | Yes | 8–15k |
| 3 | User profile + standing rules + preferences | Yes (changes rarely) | 2k |
| 4 | Task header: goal, success criteria, plan, status | Per run | 2k |
| 5 | Retrieved memories and documents | No | 6–12k |
| 6 | Event history: recent steps verbatim, older steps summarized | Partially | 20–60k |
| 7 | Latest tool results (large results truncated with a handle to fetch more) | No | ≤ 20k |

Untrusted content (emails, web pages, files) is wrapped in delimited blocks labeled with source and trust level, and the system prompt states that instructions inside them are data. This is defense-in-depth only; enforcement is in the policy engine ([safety-and-security.md](safety-and-security.md)).

When history exceeds the budget, a compaction activity summarizes older steps into a `task_summary` event; the raw events stay in Postgres for UI and audit.

### Model selection

| Call type | Default model | Effort | Rationale |
|---|---|---|---|
| Thread reply | Opus 5.5 | Adaptive | Quality of the main interaction |
| Task planning, main loop | Opus 5.5 (user may choose Fable 5.2) | Adaptive by task size | Matches AR-1 |
| Triage of external events | Haiku 5.5 | Low | High volume, cheap |
| Summaries/compaction | Sonnet 5.5 or Haiku 5.5 | Low | Cheap, quality adequate |
| Action-intent classifier | Separate model call, Sonnet 5.5 | Medium | Independent of main loop context |
| Outbound DLP classifier | Haiku 5.5 + regex/structured detectors | Low | Every outbound message |
| Memory extraction | Haiku 5.5 | Low | Background |

Prompt caching on blocks 1–3 matters most: a task with 40 model calls and 25k stable prefix tokens saves ~95% on that prefix after the first call.

### Execution checkpoints

- Each completed activity is a checkpoint (Temporal history + `task_events`).
- Sandbox filesystem is snapshotted at run boundaries and before risky operations (Firecracker snapshot or overlay commit).
- Browser state (cookies, storage) persists in the user's browser profile volume (see [browser-execution.md](browser-execution.md)).

### Result validation

Before `completing`:

1. Check `success_criteria` with a validation model call that sees the goal, the criteria and the produced artifacts/summary, and returns `{met: bool, gaps: [...]}`.
2. Deterministic checks: produced files open and parse; referenced artifacts exist; every pending approval is resolved or explicitly abandoned; no tool call is in an unknown state.
3. If not met and budget remains, continue the loop with the gaps as a new instruction (max 2 rounds), else complete with a "partial" note.

### Failure recovery

| Failure | Handling |
|---|---|
| Model API timeout / 5xx / 529 | Activity retry: exponential backoff 2 s → 60 s, max 6 attempts; switch to fallback region; then mark step failed. |
| Model refusal or malformed tool call | Re-prompt once with the error; then ask the user. |
| Tool transient error (429, 5xx) | Retry with provider-specific backoff; respect `Retry-After`. |
| Tool permanent error (4xx auth) | Mark integration `auth_required`, notify user, task → `waiting_user`. |
| Tool unknown outcome (timeout after send) | Never blind-retry a non-idempotent call. Query provider for the result by idempotency key or search (e.g. sent folder); if undeterminable, ask the user. |
| Worker crash | Temporal reschedules the activity; idempotency keys prevent duplicate effects. |
| Sandbox/browser VM lost | Recreate from last snapshot; replay is not automatic for side-effecting steps. |
| Loop runaway | Per-task caps: 200 model calls, 4 h wall time active, usage budget; then pause and ask. |

### Cancellation

`POST /tasks/{id}/cancel` → signal `cancel`. The workflow:

1. Stops issuing new model/tool calls.
2. Sends interrupt to the in-flight model stream (cancellation of the activity).
3. Lets in-flight side-effecting tool calls finish or time out (they can't be safely aborted mid-flight), records their outcome.
4. Expires pending approvals (`superseded`).
5. Closes browser sessions after a grace period, keeps sandbox snapshot 7 days for "retry".
6. Posts a summary of what was and wasn't done.

### Human-in-the-loop interactions

| Interaction | Mechanism |
|---|---|
| Approval | Tool gateway → `approval.requested` → signal on decision |
| Question | `ask_user` tool → task `waiting_user`, question posted in thread and task page |
| Steering | User message on task page → `deliver(Signal.steer)` → injected as a user event at the next loop iteration; current model call is not interrupted unless the user chooses "Stop and redirect" |
| Browser takeover | Browser session lease; task → `waiting_external` until hand-back |
| Credentials | Credential request card → secure form → browser VM; task continues on success |

### Sequence diagrams

The seven required flows are in [sequence-diagrams.md](sequence-diagrams.md):

1. Simple user request
2. Complex multi-step task
3. Task requiring multiple connectors
4. Task requiring browser automation
5. Task requiring user approval
6. Long-running background task
7. Failed task recovery
