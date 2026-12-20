# Proactive intelligence engine

## What is known

| ID | Finding | Label | Evidence | Confidence |
|---|---|---|---|---|
| PE-1 | A morning brief each day: summary, priorities, overnight updates, meeting prep, conflicts, sometimes draft replies. | OBSERVED | F-030 | High |
| PE-2 | Connected apps are checked "every few hours" / "at set intervals"; urgent items can wait until the next check. The stated reason is plan-limit cost. | OBSERVED | F-031 | High |
| PE-3 | Duet notifies only when something needs attention; users can set topics and frequency, and tune by instruction ("leave newsletters out"). | OBSERVED | F-111, S-07 | High |
| PE-4 | It suggests tasks from email and calendar, tracks the user's commitments, follows up on quiet threads, flags time-sensitive chat items even when not tagged. | OBSERVED | F-032, F-033, F-018 | High |
| PE-5 | Recurring routines from natural language; "Pause all scheduled tasks" stops checks, brief and routines but not running work or one-time reminders. | OBSERVED | F-034, F-036 | High |
| PE-6 | Background work counts toward the weekly limit only; at a limit, brief and check-ins pause. | OBSERVED | F-041, F-042 | High |
| PE-7 | December release: more reasoning before a brief/check-in, better notification timing, waits for a pause in conversation; asks a third less often. | OBSERVED | F-035, F-089 | High |
| PE-8 | Proactivity is poll-and-reason on a schedule, not a continuous event stream into the model: the expensive step is an LLM pass per check, which is why frequency is bounded. | INFERRED | PE-2, PE-6 | High |
| PE-9 | Duet likely uses cheap deterministic syncing between checks (or webhooks) and spends model calls only at check time. | INFERRED | Cost argument from PE-2; nothing published | Low-medium |

**Unknowns:** whether syncing is webhook-driven or polled, whether checks are per-user scheduled or event-triggered, scoring models, brief generation time, how "time-sensitive" is decided. See [open-questions.md](open-questions.md).

## Deterministic processing vs. LLM reasoning

| | Deterministic pipeline | LLM reasoning |
|---|---|---|
| Does | Fetch, normalize, dedupe, thread, filter by rules, compute features, schedule | Judge importance in context, decide whether to act, draft, write briefs |
| Cost | Microseconds per event, no usage charge | Cents per check; charged to user's limit |
| Properties | Predictable, testable, explainable | Flexible, context-aware, can misjudge |
| Failure mode | Misses things rules don't cover | Over/under-alerting, prompt injection exposure |
| Runs | Continuously, on every event | On a schedule, on a filtered batch |

**Design rule (PROPOSED):** deterministic code decides *what reaches the model and when*; the model decides *what matters and what to do*; deterministic policy decides *what is allowed*. Everything the model sees from external events is untrusted data.

## Proposed pipeline (PROPOSED)

### Diagram: proactive event processing

```mermaid
flowchart TB
  subgraph Sources
    WH["Webhooks<br/>(Gmail push, Calendar watch,<br/>Slack events, Graph subscriptions)"]
    POLL["Incremental pollers<br/>(history IDs, sync tokens, deltas)"]
    INTERNAL["Internal events<br/>(task finished, approval stale,<br/>commitment due)"]
    CLOCK["Schedules<br/>(brief, checks, routines, reminders)"]
  end

  subgraph Deterministic["Deterministic stage (no model)"]
    NORM["Normalize to ExternalEvent"]
    DEDUP["Dedupe<br/>(provider id + content hash)"]
    THREADING["Thread / entity linking<br/>(conversation, meeting, contact)"]
    FILTER["Rule filters<br/>(user mutes, newsletters,<br/>bulk mail, own messages)"]
    FEAT["Feature extraction<br/>(sender importance, deadlines,<br/>mentions, reply-owed, conflicts)"]
    SCORE["Heuristic score 0..1"]
    QUEUE[("Pending signals<br/>per user")]
  end

  subgraph Check["Scheduled check (model)"]
    GATE{"Check due?<br/>quiet hours? usage ok?<br/>paused?"}
    BATCH["Select top-N signals<br/>+ open commitments<br/>+ open tasks"]
    ENRICH["Context enrichment<br/>(memory, thread history,<br/>calendar, related tasks)"]
    TRIAGE["LLM triage<br/>(Haiku-class, batched)"]
    PLAN["LLM planner<br/>(Opus-class, only for<br/>items marked actionable)"]
  end

  subgraph Outcomes
    NONE["Do nothing<br/>(log reason)"]
    DIGEST["Add to next brief"]
    POST["Thread post /<br/>notification"]
    SUGGEST["Suggested task"]
    START["Start task<br/>(only if rule allows)"]
  end

  WH & POLL --> NORM --> DEDUP --> THREADING --> FILTER --> FEAT --> SCORE --> QUEUE
  INTERNAL --> QUEUE
  SCORE -- "score >= urgent threshold<br/>and rule allows" --> GATE
  CLOCK --> GATE
  GATE -- yes --> BATCH --> ENRICH --> TRIAGE
  QUEUE --> BATCH
  TRIAGE -- "ignore" --> NONE
  TRIAGE -- "fyi" --> DIGEST
  TRIAGE -- "attention" --> POST
  TRIAGE -- "actionable" --> PLAN
  PLAN --> SUGGEST
  PLAN --> START
  PLAN --> POST
```

### Stage 1: ingestion (see [connector-platform.md](connector-platform.md))

Webhooks where providers support them (Gmail Pub/Sub watch, Google Calendar watch channels, Slack Events API, Microsoft Graph subscriptions), incremental polling otherwise and as a safety net (every 15 min for active users, hourly otherwise). Raw payloads go to object storage; normalized rows to `external_events`.

### Stage 2: normalization and deduplication

```python
class ExternalEvent(BaseModel):
    id: str                                  # ext_...
    user_id: str
    integration_id: str
    source: Literal["gmail", "gcal", "slack", "outlook", "teams", "notion", ...]
    kind: Literal["message_received", "message_sent", "event_created", "event_updated",
                  "event_cancelled", "mention", "file_shared", "task_assigned", "invoice_due"]
    provider_object_id: str                  # message id, event id
    provider_version: str | None             # etag / historyId / updated timestamp
    conversation_key: str | None             # thread id, channel+ts
    occurred_at: datetime
    actor: Party | None
    participants: list[Party]
    title: str | None
    snippet: str                             # first ~500 chars, untrusted
    body_ref: str | None                     # object storage key for full body
    labels: list[str]
    content_hash: str
```

Dedupe key: `(integration_id, provider_object_id, provider_version)` unique in Postgres; webhook + poll of the same object collapse. Edits produce a new version; a version within 60 s of the previous one replaces it.

### Stage 3: deterministic features and scoring

| Feature | How |
|---|---|
| `sender_importance` | Learned from user behavior: reply rate, reply latency, VIP list in memory, org chart if available |
| `direct_to_user` | User in To vs. CC vs. list |
| `reply_owed` | Last message in conversation is inbound, addressed to user, contains a question, no reply after N hours |
| `deadline_detected` | Date parser on subject/body ("by Friday") |
| `meeting_soon` | Event in next 24 h with user as attendee; prep needed if external attendees |
| `conflict` | Overlapping events, travel events, double bookings |
| `mention` | Slack/Teams @user or keyword watchlist |
| `commitment_due` | User's own promise extracted earlier ("I'll send it Monday") reaching due date (F-032) |
| `bulk` | List-Unsubscribe header, marketing category, newsletters (filtered by default, PE-3) |
| `stale_task` | Task waiting on user > 24 h |

`score = sigmoid(w · features)`, weights initialized by hand, later fitted from feedback (thumbs, dismissals, "don't tell me about this").

### Stage 4: the scheduled check

```python
@workflow.defn
class ProactiveCheckWorkflow:
    @workflow.run
    async def run(self, user_id: str):
        cfg = await act(load_proactive_settings, user_id)
        if cfg.paused or await act(in_quiet_hours, user_id) or not await act(usage_allows, user_id, "background"):
            return "skipped"
        await act(sync_all_integrations, user_id)            # pull deltas since last check
        signals = await act(select_signals, user_id, limit=40) # top by score, unseen
        if not signals and not await act(has_due_commitments, user_id):
            return "nothing_new"                             # no model call at all
        ctx = await act(enrich, user_id, signals)            # memory, history, calendar, tasks
        triage = await act(llm_triage, ctx)                  # [{signal_id, label, reason}]
        actionable = [t for t in triage if t.label == "actionable"]
        if actionable:
            plan = await act(llm_plan_actions, ctx, actionable)
            await act(apply_plan, user_id, plan)             # suggestions, posts, task starts via policy
        await act(apply_triage, user_id, triage)             # digest, posts, notification candidates
        await act(mark_signals_seen, user_id, signals)
```

Schedule: per-user Temporal Schedule every *N* hours during the user's waking hours (default every 3 h between 08:00 and 20:00 local; configurable "frequency", PE-3). Start times jittered ±20 min to spread load. An event above the urgent threshold (e.g. meeting moved within the next 2 h, VIP direct message with deadline today) can trigger an early check, rate-limited to 1 per 30 min.

Skipping the model call when nothing new arrived is the main cost lever.

### Stage 5: triage output

```json
[
  {"signal_id": "ext_1", "label": "attention", "reason": "Client asks to move tomorrow's 10am call", "urgency": "today"},
  {"signal_id": "ext_2", "label": "ignore", "reason": "Automated receipt"},
  {"signal_id": "ext_3", "label": "actionable", "proposed": "draft_reply", "reason": "Unanswered question from manager, 2 days old"}
]
```

Labels: `ignore`, `fyi` (brief only), `attention` (notify), `actionable` (planner).

### Stage 6: proactive task generation

The planner may produce:

| Output | Policy |
|---|---|
| Draft (reply, doc) | Allowed without asking (drafts are reversible, F-082) |
| Suggested task | Always allowed; appears in Tasks as `suggested` |
| Started task | Only when a standing rule covers it, or the action is read/draft-only |
| Thread post | Subject to notification suppression |

All side effects still go through the tool gateway and policy engine; proactive origin never widens permissions.

### Notification suppression

A post becomes a push notification only if all hold:

1. Urgency ≥ user's threshold for that topic.
2. Not in quiet hours (unless urgency = `now` and user allowed breakthrough).
3. Same conversation not notified in the last 2 h.
4. User not active in the app in the last 5 min (then show in-app only).
5. Per-user cap: max 6 proactive pushes/day; excess folded into next brief.
6. "Wait for a pause": if the user is mid-conversation in the thread, hold until 2 min of inactivity (PE-7).

### Morning brief

```mermaid
sequenceDiagram
  participant S as Schedule (user local 07:00)
  participant W as MorningBriefWorkflow
  participant C as Connectors
  participant DB as Postgres
  participant M as Model (Opus)
  participant N as Notifier
  S->>W: fire
  W->>C: sync deltas since last brief
  W->>DB: overnight signals, today's calendar, open tasks, due commitments, fyi digest
  W->>M: compose brief (structured sections + candidate drafts)
  M-->>W: brief JSON
  W->>DB: drafts created (not sent), suggested tasks
  W->>DB: thread item kind=brief
  W->>N: push "Your morning brief is ready"
```

Brief sections: top priorities (max 3), today's meetings with prep notes, conflicts, waiting on you, overnight updates, drafts ready for review, suggested tasks. Generated with more reasoning effort (PE-7).

### Recurring tasks and reminders

| Type | Mechanism |
|---|---|
| Routine ("every Friday afternoon, summarize…") | `schedules` row with RRULE + Temporal Schedule → `RoutineWorkflow` → new task each fire |
| One-time reminder | `schedules` row with single fire time; survives "pause all" (PE-5) |
| Natural language parsing | Model emits RRULE via `create_schedule` tool; server validates and echoes the human-readable form for confirmation |

### Feedback loop

User actions on proactive output (open, dismiss, "not important", "more like this", accept suggestion, edit draft) are stored in `proactive_feedback` and used to (a) update scoring weights nightly, (b) write preference memories ("ignore vendor newsletters").
