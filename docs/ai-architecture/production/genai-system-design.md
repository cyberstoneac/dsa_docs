# 🏛️ GenAI System Design

> The 10K concurrent users answer — request lifecycle, LLM routing, fallbacks, TTFT/TPOT SLAs, and caching.

!!! abstract "TL;DR"
    - **GenAI system design** is distributed systems with a probabilistic, slow, expensive dependency.
    - The **request lifecycle**: auth → rate limit → cache → guardrails → route → LLM → validate → respond.
    - **TTFT** (time to first token) and **TPOT** (time per output token) are the SLAs users feel.
    - **Multi-provider routing** and **fallbacks** are required — no single LLM provider is 100% available.
    - **Caching** at three layers: exact match, semantic, and prompt prefix.
    - The hard problems are **OS problems**: concurrency, state, policy, identity, recovery.
    - Your microservices instincts transfer directly — the LLM is just an unusual backend dependency.

## 🧠 Concept

### What makes GenAI system design different

Classic system design assumes: deterministic services, fast responses, predictable cost. GenAI breaks all three:

| Assumption | GenAI reality |
|-----------|---------------|
| Deterministic output | Probabilistic — same input may vary |
| Fast responses (ms) | Slow responses (seconds) |
| Predictable cost | Token-based, variable, can spike |
| Stateless compute | Context is state; caching is complex |
| Simple retries | Retries may duplicate cost or side effects |
| Single provider | Provider outages, rate limits, version drift |

**Interview framing**: GenAI system design is distributed systems with a slow, expensive, probabilistic dependency. The problems are familiar; the dependency is unusual.

### The "10K concurrent users" question

The classic GenAI system design interview prompt. There's no single correct answer; there's a structured approach.

**Step 1 — Clarify requirements**:
- Users: 10,000 concurrent, but what's the request rate? (RPS, not users, drives design)
- Query types: chat, RAG, agentic, batch?
- Latency: interactive (< 2s TTFT) or batch?
- Cost ceiling: per user, per month?
- Availability: 99.9% or 99.99%?
- Data sensitivity: multi-tenant? PII? Regulated?

**Step 2 — Estimate load**:
- Assume 10K concurrent users × 0.1 req/s each = 1,000 RPS
- If 10% require LLM calls (rest are cached/simple), that's 100 LLM RPS
- At 1,500 tokens input + 500 tokens output, that's 200K tokens/s
- Multiply by cost per token → monthly cost estimate

**Step 3 — Design the request lifecycle** (below)

**Step 4 — Identify bottlenecks**:
- LLM provider rate limits (usually the binding constraint)
- Vector DB query throughput
- Token budget per request
- Cache hit rate
- Concurrency per instance (blocked threads vs. async)

**Step 5 — Address failure modes**:
- Provider outage → fallback
- Rate limit → queue + backpressure
- Slow response → streaming + timeout
- Bad output → guardrails + retry
- Cost spike → caps + alerts

**Interview framing**: the "10K users" prompt tests whether you can translate a user number into RPS, tokens per second, cost, and provider capacity — then design the system around those numbers.

### The request lifecycle

Every GenAI request goes through the same stages:

```
Client
  │
  ▼
┌──────────────┐
│ Auth         │  identity, tenant, scopes
└──────┬───────┘
       ▼
┌──────────────┐
│ Rate limit   │  per user, per tenant, per endpoint
└──────┬───────┘
       ▼
┌──────────────┐
│ Cache lookup │  exact → semantic → prefix
└──────┬───────┘
       ▼
┌──────────────┐
│ Input        │  PII redaction, injection detection
│ guardrails   │
└──────┬───────┘
       ▼
┌──────────────┐
│ Route        │  choose model, provider, region
└──────┬───────┘
       ▼
┌──────────────┐
│ LLM call     │  streaming, timeout, circuit-breaker
└──────┬───────┘
       ▼
┌──────────────┐
│ Output       │  citation check, toxicity, format
│ guardrails   │
└──────┬───────┘
       ▼
┌──────────────┐
│ Post-process │  format, sign, cache, log
└──────┬───────┘
       ▼
Client
```

**Every stage has a purpose**. Skipping one is how production incidents happen.

**Interview point**: describe the lifecycle as a sequence of stages, each with an SLO and a failure mode. It signals you've run GenAI in production, not just built demos.

### Latency: TTFT and TPOT

Two metrics describe user-perceived latency:

| Metric | Definition | What it measures |
|--------|-----------|------------------|
| **TTFT** | Time to first token | Perceived responsiveness |
| **TPOT** | Time per output token | Generation speed |
| **Total** | TTFT + (TPOT × output_tokens) | Full response time |

**Typical targets**:
- Interactive chat: TTFT < 500ms, TPOT < 50ms
- RAG Q&A: TTFT < 1s, TPOT < 50ms
- Batch: TTFT irrelevant, total throughput matters

**What drives TTFT**:
- Retrieval latency (vector search + re-rank)
- Prompt assembly time
- Provider queue time
- Model "warm-up" for cold starts
- Network round trips

**What drives TPOT**:
- Model size and provider throughput
- Output length
- Streaming vs. non-streaming

**Interview framing**: TTFT is what users *feel* at the start. TPOT is what they feel *during*. Both matter, and they have different optimizations.

**Optimization**: always stream. Even if the model is slow, streaming the first token quickly makes the experience feel responsive.

### Model routing

Not every request needs the same model. **Routing** picks the right model per request.

**Routing dimensions**:

| Dimension | Values | When |
|-----------|--------|------|
| **Complexity** | Simple, medium, complex | Route simple queries to cheap models |
| **Cost** | Cheap, balanced, premium | Budget-aware routing |
| **Latency** | Fast, standard, thorough | Interactive vs. batch |
| **Capability** | Text, vision, code, long-context | Per-modality routing |
| **Tenant** | Free, standard, enterprise | SLA-based routing |
| **Region** | US, EU, APAC | Data residency |

**Routing strategies**:

1. **Static rules** — classify by query, route by rule
2. **Classifier-based** — small model classifies, routes
3. **Cascading** — try cheap model, escalate on low confidence
4. **Ensemble** — run multiple, pick best
5. **Learned** — trained router based on historical performance

**Interview point**: cascading — cheap model first, escalate if confidence is low — is the most cost-efficient routing pattern. Say it explicitly.

### Fallbacks

No LLM provider is 100% available. **Fallbacks** keep the system working when a provider fails.

| Fallback level | What happens |
|---------------|-------------|
| **Retry same provider** | Transient failure; exponential backoff |
| **Retry same model, different region** | Regional outage |
| **Different model, same provider** | Model-specific outage |
| **Different provider, same model family** | Provider outage |
| **Cached response** | Return last known good |
| **Graceful degradation** | Simpler model, or "try again later" |

**Fallback design requirements**:
- **Provider abstraction** — application code doesn't know which provider
- **Health checks** — detect degradation before failure
- **Circuit breakers** — stop sending traffic to a failing provider
- **Warm standby** — second provider tested, not just configured
- **Quality fallback** — acceptable quality at lower cost/speed

**Interview framing**: fallbacks are not optional. The question isn't *if* a provider fails, but *when*, and whether your system degrades gracefully or fails hard.

### Caching: three layers

Caching is the highest-ROI optimization in GenAI. Three layers:

**Layer 1 — Exact match cache**

Same input → same output. Simple key-value (Redis).

- **Hit rate**: depends on workload; 10–40% for repeat queries
- **Use**: FAQ-style, popular queries
- **Risk**: staleness; TTL required

**Layer 2 — Semantic cache**

Similar meaning → same cached answer. Embed the query, search a cache of past queries.

- **Hit rate**: 20–50% for conversational workloads
- **Threshold**: tune on golden set; too loose returns wrong answers
- **Use**: chat assistants, RAG Q&A
- **Risk**: returns an answer for a *similar* but not *identical* question

**Layer 3 — Prompt prefix cache**

Provider-side caching of the prompt prefix (system prompt + tool definitions + retrieved context).

- **Hit rate**: high for repeated system prompts
- **Use**: agents, long system prompts
- **Risk**: provider-specific; not all providers support it

**Interview point**: name all three layers. Most candidates name only exact-match cache. The semantic cache and prefix cache are where the real savings are.

**Cost math**: if semantic caching cuts LLM calls by 30%, that's 30% off the largest cost line. It's the first optimization to build.

### Backpressure and rate limiting

When the system is overloaded, it must shed load, not collapse.

| Mechanism | Purpose |
|-----------|---------|
| **Per-user rate limit** | Fairness |
| **Per-tenant rate limit** | SLA enforcement |
| **Per-endpoint limit** | Protect expensive paths |
| **Queue with priority** | Handle burst; prioritize paid tiers |
| **Circuit breaker** | Stop hitting failing dependencies |
| **Bulkhead** | Isolate failures across tenants |
| **Timeout** | Bound total wait time |
| **Load shedding** | Reject when queue is full |

**Interview framing**: backpressure protects the system. It's better to reject 5% of requests than to fail 100%.

### Multi-provider architecture

Production systems use multiple providers:

```
                    ┌──────────────┐
                    │   Router     │
                    └──────┬───────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
   ┌─────────┐       ┌─────────┐       ┌─────────┐
   │Provider │       │Provider │       │Provider │
   │   A     │       │   B     │       │   C     │
   └─────────┘       └─────────┘       └─────────┘
        │                  │                  │
        └──────────────────┴──────────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │  Fallback    │
                    │  Cache       │
                    └──────────────┘
```

**Design requirements**:

| Requirement | Why |
|-------------|-----|
| **Provider abstraction** | Swap without changing app code |
| **Uniform interface** | Same request/response shape |
| **Token accounting** | Cost visibility per provider |
| **Rate limit tracking** | Per-provider limits |
| **Health monitoring** | Detect degradation early |
| **Cost comparison** | Route by price when quality allows |
| **Data residency** | Region-aware routing |
| **Model versioning** | Provider model updates are opaque |

**Interview point**: "I abstract the provider behind a uniform interface, monitor per-provider health and rate limits, and route based on quality, cost, latency, and region. Fallbacks are pre-configured and tested — not just documented."

### Cold start and capacity

**Cold start** = the first request to a new instance, which is slower because the model must load.

| Scenario | Cold start cost |
|----------|-----------------|
| API-based (OpenAI, Anthropic) | No cold start; provider manages |
| Self-hosted small models | Seconds |
| Self-hosted large models | Minutes |
| GPU warm pool | Reduced but still present |

**Mitigations**:
- **Keep-warm requests** — periodic pings
- **Warm pools** — pre-provisioned instances
- **Smaller models** — faster to load
- **Managed APIs** — no cold start

**Interview framing**: if self-hosting, cold start is a real capacity concern. Keep-warm and warm pools are the standard mitigations.

### Observability

What to instrument:

| Signal | Purpose |
|--------|---------|
| **TTFT, TPOT** | User-perceived latency |
| **Request rate** | Load |
| **Token usage** | Cost |
| **Cache hit rate** | Efficiency |
| **Error rate** | Health |
| **Provider latency** | Which provider is slow |
| **Fallback rate** | Provider reliability |
| **Guardrail trigger rate** | Safety |
| **Cost per request** | Unit economics |
| **Cost per tenant** | Billing, abuse detection |

**Interview point**: token usage and cost per request are the metrics unique to GenAI. They must be tracked per request, per tenant, per model.

### Failure modes

| Failure | Impact | Mitigation |
|---------|--------|-----------|
| **Provider outage** | Requests fail | Fallback provider |
| **Rate limit hit** | 429s | Queue, backpressure, alternate provider |
| **Model version change** | Quality shifts | Pin versions; golden set regression tests |
| **Cost spike** | Bill surprise | Caps, alerts, per-tenant limits |
| **Runaway agent** | Infinite loops | Iteration caps, timeouts |
| **Cache poisoning** | Wrong answers | Tenant-scoped cache; validation |
| **Prompt injection** | Data leak, action abuse | Input guardrails; tool allow-lists |
| **PII leak** | Compliance violation | Redaction; output classifiers |
| **Cold start** | Slow first request | Warm pools |
| **Retry storm** | Cascade failure | Circuit breakers, backoff |

### The production topology

```
                       ┌─────────────────┐
                       │  Load Balancer  │
                       └────────┬────────┘
                                │
                       ┌────────▼────────┐
                       │  API Gateway    │
                       │  (auth, rate    │
                       │   limit, WAF)   │
                       └────────┬────────┘
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                 ▼
        ┌──────────┐      ┌──────────┐      ┌──────────┐
        │  Chat    │      │  RAG     │      │  Agent   │
        │  Service │      │  Service │      │  Service │
        └────┬─────┘      └────┬─────┘      └────┬─────┘
             │                 │                 │
             └────────┬────────┴────────┬────────┘
                      ▼                 ▼
              ┌──────────────┐  ┌──────────────┐
              │  Model       │  │  Vector      │
              │  Router      │  │  Store       │
              └──────┬───────┘  └──────────────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   ┌─────────┐ ┌─────────┐ ┌─────────┐
   │Provider │ │Provider │ │ Self-   │
   │   A     │ │   B     │ │ hosted  │
   └─────────┘ └─────────┘ └─────────┘

Supporting:
  - Redis (cache, episodic memory, checkpoints)
  - Postgres (durable state, audit)
  - Kafka (event log, telemetry)
  - Observability stack (metrics, logs, traces)
  - Guardrails service (input/output classifiers)
```

**Interview point**: the topology is a standard microservices topology with a model router as a new dependency. Everything else — load balancer, gateway, services, cache, DB, message bus, observability — is what you already know.

## 📐 Diagram

```d2
direction: down

client: Client
lb: Load Balancer
gw: API Gateway\nauth, rate limit, WAF

chat: Chat Service
rag: RAG Service
agent: Agent Service

router: Model Router
cache: Cache\n(exact, semantic, prefix)
guard: Guardrails\n(input/output)
vec: Vector Store
state: State Store\n(Redis, Postgres)
log: Event Log\n(Kafka)

p1: Provider A
p2: Provider B
ps: Self-hosted

client -> lb -> gw
gw -> chat
gw -> rag
gw -> agent
chat -> router
rag -> router
rag -> vec
agent -> router
agent -> state
router -> cache
router -> guard
router -> p1
router -> p2
router -> ps
p1 -> log
p2 -> log
ps -> log
```

## 🎯 Interview Answer

**If asked: "Design a GenAI system for 10,000 concurrent users."**

**Say:** First I'd clarify RPS, not users — 10,000 concurrent users at 0.1 requests per second each is 1,000 RPS. If 10% need LLM calls, that's 100 LLM RPS. At 1,500 input plus 500 output tokens, that's 200,000 tokens per second, which I'd cost against provider pricing. Then I'd design the request lifecycle: auth, rate limit, cache lookup across exact, semantic, and prefix caches, input guardrails, model routing, the LLM call with streaming and a circuit breaker, output guardrails, and post-processing. I'd design multi-provider routing with fallbacks, backpressure, and observability — TTFT, TPOT, token usage, cost per request, cache hit rate. The bottlenecks are usually provider rate limits and cost, not compute.

**If asked: "How do you handle LLM provider outages?"**

**Say:** Multi-provider architecture with fallbacks. I abstract the provider behind a uniform interface, so application code doesn't know which provider is serving. I monitor per-provider health and rate limits, route based on quality, cost, latency, and region, and pre-configure fallback providers. Circuit breakers stop sending traffic to a failing provider. If all providers fail, I fall back to cached responses or graceful degradation — a simpler model or a "try again later" message. Fallbacks are tested, not just documented.

**If asked: "How do you reduce GenAI costs?"**

**Say:** Three layers of caching first. Exact-match cache for repeat queries. Semantic cache for similar-meaning queries — typically 20–50% hit rate on conversational workloads. And prompt prefix caching for repeated system prompts and tool definitions. Then model routing — cascading is the most efficient, where a cheap model handles simple queries and escalates to a premium model on low confidence. Then token budget management — trim context, cap output. And observability — track cost per request, per tenant, per model, so you can see where the money goes.

**If asked: "What are TTFT and TPOT?"**

**Say:** Time to first token and time per output token. TTFT is what users feel at the start — it's retrieval, prompt assembly, provider queue time, and network. TPOT is generation speed — it depends on model size, provider throughput, and output length. Total latency is TTFT plus TPOT times output tokens. Interactive chat wants TTFT under 500ms and TPOT under 50ms. The key optimization is streaming — even if the model is slow, streaming the first token quickly makes the experience feel responsive.

**If asked: "How do you handle rate limits and backpressure?"**

**Say:** Multiple layers. Per-user and per-tenant rate limits for fairness and SLA enforcement. Per-endpoint limits to protect expensive paths. A queue with priority so paid tiers get served first. Circuit breakers to stop hitting failing dependencies. Bulkheads to isolate failures across tenants. Timeouts to bound total wait. And load shedding — reject when the queue is full. It's better to reject 5% of requests than to fail 100%.

**If asked: "What's the biggest difference from classic system design?"**

**Say:** The dependency is slow, expensive, and probabilistic. Classic services respond in milliseconds with deterministic output at predictable cost. An LLM responds in seconds, may vary on the same input, and costs per token. So you need caching at three layers, model routing and fallbacks, streaming for perceived latency, and cost observability. But the architecture — load balancer, gateway, services, cache, DB, message bus, observability — is a standard microservices topology. The hard problems are still concurrency, state, policy, identity, and recovery.

**If asked: "How do you handle model version changes?"**

**Say:** Pin model versions where the provider allows. Run a golden set regression test on every version change, measuring quality, latency, and cost. Compare against the previous version before promoting. If quality degrades, keep the old version or adjust prompts. Version changes are opaque from the provider's side — you find out by measuring, not by reading release notes.

## 🪤 Interview Traps

- **"Design for 10,000 users."** Users aren't the metric. RPS and tokens per second are.
- **"One provider is fine."** No — provider outages are a matter of when. Multi-provider fallback is required.
- **"Cache is just exact match."** No — three layers: exact, semantic, prefix.
- **"Streaming is a nice-to-have."** No — it's the primary TTFT optimization.
- **"Cost is someone else's problem."** No — cost per request is a first-class observability metric.
- **"Retries always work."** No — retries without circuit breakers cause retry storms.
- **"Model version changes are safe."** No — they can silently degrade quality. Golden set regression tests required.
- **"Semantic cache is free accuracy."** No — a too-loose threshold returns wrong answers. Tune on a golden set.
- **"Guardrails are a filter after generation."** No — input guardrails run before, output guardrails after.
- **"Cold start isn't real."** For self-hosted models, it is. Warm pools and keep-warm requests.

## 🔑 Key Interview Tips

- Convert **users to RPS to tokens per second** in the first two minutes. It's the translation that shows system thinking.
- Describe the **request lifecycle** as a sequence of stages, each with an SLO and failure mode. It signals production experience.
- Name **TTFT and TPOT** and say **"always stream"** for perceived latency. It's the correct SLA framing.
- Bring up **three caching layers** — exact, semantic, prefix. Most candidates name only one.
- Say **"cascading is the most cost-efficient routing pattern"** — cheap model first, escalate on low confidence.
- For fallbacks, say **"tested, not just documented."** It's the operational distinction that matters.
- Mention **cost per request, per tenant, per model** as an observability metric. It signals unit economics awareness.
- Use the phrase **"better to reject 5% than fail 100%"** for backpressure. It's memorable and correct.
- Frame the architecture as **standard microservices + a model router**. It reassures the interviewer that you're not inventing new patterns.
- Close with **"the hard problems are OS problems"** — concurrency, state, policy, identity, recovery.

## ⚠️ Common Pitfalls

- **Sizing for users, not RPS.** Users don't drive load; requests per second do.
- **Single provider.** Provider outages are inevitable.
- **No fallback.** Failure cascades to users.
- **No caching.** Cost and latency both suffer.
- **No streaming.** Perceived latency is worse than necessary.
- **No circuit breaker.** Retry storms amplify outages.
- **No cost tracking.** Spend spikes are invisible until the bill.
- **No guardrails.** Prompt injection, PII leaks, unsafe outputs.
- **No golden set.** Model version changes silently degrade quality.
- **No warm pool.** Self-hosted cold starts hurt first-request latency.
- **No per-tenant cost tracking.** Can't bill accurately or detect abuse.
- **No backpressure.** Overload collapses the system instead of shedding load.
- **No semantic cache tuning.** Wrong answers served from cache.
- **No observability for TTFT/TPOT.** Can't optimize what you don't measure.
- **Skipping the clarification step.** Designing for the wrong load profile.
