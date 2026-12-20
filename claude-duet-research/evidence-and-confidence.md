# Evidence and confidence

How the findings in this report were produced, how much to trust each kind, and a consolidated finding register.

## Method

| Step | Done | Not done |
|---|---|---|
| Tool inventory | REA 7.2.0 CLI installed and verified; MCP registration done (not loaded in the research session) | — |
| Terms check | Anthropic Consumer Terms Section 3 read (S-22) | — |
| Public sources | 20 official Anthropic pages and 5 press articles read (S-01 to S-19); Managed Agents platform docs read (S-20, S-21) | Webinar recording (S-08); two press pieces read only as search summaries (S-12, S-13) |
| Frontend bundles / source maps | — | **Not done** (ToS Section 3, items 3 and 4) |
| Network / streaming observation | — | **Not done** (ToS Section 3, items 3, 4 and 7) |
| Controlled experiments in the app | — | **Not done**; possible later as manual, user-run observation of visible behavior |
| REA analysis | — | **Not used on Duet**; no legitimate target was available. REA remains installed for authorized targets. |

So: every OBSERVED claim comes from Anthropic's own published statements (or, where marked, press). No claim comes from inspecting Duet's software.

## Confidence scale

| Level | Meaning |
|---|---|
| High | Stated directly in a current official Anthropic source, or consistent across several official sources |
| Medium-high | Strong inference from several official statements; one plausible alternative |
| Medium | Reasonable inference; several alternatives |
| Low | Speculative; included to frame a question |

## How much to trust each source type

| Type | Reliability | Caveats |
|---|---|---|
| Official help center (support.claude.com) | High for user-facing behavior | Describes *what*, rarely *how*; updated often ("updated yesterday") |
| Official safety/product articles (claude.com) | High for stated design commitments | Marketing framing; architecture stated at a high level |
| Platform docs (Managed Agents) | High for that product | Applies to Duet only where Anthropic says so (credential design, F-061) |
| Press, Dec 2026 | Medium | Secondary; may paraphrase loosely |
| Press, Oct 2026 (preview) | Medium-low for current state | Several claims superseded (conflicts C-1 to C-5 in the ledger) |

## Finding register

All findings with an OBSERVED or INFERRED label across the report. PROPOSED designs are not listed (they are recommendations, not findings).

| ID | Finding (short) | Label | Confidence | Evidence | Document |
|---|---|---|---|---|---|
| A-1 | App: one thread, Tasks, Make, Channels | OBSERVED | High | F-002, F-010–F-015 | system-architecture |
| A-2 | Work runs server-side, continues when clients close | OBSERVED | High | F-050, F-111 | system-architecture |
| A-3 | Browser on separate VM, fixed command set | OBSERVED | High | F-051, F-052 | system-architecture |
| A-4 | Credentials/approvals on separate machines; egress token injection | OBSERVED | High | F-060, F-061, P-001 | system-architecture |
| A-5 | Proactivity periodic, budgeted | OBSERVED | High | F-031, F-041 | system-architecture |
| A-6 | Shared account memory/skills/connectors/artifacts + working notes | OBSERVED | High | F-090, F-095, F-113 | system-architecture |
| A-7 | Layered safety | OBSERVED | High | F-083–F-087 | system-architecture |
| A-8 | Built on Managed Agents / Claude Code infrastructure | INFERRED | Medium-high | F-061, F-085, F-100, S-02 | system-architecture |
| A-9 | Thin clients over server state | INFERRED | High | F-001, F-050, F-081, F-056 | system-architecture |
| A-10 | Durable, event-based task state | INFERRED | High | F-081, F-042, F-111, P-002–P-004 | system-architecture |
| FE-1–FE-11 | UI behaviors (routes, cards, takeover, secure form, settings) | OBSERVED | High | F-001–F-020, F-054, F-062 | frontend-architecture |
| BE-1–BE-4 | Account-level identity/limits/org switches; credentials isolated | OBSERVED | High | F-002, F-040–F-042, F-006, F-097, F-060 | backend-architecture |
| BE-5 | Duet is a tenant of a shared account platform | INFERRED | High | BE-1–BE-3 | backend-architecture |
| BE-6 | Duet-specific services for tasks, scheduling, browser, approvals | INFERRED | Medium | F-012, F-030, F-051, F-017 | backend-architecture |
| AR-1–AR-5, AR-7 | Model defaults, thread/task split, steering, non-blocking approvals, Claude Code as tool, background origin | OBSERVED | High | F-004, S-07, F-012–F-015, F-081, F-100, F-036, F-041 | agent-runtime |
| AR-6 | Loop resembles Managed Agents sessions | INFERRED | Medium | P-002–P-004, S-02 | agent-runtime |
| PE-1–PE-7 | Brief, periodic checks, notification tuning, suggestions, routines, billing, Dec improvements | OBSERVED | High | F-030–F-036, F-041, F-042, F-089, F-111 | proactive-engine |
| PE-8 | Poll-and-reason on schedule | INFERRED | High | PE-2, PE-6 | proactive-engine |
| PE-9 | Cheap deterministic sync between checks | INFERRED | Low-medium | Cost reasoning | proactive-engine |
| ME-1–ME-6 | Shared memory, working notes, chat search, user controls, disconnect behavior, no secrets in memory | OBSERVED | High | F-060, F-071, F-090–F-095 | memory-engine |
| ME-7 | Two memory tiers | INFERRED | High | ME-1, ME-2 | memory-engine |
| BX-1–BX-9 | Cloud computer, browser VM, commands, UA/IPs, takeover, masking, 7-day sign-in, password encryption, egress injection | OBSERVED | High | F-050–F-056, F-061–F-063 | browser-execution |
| BX-10 | One persistent browser profile per user | INFERRED | High | BX-7 | browser-execution |
| BX-11 | Persistent profile, on-demand compute | INFERRED | Medium | BX-7 | browser-execution |
| BX-12 | Sandbox checkpointing like Managed Agents | INFERRED | Low-medium | P-004 | browser-execution |
| CP-1–CP-5 | Account-level connectors, catalog, connection/revocation, tool toggles, payment wallets | OBSERVED | High | F-070–F-074, F-096, F-115 | connector-platform |
| CP-6 | Vault-style token handling | OBSERVED (Managed Agents) / INFERRED (Duet) | Medium-high | P-001, F-061 | connector-platform |
| CP-7 | Connectors are MCP servers | INFERRED | Medium-high | CP-1, CP-2, P-001 | connector-platform |
| SS-1–SS-12 | Safety layers, hard blocks, never-ruleable actions, card content, auto actions, intent check, DLP tiers, injection stance, credential isolation, browser isolation, payments, testing | OBSERVED | High | F-051–F-052, F-060–F-063, F-073, F-080–F-088, F-112, F-114, F-115 | safety-and-security |
| SS-13 | Approval enforcement outside the model | INFERRED | High | SS-6, SS-9 | safety-and-security |

## What would raise confidence most

1. An Anthropic engineering post on Duet's runtime (closes A-8, AR-6, BE-6, Q-BE-1 to Q-BE-3).
2. The webinar recording (S-08), which covers decision cards, browser handoff and integration across products.
3. User-run manual observation of timings (check intervals, brief time, notification behavior) recorded as screenshots, with no automation.
