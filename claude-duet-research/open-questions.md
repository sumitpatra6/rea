# Open questions

What this investigation could not establish about Claude Duet, grouped by subsystem. Each item says why it is open and what would answer it legitimately.

**Why so many are open:** analyzing Duet's frontend code and network traffic was ruled out because Anthropic's Consumer Terms (Section 3) prohibit reverse engineering, scraping and automated access (see [investigation-plan.md](investigation-plan.md)). Anthropic has published no engineering write-up or developer docs for Duet (ledger, "Searched and not found").

**Legitimate ways to close them:** (a) Anthropic publishes more (engineering blog, help articles, talks; the 2026-12-17 webinar recording, S-08, was not reviewed); (b) written permission from Anthropic for technical analysis; (c) careful manual use of the product as an ordinary user, observing visible behavior only (timings, UI states, notifications), recorded by the user.

## Frontend

| # | Question | Why it matters | Possible source |
|---|---|---|---|
| Q-FE-1 | Which web framework, router and state library does claude.ai/duet use? | Only matters for exact replication, not for a comparable design | Code analysis (needs permission) |
| Q-FE-2 | SSE, WebSocket or polling for thread/task updates? | Affects reconnection semantics | Code/traffic analysis (needs permission) |
| Q-FE-3 | How is the browser live view transported (screencast frames, WebRTC, VNC)? | Bandwidth, latency, cost | Same |
| Q-FE-4 | What does the web layout look like (tabs vs. sidebar)? Only the mobile tab bar is documented (F-011). | UI parity | Manual use / screenshots by the user |
| Q-FE-5 | How is the secure password form isolated in the web client (iframe, separate origin, native view)? | Security of credential entry | Anthropic security docs |
| Q-FE-6 | Is web push used, or only native push? | Notification design | Manual use |

## Backend and API

| # | Question | Why it matters | Possible source |
|---|---|---|---|
| Q-BE-1 | How are Duet's backend services divided, and what do they share with claude.ai? | Service boundaries | Engineering post |
| Q-BE-2 | Is a Duet task a Managed Agents session internally? (Shared safeguards and credential design are stated, F-061, S-02; shared runtime is not.) | Would validate the event model in [agent-runtime.md](agent-runtime.md) | Engineering post |
| Q-BE-3 | What workflow/orchestration engine runs tasks and schedules? | Reliability design | Engineering post |
| Q-BE-4 | Which data stores, regions, and residency rules apply to Duet data? | Compliance | Privacy/trust documentation |
| Q-BE-5 | How exactly are background usage units computed (cost per check)? Only "counts toward weekly limit" is published (F-041). | Capacity and pricing model | Help center |

## Agent runtime

| # | Question |
|---|---|
| Q-AR-1 | Does Duet use explicit plans and subagents for large tasks, or one long loop? |
| Q-AR-2 | How is context constructed and compacted across a long ongoing thread? |
| Q-AR-3 | What are the per-task limits (steps, wall time, spend)? |
| Q-AR-4 | How does Duet decide a task is finished (F-014 vs. preview-era C-3)? |
| Q-AR-5 | Is there an explicit cancel action? None is documented (F-020). |
| Q-AR-6 | How are model and effort chosen per step when the user doesn't choose (F-004 says Duet "sets effort itself")? |

## Proactive engine

| # | Question |
|---|---|
| Q-PE-1 | Are connected accounts synced continuously (webhooks) with only the reasoning pass on a schedule, or polled at check time? |
| Q-PE-2 | What is the actual check interval ("every few hours") and can urgent events trigger an early check? |
| Q-PE-3 | How are importance and urgency scored, and what signals are used (sender history, VIPs)? |
| Q-PE-4 | When is the morning brief generated relative to the user's day, and is the time configurable? |
| Q-PE-5 | How is "wait for a pause in the conversation" implemented (F-035)? |

## Memory

| # | Question |
|---|---|
| Q-ME-1 | What exactly goes into working notes vs. shared memory (F-095), and why are working notes hidden from the memory page? |
| Q-ME-2 | Is retrieval vector-based, keyword, or structured? |
| Q-ME-3 | Do memories expire or decay? |
| Q-ME-4 | Is connected-app content (emails, docs) indexed by Duet, or fetched live? What is its retention? |

## Cloud computer and browser

| # | Question |
|---|---|
| Q-BX-1 | VM technology, OS, browser engine and resource limits? |
| Q-BX-2 | How long does the cloud computer persist between tasks, and what happens to its files? |
| Q-BX-3 | Does the agent operate the browser from screenshots, the accessibility tree, DOM text, or a mix? (Page text and screenshots "if used" are returned, F-052.) |
| Q-BX-4 | How are downloads scanned and where do they go? |
| Q-BX-5 | How does the switch to the user's own Chrome (F-110) work technically, and how does it relate to Claude in Chrome? |
| Q-BX-6 | What egress restrictions apply to the browser VM? |

## Connectors

| # | Question |
|---|---|
| Q-CP-1 | Which scopes does each connector request? |
| Q-CP-2 | Which connectors have "limited features" in Duet (F-072) and why? |
| Q-CP-3 | Is Microsoft 365 now usable in Duet? Preview press said no (S-09); the product page lists it among plugins (S-15). |
| Q-CP-4 | How are rate limits handled when proactive checks and interactive tasks compete for the same provider quota? |

## Safety and data

| # | Question |
|---|---|
| Q-SS-1 | What exactly does the intent classifier see (full context or a reduced view)? S-02 says hidden text can sway it, which suggests it sees some page content. |
| Q-SS-2 | How are approvals bound to the exact executed action? |
| Q-SS-3 | What is the full list of actions that never prompt, always prompt, and are blocked? Only examples are published (F-082 to F-084). |
| Q-SS-4 | Retention periods for Duet chats, task logs, screenshots, browser profiles and working notes; whether Duet data is used for model training (only saved passwords are explicitly excluded, S-03). |
| Q-SS-5 | Audit log availability for Team owners (none documented). |

## Product facts to re-check

| # | Item |
|---|---|
| Q-PF-1 | Press-only figures (pricing tiers from S-09) are unverified against an Anthropic pricing page. |
| Q-PF-2 | Several facts are dated: Team auto-enable on 2026-12-17 and limit-reset expiry on 2026-12-15 have passed; current state unknown. |
| Q-PF-3 | Two sources (S-12 CNBC, S-13 The Decoder) were read only as search summaries. |
| Q-PF-4 | The webinar recording (S-08) was not reviewed and may answer several runtime questions. |
