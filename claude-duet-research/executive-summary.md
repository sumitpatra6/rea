# Executive summary

## What this is

A reconstruction of Claude Duet's architecture from public sources, plus a proposed design for building a comparable proactive-agent platform in Python. Prepared 2026-12-20.

**Read this first:** Duet's code and network traffic were *not* analyzed. Anthropic's Consumer Terms (Section 3) prohibit reverse engineering, scraping and automated access to its services, so the investigation used Anthropic's published documentation (20 official pages, plus Managed Agents platform docs) and press coverage. Findings about Duet are labeled OBSERVED (stated publicly) or INFERRED (reasoned from several statements). Everything about *how to build it* is labeled PROPOSED and is a recommendation, not a claim about Anthropic's internals.

## What Claude Duet is (observed)

- A **proactive agent app** on the Claude account (web at claude.ai/duet, iOS, Android, Mac), generally available since 2026-12-10 on Pro, Max, Ultra and Team plans in 150+ countries (not EEA/UK/CH). Default model Claude Opus 5.5.
- **One ongoing thread** plus optional channels, a **Tasks** tab (active / saved / history, each task with its own steerable page) and a **Make** tab of editable files (briefs, models, decks, dashboards).
- **Proactive:** a morning brief, checks of connected apps "every few hours" (deliberately not continuous, because each check costs plan usage), task suggestions, commitment tracking, natural-language routines. Background work counts toward the weekly limit only.
- **Its own cloud computer**, plus a **browser on a separate VM** that the agent drives only through a fixed command set; users can watch, take control and hand back. Sign-ins persist up to 7 days.
- **Credentials never reach the model:** tokens are injected by an egress proxy (the Managed Agents vault design), passwords go through a form that encrypts them with a single-use key held only by the browser VM, password managers hand credentials straight to the browser.
- **Layered safety:** hard blocks (trading, moving money between accounts, accessing others' accounts), actions that always ask (payments, deleting orders, creating accounts), standing rules for the rest, an intent-check classifier derived from Claude Code's auto mode, and an outbound information classifier with "never share" and "needs consent" tiers.
- **Memory:** uses and adds to the account's shared memory, plus private working notes removed only by deleting Duet data.

## What it implies about the architecture (inferred)

1. Duet is a **server-resident agent**: clients are thin views; every task is a durable, event-logged process that can wait days and resume.
2. It is a **tenant of the Claude account platform** (identity, usage limits, memory, connectors, artifacts) and very likely reuses **Managed Agents / Claude Code** infrastructure (stated for credentials and safety; not stated for the runtime).
3. Proactivity is **poll-and-reason on a schedule**, with cost as the governing constraint.
4. **Enforcement lives outside the model**: approvals and credentials are processed on machines the model can't reach.

## Recommended build (proposed)

| Decision | Recommendation |
|---|---|
| Shape | Python **modular monolith** (`api`, `worker`, `ingest` from one codebase) + four small isolated security services (`vault`, `egress-proxy`, `compute-cp`, `secure-form`) |
| API | FastAPI, cookie sessions, REST + SSE with resumable per-stream sequence numbers |
| Orchestration | **Temporal** for tasks, approvals, schedules and recovery; agent loop as activities; no LangGraph in the core |
| State | **PostgreSQL** (+ pgvector, RLS) as system of record; Redis for ephemeral state; S3 for blobs; Redpanda only at large scale |
| Execution | **Firecracker microVMs**: separate sandbox (code) and browser (Chromium + fixed command API) VMs, egress controls, published IPs |
| Connectors | Native connectors for Gmail/Calendar/Slack/Microsoft/Notion with webhooks + incremental sync; MCP client for the long tail; tokens only in the vault/egress proxy |
| Safety | Model proposes, policy engine decides: classification, hard blocks, rules, intent check on reduced context, DLP, taint tracking, signed approvals bound to exact arguments |
| Memory | Atomic typed memories, hybrid retrieval, fixed token budgets; never learn preferences from untrusted content |

## Economics (estimated)

Model calls dominate. Under stated assumptions (~84 model calls per daily active user, Opus-class for main work), the model bill is about **$2.40 per daily active user per day** at list prices. That is roughly $360k/month for 10,000 users and $36M/month for 1M users, against non-model infrastructure of ~$25–40k and ~$1.5–3M/month respectively. Model routing, skipping no-op checks, caching and batch pricing are the main levers. See [infrastructure-and-scaling.md](infrastructure-and-scaling.md).

## Roadmap

Ten phases, about 50 weeks end to end for a team of 6–8 if run strictly in sequence (less with overlap): core platform → conversation runtime → durable tasks → connectors → memory → proactive engine → browser infrastructure → safety engine → notifications/artifacts → production hardening. Safety design starts in Phase 3, not Phase 8. See [implementation-roadmap.md](implementation-roadmap.md).

## Biggest unknowns

Duet's service split and orchestration engine, whether a Duet task *is* a Managed Agents session, how syncing works between checks, VM technology and lifetimes, retention periods, and the exact approval matrix. See [open-questions.md](open-questions.md).
