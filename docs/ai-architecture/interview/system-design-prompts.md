# 🏛️ System Design Prompts

> Full AI system design questions with structured answers for senior interviews.

!!! abstract "How to use this page"
    - Each prompt follows the same structure: **clarify → estimate → design → bottlenecks → failure modes → trade-offs**.
    - Read the model answer aloud — it's written to be spoken in 25–40 minutes.
    - The prompts mirror what senior AI architect loops actually ask.
    - Practice drawing the topology on a whiteboard before you speak.

## 🧭 The Universal Framework

Every AI system design prompt follows the same arc. Memorize this.

```
1. Clarify (5 min)
   - Users, RPS, latency SLA, cost ceiling, availability, sensitivity
2. Estimate (5 min)
   - RPS → LLM RPS → tokens/s → cost/month → provider capacity
3. Design (15 min)
   - Request lifecycle, data flow, storage, routing, caching
4. Bottlenecks (5 min)
   - Provider rate limits, cost, retrieval throughput, concurrency
5. Failure modes (5 min)
   - Provider outage, rate limit, drift, injection, cost spike
6. Trade-offs (5 min)
   - What you optimized for, what you gave up, what you'd change at 10×
```

**The one-line framing for any prompt**: "I'd clarify RPS and cost ceiling first, then design a standard microservices topology with a model router, three cache layers, and multi-provider fallback — the hard problems are OS problems: concurrency, state, policy, identity, recovery."

## 🎯 Prompt 1 — Design a Customer Support Copilot

**The ask**: An enterprise wants an AI assistant that answers customer support questions for 50,000 users, grounded in internal docs and ticket history.

### Clarify

| Question | Assumption |
|----------|-----------|
| RPS | 50K users × 0.05 req/s = 2,500 RPS peak |
| LLM RPS | 30% need LLM = 750 RPS |
| Latency SLA | TTFT < 1s, total < 5s |
| Cost ceiling | $0.05/request average |
| Availability | 99.9% |
| Sensitivity | PII, multi-tenant |

### Estimate

- 750 LLM RPS × 2,000 input tokens = 1.5M input tokens/s
- 750 LLM RPS × 400 output tokens = 300K output tokens/s
- At balanced-tier pricing, monthly cost is significant — caching is not optional

### Design

```
Client → API Gateway (auth, rate limit)
       → Chat Service
           → Exact cache → Semantic cache → Prefix cache
           → Input guardrails (PII, injection)
           → Retrieval Service (hybrid + re-rank, tenant-filtered)
           → Model Router (cascade: fast → balanced → frontier)
           → LLM call (streaming, circuit-breaker)
           → Output guardrails (citation, PII, toxicity)
           → Response
Supporting: Redis (cache, memory), pgvector (embeddings),
            Postgres (tickets, audit), Kafka (telemetry)
```

### Bottlenecks

- **Provider rate limits** — usually the binding constraint. Mitigate with multi-provider + queue.
- **Retrieval throughput** — hybrid + re-rank at 750 RPS needs horizontal scale.
- **Cost** — semantic cache hit rate is the biggest lever.
- **TTFT** — re-ranking latency must be bounded.

### Failure modes

| Failure | Mitigation |
|---------|-----------|
| Provider outage | Multi-provider fallback |
| Rate limit hit | Queue + backpressure |
| Stale answers | Freshness metadata, re-index |
| Wrong answers | Retrieval eval, faithfulness check |
| Tenant leak | Filter at vector store |
| Injection via ticket | Privilege separation, tool allow-list |

### Trade-offs

- **Optimized for**: quality and cost, via cascading and semantic caching.
- **Gave up**: some latency — re-ranking adds 50–200ms.
- **At 10×**: dedicated vector DB, self-hosted small model for classification, regional deployments.

## 🎯 Prompt 2 — Design a Document Q&A System for 1M Documents

**The ask**: A legal firm wants to ask questions across 1M contracts, with citations and tenant isolation.

### Clarify

| Question | Assumption |
|----------|-----------|
| Corpus | 1M documents, ~500K tokens each |
| Users | 500 lawyers, low concurrency |
| Latency SLA | TTFT < 2s, total < 10s |
| Accuracy | Citation required; wrong answers costly |
| Sensitivity | Highly confidential, per-matter isolation |

### Estimate

- 1M docs × 500K tokens = 500B tokens to embed
- At 500 chunks/doc × 1M = 500M vectors
- Storage: ~3TB for embeddings at 1,536 dims (float32)
- Ingestion: weeks, batch-processed

### Design

```
Ingestion (offline):
  Documents → Parse (clause-aware for legal)
            → Chunk (parent-child: 1,500-token parent, 300-token child)
            → Embed (batch, one model)
            → Store (pgvector or dedicated, HNSW)
            → Metadata (matter_id, date, type, parties)

Query (online):
  Query → Rewrite → Hybrid retrieval (dense + sparse)
        → Matter filter (tenant isolation at query)
        → Cross-encoder re-rank
        → Top-5 parent chunks
        → Generation with citation enforcement
        → Citation validation (does cited chunk support claim?)
```

### Bottlenecks

- **Ingestion throughput** — weeks of compute; batch and parallelize.
- **Re-ranking at scale** — 1M docs is fine; the filter narrows to ~100K per matter.
- **Storage cost** — quantize embeddings; archive cold matters.

### Failure modes

| Failure | Mitigation |
|---------|-----------|
| Cross-matter leak | Filter at vector store by matter_id |
| Hallucinated citation | Validate citations post-generation |
| Missed clause | Hybrid retrieval + parent-child |
| Stale contract | Re-index on amendment |
| PII in output | Output classifier |

### Trade-offs

- **Optimized for**: accuracy and citation integrity.
- **Gave up**: latency — re-ranking + citation validation add seconds.
- **At 10×**: dedicated vector DB (Qdrant, Weaviate), quantization, tiered storage.

## 🎯 Prompt 3 — Design a Multi-Tenant GenAI Platform

**The ask**: A SaaS company wants to offer GenAI features to 1,000 tenants with per-tenant SLAs and cost isolation.

### Clarify

| Question | Assumption |
|----------|-----------|
| Tenants | 1,000, ranging from free to enterprise |
| SLA | Free: best-effort; Enterprise: 99.99% |
| Cost | Must be attributable per tenant |
| Isolation | Data isolation required; noise isolation preferred |
| Features | Chat, RAG, agents |

### Estimate

- Total RPS dominated by free tier; cost dominated by enterprise
- Per-tenant token budgets needed to prevent abuse
- Cost per request must be tracked per tenant for billing

### Design

```
Platform layers:
  Tenant Registry (plans, quotas, SLAs)
  Auth & Identity (tenant-scoped tokens)
  Rate Limiter (per-tenant, per-plan)
  Cost Tracker (per-tenant, per-model, per-request)
  Model Router (plan-aware: free → fast, enterprise → frontier)
  Cache (tenant-scoped keys, no cross-tenant hits)
  Guardrails (per-tenant policy)
  Audit Log (immutable, per-tenant)

Storage:
  Vector store: metadata filter on tenant_id
  State: tenant-scoped Redis namespaces
  Audit: tenant-partitioned Kafka topics
```

### Bottlenecks

- **Noisy neighbor** — one tenant's spike affects others. Mitigate with bulkheads + per-tenant quotas.
- **Cost attribution** — must track tokens per request, per tenant, per model.
- **Cache poisoning** — cache keys must include tenant_id.

### Failure modes

| Failure | Mitigation |
|---------|-----------|
| Cross-tenant data leak | Filter at query time, not after |
| Noisy neighbor | Bulkheads, per-tenant quotas |
| Cost blowout by one tenant | Per-tenant caps, alerts |
| SLA violation for enterprise | Priority queue, dedicated capacity |
| Cache poisoning | Tenant-scoped keys |
| Abuse | Rate limits, anomaly detection |

### Trade-offs

- **Optimized for**: isolation and cost attribution.
- **Gave up**: some efficiency — dedicated capacity for enterprise is idle for free tier.
- **At 10×**: separate deployments for the largest tenants, dedicated vector DBs per tier.

## 🎯 Prompt 4 — Design a Code Review Agent

**The ask**: A dev team wants an AI agent that reviews pull requests, comments inline, and flags security issues.

### Clarify

| Question | Assumption |
|----------|-----------|
| Volume | 500 PRs/day, ~10 files each |
| Latency | Review within 10 minutes (async) |
| Accuracy | False positives erode trust; precision > recall |
| Permissions | Read code, comment on PRs, no write access |
| Sensitivity | Source code is IP |

### Estimate

- 500 PRs × 10 files × 2,000 tokens = 10M tokens/day
- At balanced-tier pricing, ~$150/day
- Peak load during work hours

### Design

```
PR opened → Webhook → Queue
          → Agent Service
              → Fetch diff (read-only token)
              → Retrieve context (past reviews, style guide, similar fixes)
              → Plan: which files to review, in what order
              → For each file: EXECUTE (LLM review) → VERIFY (schema, severity)
              → Tool: post comments (approval gate for security findings)
              → Audit log
```

### Bottlenecks

- **Tool permissions** — code agent needs read access but not write. Scope tightly.
- **Cost per PR** — cascading: fast model for style, balanced for logic, frontier for security.
- **False positives** — a review that cries wolf gets ignored. Precision matters more than recall.

### Failure modes

| Failure | Mitigation |
|---------|-----------|
| Malicious PR content | Indirect injection defense; PR text is untrusted |
| Excessive permissions | Read-only token; comment-only write |
| False positives | Golden set of known-good PRs |
| Missed security issue | Frontier model for security pass |
| Cost spike | Per-PR budget cap |

### Trade-offs

- **Optimized for**: precision and security.
- **Gave up**: recall — some issues missed to keep trust.
- **At 10×**: fine-tuned small model for style, self-hosted frontier for security.

## 🎯 Prompt 5 — Design an Agentic Workflow for Invoice Processing

**The ask**: Automate invoice intake — extract, validate, route for approval, post to ERP.

### Clarify

| Question | Assumption |
|----------|-----------|
| Volume | 10,000 invoices/day |
| Latency | Batch, hours acceptable |
| Accuracy | Financial — errors are costly |
| Integration | ERP write access |
| Compliance | Audit trail required |

### Estimate

- 10K invoices × 3,000 tokens = 30M tokens/day
- Batch API pricing → 50% discount
- Peak: month-end spikes 3×

### Design

```
Invoice → OCR/Parse → Extract (LLM) → Validate (schema, vendor, PO)
        → Route by confidence:
             High → Auto-approve → Post to ERP
             Medium → Human review → Post
             Low → Reject or escalate
        → Audit every step
```

**State machine**:
```
RECEIVED → EXTRACTING → VALIDATING → ROUTING
                                      ├→ AUTO_APPROVE → POSTING → DONE
                                      ├→ HUMAN_REVIEW → POSTING → DONE
                                      └→ REJECTED
```

### Bottlenecks

- **ERP write throughput** — batch posting, idempotency keys.
- **Human review queue** — volume depends on extraction quality.
- **Month-end spikes** — queue-based, not synchronous.

### Failure modes

| Failure | Mitigation |
|---------|-----------|
| Duplicate posting | Idempotency key |
| Wrong vendor | Validation against master data |
| Extraction error | Confidence threshold → human review |
| ERP outage | Queue, retry, circuit breaker |
| Audit gap | Event log, non-repudiable |

### Trade-offs

- **Optimized for**: accuracy and auditability.
- **Gave up**: latency — human review adds hours.
- **At 10×**: fine-tuned extraction model, dedicated OCR pipeline.

## 🎯 Prompt 6 — Design a RAG System for Real-Time Support

**The ask**: Real-time chat support grounded in a corpus that changes daily.

### Clarify

| Question | Assumption |
|----------|-----------|
| Corpus | 50K docs, updated daily |
| Volume | 5,000 chats/day, ~10 turns each |
| Latency | TTFT < 1s |
| Freshness | Docs older than 24h may be stale |
| Tenants | Single tenant |

### Estimate

- 50K chats × 10 turns × 2,000 tokens = 1B tokens/day if all turns hit LLM
- With caching (semantic + memory), reduce to ~300M
- Re-indexing 50K docs daily is feasible

### Design

```
Ingestion (daily):
  Changed docs → Chunk → Embed → Upsert with timestamp

Query:
  Turn → Memory advisor (history)
       → Semantic cache (exact + semantic)
       → Hybrid retrieval (freshness filter: 24h)
       → Re-rank
       → Generation with citation
       → Response
```

### Bottlenecks

- **Re-indexing** — incremental, not full rebuild.
- **Cache invalidation** — semantic cache must be invalidated when source docs change.
- **Freshness** — metadata filter on `updated_at`.

### Failure modes

| Failure | Mitigation |
|---------|-----------|
| Stale cache | TTL + invalidation on doc update |
| Stale retrieval | Freshness metadata filter |
| Missing doc | Fallback to "let me escalate" |
| Repeated questions | Semantic cache |
| Long conversations | Memory window + summarization |

### Trade-offs

- **Optimized for**: freshness and cache hit rate.
- **Gave up**: cache durability — aggressive TTL.
- **At 10×**: streaming ingestion, event-driven re-indexing.

## 🎯 Prompt 7 — Design an AI Gateway

**The ask**: A central service that all internal teams call for LLM access, with policy, cost, and observability.

### Clarify

| Question | Assumption |
|----------|-----------|
| Consumers | 50 internal teams |
| Volume | 10M requests/day |
| Controls | Per-team quotas, model allow-lists, audit |
| Providers | 3 providers, 10 models |
| SLA | 99.95% |

### Estimate

- 10M req/day = 115 RPS average, 500 RPS peak
- Cost attribution per team requires per-request tracking
- Log volume: 10M × 1KB = 10GB/day

### Design

```
Client → AI Gateway
           → Auth (team identity, scopes)
           → Rate limit (per-team, per-model)
           → Policy (allow-list, PII, injection)
           → Router (provider, model, region)
           → Cache (exact, semantic, prefix)
           → Provider abstraction
           → Output validation
           → Cost tracking → Billing
           → Audit log → SIEM
```

### Bottlenecks

- **Gateway is a single point** — must be horizontally scaled, stateless.
- **Policy evaluation latency** — cache policy decisions per team.
- **Log volume** — sample, aggregate, archive.

### Failure modes

| Failure | Mitigation |
|---------|-----------|
| Gateway down | Multi-region, health checks |
| Provider outage | Fallback routing |
| Quota exhaustion | Queue, degrade, alert |
| Policy bypass | Centralize enforcement |
| Cost tracking gap | Async, idempotent |

### Trade-offs

- **Optimized for**: control and observability.
- **Gave up**: some latency — policy adds ~10ms.
- **At 10×**: regional gateways, edge caching, dedicated capacity per large team.

## 🎯 Prompt 8 — Design Evaluation Infrastructure

**The ask**: A platform team needs to evaluate every prompt, model, and retrieval change before deploy.

### Clarify

| Question | Assumption |
|----------|-----------|
| Teams | 20 product teams |
| Golden sets | 50–500 examples per task |
| Cadence | On every PR, nightly, weekly |
| Metrics | Retrieval + generation |
| Cost | Eval cost must be bounded |

### Design

```
PR opened → CI pipeline
              → Run golden set (offline eval)
                  → Retrieval metrics (recall, MRR, nDCG)
                  → Generation metrics (faithfulness, relevance)
                  → LLM-as-judge (different model)
                  → Compare to baseline
              → Pass/fail gate
              → Report

Nightly:
  Full golden set run + drift detection

Weekly:
  Human calibration sample
  Golden set refresh from production failures
```

### Bottlenecks

- **Cost** — LLM-as-judge is expensive; sample and batch.
- **Flakiness** — judge variance; use pairwise comparisons.
- **Golden set drift** — refresh from production.

### Failure modes

| Failure | Mitigation |
|---------|-----------|
| Judge bias | Different model, rubrics, calibration |
| Golden set staleness | Weekly refresh |
| Silent regression | Baseline comparison |
| Eval cost spike | Sampling, batch, caching |
| No human signal | Weekly calibration |

### Trade-offs

- **Optimized for**: catching regressions before deploy.
- **Gave up**: some speed — CI takes 10 minutes.
- **At 10×**: parallelized eval, cached judge results, per-team golden sets.

## 🔑 Cross-Cutting Patterns

Every answer above uses the same building blocks. Name them explicitly.

| Pattern | Where it appears |
|---------|-----------------|
| **Three cache layers** | Every prompt |
| **Cascading model routing** | Every prompt |
| **Multi-provider fallback** | Every prompt |
| **Tenant filter at query time** | Multi-tenant prompts |
| **Golden set evaluation** | Every prompt |
| **Verification gates** | Agentic prompts |
| **Idempotency keys** | Any side-effecting prompt |
| **Event log / audit** | Financial, compliance prompts |
| **Checkpointing** | Long-running prompts |
| **Cost per request, per tenant, per model** | Every prompt |
| **TTFT/TPOT** | Every interactive prompt |
| **Guardrails input + output** | Every prompt |

## 🎤 Delivery Tips

- **Clarify before designing.** State your assumptions out loud. "I'll assume 2,500 RPS peak; correct me if that's off."
- **Estimate in tokens.** Users → RPS → LLM RPS → tokens/s → cost/month. It signals operational awareness.
- **Draw the topology.** Whiteboard beats prose.
- **Name the bottleneck.** Every design has one binding constraint. Say what it is and how you'd address it.
- **Close with trade-offs.** "I optimized for X, gave up Y, and at 10× I'd change Z."
- **Say "the hard problems are OS problems."** Concurrency, state, policy, identity, recovery. It lands with backend interviewers.
- **Don't skip failure modes.** Interviewers test whether you design for the happy path only.
- **Use the same framing across prompts.** Consistency signals seniority.

## ⚠️ Common Mistakes

- **Designing before clarifying.** Wrong RPS, wrong architecture.
- **Skipping the estimate.** Users isn't a metric; RPS is.
- **No caching.** Missing the highest-ROI optimization.
- **Single provider.** Outage = total failure.
- **No cost tracking.** Can't optimize what you can't see.
- **No evaluation.** Guessing at quality.
- **No failure modes.** Happy-path design.
- **No trade-offs stated.** No judgment shown.
- **Tenant filter after retrieval.** Data leak.
- **No idempotency.** Duplicate side effects.
- **No streaming.** Worse perceived latency.
- **No TTFT/TPOT.** Can't reason about user experience.
- **No audit trail.** Can't answer "why did the AI do that?"
- **No caps.** Loops and cost spiral.
- **Framework-first.** Naming LangGraph before knowing why you need a graph.