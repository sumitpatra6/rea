# Evidence ledger

Every Duet-specific claim in the reports cites an ID from this file. Sources (S-) are pages; facts (F-) are statements taken from them.

**Source types:** DOC = official Anthropic page about Duet. PLATFORM = official Anthropic developer docs for a related product (not Duet). PRESS = third-party coverage.

**Scope of this ledger:** public sources only. No Duet frontend code, network traffic or app session was inspected (see `investigation-plan.md`, terms of service check). So no fact here is about Duet's internal implementation; facts are about what Anthropic states and what the product visibly does.

## Sources

| ID | Type | URL | Date on page | Read |
|---|---|---|---|---|
| S-01 | DOC | https://support.claude.com/en/articles/17631495-get-started-with-claude-duet | "Updated yesterday" (≈2026-12-19) | Full, 2026-12-20 |
| S-02 | DOC | https://claude.com/resources/articles/claude-duet-safety-privacy-and-security | 2026-10-23, updated 2026-12-10 | Full, 2026-12-20 |
| S-03 | DOC | https://support.claude.com/en/articles/19073289-save-logins-so-claude-can-sign-in-for-you | "Updated yesterday" | Full, 2026-12-20 |
| S-04 | DOC | https://claude.com/changelog/saved-logins-for-browser-tasks | 2026-12-18 | Full, 2026-12-20 |
| S-05 | DOC | https://support.claude.com/en/articles/18942477-install-and-use-claude-duet-for-mac | Not dated | Full, 2026-12-20 |
| S-06 | DOC | https://claude.com/resources/articles/claude-duet-waitlist-lifted | 2026-12-10 | Full, 2026-12-20 |
| S-07 | DOC | https://academy.claude.com/tutorials/use-claude-duet | Not dated | Full, 2026-12-20 |
| S-08 | DOC | https://claude.com/resources/webinars/meet-claude-duet | Session 2026-12-17 | Full (agenda only) |
| S-09 | PRESS | https://www.datacamp.com/blog/claude-duet | 2026-10-25 (preview era) | Full |
| S-10 | PRESS | https://www.engadget.com/2300253/how-to-use-claude-duet/ | 2026-10-31 (preview era) | Full |
| S-11 | PRESS | https://www.macrumors.com/2026/10/21/anthropic-claude-duet/ | 2026-10-21 | Full |
| S-12 | PRESS | https://www.cnbc.com/2026/10/21/anthropic-preview-of-claude-duet-personal-ai-agent-take-on-muse-dots.html | 2026-10-21 | Search summary only |
| S-13 | PRESS | https://the-decoder.com/anthropic-officially-launches-claude-duet-in-more-than-150-countries-without-a-waitlist/ | Dec 2026 | Search summary only |
| S-14 | DOC | https://claude.com/blog/claude-duet (launch post, updated for no waitlist) | 2026-10-21, updated | Full |
| S-15 | DOC | https://claude.com/product/claude-duet | Current | Full |
| S-16 | DOC | https://claude.com/changelog/claude-duet-research-preview ; /claude-duet-pays-with-link ; /claude-duet-out-of-research-preview | 2026-10-21, 2026-10-21, 2026-12-10 | Full |
| S-17 | DOC | https://support.claude.com/en/articles/17666484-how-to-use-link-by-stripe-with-claude-duet ; …/17666489-how-to-use-shop-pay-with-claude-duet | Current | Full |
| S-18 | DOC | https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context | Current | Full (Duet section) |
| S-19 | DOC | https://support.claude.com/en/articles/11176164-use-connectors ; …/9267276-roles-and-permissions | Current | Full (Duet mentions) |
| S-20 | PLATFORM | https://platform.claude.com/docs/en/managed-agents/vaults | Current | Full |
| S-21 | PLATFORM | https://platform.claude.com/docs/en/managed-agents/events-and-streaming | Current | Full |
| S-22 | PLATFORM | https://www.anthropic.com/legal/consumer-terms | Effective 2025-10-08 | Full (Section 3) |

Where October press (S-09 to S-11) conflicts with December official pages (S-01, S-02, S-06, S-07), the December official page wins. Conflicts are listed at the end.

## Facts

### Product, clients, availability

| ID | Fact | Sources |
|---|---|---|
| F-001 | Clients: iPhone, Android, Mac app (Apple silicon, macOS 26.5+), web at claude.ai/duet. No Windows app listed. | S-01, S-05, S-06 |
| F-002 | Standalone app, separate from the Claude app, "running the same Claude"; uses the same Claude account. | S-07, S-01 |
| F-003 | Plans: Pro, Max, Ultra, Team (org must enable). Enterprise is private beta. Not in EEA, UK, Switzerland. 150+ countries. Out of research preview 2026-12-10. | S-01, S-06 |
| F-004 | Default model Claude Opus 5.5; Duet sets effort itself. Max, Ultra and most Team Premium seats can switch to Claude Fable 5.2 or pick effort. | S-01, S-06 |
| F-005 | No public Duet API or SDK announced. | S-09 |
| F-006 | Team owners choose whether Duet can work with each user's chats, projects, Claude Code sessions and Cowork tasks. Org setting: Organization settings > Products > Claude Duet. | S-01 |

### UI and interaction model

| ID | Fact | Sources |
|---|---|---|
| F-010 | One ongoing main thread ("Chat") that resumes where you left off. Optional Channels: separate topic threads that share memory. | S-01, S-07, S-06 |
| F-011 | Mobile bottom tabs: Chat, Tasks, Make, optional Channels. | S-07 |
| F-012 | Tasks tab: shared to-do list with active, saved-for-later and history; tasks needing input are highlighted. Adding or accepting a suggested task starts it immediately. | S-01, S-07, S-06 |
| F-013 | Each task has its own page; the user can steer mid-task. | S-02 |
| F-014 | Duet may close a task it judges finished; user can reopen. (Preview-era press said only the user can complete a task: conflict C-3.) | S-07, S-09 |
| F-015 | Make tab holds finished work: research briefs, financial models, slide decks, dashboards, as editable files. Press reports numbers link back to the source email/file. | S-01, S-07, S-09 |
| F-016 | Input by text or voice message. Mac app has voice calls that keep listening for up to one hour across other apps. | S-07, S-05 |
| F-017 | Approval UI is a "decision card" with Duet's recommendation and "Allow once". | S-01, S-08 |
| F-018 | Duet posts in the main thread when a task finishes or needs a decision; sends progress updates and follows up on quiet threads. | S-01, S-07 |
| F-019 | Feedback is given by telling Duet in chat; it passes it to the team. | S-01, S-07 |
| F-020 | No explicit cancel control is documented. | S-07 (absence) |

### Proactive behavior

| ID | Fact | Sources |
|---|---|---|
| F-030 | Daily morning brief: summary, top priorities, overnight updates, meeting prep, possibly draft replies. Flags conflicts (e.g. a meeting over an airport trip). | S-01, S-06, S-07 |
| F-031 | Checks connected apps "every few hours" / "at set intervals", not continuously, because each check uses plan limits. Urgent items can wait until the next check. | S-01, S-07, S-10 |
| F-032 | Follows connected chats/channels and flags time-sensitive items even when the user is not tagged. Tracks the user's own commitments and drafts follow-ups. | S-06 |
| F-033 | Suggests tasks from email and calendar; user picks which to keep. | S-07 |
| F-034 | Recurring work ("routines") is created in natural language, e.g. "every Friday afternoon". | S-01, S-07 |
| F-035 | December update: Duet spends more reasoning before a brief or check-in, times notifications better, and waits for a pause in the conversation. | S-06 |
| F-036 | "Pause all scheduled tasks" stops check-ins, brief and Duet-scheduled tasks; running work continues, one-time reminders still arrive; routines in Claude projects and Claude Code keep running. | S-01, S-07 |

### Usage and billing

| ID | Fact | Sources |
|---|---|---|
| F-040 | No extra cost; uses plan limits (five-hour session limit and weekly limit). | S-01 |
| F-041 | Proactive background work (brief, check-ins) counts toward the weekly limit but not the five-hour limit. | S-01 |
| F-042 | At a limit, brief and check-ins pause; other work continues only if usage credits are on. Team admins can let brief/check-ins use credits. | S-01 |

### Cloud computer and browser

| ID | Fact | Sources |
|---|---|---|
| F-050 | Duet "works on its own computer in the cloud" and keeps working after the app closes. It can also use the user's own computer if allowed (Mac only, opt-in). | S-01, S-02, S-06 |
| F-051 | The browser runs on its own dedicated cloud VM, separate from the model and from the cloud computers the agent uses. | S-02 |
| F-052 | The agent controls the browser only through a fixed command set (open, click, type). Site code and cookies stay on the browser machine; cookies cannot be read through agent commands. Returned to agent: page text, screenshots if used, downloads. | S-02 |
| F-053 | Browser requests carry a distinct User-Agent; Anthropic publishes the IP addresses; some sites chose to block it. | S-02 |
| F-054 | User can watch the browser, take control, and hand back. While the user has control, the agent does not see the page. On hand-back it sees the page including unsubmitted form text. If the user doesn't hand back, the window closes before Claude continues. | S-01, S-02, S-06 |
| F-055 | Browser tries to hide password, card, security-code and one-time-code fields but may miss some. | S-01, S-03 |
| F-056 | Cloud browser stays signed in to a site for up to 7 days after last use; in Duet this applies across chats and tasks. Deleting a Claude chat clears that chat's cloud browser, not Duet's. | S-03 |
| F-057 | Duet cannot see local files except attached/dropped/opened files, or folders/apps allowed in the Mac app. | S-01, S-05 |

### Credentials and saved logins

| ID | Fact | Sources |
|---|---|---|
| F-060 | Claude is designed not to see typed passwords, browser cookies or connected-app tokens, and cannot save them to memory. Credentials and approvals run on separate machines the model can't access. | S-02 |
| F-061 | Connected-app tokens follow the Managed Agents design: the real credential never enters the agent's machine; a placeholder sits there and a proxy outside the machine inserts the real value at request time. | S-02 |
| F-062 | Passwords are typed into an in-app form that encrypts with a single-use key existing only on the cloud browser machine; the ciphertext passes unopened to the browser, which types it. The form appears only inside the app, during a sign-in the user requested. | S-02 |
| F-063 | 1Password: Duet requests a credential, the user approves in 1Password, credential goes to the browser without passing through the model. | S-02 |
| F-064 | Saved logins (beta, US): "Ask every time" (default; passkey-locked second key Anthropic doesn't hold) or "Always allow" (Anthropic-held key). AES-256-GCM at rest, per-login key. One login per site; fills only on the exact site. | S-03, S-04 |
| F-065 | Saved passwords expire 90 days after last saved; encrypted backups may keep removed passwords about 3 weeks. Scheduled tasks re-approve after edits, log-out-all, or ~45 days of inactivity. | S-03 |
| F-066 | Email notifications are sent for passkey setup, "Always allow", removal, monthly per device using a login, up to daily when a scheduled task signs in. | S-03 |
| F-067 | Many banks and SSO providers can't be saved. | S-04 |

### Connectors

| ID | Fact | Sources |
|---|---|---|
| F-070 | Duet uses the connectors already connected to the Claude account (Gmail, Google Calendar, Google Drive, Slack, QuickBooks, HubSpot, DocuSign, Calendly…). Over 15,000 connectors and plugins in the Claude Marketplace. | S-01, S-06 |
| F-071 | The user starts every connection. Disconnecting stops new access immediately and deletes Claude's copy of the token; already-read information can remain in chats, tasks and memory. Revoke at the source via the service's connected-apps page. | S-01, S-02 |
| F-072 | Slack has limited features in Duet; press says Microsoft 365 could not be connected in preview. | S-01, S-09 |
| F-073 | Link (Stripe) and Shop Pay are connected inside Duet, not the connectors directory; purchases use a one-time card limited to merchant and amount, approved in the wallet's app. | S-01, S-02 |
| F-074 | Connector tools can be turned off individually in connector settings. | S-07 |

### Approvals and safety

| ID | Fact | Sources |
|---|---|---|
| F-080 | Before a sensitive message, payment or deletion, Duet shows action, destination, content and every recipient, then waits. | S-02 |
| F-081 | If the user can't approve right away, Duet finishes other parts of the task and brings the approval back later. | S-01, S-07 |
| F-082 | Small changes may happen without asking (save a draft, add a calendar event without guests). | S-01 |
| F-083 | Standing rules ("don't ask again") are set by telling Duet or in Settings > Rules. Some steps can never be covered by a rule: paying/sending money, deleting an order, creating an account. Purchases always ask, even in routines. | S-01, S-02 |
| F-084 | Off-limits even with approval: trading securities, moving money between accounts, accessing someone else's account. | S-01, S-02 |
| F-085 | An automated check runs alongside important actions, built on the Claude Code auto-mode classifier extended for Duet, checking the action matches user intent. Described as one safeguard among several. | S-02, S-06 |
| F-086 | Outbound information classifier on drafted messages: tier 1 never share (credentials, full card/bank numbers, government IDs); tier 2 needs consent (health, finances…). Blocked messages can be rewritten without the sensitive part. | S-02 |
| F-087 | Content read from email and web pages is treated as information, not instructions; no defense is perfect. | S-01, S-02 |
| F-088 | Testing: routine-shaped evals (innocent / injected / overreach variants), shadow traffic, red teams, external pen test with source access, in HackerOne scope. | S-02 |
| F-089 | Duet asks about a third less often before email, calendar and document work (December vs. preview). | S-06 |

### Memory and data

| ID | Fact | Sources |
|---|---|---|
| F-090 | Duet uses the Claude account's memory, skills, plugins and connectors, so it has context from the first message. | S-01, S-06, S-07 |
| F-091 | Conversation history and memory persist across tasks until the user deletes Duet data. User can reset memory; Duet asks before learning writing style. Users can ask what it knows. | S-02, S-06, S-07 |
| F-092 | Duet can search Duet and Claude chats (setting "Search and reference chats"). | S-01 |
| F-093 | "Delete data": irreversible; doesn't delete connectors or Claude memory; some artifacts may be kept; disconnects 1Password/Link/Shop Pay; turns off "Always allow" logins. Team org deletion starts after 7 days; Duet must stay off 30 days. | S-01, S-07 |
| F-094 | Enterprise Compliance API (beta) includes Duet chats; for computer use it shows tools used, not screenshots. | S-05 |

| F-095 | Duet "uses and adds to" shared Claude memory, and also keeps separate **working notes** that don't appear in Settings > Claude's memory and are removed only by deleting Duet data. If an org turns memory off, Duet stops using working notes but does not delete them. | S-18 |
| F-096 | Connectors apply at account level; an app can't be turned off for just one Duet chat. | S-19 |
| F-097 | Team: only Owner/Primary Owner can turn Duet on/off and delete the org's Duet data. | S-19 |

### Additional (launch post, product page, changelog, payments)

| ID | Fact | Sources |
|---|---|---|
| F-110 | With permission, Duet can switch to the user's own Chrome browser and use sites they are signed into. | S-15 |
| F-111 | Notifies only when something needs attention; users can set topics and frequency. Long tasks continue after the app closes and the user is notified when results are ready. | S-14, S-15 |
| F-112 | Reading, searching and drafting run without prompts; user-scheduled tasks run without approval (but payments always ask, F-083). | S-14, S-15, S-16 |
| F-113 | Artifacts are shared with the Claude account; feedback carries into later conversations and artifacts. | S-15 |
| F-114 | Prompt-injection defenses come from Anthropic's browser-use research; a dedicated classifier plus system prompt block sharing the strictest data tier. | S-14 |
| F-115 | Link payment: Spend Request approved in Link app / app.link.com; one-time virtual card capped at approved amount; Duet sees only last four digits and billing address; no recurring payments; merchants can block. Shop Pay same pattern, US only. | S-16, S-17 |
| F-116 | Dec 10 release: "finishes more of the work, interrupts less, integrates more deeply with other Claude products, shows more of what it is doing". | S-16 |
| F-117 | Anthropic is working on letting users email or message Duet from more platforms. | S-06 |

### Searched and not found (official sources)

No official engineering write-up of how Duet is built; no developer docs; no specs for the cloud VM (OS, persistence, storage); no notification/brief settings article; no quantified cost per background check; no Duet-specific data retention periods; no Team audit log or connector allowlist for Duet; no files/artifacts article.

### Cross-product

| ID | Fact | Sources |
|---|---|---|
| F-100 | Duet can start a Claude Code session or post to a project; asks before messaging one unless "always allow"; auto mode checks each. | S-01, S-06 |

### Related platform facts (not Duet; used as design precedent)

| ID | Fact | Sources |
|---|---|---|
| P-001 | Managed Agents: vaults hold per-user credentials. MCP OAuth tokens are injected when the agent connects to the matching server URL; Anthropic refreshes them. Environment-variable secrets exist in the sandbox as opaque placeholders substituted at egress, limited by `allowed_hosts` and header/body location. Write-only secret fields. | S-20 |
| P-002 | Managed Agents sessions are event-based: client sends `user.*` events, receives session/agent events over a stream. Reconnect = open stream, list history, dedupe by event ID. | S-21 |
| P-003 | A session goes idle with `stop_reason` `end_turn`, `requires_action` (tool confirmation or custom tool result needed) or `budget_reached`. Tool calls carry `evaluated_permission` (`allow`/`ask`); `user.tool_confirmation` answers. | S-21 |
| P-004 | `user.interrupt` stops the agent; tool calls in flight can delay it. Sandbox is checkpointed when the session idles; state kept 30 days. | S-21 |

## Conflicts between sources

| ID | Topic | Older claim | Newer claim | Used |
|---|---|---|---|---|
| C-1 | Browser takeover | User cannot see or take over the browser (S-09, Oct) | Watch, take over, hand back (S-02, S-06, Dec) | Newer |
| C-2 | Connector count | 6,000+ (S-09) | 15,000+ (S-06) | Newer |
| C-3 | Task completion | Only the user completes tasks (S-09) | Duet may close, user reopens (S-07) | Newer, flagged |
| C-4 | Availability | US Pro/Max waitlist (Oct press) | 150+ countries, Pro/Max/Ultra/Team (S-06) | Newer |
| C-5 | 1Password | "Coming soon" (S-09) | Available in eligible countries (S-06) | Newer |
