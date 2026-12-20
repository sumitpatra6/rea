# Connector platform

## What is known

| ID | Finding | Label | Evidence | Confidence |
|---|---|---|---|---|
| CP-1 | Duet uses connectors already connected to the Claude account; connectors are account-level and can't be scoped to one Duet chat. | OBSERVED | F-070, F-096 | High |
| CP-2 | Catalog of 15,000+ connectors and plugins (Claude Marketplace), including Gmail, Google Calendar, Drive, Slack, QuickBooks, HubSpot, DocuSign, Calendly, Microsoft 365, Notion, Linear, Salesforce. | OBSERVED | F-070, S-15 | High |
| CP-3 | The user starts every connection; disconnecting stops access immediately and deletes Claude's copy of the token; revoking at the provider is separate. | OBSERVED | F-071 | High |
| CP-4 | Individual connector tools can be turned off. Some connectors have limited features in Duet (Slack). | OBSERVED | F-072, F-074 | High |
| CP-5 | Payment wallets (Link, Shop Pay) are a separate category connected inside Duet, with approval happening in the wallet's own app. | OBSERVED | F-073, F-115 | High |
| CP-6 | Token handling follows Managed Agents vaults: MCP OAuth credentials keyed by server URL, injected at connection time, refreshed by the platform; env secrets as placeholders substituted at egress with host allowlists. | OBSERVED (for Managed Agents) / INFERRED (that Duet uses the same) | P-001, F-061 | Medium-high |
| CP-7 | Claude connectors are MCP servers; Duet tools come from the same MCP connectors. | INFERRED | CP-1, CP-2 (marketplace of "connectors and plugins"), P-001 | Medium-high |

**Unknowns:** whether Duet syncs connector data in the background or queries live at check time, webhook use, rate-limit strategy, scopes requested. See [open-questions.md](open-questions.md).

## Proposed design (PROPOSED)

### Three separate layers

| Layer | Responsibility | Does not |
|---|---|---|
| **Connector** | Talk to one provider: auth, API calls, pagination, rate limits, sync, webhooks, normalization | Decide what the agent may do |
| **Tool** | A model-facing capability with schema and risk metadata, implemented by a connector | Hold credentials |
| **Authorization policy** | Decide allow/ask/deny for a specific tool call for this user, task, context | Know provider details |

A tool call path: model → tool gateway → policy → connector → egress proxy (credential injected) → provider.

### Connector interface

```python
class Connector(Protocol):
    id: str                                   # "gmail"
    auth: AuthSpec                            # oauth2 config, scopes per capability
    capabilities: set[Capability]             # read_mail, send_mail, read_calendar, ...

    def tools(self) -> list[ToolSpec]: ...    # model-facing tools
    async def call(self, ctx: CallContext, tool: str, args: dict) -> ToolResult: ...

    # sync side
    async def initial_sync(self, ctx: SyncContext) -> SyncCursor: ...
    async def incremental_sync(self, ctx: SyncContext, cursor: SyncCursor) -> SyncPage: ...
    async def subscribe(self, ctx: SyncContext) -> Subscription | None: ...   # webhooks
    async def handle_webhook(self, req: WebhookRequest) -> list[RawChange]: ...
    def normalize(self, change: RawChange) -> list[ExternalEvent]: ...

class ToolSpec(BaseModel):
    name: str                                 # "gmail.send_message"
    description: str
    input_schema: dict
    capability: Capability
    side_effect: Literal["none", "reversible", "irreversible"]
    external_recipient: bool
    money: bool
    ruleable: bool
    idempotency: Literal["native", "emulated", "none"]
    default_policy: Literal["allow", "ask", "deny"]
```

Two implementation kinds behind the same interface:

1. **Native connectors** (Python modules) for the core set where deep sync and webhooks matter: Gmail, Google Calendar, Slack, Outlook/Graph mail+calendar, Teams, Notion.
2. **MCP connectors** for the long tail: the platform is an MCP client; tools come from `tools/list`; risk metadata comes from MCP tool annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) plus platform overrides; default policy for unannotated write tools is `ask`.

### OAuth 2.0

```mermaid
sequenceDiagram
  participant U as User (client)
  participant API as API
  participant P as Provider (e.g. Google)
  participant V as Vault
  U->>API: POST /integrations {connector:"gmail"}
  API->>API: create pending integration, PKCE verifier, state (signed, 10 min)
  API-->>U: authorize_url (scopes for enabled capabilities)
  U->>P: consent
  P-->>U: redirect with code + state
  U->>API: GET /integrations/oauth/callback?code&state
  API->>P: token exchange (code + verifier) via egress proxy
  P-->>API: access_token, refresh_token, scope, expires_in
  API->>V: store (write-only) -> credential_ref
  API->>API: integration active, store granted scopes, discard tokens from memory
  API-->>U: connected
```

- Request the narrowest scopes per enabled capability; incremental authorization when the user enables a write tool later.
- Store granted scopes; tools needing ungranted scopes are hidden.
- The API process holds tokens only transiently during exchange. Better (production): the token exchange itself runs in the secrets zone.

### Credential storage and refresh

| Concern | Design |
|---|---|
| Storage | Vault service: AES-256-GCM per-credential data key, wrapped by KMS key per tenant (envelope encryption). |
| Access | No read API from the control plane. Only the egress proxy (and browser VMs for passwords) can obtain plaintext, by credential ref, for an allowed host. |
| Injection | Connector code makes requests with `Authorization: Bearer {{cred:int_123}}`; the egress proxy validates host against the credential's allowlist and substitutes the header. |
| Refresh | Vault refreshes tokens 5 min before expiry or on 401 (single-flight lock per credential). Refresh token rotation stored atomically. Failure → integration `auth_required` event → user notified. |
| Revocation | Disconnect: call provider revoke endpoint (best effort), delete ciphertext, archive record (CP-3). |

### Incremental synchronization

| Provider | Change source | Cursor |
|---|---|---|
| Gmail | Pub/Sub `watch` (renew every 6 days) + `history.list` | `historyId` |
| Google Calendar | `events.watch` channels (renew before expiry) + `events.list` with `syncToken` | `syncToken` |
| Slack | Events API (`message.*`, `app_mention`) | `event_id` dedupe; `conversations.history` with `oldest` for backfill |
| Outlook / Teams | Microsoft Graph change notifications (subscriptions renew ≤ 3 days) + delta queries | `@odata.deltaLink` |
| Notion | Webhooks where available; else poll `search` with `last_edited_time` | timestamp |
| Others (MCP) | No sync; queried live at check time | — |

Full resync when a cursor becomes invalid (Gmail 404 history, Graph `410 Gone`, Google `410` sync token): bounded backfill (last 14 days).

### Webhooks

```mermaid
flowchart LR
  P["Provider"] -->|"POST /webhooks/{connector}/{integration}"| RX["Receiver<br/>(verify signature,<br/>return 2xx fast)"]
  RX --> RAW[("raw_webhooks<br/>(dedupe on provider event id)")]
  RAW --> Q["sync queue"]
  Q --> W["ConnectorSyncWorkflow<br/>(incremental fetch by cursor)"]
  W --> N["normalize"] --> EE[("external_events")]
```

Webhook payloads are treated as *hints*: the worker fetches the real change through the API by cursor. This avoids trusting payload content and handles missed or reordered notifications.

### Rate limits and retries

| Mechanism | Design |
|---|---|
| Provider limits | Token bucket per `(provider, integration)` and per `(provider, app)` in Redis; sized from provider docs; adaptive: shrink on 429. |
| Backoff | Respect `Retry-After`; else exponential 1 s → 5 min with full jitter; max 8 attempts for sync, 4 for interactive tool calls. |
| Priority | Interactive tool calls get reserved bucket capacity over background sync. |
| Circuit breaker | Per provider: open after 50% errors over 1 min (min 20 calls); half-open probe after 30 s. |
| Non-idempotent writes | Never auto-retried after an ambiguous failure (see [distributed-systems.md](distributed-systems.md)). |

### Tool discovery

- At task start, the tool gateway lists tools from the user's active integrations (native registry + cached MCP `tools/list`, refreshed hourly or on `tools/list_changed`).
- Tools are filtered by: enabled by user (CP-4), granted scopes, org policy, connector health.
- Selection for the prompt: see [agent-runtime.md](agent-runtime.md#tool-selection).

### Data normalization

Every connector maps provider objects into a small set of platform types: `Message`, `Conversation`, `CalendarEvent`, `Person`, `Document`, `TaskItem`, `Invoice`. Proactive features and memory work only on these types, so adding a connector doesn't require changing the proactive engine.

### Connector summary

| Connector | Read tools | Write tools (default policy) | Notes |
|---|---|---|---|
| Gmail | search, get thread, list labels | create draft (allow), send (ask), label/archive (allow), delete (ask) | Drafting is the main proactive output |
| Google Calendar | list, get, free/busy | create without guests (allow), with guests (ask), update/delete (ask) | Matches F-082 |
| Slack | search, history, user info | post to channel (ask; ruleable per channel), DM (ask) | Duet: limited features (CP-4) |
| Outlook / Teams | Graph mail/calendar/chats | as Gmail/Calendar/Slack | Graph subscriptions |
| Notion | search, get page/db | create/update page (ask; ruleable) | |
| Payments (Link-like) | — | spend request (always ask, not ruleable) | Approval in wallet app (CP-5) |
