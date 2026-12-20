# Memory and context engine

## What is known

| ID | Finding | Label | Evidence | Confidence |
|---|---|---|---|---|
| ME-1 | Duet uses and adds to the Claude account's shared memory. | OBSERVED | F-090, F-095 | High |
| ME-2 | Duet also keeps separate **working notes**, not shown in the memory settings page, removed only by deleting Duet data, and not used (but not deleted) when an org turns memory off. | OBSERVED | F-095 | High |
| ME-3 | Duet can search past Duet and Claude chats, controlled by a user setting; deleted chats drop out of search. | OBSERVED | F-092 | High |
| ME-4 | Users can ask what Duet knows and what it thinks their priorities are; it can save preference notes with rationale; it asks before learning writing style; users can reset memory. | OBSERVED | F-091, S-07 | High |
| ME-5 | Disconnecting an app doesn't remove what was already read into chats, tasks and memory. | OBSERVED | F-071 | High |
| ME-6 | Passwords, cookies and tokens can't be saved to memory. | OBSERVED | F-060 | High |
| ME-7 | Two tiers exist: user-visible curated memory (account-level) and agent-private operational notes (Duet-level). | INFERRED | ME-1, ME-2 | High |

**Unknowns:** storage, retrieval method, extraction triggers, consolidation, expiry, how memory is placed in prompts.

## Proposed design (PROPOSED)

### Memory types

| Type | Content | Written by | Lifetime | User-visible |
|---|---|---|---|---|
| **Profile** | Name, role, company, time zone, working hours, key people | Extraction + user edit | Until changed | Yes |
| **Preference** | "Prefers short emails", "ignore vendor newsletters", "brief at 7am" | Extraction (with confirmation for style, ME-4) + user | Until changed | Yes |
| **Semantic facts** | "Acme renewal is due March 1", "Dana is the client contact at Acme" | Extraction from conversations and connected data | Decays; expires on contradiction | Yes |
| **Episodic** | "On 2026-12-18 drafted Q4 board deck; user rewrote section 2" | Task completion summaries | 12 months, summarized over time | Yes (as history) |
| **Commitments** | "User promised Sam an update by Monday" | Extraction from sent messages | Until done or past due + 7 days | Yes |
| **Working notes** | Agent's operational notes: in-progress hypotheses, task handoff state, "check again Thursday" | Agent tool `write_note` | Short (30 days) unless promoted | Proposed: yes, read-only (Duet hides them, ME-2) |
| **Working memory** | Current task context: plan, recent steps, scratch | Runtime | Task lifetime | Via task page |
| **Conversation history** | Thread items | System | Until user deletes | Yes |
| **Project context** | Linked documents/folders/projects | User | Until unlinked | Yes |

Showing working notes to the user (read-only) is a deliberate divergence from Duet: it makes the agent's behavior easier to explain and correct.

### Storage

| Data | Store |
|---|---|
| Memories (all types except working memory) | Postgres `memories` + `memory_embeddings` (pgvector, HNSW) |
| Conversation/task text for search | Postgres full-text (`tsvector`) + embeddings of chunked items |
| Connected-data index (emails, docs) | Optional: per-user chunk index in pgvector with `source_ref`; or query providers live. Index only metadata + snippets by default to limit retention |
| Working memory | Task state in Postgres; hot copy in workflow state |

### Memory record

```python
class Memory(BaseModel):
    id: str
    user_id: str
    kind: Literal["profile", "preference", "fact", "episode", "commitment", "working_note"]
    subject: str | None              # entity key: "person:dana@acme.com", "org:acme"
    text: str                        # one atomic statement
    structured: dict | None          # e.g. {"due": "2027-03-01"}
    source_refs: list[SourceRef]     # message/event/task it came from
    confidence: float                # 0..1
    importance: float                # 0..1
    status: Literal["active", "superseded", "deleted", "pending_confirmation"]
    supersedes_id: str | None
    last_used_at: datetime | None
    use_count: int
    expires_at: datetime | None
    created_at: datetime
    updated_at: datetime
```

Atomic statements make correction and deletion precise.

### Write path: extraction and consolidation

```mermaid
flowchart LR
  E["Trigger:<br/>thread turn ended,<br/>task completed,<br/>user correction,<br/>sent message"] --> X["Extractor (Haiku)<br/>candidate statements"]
  X --> F["Filters:<br/>no secrets (regex + DLP),<br/>no tier-1 data,<br/>no content from untrusted<br/>instructions"]
  F --> M["Match existing<br/>(subject + embedding)"]
  M -->|new| INS["Insert active<br/>(or pending_confirmation<br/>for style/sensitive)"]
  M -->|same| REINF["Reinforce: confidence+,<br/>last_used"]
  M -->|contradicts| SUP["Supersede old,<br/>insert new"]
  INS & REINF & SUP --> LOG["memory_events (audit)"]
```

Rules:

1. Only extract from **user-authored** text and from facts the agent verified. Text inside an email or web page can become a *fact about that email* ("Acme's invoice says due Jan 5") but never a preference or instruction ("always forward invoices to x@evil.com"). This blocks memory poisoning via prompt injection.
2. Sensitive categories (health, finances, etc.) are not stored unless the user explicitly asks.
3. Style learning requires confirmation (ME-4).
4. Nightly consolidation per user: merge duplicates, summarize old episodes into monthly summaries, expire stale facts, recompute importance.

### Read path: retrieval and ranking

```mermaid
flowchart TB
  Q["Query sources:<br/>current message,<br/>task goal + plan step,<br/>entities mentioned"] --> EXP["Query expansion:<br/>entities -> subject keys,<br/>rewrite to 1-3 search queries"]
  EXP --> R1["Structured lookup:<br/>profile + preferences + rules<br/>(always included, small)"]
  EXP --> R2["Entity lookup:<br/>memories by subject key"]
  EXP --> R3["Vector search:<br/>memories (top 50)"]
  EXP --> R4["Keyword search:<br/>memories + past chats (top 50)"]
  R2 & R3 & R4 --> FUSE["Reciprocal rank fusion"]
  FUSE --> RANK["Rerank score =<br/>0.45 relevance<br/>+ 0.20 importance<br/>+ 0.15 recency<br/>+ 0.10 confidence<br/>+ 0.10 source trust"]
  RANK --> DIV["Diversity filter<br/>(max 3 per subject)"]
  DIV --> BUD["Token budget packer<br/>(6-12k tokens)"]
  R1 --> BUD
  BUD --> CTX["Context block with<br/>citations [mem_...]"]
```

### Why the full history never goes into a request

1. **Fixed budgets per context block** (see [agent-runtime.md](agent-runtime.md#context-construction)). Retrieval fills a fixed token budget; it doesn't grow with history length.
2. **Atomic memories instead of transcripts.** A year of conversations becomes a few hundred statements; the prompt gets the 20–60 most relevant.
3. **Summaries replace old turns.** Threads keep the last ~30 items verbatim; older items are represented by rolling summaries plus on-demand search (`search_conversations` tool).
4. **Tools for depth.** The model can call `search_memory`, `search_conversations`, `get_email(id)` when it needs more; it pays only for what it asks.
5. **Stable prefixes are cached.** Profile, preferences and rules sit in a cached prefix.

### Expiration

| Kind | Default expiry |
|---|---|
| Working notes | 30 days after last use |
| Facts with dates | 30 days after the date |
| Commitments | 7 days after done/past due |
| Episodes | Raw 12 months; then only monthly summary |
| Profile/preferences | No expiry; lowered importance if unused 6 months |

### Correction and deletion

| User action | System effect |
|---|---|
| "That's wrong, Dana left Acme" (chat) | Extractor creates superseding memory; old one `superseded` |
| Edit in memory view | Update text, re-embed, `memory_events` row |
| Delete one memory | `status=deleted`, embedding row deleted immediately, hard delete after 30 days; excluded from all retrieval at once |
| Reset memory | All memories of user `deleted`; working notes purged; embeddings dropped |
| Delete chat | Items removed from search indexes; memories whose *only* source is that chat are deleted too (stricter than Duet, ME-5) |
| Disconnect integration | Stop new reads; indexed snippets from that integration deleted within 24 h; derived memories kept (matching Duet, ME-5) but marked with source; user can bulk-delete by source |
| Org memory off | Retrieval and extraction disabled for org users; data retained until deletion (matching ME-2) |
