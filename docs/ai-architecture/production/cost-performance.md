# 💰 Cost & Performance Optimization

> Semantic caching, token budgets, batch vs streaming, and when self-hosting beats API.

!!! abstract "TL;DR"
    - **Cost is a first-class architectural concern**, not an afterthought. Token spend compounds silently.
    - **Caching is the highest-ROI optimization.** Three layers: exact match, semantic, prompt prefix.
    - **Semantic caching** typically cuts LLM calls by **20–50%** on conversational workloads.
    - **Token budgets** bound input, output, and total cost per request, per tenant, per session.
    - **Batch vs. streaming** is a cost/latency trade-off — batch is cheaper, streaming feels faster.
    - **Self-hosting beats API** only above a utilization threshold; below it, API wins on TCO.
    - **Cost per request, per tenant, per model** is the observability triad. Track all three.

## 🧠 Concept

### Why cost is architectural

In most backend systems, compute is cheap and predictable. In GenAI:

| Property | Implication |
|----------|-------------|
| **Per-token cost** | Every input and output token costs money |
| **Variable per request** | Cost depends on prompt size and output length |
| **Compounding** | Agents, retries, and loops multiply token spend |
| **Invisible** | Costs accrue per call; no single "request" bill |
| **Asymmetric** | Input and output priced differently |
| **Provider-dependent** | Same workload costs 10–100× more on some providers |

A single misconfigured retry loop can turn a $5K/month service into a $50K/month service. Cost is a design property, not an operational afterthought.

**Interview framing**: "Cost is the third dimension of every GenAI design decision, alongside quality and latency. I treat it as architectural."

### The cost equation

The base cost model:

```
cost = (input_tokens × input_price) + (output_tokens × output_price)
```

Then multiply by:

- **Number of requests** — RPS × time
- **Retries** — expected retries per request
- **Agent steps** — steps per run × tokens per step
- **Cache miss rate** — 1 − cache hit rate
- **Model tier multiplier** — frontier vs. balanced vs. fast

**Interview point**: cost is a function of tokens, retries, steps, and cache hit rate. Every optimization targets one of those.

### Caching: the highest-ROI optimization

Caching is where the biggest wins come from. Three layers, each with different hit rates and risks.

**Layer 1 — Exact match cache**

Same input string → same output. Simple key-value store.

| Property | Value |
|----------|-------|
| **Hit rate** | 10–40% (workload-dependent) |
| **Latency saved** | Full LLM round trip |
| **Cost saved** | Full request cost |
| **Risk** | Staleness — TTL required |
| **Implementation** | Redis, Memcached |

**Layer 2 — Semantic cache**

Similar meaning → same cached answer. Embed the query, search a cache of past queries.

| Property | Value |
|----------|-------|
| **Hit rate** | 20–50% (conversational workloads) |
| **Latency saved** | Full LLM round trip |
| **Cost saved** | Full request cost |
| **Risk** | Similar ≠ identical; threshold matters |
| **Implementation** | Vector store with TTL |

Semantic caching is where the real savings live. The threshold determines the trade-off:

- **Too loose** — returns answers for questions that are semantically close but different
- **Too tight** — barely hits; no savings
- **Tuned** — hits on genuine paraphrases and repeats

**Interview framing**: "I tune the semantic cache threshold on a golden set. The goal is to maximize hit rate without returning wrong answers. Typically 0.92–0.96 cosine similarity."

**Layer 3 — Prompt prefix cache**

Provider-side caching of the prompt prefix — system prompt, tool definitions, retrieved context that repeats across requests.

| Property | Value |
|----------|-------|
| **Hit rate** | High for repeated system prompts |
| **Latency saved** | Partial (prefix computation) |
| **Cost saved** | 50–90% of input cost on cached prefixes |
| **Risk** | Provider-specific; not all support it |
| **Implementation** | Provider feature; enable and structure prompts |

**Interview point**: structure prompts so the stable prefix comes first. System prompt, tool definitions, retrieved context, then the variable user query. Providers that support prefix caching charge less for the cached portion.

### Token budgets

A **token budget** is the maximum tokens a request, session, or tenant can consume. Budgets bound cost and prevent runaway spend.

**Budget dimensions**:

| Budget | Purpose | Typical limit |
|--------|---------|--------------|
| **Input tokens per request** | Bound prompt size | 4K–32K |
| **Output tokens per request** | Bound generation length | 500–4K |
| **Total tokens per session** | Bound multi-turn cost | 50K–500K |
| **Tokens per tenant per day** | Enforce SLA tiers | Per plan |
| **Tokens per agent run** | Bound agent loops | 10K–100K |
| **Cost per request** | Direct cost cap | $0.01–$1 |

**Enforcement**:

- **Pre-call check** — reject if projected tokens exceed budget
- **Post-call tracking** — record actual tokens and cost
- **Degradation** — fall back to cheaper model when near budget
- **Alerting** — notify when approaching limits
- **Hard cap** — reject when budget exhausted

**Interview framing**: "Budgets are enforced pre-call and tracked post-call. When a session is near its budget, I degrade to a cheaper model rather than failing outright."

### The input/output asymmetry

Input and output tokens are priced differently — output is usually 3–5× more expensive.

Implication: **output length dominates cost** for most workloads.

**Optimizations**:
- **Shorter outputs** — instruct the model to be concise
- **Structured output** — JSON is more token-efficient than prose for the same information
- **Stop sequences** — halt generation at the right point
- **Max tokens cap** — hard limit on output length

**Interview point**: "Output tokens usually dominate cost. The first optimization is shorter, more structured outputs."

### Batch vs. streaming

Two modes of execution with different cost and latency profiles.

| Dimension | Batch | Streaming |
|-----------|-------|-----------|
| **Latency** | Total time to completion | TTFT is fast; total time similar |
| **Cost** | Often cheaper (batch APIs) | Standard rate |
| **UX** | Feels slow | Feels responsive |
| **Complexity** | Simpler | More complex (partial responses) |
| **Use case** | Offline analysis, reports | Interactive chat, assistants |

**Batch APIs**: OpenAI, Anthropic, and others offer batch APIs at **50% discount** for non-urgent workloads. Submit thousands of requests, retrieve results hours later.

**Interview framing**: "For interactive workloads, I stream — it's the perceived latency win. For batch analysis and reports, I use batch APIs and take the 50% discount. The choice is driven by whether a human is waiting."

### Context optimization

Context is input cost. Every optimization here is a cost optimization.

| Optimization | Saving |
|-------------|--------|
| **Trim retrieved docs** | Fewer input tokens |
| **Summarize history** | Fewer input tokens |
| **Structured over prose** | Fewer input tokens |
| **Prompt prefix caching** | 50–90% off cached portion |
| **Fewer tool definitions** | Fewer input tokens |
| **Cache tool results** | Skip redundant calls |

**Interview point**: "Context engineering is cost engineering. Every token you don't send is a token you don't pay for."

### Model selection for cost

Model choice is the largest single cost lever.

| Tier | Relative cost | When |
|------|--------------|------|
| **Frontier** | 30–60× | Complex reasoning only |
| **Flagship** | 10–30× | General production |
| **Balanced** | 3–10× | High-volume production |
| **Fast** | 1× | Real-time, high-throughput |
| **Economy** | 0.1–1× | Cost-sensitive batch |

**Cascading** (see [Model Selection & Routing](model-selection-routing.md)) typically delivers **40–85% cost reduction** while retaining **96–100% quality** on structured tasks.

**Interview framing**: "Model selection is the largest cost lever. Cascading — cheap model first, escalate on failure — is the pattern I start with. It's 40–85% cheaper with negligible quality loss on most tasks."

### Self-hosting vs. API

When does self-hosting beat API on total cost of ownership?

**Self-hosting costs**:

| Cost | Notes |
|------|-------|
| **GPU hardware or cloud GPU** | $1–$30/hour per GPU |
| **Engineering time** | Model serving, optimization, monitoring |
| **Operations** | Autoscaling, health checks, updates |
| **Utilization waste** | Idle GPUs still cost |
| **Model updates** | Rebuild, redeploy, retest |
| **Cold start** | Warm pools add cost |

**API costs**:

| Cost | Notes |
|------|-------|
| **Per-token pricing** | Predictable, scales with use |
| **No infrastructure** | Provider handles ops |
| **Rate limits** | Throughput ceiling |
| **Lock-in** | Provider abstraction mitigates |

**Break-even analysis**:

- **Low utilization** (< 30%): API wins. You pay for what you use.
- **Medium utilization** (30–60%): depends on workload. Complex.
- **High utilization** (> 60%): self-hosting wins. API cost exceeds infrastructure.

**When self-hosting wins**:
- **High sustained utilization** — GPUs at 60%+ utilization
- **Privacy or data residency requirements** — data cannot leave the boundary
- **Model customization** — fine-tuned weights
- **Latency-sensitive** — no provider round trip
- **Predictable load** — no spikes, steady traffic

**When API wins**:
- **Variable or spiky load** — API scales to zero
- **Low volume** — infrastructure cost dominates
- **Rapid iteration** — swap models without retooling
- **No ML ops team** — provider handles serving

**Interview framing**: "Self-hosting is a utilization game. Below 60% utilization, API almost always wins on TCO. Above it, self-hosting wins — assuming you have the ML ops capability. The break-even is workload-dependent, and I'd model it before committing."

### Spot GPUs and cost arbitrage

For self-hosted batch workloads:

- **Spot instances** — 60–90% cheaper than on-demand
- **Preemptible** — can be killed; workloads must be resumable
- **Reserved instances** — 30–50% discount for commitment
- **Multi-region arbitrage** — different regions, different prices

**Interview point**: "Spot GPUs are a 60–90% cost reduction for batch workloads that can tolerate preemption. The requirement is resumability — which we already need for long-running agents."

### Quantization and model compression

For self-hosted models:

| Technique | Effect | Trade-off |
|-----------|--------|-----------|
| **FP16** | Baseline | Highest quality, most memory |
| **INT8** | ~2× throughput | Small quality loss |
| **INT4** | ~4× throughput | Noticeable quality loss |
| **Distillation** | Smaller model | Requires training |
| **Pruning** | Smaller model | Requires retraining |

**Interview framing**: "Quantization is a throughput/latency optimization with a quality cost. INT8 is usually safe; INT4 is workload-dependent. I benchmark on a golden set before deploying."

### Observability for cost

Cost is invisible without instrumentation. Track:

| Metric | Purpose |
|--------|---------|
| **Cost per request** | Unit economics |
| **Cost per tenant** | Billing, abuse detection |
| **Cost per model** | Model selection validation |
| **Cost per task type** | Where spend concentrates |
| **Cache hit rate** | Efficiency |
| **Token usage distribution** | Identify outliers |
| **Escalation rate** | Cascading effectiveness |
| **Retry rate** | Hidden cost multiplier |

**Interview point**: "Cost per request, per tenant, per model — that's the observability triad. Without it, you can't optimize what you can't see."

### Cost anomalies and abuse

Cost spikes are often abuse or misconfiguration:

| Anomaly | Cause | Fix |
|---------|-------|-----|
| **Sudden 10× cost** | Retry storm | Circuit breakers |
| **Single tenant dominates** | Abuse or misconfigured client | Per-tenant caps |
| **Long outputs everywhere** | Prompt regression | Output length monitoring |
| **Context explosion** | History not trimmed | Budget enforcement |
| **Cache miss spike** | Cache poisoning or threshold change | Alert on hit rate |
| **Escalation spike** | Cheap model degraded | Verify quality per tier |
| **Token spike per request** | Prompt injection or bad retrieval | Input size monitoring |

**Interview framing**: "Cost anomalies are usually a symptom. The fix is not to raise the budget — it's to find the root cause, whether that's retries, abuse, or a regression."

### The cost optimization playbook

Ordered by ROI:

| Priority | Optimization | Typical saving |
|----------|-------------|---------------|
| **1** | Semantic caching | 20–50% |
| **2** | Cascading model routing | 40–85% |
| **3** | Prompt prefix caching | 30–50% of input cost |
| **4** | Context trimming | 20–40% of input cost |
| **5** | Output length caps | 20–40% of output cost |
| **6** | Batch APIs for non-urgent | 50% |
| **7** | Model tier selection | 3–10× |
| **8** | Self-hosting at high utilization | 30–60% above break-even |
| **9** | Quantization (self-hosted) | 2–4× throughput |
| **10** | Spot GPUs (batch) | 60–90% |

**Interview framing**: "I start with caching and cascading — those two give the biggest wins with the least effort. Then context trimming and output caps. Then, for non-urgent workloads, batch APIs. Self-hosting only enters the picture above 60% utilization."

### Cost and quality — the honest trade-off

Cost optimization has limits. Some tasks need frontier models. Some outputs need to be long. Some workloads can't be cached.

**When to stop optimizing**:
- Quality degradation exceeds acceptable thresholds
- Cache hit rate plateaus
- Escalation rate is high (cheap model is failing)
- Latency becomes unacceptable
- Engineering cost exceeds savings

**Interview framing**: "Cost optimization stops when quality degrades below the golden set threshold or when the engineering cost exceeds the savings. It's a trade-off, not a maximization."

## 📐 Diagram

```d2
direction: down

request: Request

cache1: Exact cache\n(hit: 10–40%)
cache2: Semantic cache\n(hit: 20–50%)
cache3: Prefix cache\n(provider-side)

budget: Token Budget\n(input, output, total)
route: Router\n(cascade by tier)
fast: Fast tier
balanced: Balanced tier
frontier: Frontier tier

track: Cost Tracker\n(per request, tenant, model)
log: Telemetry\n(Kafka)
alert: Alerts\n(anomaly, caps)

request -> cache1
cache1 -> cache2: miss
cache2 -> cache3: miss
cache3 -> budget: miss
budget -> route
route -> fast
fast -> balanced: escalate
balanced -> frontier: escalate
fast -> track
balanced -> track
frontier -> track
track -> log
log -> alert
```

## 🎯 Interview Answer

**If asked: "How do you reduce GenAI costs?"**

**Say:** I start with caching and cascading — those two give the biggest wins with the least engineering. Three cache layers: exact match, semantic, and prompt prefix. Semantic caching alone cuts LLM calls by 20–50% on conversational workloads. Then cascading — cheap model first, escalate on failure — which typically delivers 40–85% cost reduction while retaining 96–100% quality on structured tasks. Then context trimming and output caps. Then batch APIs for non-urgent workloads — 50% discount. Self-hosting only enters the picture above 60% utilization.

**If asked: "What is semantic caching?"**

**Say:** You embed the incoming query, search a cache of past queries by similarity, and if a sufficiently similar query exists, return the cached answer. It hits on paraphrases and repeats — "how do I reset my password" and "password recovery steps" map to the same cached response. Typical hit rate is 20–50% on conversational workloads. The threshold is the key tuning parameter — too loose returns answers for similar but different questions; too tight barely hits. I tune it on a golden set, typically 0.92–0.96 cosine similarity.

**If asked: "What is a token budget and how do you enforce it?"**

**Say:** A token budget is the maximum tokens a request, session, or tenant can consume. I enforce at multiple levels: input tokens per request, output tokens per request, total tokens per session, tokens per tenant per day, tokens per agent run, and cost per request. Enforcement is pre-call — reject if projected tokens exceed budget — plus post-call tracking of actual tokens and cost. When a session is near budget, I degrade to a cheaper model rather than failing outright.

**If asked: "When does self-hosting beat API?"**

**Say:** It's a utilization game. Below 60% GPU utilization, API almost always wins on total cost of ownership because you pay for what you use and the provider handles ops. Above 60%, self-hosting wins — assuming you have the ML ops capability to serve, monitor, and update models. Self-hosting also wins when there are hard privacy or data residency requirements, when you need fine-tuned weights, or when latency is critical and you can't tolerate a provider round trip. I'd model the break-even for the specific workload before committing.

**If asked: "How do you handle cost anomalies?"**

**Say:** Cost anomalies are usually a symptom, not the problem. A sudden 10× cost is often a retry storm — fix with circuit breakers. A single tenant dominating is abuse or a misconfigured client — fix with per-tenant caps. Long outputs everywhere is a prompt regression — fix with output length monitoring. Context explosion is untrimmed history — fix with budget enforcement. The fix is to find the root cause, not to raise the budget.

**If asked: "How do you balance cost and quality?"**

**Say:** Cost optimization stops when quality degrades below the golden set threshold or when the engineering cost exceeds the savings. Some tasks need frontier models. Some outputs need to be long. Some workloads can't be cached. It's a trade-off, not a maximization. I measure quality per task type on a golden set and treat the threshold as a hard constraint, then optimize cost within that constraint.

**If asked: "What's the highest-ROI cost optimization?"**

**Say:** Caching, in three layers. Exact match for repeat queries. Semantic cache for paraphrases — 20–50% hit rate on conversational workloads. Prompt prefix caching for repeated system prompts — 50–90% off the cached input. Combined, caching typically cuts LLM costs by 30–50% with no quality loss. The second is cascading model routing, which delivers 40–85% cost reduction on structured tasks. Those two together get you most of the way.

## 🪤 Interview Traps

- **"Cost is an ops concern."** No — it's architectural. Design decisions determine cost.
- **"Just use a cheaper model."** No — cascading gets you cheap by default with quality on escalation.
- **"Cache is cache."** No — three layers with different hit rates and risks.
- **"Semantic caching is free accuracy."** No — threshold tuning matters; too loose returns wrong answers.
- **"Self-hosting is always cheaper."** No — only above 60% utilization.
- **"Batch APIs are only for offline."** They're for anything non-urgent, including internal reports.
- **"Token budgets are limits."** They're enforcement plus degradation plus alerting.
- **"Output length doesn't matter much."** Output tokens typically dominate cost.
- **"Cost anomalies mean raise the budget."** No — find the root cause.
- **"Optimization is unbounded."** No — it stops when quality degrades below the threshold or engineering cost exceeds savings.

## 🔑 Key Interview Tips

- Lead with **"caching and cascading are the highest-ROI optimizations."** It signals you know where the wins are.
- Name **three cache layers** — exact, semantic, prefix — and their typical hit rates (10–40%, 20–50%, high for prefixes).
- Say **"tune the semantic cache threshold on a golden set, typically 0.92–0.96 cosine similarity."** Concrete numbers signal experience.
- For token budgets, say **"enforced pre-call, tracked post-call, degrade when near budget."** It's the operational pattern.
- Mention **output tokens dominate cost** and the **input/output asymmetry**. Most candidates miss this.
- For self-hosting, say **"utilization game, break-even around 60%."** It's the honest answer.
- Bring up **batch APIs at 50% discount** for non-urgent workloads. Simple, high-signal.
- For observability, say **"cost per request, per tenant, per model."** It's the triad.
- When asked about anomalies, say **"cost anomalies are symptoms, not problems."** It reframes the response correctly.
- For self-hosting optimizations, mention **spot GPUs (60–90% cheaper) and INT8 quantization (~2× throughput)**.

## ⚠️ Common Pitfalls

- **No cost tracking.** Spend is invisible until the bill arrives.
- **No semantic cache.** Missing 20–50% savings on conversational workloads.
- **No budget enforcement.** Runaway sessions, no caps.
- **Routing everything to frontier.** Most expensive pattern; no quality benefit.
- **Self-hosting without utilization analysis.** Infrastructure cost exceeds API cost.
- **Output length unbounded.** Output tokens dominate cost.
- **No prompt prefix caching.** Missing 50–90% off cached input.
- **No per-tenant cost tracking.** Can't bill accurately or detect abuse.
- **No anomaly alerts.** Cost spikes go unnoticed for weeks.
- **Batch APIs ignored for internal workloads.** Missing 50% discount.
- **Semantic cache threshold untuned.** Wrong answers served from cache.
- **Escalation without caps.** Agent loops escalate forever.
- **No quality measurement on cost-optimized paths.** Silent degradation.
- **Optimization without golden set.** Optimizing on vibes.
- **Treating cost as ops-only.** Architectural decisions drive cost; ops can't fix what design created.
