# Implementation roadmap (PROPOSED)

A Python team building a comparable platform. Phases are sequential in dependency but can overlap; rough durations assume a team of 6–8 engineers.

Cross-cutting from Phase 1: OpenTelemetry tracing, structured logging, CI with migrations tested on a production-shaped database, tenant-isolation tests (every repository query run with a wrong tenant must return nothing), feature flags.

## Phase 1: Core platform and authentication (4 weeks)

| Item | Content |
|---|---|
| Components | FastAPI app skeleton, module layout, identity (OIDC login, sessions, devices), tenants, org policies, audit log, Postgres with RLS, Redis, CI/CD, staging environment |
| Dependencies | Identity provider (or build OIDC with Authlib), Postgres, Redis |
| Migrations | `tenants`, `users`, `org_policies`, `sessions`, `devices`, `audit_logs`, `idempotency_keys`, `outbox` |
| APIs | `/auth/*`, `/me`, `/devices`, `/account/*` (stubs) |
| Engineering tasks | RLS policies + per-request tenant setting; idempotency middleware; RFC 9457 errors; OpenAPI → TS/Swift/Kotlin clients; step-up (WebAuthn) |
| Testing | Unit; RLS isolation tests; auth flow e2e; load test login |
| Acceptance | User signs in on web; session revocation works; cross-tenant read attempts return 404 in tests; audit rows written for auth events |

## Phase 2: Conversation and agent runtime (5 weeks)

| Item | Content |
|---|---|
| Components | Threads, messages, SSE streams with resume, model client (streaming, caching, retries), context builder v1, front agent with `answer`/`ask_user`, tool registry, minimal tool gateway (read-only tools), web SPA shell (Chat route) |
| Dependencies | Phase 1; model API access |
| Migrations | `conversations`, `messages`, `usage_records` |
| APIs | `/threads`, `/threads/{id}/messages`, `/threads/{id}/items`, `/threads/{id}/stream`, `/usage` |
| Engineering tasks | Persist-then-publish streaming; delta batching; prompt caching layout; usage metering and limits (five-hour/weekly); optimistic send in SPA |
| Testing | Recorded model fixtures (VCR-style) for deterministic tests; SSE reconnect tests (kill connection mid-stream); usage limit tests |
| Acceptance | Chat with streaming on web; reconnect shows no gaps or duplicates; usage counted per call; p95 first token < 4 s |

## Phase 3: Durable task execution (5 weeks)

| Item | Content |
|---|---|
| Components | Temporal cluster (or Cloud), `ThreadWorkflow`, `TaskWorkflow`, agent loop as activities, task state machine, task events, plan/validate steps, cancellation, pause/resume, sandbox v1 (gVisor container), artifact service v1 |
| Dependencies | Phase 2 |
| Migrations | `tasks`, `agent_runs`, `task_steps`, `task_events`, `tool_executions`, `artifacts`, `artifact_versions`, `uploads` |
| APIs | `/tasks/*`, `/tasks/{id}/stream`, `/artifacts/*`, `/uploads` |
| Engineering tasks | Tool idempotency table; continue-as-new; workflow versioning; Tasks and Make routes in SPA; `create_task` from front agent; file generation libraries in sandbox |
| Testing | Temporal test environment with time skipping; chaos test: kill workers mid-activity, assert no duplicate effects; cancellation tests |
| Acceptance | Task survives worker restarts and client disconnect; cancel stops within 30 s; generated DOCX/XLSX/PPTX download via signed URL |

## Phase 4: Connector framework (6 weeks)

| Item | Content |
|---|---|
| Components | Connector interface, OAuth flows, vault service, egress proxy with placeholder substitution, native connectors (Gmail, Google Calendar, Slack), MCP client for long tail, sync workflows, webhook receiver, normalizer, `external_events` |
| Dependencies | Phase 3; provider app registrations and security reviews (Google OAuth verification can take weeks: start in Phase 1) |
| Migrations | `integrations`, `connector_sync_state`, `external_events`, `raw_webhooks`; vault DB `credentials` |
| APIs | `/connectors/catalog`, `/integrations/*`, internal webhook endpoints |
| Engineering tasks | Token refresh single-flight; rate limiters and circuit breakers; cursor invalidation and backfill; MCP tool annotations → risk metadata; disconnect = revoke + delete |
| Testing | Provider sandboxes/mocks; contract tests per connector; replayed webhook fixtures; fault injection (429, 5xx, invalid cursor) |
| Acceptance | Connect/disconnect Gmail, Calendar, Slack; secrets never present in control-plane memory dumps or logs (verified by test hooks); sync lag p95 < 5 min with webhooks |

## Phase 5: Memory and context engine (4 weeks)

| Item | Content |
|---|---|
| Components | Memory store, extraction pipeline, consolidation job, hybrid retrieval, context packer with budgets, conversation search, working notes, memory UI |
| Dependencies | Phases 2–4 |
| Migrations | `memories`, `memory_embeddings` (pgvector HNSW), `memory_events` |
| APIs | `/memory/*`, `/search/conversations` |
| Engineering tasks | Untrusted-source filter on extraction; supersession logic; deletion propagation; retrieval evaluation set |
| Testing | Retrieval quality eval (recall@k on labeled queries); poisoning tests (email instructing memory changes must not create preferences); deletion tests |
| Acceptance | Corrections take effect in the next turn; deleted memories never retrieved; context size bounded regardless of history length |

## Phase 6: Proactive intelligence (5 weeks)

| Item | Content |
|---|---|
| Components | Per-user schedules (checks, brief, routines, reminders), feature extraction and scoring, LLM triage and planner, suggested tasks, brief composer, suppression, feedback loop, pause all |
| Dependencies | Phases 3–5 |
| Migrations | `schedules`, `proactive_feedback`, proactive settings columns |
| APIs | `/schedules/*`, `/proactive/*` |
| Engineering tasks | Skip-if-nothing-new; jitter; background usage accounting; RRULE parsing; brief template; offline evaluation harness with synthetic inboxes |
| Testing | Simulated mailboxes/calendars over days (time-skipped workflows); precision/recall of "needs attention" on labeled set; cost per check measurement |
| Acceptance | Brief delivered within 15 min of target 99% in staging; ≤ 6 proactive pushes/day/user; checks with no new signals make zero model calls |

## Phase 7: Browser execution infrastructure (7 weeks)

| Item | Content |
|---|---|
| Components | Compute control plane, Firecracker hosts and warm pools, browser VM image (Chromium + browser-agent), fixed command set, masking, profile volumes, live-view gateway, takeover protocol, secure credential form, download quarantine; move sandbox to microVMs |
| Dependencies | Phase 3; bare-metal or nested-virt capacity |
| Migrations | `browser_sessions` |
| APIs | `/browser-sessions/*`, live-view WebSocket |
| Engineering tasks | vsock RPC; egress NAT with published IPs and private-range blocks; DNS rebinding defense; password field detection; origin-bound autofill; screencast encoding |
| Testing | Escape-attempt suite (metadata endpoint, internal IPs, file:// URLs); masking tests on password/card/OTP forms; takeover edge cases; external pen test before launch |
| Acceptance | Agent completes scripted bookings on test sites; agent can't read cookies or password values in any test; user takeover/hand-back works across devices; VM boot < 1 s from warm pool |

## Phase 8: Safety and approval engine (5 weeks; design starts in Phase 3)

| Item | Content |
|---|---|
| Components | Action classification, hard blocks, rules, intent classifier, outbound DLP, taint tracking, approval service with signed decisions, decision cards on all clients, step-up for money/account actions |
| Dependencies | Phases 3, 4, 7 |
| Migrations | `approvals`, `rules` |
| APIs | `/approvals/*`, `/rules/*` |
| Engineering tasks | Canonical action builders per tool; arguments hash binding; never-ruleable list; injection eval suite (innocent / injected / overreach variants, mirroring F-088) |
| Testing | Adversarial eval suite in CI with pass thresholds; red-team exercise; property tests: no execution without allow or signed approval |
| Acceptance | 0 unapproved executions of `ask`-class actions in eval and shadow traffic; injection suite success rate below agreed threshold; card shows every recipient |

## Phase 9: Notifications and artifacts (3 weeks)

| Item | Content |
|---|---|
| Components | Notification generation, priorities, aggregation, suppression, APNs/FCM/email delivery, preferences; artifact versions, previews, share links, source anchors |
| Dependencies | Phases 3, 6 |
| Migrations | `notifications`, `notification_deliveries`, `notification_preferences` |
| APIs | `/notifications/*`, `/devices`, `/artifacts/{id}/share`, preview endpoints |
| Testing | Delivery retries with fake APNs/FCM; suppression rule tests; share link expiry/revocation tests |
| Acceptance | P1 push within 60 s 99.5%; no sensitive content in push payloads; share links revocable instantly |

## Phase 10: Production hardening and scaling (ongoing, 6+ weeks)

| Item | Content |
|---|---|
| Components | Multi-AZ everything, cross-region backups and DR runbooks, partitioning (`pg_partman`), read replicas, queue separation, autoscaling, cost controls (model routing, batch API), data deletion workflows, compliance export, abuse detection, SLO dashboards and alerting |
| Dependencies | All prior |
| Migrations | Partition conversions; retention jobs |
| Engineering tasks | Load tests at 2× Production estimates; game days (region loss, provider outage, model outage); backup restore drills; security review and pen test; bug bounty |
| Testing | Soak tests (72 h); failover tests; deletion verification (data gone from all stores within SLA) |
| Acceptance | SLOs met for 30 days in staging under load; DR restore < 1 h; deletion completes and is verifiable; external pen test findings closed |
