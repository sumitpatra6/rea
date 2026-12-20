# Infrastructure and scaling (PROPOSED)

Nothing here describes Anthropic's infrastructure. No Duet capacity or cost figures are public; all numbers below are **estimates from stated assumptions**. Change the assumptions and recompute.

## 1. Technology stack evaluation

| Technology | Role | MVP | Production (10k) | Large scale (1M) | Notes |
|---|---|---|---|---|---|
| **FastAPI** | API, SSE | Essential | Essential | Essential | Async, Pydantic schemas → OpenAPI → typed clients. |
| **Temporal** | Workflows, schedules | Essential from Phase 3 (Postgres queue before that is acceptable) | Essential | Essential (Temporal Cloud or sharded self-host) | See [distributed-systems.md](distributed-systems.md#1-orchestration-technology-comparison). |
| **LangGraph** | Agent graphs | Not needed | Optional inside activities | Optional | Avoid two state stores. |
| **PostgreSQL** | System of record, pgvector, FTS | Essential | Essential (primary + replicas) | Essential, sharded (Citus) or split per module | |
| **Redis** | Pub/sub, rate limits, cache, semaphores | Essential | Essential (managed, replicated) | Cluster mode | No durable data. |
| **Kafka / Redpanda** | Event stream | Not needed (outbox → Redis/direct) | Optional; useful for ingestion buffering | Essential for external events (~17k/s avg) and analytics | Redpanda: simpler ops, Kafka API. |
| **Playwright** | Browser driver inside browser VMs | Essential (for browser tasks) | Essential | Essential | Use CDP directly for screencast; Playwright for actions. |
| **Docker** | Packaging; sandbox for dev | Essential | Essential (images) | Essential | Containers alone are not a sufficient isolation boundary for untrusted browsing/code. |
| **Firecracker** | MicroVM isolation | Hardened containers (gVisor) acceptable for closed alpha | Essential | Essential | Needs bare metal or nested virt hosts. Alternatives: Kata Containers, Cloud Hypervisor. |
| **S3-compatible storage** | Artifacts, snapshots, blobs | Essential | Essential | Essential | Lifecycle rules for retention. |
| **OpenTelemetry** | Traces, metrics, logs | Essential (cheap to start) | Essential | Essential | Trace ID across API → workflow → activity → provider. |
| **Prometheus + Grafana** | Metrics, dashboards, alerts | Basic | Essential | Essential (Mimir/Thanos for scale) | Plus Tempo (traces) and Loki (logs). |

**No extra microservices.** The modular monolith (`api`, `worker`, `ingest` from one codebase) plus the small security services (`vault`, `egress-proxy`, `compute-cp`, `secure-form`) is the target shape through Production. At large scale, split by load: `ingest` and `sync` become their own fleet; `memory` retrieval may become a service; the database is sharded by user.

## 2. Deployment architecture

### Diagram: deployment

```mermaid
flowchart TB
  subgraph Region["Cloud region (primary)"]
    subgraph Pub["Public subnet"]
      LB["L7 load balancer + WAF"]
      LIVELB["WebSocket LB (live view)"]
      WHLB["Webhook ingress"]
    end
    subgraph K8s["Kubernetes cluster (private subnets)"]
      APIP["api pods (HPA on RPS + SSE conns)"]
      WRKI["worker pods: interactive queue"]
      WRKB["worker pods: background queue"]
      WRKS["worker pods: sync queue"]
      ING["ingest pods"]
      LVG["live-view gateway pods"]
      OTEL["OTel collectors"]
    end
    subgraph SecK8s["Isolated cluster / node pool (secrets zone)"]
      VAULT["vault"]
      EGP["egress proxy"]
      SF["secure-form"]
    end
    subgraph VMFleet["VM hosts (bare metal)"]
      CCP["compute control plane"]
      H1["Firecracker host 1..N"]
    end
    subgraph Managed["Managed services"]
      PG[("PostgreSQL primary + replicas")]
      VPG[("Vault PostgreSQL")]
      RD[("Redis")]
      S3[("Object storage")]
      KMS["KMS / HSM"]
      TMP["Temporal (Cloud or self-hosted)"]
    end
    NAT["Browser egress NAT<br/>(published IPs)"]
  end
  CDN["CDN (SPA assets)"]
  Users["Clients"] --> CDN & LB & LIVELB
  SaaS["SaaS webhooks"] --> WHLB --> ING
  LB --> APIP
  LIVELB --> LVG --> H1
  APIP --> PG & RD & TMP
  WRKI & WRKB & WRKS --> TMP & PG & RD
  WRKI & WRKB --> CCP --> H1
  WRKS --> EGP
  WRKI --> EGP
  EGP --> VAULT --> VPG & KMS
  H1 --> NAT --> Internet["Internet"]
  H1 --> EGP
  APIP & WRKI & ING --> OTEL
```

Multi-region: active-passive for MVP/Production (async replica in second region, RPO ≤ 5 min, RTO ≤ 1 h). Large scale: users homed to a region (data residency), each region a full cell; global layer only for identity routing.

## 3. Capacity model

### Assumptions (all stages)

| # | Assumption | Value |
|---|---|---|
| A1 | Daily active share of users | 50% |
| A2 | Thread messages per DAU per day | 10 (1.5 model calls each) |
| A3 | Tasks per DAU per day | 1 (25 model calls each, 10 min active time) |
| A4 | Proactive checks per DAU per day | 5 scheduled, 50% skipped (nothing new); a run = 1 Haiku triage + ~1 Opus planning call |
| A5 | Morning brief | 1/day, 3 Opus calls |
| A6 | Cheap model calls (extraction, DLP, summaries) per DAU per day | 30 Haiku |
| A7 | Intent-check calls per DAU per day | 5 Sonnet |
| A8 | Opus-class call size | 30k input (25k cache read, 5k uncached), 1k output |
| A9 | Haiku call size | 8k input, 300 output; Sonnet: 6k input, 300 output |
| A10 | Share of tasks using browser / sandbox | 30% / 40%; browser active 8 min, sandbox 6 min |
| A11 | API requests per DAU per day (excluding streams) | 150 |
| A12 | Peak-to-average ratio | 4× |
| A13 | Connected integrations per user | 2.5 |
| A14 | External events per user per day (all users, active or not) | 150 |
| A15 | Model prices (list, per MTok, from platform docs 2026-12-20) | Opus 5.5: $4 in / $0.20 cache read / $20 out. Sonnet 5.5: $2 / $10. Haiku 5.5: $0.10 / $0.50 |

### Derived per-DAU model usage and cost

| Model | Calls/DAU/day | Cost per call | Cost/DAU/day |
|---|---|---|---|
| Opus 5.5 | 15 (A2) + 25 (A3) + 2.5 (A4) + 3 (A5) ≈ **46** | 25k×$0.20 + 5k×$4 + 1k×$20 per M = $0.005 + $0.020 + $0.020 = **$0.045** (+~10% cache writes ≈ $0.05) | **$2.30** |
| Haiku 5.5 | 30 + 2.5 ≈ **33** | 8k×$0.10 + 0.3k×$0.50 per M ≈ $0.00095 | $0.03 |
| Sonnet 5.5 | **5** | 6k×$2 + 0.3k×$10 per M = $0.015 | $0.075 |
| **Total** | **≈ 84 calls** | | **≈ $2.40 / DAU / day** (≈ $72/month) |

This is the dominant cost. Levers: route simple task steps to Sonnet (≈ halves task cost), skip more no-op checks, shrink stable prefixes, batch API (50% off) for non-urgent extraction and nightly consolidation.

### Stage 1: Prototype (1–10 users)

| Metric | Estimate | Calculation |
|---|---|---|
| API throughput | < 1 rps | 10 × 150 / 86,400 |
| Concurrent agent executions | 1–3 | |
| Background workers | 1 worker process (all queues) | |
| Database | Single managed Postgres, 2 vCPU / 8 GB, 20 GB | |
| Event throughput | < 0.1/s | 10 × 150 / 86,400 |
| Browser capacity | 2 concurrent VMs (or gVisor containers) on one 8 vCPU host | |
| Storage | < 50 GB | |
| LLM requests | ≈ 840/day | 10 × 84 |
| LLM cost | ≈ $24/day ≈ $720/month | 10 × $2.40 |
| Infra cost | ≈ $400–800/month | 1 app VM, small Postgres, Redis, S3, 1 VM host, Temporal dev server or Cloud starter |

### Stage 2: Production (10,000 users → 5,000 DAU)

| Metric | Estimate | Calculation |
|---|---|---|
| API throughput | ≈ 9 rps avg, ≈ 35 rps peak | 5,000 × 150 / 86,400 = 8.7; ×4 |
| Open SSE streams (peak) | ≈ 1,000 | ~20% of DAU online at peak |
| LLM requests | ≈ 420k/day; ≈ 5/s avg, ≈ 20/s peak | 5,000 × 84 |
| LLM cost | ≈ $12k/day ≈ $360k/month | 5,000 × $2.40 |
| Concurrent agent tasks | ≈ 35 avg, ≈ 140 peak | 5,000 tasks × 600 s / 86,400 = 35; ×4 |
| Concurrent proactive checks | ≈ 10 peak | 12,500 checks/day × ~60 s / 86,400 × 4 (jitter flattens peak) |
| Background worker count | 8–12 worker pods (async; ~50 concurrent activities each), split across queues | peak ~200 concurrent activities incl. model streaming |
| Browser capacity | ≈ 8 avg, ≈ 35 peak VMs + 20% warm pool | 1,500 × 480 s / 86,400 = 8.3; ×4 |
| Sandbox capacity | ≈ 8 avg, ≈ 35 peak VMs | 2,000 × 360 s / 86,400 = 8.3; ×4 |
| VM hosts | 3 × (32 vCPU, 128 GB), 2:1 vCPU overcommit | 70 VMs × 2 vCPU / 2 = 70 vCPU; ×1.3 headroom |
| Event processing | ≈ 17/s avg, ≈ 70/s peak | 10,000 × 150 / 86,400 |
| Sync polling | ≈ 15/s | 12,500 active integrations / 900 s + 12,500 others / 3,600 s |
| Database | Primary 16 vCPU / 64 GB + 1 read replica; ≈ 3 M rows/day; ≈ 0.5–1 TB after a year | external_events 1.5 M/day dominates (30-day partitions ≈ 45 M rows) |
| Object storage | ≈ 5–8 TB in first year | screenshots 4.5 MB × 1,500/day × 30 d ≈ 200 GB; artifacts ≈ 2 GB/day; profiles ≈ 100 MB × 10k = 1 TB; sandbox snapshots (7 d) ≈ 0.7 TB |
| Infra cost (non-LLM) | ≈ $25k–40k/month | k8s nodes $8k, Postgres $3k, VM hosts $6k, Redis $1k, storage/egress $2k, Temporal $3–5k, observability $3k, security tooling $2k |

### Stage 3: Large scale (1,000,000 users → 500,000 DAU)

| Metric | Estimate | Calculation / note |
|---|---|---|
| API throughput | ≈ 870 rps avg, ≈ 3,500 rps peak | ×100 of Stage 2 |
| Open SSE streams (peak) | ≈ 100k | Dedicated stream gateway tier; Redis Cluster pub/sub or NATS |
| LLM requests | ≈ 42 M/day; ≈ 490/s avg, ≈ 2,000/s peak | Needs negotiated capacity and multi-region model endpoints |
| LLM cost (list) | ≈ $1.2 M/day ≈ $36 M/month | Commercial pricing, routing and batching change this materially |
| Concurrent agent tasks | ≈ 3,500 avg, ≈ 14,000 peak | |
| Background workers | ≈ 400–600 pods across queues and regions | |
| Browser VMs | ≈ 830 avg, ≈ 3,500 peak | ≈ 120–150 VM hosts per region set, plus sandboxes ≈ same |
| Event processing | ≈ 17k/s avg, ≈ 70k/s peak | Redpanda/Kafka required; partition by user ID |
| Database | Sharded Postgres (e.g. Citus, 32 workers) by `tenant_id`/`user_id`; external events moved to stream + short-TTL store | ≈ 300 M rows/day |
| Object storage | ≈ 0.5–1 PB/year | Aggressive lifecycle rules |
| Infra cost (non-LLM) | ≈ $1.5–3 M/month | Order-of-magnitude only |

### Scaling bottlenecks to plan for

1. **Model capacity and cost**: dominant at every stage.
2. **Webhook subscription renewals**: Graph (≤ 3 days) and Gmail (7 days) renewals at 2.5M integrations ≈ 10 renewals/s continuously.
3. **VM fleet**: bare-metal capacity planning and warm pools; noisy neighbors.
4. **SSE fan-out**: connection count, not throughput.
5. **Postgres write volume**: `task_events`, `external_events`, `usage_records` partitioning and eventual sharding.

## 4. Observability

### Metrics (Prometheus)

| Area | Metrics |
|---|---|
| API | `http_requests_total{route,code}`, latency histograms, open SSE streams, stream reconnects |
| Agent | tasks by status, task duration, model calls per task, tokens in/out/cached by model and origin, model latency (TTFT, total), model errors by type |
| Tools | calls by tool and outcome, latency, approvals requested/approved/denied, policy denials by rule, DLP blocks by tier |
| Proactive | checks run/skipped, triage label distribution, notifications sent/suppressed, brief delivery lateness |
| Connectors | sync lag per provider, webhook backlog, 429s, circuit state, auth failures |
| Execution | VMs running/warm, boot time, lease expiries, egress denies |
| Usage | users at limit, background pauses |
| Temporal | schedule-to-start latency per queue, workflow failures, activity retries |

### Traces

One trace per user action or workflow step: `POST /messages` → workflow signal → `call_model` activity → `execute_tool` → egress proxy → provider. Trace ID stored in `task_events` for each step, so a support engineer can open the trace from the task page.

### Structured logs

JSON logs with `request_id`, `trace_id`, `tenant_id` (hashed), `user_id` (hashed), `task_id`, `workflow_id`, `event`, `outcome`. **Never log** prompts, email bodies, tool arguments with content, or credentials. Content-level debugging uses the task event log under access control.

### SLOs

| SLO | Target | Measurement window |
|---|---|---|
| API availability (non-stream requests, 5xx excluded from success) | 99.9% | 30 days |
| Message accepted latency (POST → 202) | p99 < 500 ms | 30 days |
| First agent token after user message | p95 < 4 s | 30 days |
| Task completion (tasks reaching completed/cancelled/user-waiting, not failed by platform error) | 98% | 7 days |
| Background sync freshness (time from provider change to `external_events`) | 95% within 15 min | 7 days |
| Proactive check on time (start within 30 min of schedule) | 99% | 7 days |
| Morning brief delivered within 15 min of user's brief time | 99% | 30 days |
| Notification delivery (push accepted by APNs/FCM within 60 s of creation) | 99.5% | 30 days |
| Approval card visible on all devices after creation | p99 < 5 s | 30 days |

### Alerting

| Alert | Condition | Severity |
|---|---|---|
| API error budget burn | 2% budget in 1 h | Page |
| Interactive schedule-to-start latency | > 10 s for 5 min | Page |
| Model error rate | > 5% for 5 min | Page |
| Task platform-failure rate | > 3% over 1 h | Page |
| Sync lag | > 30 min for a provider | Ticket → page if > 2 h |
| VM warm pool empty | 5 min | Page |
| Unsigned approval execution attempt | any | Page (security) |
| Vault decrypt from unexpected caller | any | Page (security) |
| DLQ growth | > 100 items/h | Ticket |
