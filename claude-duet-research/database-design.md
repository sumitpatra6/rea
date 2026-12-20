# Database and data architecture (PROPOSED)

Duet's data stores are not documented anywhere public; everything here is a proposed design. Retention values that mirror Duet's published behavior cite the fact ID.

## Where data lives

| Store | Holds | Why |
|---|---|---|
| **PostgreSQL 16 + pgvector** | All durable business state: users, threads, tasks, events, approvals, memories, integrations metadata, schedules, notifications, audit | Transactions, constraints, RLS, one store to operate. pgvector avoids a separate vector DB until ~100M vectors. |
| **Redis 7** | Sessions cache, rate-limit buckets, SSE pub/sub, short locks, usage window counters, idempotency fast-path | Low-latency ephemeral state; everything here can be rebuilt. |
| **Object storage (S3-compatible)** | Artifacts and versions, uploads, raw webhook payloads, email bodies fetched on demand (short TTL), screenshots, sandbox snapshots, browser profile volumes (encrypted), quarantine bucket | Large blobs; lifecycle policies for expiry. |
| **Temporal persistence** (its own Postgres) | Workflow histories, timers, schedules | Owned by Temporal; not queried by the app. |
| **Event stream** (Postgres outbox → Redpanda at scale) | Domain events between modules; external event ingestion at high volume | Decoupling and replay. Not needed in the MVP beyond the outbox. |
| **Vault store** (separate Postgres) | Encrypted credentials | Separate blast radius and access path. |

## ER diagram

```mermaid
erDiagram
  tenants ||--o{ users : has
  tenants ||--o{ org_policies : has
  users ||--o{ sessions : has
  users ||--o{ devices : has
  users ||--o{ conversations : owns
  conversations ||--o{ messages : contains
  users ||--o{ tasks : owns
  conversations ||--o{ tasks : "posts updates to"
  tasks ||--o{ task_steps : has
  tasks ||--o{ task_events : logs
  tasks ||--o{ agent_runs : has
  agent_runs ||--o{ task_steps : produces
  task_steps ||--o| tool_executions : executes
  tasks ||--o{ approvals : requires
  task_steps ||--o| approvals : "gated by"
  users ||--o{ rules : sets
  users ||--o{ memories : has
  memories ||--o| memory_embeddings : indexed
  users ||--o{ integrations : connects
  integrations ||--|| credentials : "uses (ref)"
  integrations ||--o{ connector_sync_state : tracks
  integrations ||--o{ external_events : emits
  users ||--o{ artifacts : owns
  artifacts ||--o{ artifact_versions : has
  tasks ||--o{ artifacts : produces
  users ||--o{ schedules : has
  schedules ||--o{ tasks : spawns
  users ||--o{ notifications : receives
  tenants ||--o{ audit_logs : records
  users ||--o{ usage_records : consumes
  tasks ||--o{ browser_sessions : uses
```

## Conventions

- Primary keys: `text` prefixed IDs generated in the app (`tsk_` + ULID). ULIDs sort by time, which keeps B-tree inserts local.
- Every tenant table has `tenant_id text NOT NULL` and an RLS policy `tenant_id = current_setting('app.tenant_id')`.
- `created_at timestamptz NOT NULL DEFAULT now()`, `updated_at` maintained by trigger where rows change.
- Soft delete via `deleted_at` only where undo or audit needs it; otherwise hard delete.
- Large append-only tables (`task_events`, `messages`, `external_events`, `audit_logs`, `usage_records`) are range-partitioned by month (`pg_partman`).

## Tables

### tenants

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| kind | text | NOT NULL, CHECK in ('personal','team','enterprise') |
| name | text | |
| plan | text | NOT NULL |
| region | text | NOT NULL (data residency) |
| kms_key_id | text | NOT NULL |
| created_at | timestamptz | NOT NULL |

Retention: life of account.

### users

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id | text | FK tenants, NOT NULL |
| account_subject | text | UNIQUE NOT NULL (identity provider subject) |
| email | citext | NOT NULL |
| display_name | text | |
| timezone | text | NOT NULL DEFAULT 'UTC' |
| locale | text | |
| role | text | CHECK in ('primary_owner','owner','admin','member') |
| duet_enabled | boolean | NOT NULL DEFAULT false |
| proactive_paused | boolean | NOT NULL DEFAULT false |
| created_at, updated_at | timestamptz | |

Indexes: `(tenant_id)`, unique `(account_subject)`. Retention: until account deletion.

### org_policies

| Column | Type | Constraints |
|---|---|---|
| tenant_id | text | PK, FK tenants |
| duet_allowed | boolean | NOT NULL |
| memory_allowed | boolean | NOT NULL |
| computer_use_allowed | boolean | NOT NULL |
| connector_allowlist | text[] | NULL = all |
| background_uses_credits | boolean | NOT NULL DEFAULT false |
| audit_retention_days | int | NOT NULL DEFAULT 365 |
| updated_by | text | FK users |
| updated_at | timestamptz | |

### sessions

| Column | Type | Constraints |
|---|---|---|
| id | text | PK (hash of opaque token; token itself never stored) |
| user_id | text | FK users, NOT NULL |
| tenant_id | text | NOT NULL |
| device_id | text | FK devices |
| kind | text | CHECK in ('web','native') |
| created_at | timestamptz | |
| last_seen_at | timestamptz | |
| expires_at | timestamptz | NOT NULL |
| revoked_at | timestamptz | |
| step_up_at | timestamptz | last passkey assertion |

Indexes: `(user_id) WHERE revoked_at IS NULL`, `(expires_at)`. Retention: deleted 30 days after expiry.

### devices

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| user_id | text | FK users |
| tenant_id | text | |
| platform | text | CHECK in ('ios','android','mac','web') |
| push_token | text | |
| trusted | boolean | NOT NULL DEFAULT false |
| last_verified_at | timestamptz | |
| created_at | timestamptz | |

Unique `(user_id, push_token)`.

### conversations (threads)

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id | text | NOT NULL |
| user_id | text | FK users, NOT NULL |
| kind | text | CHECK in ('main','channel') |
| title | text | |
| last_seq | bigint | NOT NULL DEFAULT 0 |
| summary | text | rolling summary of older items |
| summary_upto_seq | bigint | |
| archived_at | timestamptz | |
| created_at, updated_at | timestamptz | |

Constraints: partial unique `(user_id) WHERE kind='main'` (exactly one main thread). Retention: until user deletes.

### messages (thread items)

| Column | Type | Constraints |
|---|---|---|
| id | text | PK (with created_at for partitioning) |
| tenant_id | text | NOT NULL |
| conversation_id | text | FK conversations, NOT NULL |
| seq | bigint | NOT NULL |
| kind | text | CHECK in ('user_message','agent_message','task_card','approval_card','brief','suggestion','system_notice','file') |
| author | text | CHECK in ('user','agent','system') |
| content | jsonb | NOT NULL |
| client_message_id | text | |
| task_id | text | FK tasks |
| approval_id | text | FK approvals |
| search_tsv | tsvector | generated |
| created_at | timestamptz | NOT NULL |
| deleted_at | timestamptz | |

Indexes: unique `(conversation_id, seq)`, unique `(conversation_id, client_message_id)`, GIN `(search_tsv)`. Partitioned by month. Retention: until deleted by user; deleted items purged after 30 days.

### tasks

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id | text | NOT NULL |
| user_id | text | FK users, NOT NULL |
| conversation_id | text | FK conversations |
| schedule_id | text | FK schedules |
| parent_task_id | text | FK tasks (subagents) |
| title | text | NOT NULL |
| instructions | text | NOT NULL |
| success_criteria | jsonb | |
| plan | jsonb | |
| origin | text | CHECK in ('user','agent_suggested','routine','proactive') |
| status | text | CHECK in task status set (see [agent-runtime.md](agent-runtime.md#lifecycle)) |
| needs_input | boolean | NOT NULL DEFAULT false |
| priority | smallint | NOT NULL DEFAULT 0 |
| model | text | |
| effort | text | |
| workflow_id | text | UNIQUE |
| last_seq | bigint | NOT NULL DEFAULT 0 |
| progress_summary | text | |
| usage_units | numeric(14,4) | NOT NULL DEFAULT 0 |
| budget_units | numeric(14,4) | |
| error | jsonb | |
| created_at, updated_at, started_at, completed_at | timestamptz | |

Indexes: `(user_id, status, updated_at DESC)`, `(user_id) WHERE needs_input`, `(schedule_id)`, `(parent_task_id)`. Retention: completed tasks kept until user deletes; history view paginated.

### agent_runs

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| task_id | text | FK tasks, NOT NULL |
| tenant_id | text | |
| trigger | text | CHECK in ('start','steer','retry','resume','approval') |
| status | text | CHECK in ('running','succeeded','failed','cancelled') |
| model | text | |
| input_tokens, cached_tokens, output_tokens | bigint | |
| started_at, ended_at | timestamptz | |

Index `(task_id, started_at)`.

### task_steps

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| task_id | text | FK tasks, NOT NULL |
| agent_run_id | text | FK agent_runs |
| tenant_id | text | |
| ordinal | int | NOT NULL |
| kind | text | CHECK in ('plan','model','tool','approval','browser','subtask','validation') |
| title | text | |
| tool_name | text | |
| status | text | CHECK in ('running','succeeded','failed','skipped','waiting') |
| input_ref | text | object storage key for large inputs |
| output_ref | text | |
| error | jsonb | |
| started_at, ended_at | timestamptz | |

Unique `(task_id, ordinal)`. Retention: with task; large payload blobs expire after 90 days (summaries kept).

### task_events

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id | text | NOT NULL |
| task_id | text | FK tasks, NOT NULL |
| seq | bigint | NOT NULL |
| type | text | NOT NULL (e.g. `task.step.started`) |
| payload | jsonb | NOT NULL |
| visibility | text | CHECK in ('user','internal') |
| created_at | timestamptz | NOT NULL |

Unique `(task_id, seq)`. Partitioned by month. Retention: user-visible events with the task; internal events 180 days.

### tool_executions

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id | text | |
| task_id | text | FK tasks |
| step_id | text | FK task_steps, UNIQUE |
| idempotency_key | text | UNIQUE NOT NULL |
| tool_name | text | NOT NULL |
| arguments_hash | text | NOT NULL |
| approval_id | text | FK approvals |
| status | text | CHECK in ('started','succeeded','failed','unknown') |
| provider_ref | text | provider's ID for the created object |
| started_at, ended_at | timestamptz | |

Retention: 1 year (audit support).

### approvals

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id | text | NOT NULL |
| user_id | text | FK users |
| task_id | text | FK tasks |
| step_id | text | FK task_steps |
| action | jsonb | NOT NULL (CanonicalAction) |
| arguments_hash | text | NOT NULL |
| action_class | text | NOT NULL |
| risk | text | CHECK in ('low','medium','high') |
| ruleable | boolean | NOT NULL |
| recommendation | text | |
| status | text | CHECK in ('pending','approved','denied','expired','superseded') |
| decision | text | CHECK in ('allow_once','always_allow','deny','edit') |
| decided_by_session | text | FK sessions |
| decision_signature | text | |
| created_at, decided_at, expires_at | timestamptz | |

Indexes: `(user_id) WHERE status='pending'`, `(task_id)`. Retention: 1 year.

### rules

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id, user_id | text | |
| effect | text | CHECK in ('allow','ask','deny') |
| tool_pattern | text | NOT NULL |
| conditions | jsonb | NOT NULL DEFAULT '{}' |
| source | text | CHECK in ('settings','chat','org') |
| created_at, updated_at | timestamptz | |

### memories / memory_embeddings

`memories`: columns as in [memory-engine.md](memory-engine.md#memory-record) (`kind`, `subject`, `text`, `structured jsonb`, `source_refs jsonb`, `confidence real`, `importance real`, `status`, `supersedes_id`, `last_used_at`, `use_count`, `expires_at`). Indexes: `(user_id, kind, status)`, `(user_id, subject)`, GIN on `to_tsvector(text)`, `(expires_at)`.

`memory_embeddings`: `memory_id text PK FK`, `tenant_id`, `user_id`, `model text`, `embedding vector(1024)`. Index: HNSW `(embedding vector_cosine_ops)`; queries always include `user_id` filter (use partial indexes per large tenant or `pgvector` iterative scan).

Retention: per memory-engine expiry rules; deleted rows purged after 30 days.

### integrations

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id, user_id | text | |
| connector_id | text | NOT NULL |
| account_label | text | |
| status | text | CHECK in ('pending','active','auth_required','error','revoked') |
| scopes | text[] | |
| credential_ref | text | ref into vault, no secret |
| disabled_tools | text[] | DEFAULT '{}' |
| created_at, updated_at, revoked_at | timestamptz | |

Unique `(user_id, connector_id, account_label) WHERE status<>'revoked'`.

### credentials (vault database, separate)

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id | text | NOT NULL |
| kind | text | CHECK in ('oauth','bearer','env_secret','site_password') |
| ciphertext | bytea | NOT NULL |
| wrapped_data_key | bytea | NOT NULL |
| kms_key_id | text | NOT NULL |
| passkey_wrapped | boolean | NOT NULL DEFAULT false (second layer for "ask every time") |
| allowed_hosts | text[] | NOT NULL |
| injection_locations | text[] | DEFAULT '{header}' |
| site_origin | text | for site_password |
| mode | text | CHECK in ('ask_every_time','always_allow') |
| expires_at | timestamptz | passwords: 90 days after save (F-065) |
| created_at, rotated_at, archived_at | timestamptz | |

No SELECT grant on `ciphertext` for any control-plane role.

### connector_sync_state

| Column | Type | Constraints |
|---|---|---|
| integration_id | text | PK part, FK |
| stream | text | PK part (e.g. 'mail','calendar') |
| tenant_id | text | |
| cursor | text | historyId / syncToken / deltaLink |
| subscription_id | text | |
| subscription_expires_at | timestamptz | |
| last_success_at | timestamptz | |
| consecutive_failures | int | NOT NULL DEFAULT 0 |
| next_run_at | timestamptz | |

Index `(next_run_at)`, `(subscription_expires_at)`.

### external_events

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id, user_id | text | |
| integration_id | text | FK |
| source, kind | text | NOT NULL |
| provider_object_id | text | NOT NULL |
| provider_version | text | NOT NULL DEFAULT '' |
| conversation_key | text | |
| occurred_at | timestamptz | NOT NULL |
| actor | jsonb | |
| participants | jsonb | |
| title | text | |
| snippet | text | ≤ 500 chars |
| body_ref | text | object key, short TTL |
| features | jsonb | |
| score | real | |
| triage_label | text | |
| seen_at | timestamptz | |
| created_at | timestamptz | |

Unique `(integration_id, provider_object_id, provider_version)`. Index `(user_id, seen_at NULLS FIRST, score DESC)`. Partitioned monthly. Retention: 30 days (snippets), then dropped by partition.

### artifacts / artifact_versions

`artifacts`: `id`, `tenant_id`, `user_id`, `task_id`, `title`, `kind`, `latest_version int`, `sources jsonb`, `share_token_hash text`, `created_at`, `deleted_at`.
`artifact_versions`: `artifact_id FK`, `version int`, `object_key`, `mime_type`, `size_bytes bigint`, `sha256 text`, `created_by text CHECK in ('agent','user')`, `created_at`; PK `(artifact_id, version)`.
Retention: until user deletes; deleted after 30 days. Share links expire (default 30 days).

### schedules

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id, user_id | text | |
| kind | text | CHECK in ('routine','reminder','brief','proactive_check') |
| title | text | |
| instructions | text | |
| rrule | text | |
| run_at | timestamptz | single-fire |
| timezone | text | NOT NULL |
| temporal_schedule_id | text | UNIQUE |
| paused | boolean | NOT NULL DEFAULT false |
| next_run_at, last_run_at | timestamptz | |
| created_via | text | |

### notifications

| Column | Type | Constraints |
|---|---|---|
| id | text | PK |
| tenant_id, user_id | text | |
| kind | text | e.g. 'approval_needed','task_completed','brief_ready','attention' |
| priority | smallint | 0–3 |
| title, body | text | |
| deep_link | text | |
| group_key | text | for aggregation |
| channels | text[] | requested |
| status | text | CHECK in ('pending','sent','suppressed','failed','read') |
| suppressed_reason | text | |
| created_at, sent_at, read_at | timestamptz | |

Index `(user_id, read_at NULLS FIRST, created_at DESC)`, `(group_key, created_at)`. Retention 90 days.

`notification_deliveries`: `notification_id`, `device_id`, `channel`, `attempt`, `status`, `provider_response`, `created_at`. Retention 30 days.

### audit_logs

| Column | Type | Constraints |
|---|---|---|
| id | bigserial | PK (with created_at) |
| tenant_id | text | NOT NULL |
| actor_type | text | 'user','agent','system','admin' |
| actor_id | text | |
| action | text | NOT NULL |
| target_type, target_id | text | |
| task_id | text | |
| details | jsonb | |
| prev_hash | bytea | hash chain per tenant |
| hash | bytea | NOT NULL |
| created_at | timestamptz | NOT NULL |

Append-only: no UPDATE/DELETE grants; partitions exported to WORM object storage monthly. Retention: org setting, default 365 days.

### Supporting tables

| Table | Purpose |
|---|---|
| `browser_sessions` | `id, user_id, task_id, status, controller, lease_expires_at, vm_id, started_at, ended_at` |
| `usage_records` | Per model call: `user_id, task_id, origin, model, input/cached/output tokens, units, created_at` (partitioned; 13 months) |
| `idempotency_keys` | `(tenant_id, key)` PK, `request_hash`, `response jsonb`, `expires_at` (24 h) |
| `outbox` | `id, topic, key, payload, created_at, published_at` (deleted after publish + 7 days) |
| `proactive_feedback` | `user_id, external_event_id, notification_id, action, created_at` |
| `memory_events` | Memory audit: create/update/supersede/delete |
| `uploads` | `id, user_id, object_key, mime, size, scan_status, extracted_text_ref` |

## Retention summary

| Data | Retention |
|---|---|
| Conversations, tasks, artifacts, memories | Until user deletes; purge 30 days after deletion |
| External event snippets | 30 days |
| Fetched email bodies / page captures | 24 h object TTL |
| Screenshots | 30 days |
| Internal task events, large step payloads | 180 / 90 days |
| Usage records | 13 months |
| Audit logs | 365 days default (org-configurable) |
| Saved passwords | 90 days after last save (F-065) |
| Backups | 21 days (cf. ~3 weeks, F-065) |
| Full data deletion | Workflow; org deletion delayed 7 days (F-093) |
