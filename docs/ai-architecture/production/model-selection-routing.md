# 🎯 Model Selection & Routing

> GPT vs Claude vs Gemini vs open-weight, cascading models, and cost/quality/latency trade-offs.

!!! abstract "TL;DR"
    - **No single model wins on all axes.** Selection is a portfolio decision, not a vendor decision.
    - Model tiers: **frontier**, **flagship**, **balanced**, **fast**, **economy**, **edge**.
    - **Task-model affinity** matters more than raw benchmark scores.
    - **Cascading** — cheap model first, escalate on low confidence — is the most cost-efficient routing pattern.
    - **Multi-provider routing** is required for availability, cost, and capability reasons.
    - The routing layer is a **first-class architectural component**, not a config file.
    - Cost reductions of **40–85%** are documented in production routing deployments [citation:15].

## 🧠 Concept

### The model landscape

Models fall into tiers based on capability, cost, and latency. Understanding the tiers is the foundation of routing.

| Tier | Examples | Cost (per 1M tokens) | Best for |
|------|----------|---------------------|----------|
| **Frontier** | Claude Fable, GPT-5.5 High, Gemini 3 Ultra | $15–$30 | Complex reasoning, research |
| **Flagship** | GPT-5.5 Medium, Claude Opus, Gemini 3 Pro | $5–$15 | General production use |
| **Balanced** | Claude Sonnet, GPT-5.5 Low, Gemini 3 Flash | $1–$5 | High-volume production |
| **Fast** | Claude Haiku, GPT-4.1 Mini, Gemini 2.0 Flash | $0.10–$1 | Real-time, high-throughput |
| **Economy** | DeepSeek V3, Llama 3.3 70B, Qwen 2.5 72B | $0.01–$0.10 | Cost-sensitive batch |
| **Edge** | Phi-4, Gemma 2 9B, Llama 3.2 8B | $0.001–$0.01 | On-device, air-gapped |

**Interview framing**: name the tiers, not the models. "Frontier for complex reasoning, balanced for production, fast for real-time, economy for batch" is a framework. "Use Claude" is a preference.

### The cost-quality-latency triangle

Every model choice is a trade-off among three dimensions:

| Dimension | What it means | How it's measured |
|-----------|--------------|-------------------|
| **Cost** | Price per token (input + output) | $/1M tokens |
| **Quality** | Task accuracy, faithfulness, correctness | Golden set scores |
| **Latency** | TTFT and TPOT | ms |

You can't optimize all three simultaneously. A frontier model gives quality but costs more and may be slower. A fast model gives latency but may lack reasoning depth. An economy model gives cost but may fail on complex tasks.

**Interview point**: "I optimize for the dimension that matters most for the task, and accept trade-offs on the others. For interactive chat, latency matters most. For batch analysis, cost matters most. For high-stakes decisions, quality matters most."

### Task-model affinity

Different models are better at different tasks. Affinity is not about benchmark scores; it's about fit.

| Task | Strong models | Notes |
|------|--------------|-------|
| **Code generation** | Claude Sonnet, DeepSeek Coder | Claude for complex reasoning; DeepSeek for cost |
| **Creative writing** | GPT-5.5 High, Claude Sonnet | GPT for nuance; Claude for structure |
| **Factual extraction** | Gemini Pro, GPT-5.5 Medium | Gemini for long context; GPT for precision |
| **Summarization** | Claude Haiku, DeepSeek V3 | Fast and accurate |
| **Translation** | Gemini Pro, DeepSeek V3 | Gemini for multilingual breadth |
| **Structured output (JSON)** | GPT-5.5, Claude Sonnet | Strong schema adherence |
| **Tool calling** | Claude Sonnet, GPT-5.5 | Reliable structured invocations |

**Interview framing**: "I benchmark per task, not per model. A model that wins on summarization may lose on code generation. The routing layer maps task type to the best-fit model."

### Routing architectures

**Static rules**

Route by query classification: "if task = classification, use fast model; if task = reasoning, use frontier."

- Simple, predictable
- Requires a classifier
- Can't adapt to individual query complexity

**Cascading**

Try a cheap model first. If confidence is low or verification fails, escalate to a more capable model.

```
Request → Fast model → Verify
                         │
                    ┌────┴────┐
                    ▼         ▼
                  Pass      Fail
                    │         │
                    ▼         ▼
                  Return   Escalate to balanced
                              │
                         ┌────┴────┐
                         ▼         ▼
                       Pass      Fail
                         │         │
                         ▼         ▼
                       Return   Escalate to frontier
```

- **40–85% cost reduction** in production deployments [citation:15]
- **96–100% quality retention** on structured tasks [citation:15]
- Requires a verification gate (confidence score, schema check, quality heuristic)

**Classifier-based**

A small, fast model (or encoder) classifies the request and routes accordingly.

- **~35–65ms median latency** for encoder-only classifiers [citation:12]
- Runs locally, no API cost
- Trained on task families
- Trade-off: classifier accuracy limits routing quality

**Learned routing**

A model trained on historical performance data predicts the best model per query.

- **RouteLLM** learns from human preference data [citation:18]
- **RouterDC** uses contrastive learning [citation:18]
- **MixLLM** frames routing as a contextual bandit [citation:18]
- Higher setup cost; better adaptivity

**Ensemble**

Run multiple models, pick the best output (via a judge or ranker).

- Highest quality
- Highest cost and latency
- Rarely justified for real-time; sometimes for high-stakes batch

**Interview point**: "Cascading is the most cost-efficient pattern. It's cheap by default, escalates only when needed, and the verification gate ensures quality. I'd start there."

### The routing layer as architecture

The routing layer is not a config file. It's a first-class architectural component.

| Concern | Design decision |
|---------|----------------|
| **Provider abstraction** | Uniform interface across providers |
| **Health monitoring** | Per-provider latency, error rate, availability |
| **Circuit breakers** | Stop routing to failing providers |
| **Cost tracking** | Per-request, per-tenant, per-model |
| **Rate limit tracking** | Per-provider quotas |
| **Fallback chains** | Tested, not just configured |
| **Data residency** | Region-aware routing |
| **Model versioning** | Pin versions; detect drift |
| **Observability** | Which model handled which request, and why |

**Interview framing**: "The routing layer is where policy meets execution. It's not a library you import; it's a service you design."

### Multi-provider strategy

Single-provider is a risk. Multi-provider is a requirement.

| Risk | Mitigation |
|------|-----------|
| Provider outage | Fallback to alternate provider |
| Rate limit hit | Route to alternate or queue |
| Price increase | Route by cost when quality allows |
| Model deprecation | Abstraction layer enables swap |
| Region restriction | Region-aware routing |
| Capability gap | Route to provider with the needed capability |

**The abstraction layer**: tools like LiteLLM and AWS Bedrock provide a uniform interface across providers. Enterprises using an abstraction layer report **60–80% lower migration costs** compared to hardcoded integrations [citation:8].

**Interview point**: "I abstract the provider behind a uniform interface. Application code doesn't know which provider is serving. Fallbacks are pre-configured and tested, not just documented."

### Cascading in depth

Cascading is the highest-ROI routing pattern. The mechanics:

**Step 1 — Route to the cheapest capable model**

Not the cheapest overall — the cheapest that can plausibly handle the task. A classification task routes to a fast model; a reasoning task might route to balanced.

**Step 2 — Verify the output**

Verification depends on task type:

| Task | Verification |
|------|-------------|
| Structured output | Schema validation (JSON parse) |
| Extraction | Field completeness check |
| Classification | Confidence score threshold |
| Generation | Quality heuristic or LLM-as-judge |
| Tool calling | Schema validation + tool availability |

**Step 3 — Escalate on failure**

If verification fails, route to the next tier. Carry the failure context so the stronger model can correct it.

**Step 4 — Cap escalation**

Don't escalate forever. Two or three tiers maximum. If frontier fails, return the best available result or fail gracefully.

**Cost math**: if 70% of queries pass at the cheap tier, 25% at the balanced tier, and 5% at frontier:

- Without cascading (all frontier): 100% × $15 = $15 per 100 queries
- With cascading: (70 × $0.5) + (25 × $5) + (5 × $15) = $35 + $125 + $75 = $235 per 100 queries
- **Cost reduction: ~84%**

**Interview framing**: "Cascading works because most queries are simple. If 70% can be handled by a fast model, you save 70% on those queries. The verification gate is what makes it safe — you escalate on failure, not on hope."

### Evaluation for routing

You can't route well without measuring. The evaluation framework:

| Dimension | What to measure | How |
|-----------|----------------|-----|
| **Quality per task** | Task-specific accuracy | Golden set per task type |
| **Cost per task** | Tokens × price | Token counting |
| **Latency per task** | p50 and p95 TTFT/TPOT | Request tracing |
| **Verification pass rate** | % of queries passing at each tier | Routing logs |
| **Escalation rate** | % escalating from cheap to expensive | Routing logs |
| **Quality degradation** | Quality loss from cascading | Compare to frontier baseline |

**Interview point**: "I benchmark each model per task type — chat, classification, code generation, summarization — measuring cost, latency, and accuracy. The routing rules come from the data, not from intuition."

### When to use which pattern

| Pattern | When | Cost | Quality | Latency |
|---------|------|------|---------|---------|
| **Static rules** | Clear task taxonomy | Low | Medium | Low |
| **Cascading** | High volume, mixed complexity | Lowest | High | Variable |
| **Classifier** | Need fast routing decisions | Low | Medium | Low |
| **Learned** | Complex query distribution | Medium | High | Medium |
| **Ensemble** | High-stakes, batch | Highest | Highest | Highest |

**Default recommendation**: start with static rules + cascading. Add a classifier when the task taxonomy is unclear. Move to learned routing only when you have enough data and the complexity justifies it.

### Common routing failures

| Failure | Symptom | Fix |
|---------|---------|-----|
| **Over-escalation** | Everything routes to frontier | Tighten verification; fix classifier |
| **Under-escalation** | Quality degrades | Loosen verification; add escalation tier |
| **Routing loops** | Request bounces between providers | Cap escalation; circuit breakers |
| **Stale routing rules** | New model available, rules unchanged | Review rules quarterly |
| **No cost visibility** | Can't tell if routing helps | Track cost per request, per model |
| **No quality measurement** | Can't tell if routing degrades quality | Golden set per task type |
| **Provider lock-in** | Hard to swap providers | Abstraction layer |
| **Untested fallbacks** | Fallback fails when needed | Test failover regularly |
| **Classifier drift** | Routing decisions degrade over time | Monitor classifier accuracy |
| **No observability** | Can't explain routing decisions | Log routing decisions with rationale |

### The routing decision framework

A framework you can defend in an interview:

```
1. Classify the task (if needed)
   │
   ▼
2. Select the cheapest capable tier
   │
   ▼
3. Execute
   │
   ▼
4. Verify (schema, confidence, quality)
   │
   ├─ Pass → return
   │
   └─ Fail → escalate one tier
              │
              ▼
         Repeat until frontier or cap
              │
              ▼
         Return best available or fail gracefully
```

**Interview framing**: "Classify, route cheap, verify, escalate on failure, cap escalation. The verification gate is the key — it's what makes cascading safe."

## 📐 Diagram

```d2
direction: down

request: Request

classify: Task Classifier\n(encoder, rules)
router: Router\n(policy engine)

fast: Fast tier\n(Haiku, Flash)
balanced: Balanced tier\n(Sonnet, Pro)
frontier: Frontier tier\n(Opus, GPT-5.5)

verify1: Verify fast
verify2: Verify balanced

fallback: Fallback\n(alternate provider, cache)

request -> classify -> router
router -> fast
fast -> verify1
verify1 -> return1: pass
verify1 -> balanced: fail
balanced -> verify2
verify2 -> return2: pass
verify2 -> frontier: fail
frontier -> return3
verify1 -> fallback: provider down
verify2 -> fallback: provider down

health: Health Monitor\n(latency, errors, rate limits)
health -> router: routing signals
```

## 🎯 Interview Answer

**If asked: "How do you choose a model?"**

**Say:** I benchmark per task type, not per model. There's no single model that wins on all axes. I measure cost, latency, and accuracy for each workload category — chat, classification, code generation, summarization — and the routing rules come from the data. Then I use tiers: fast models for simple tasks, balanced for production, frontier for complex reasoning. The decision is a portfolio decision, not a vendor decision.

**If asked: "What is cascading and why use it?"**

**Say:** Cascading means routing to the cheapest capable model first, verifying the output, and escalating to a more capable model only on failure. It works because most queries are simple — if 70% pass at the fast tier, you save 70% on those queries. Production deployments report 40–85% cost reduction while retaining 96–100% quality on structured tasks. The key is the verification gate. You escalate on failure, not on hope. The verification depends on the task: schema validation for structured output, confidence thresholds for classification, quality heuristics for generation.

**If asked: "How do you handle model routing?"**

**Say:** The routing layer is a first-class architectural component, not a config file. It has a task classifier, a policy engine, health monitoring per provider, circuit breakers, cost tracking, and an abstraction layer that makes providers swappable. Application code doesn't know which provider is serving. Fallbacks are pre-configured and tested. The routing decisions are logged with rationale, so you can explain why a request went to a particular model.

**If asked: "What are the trade-offs between model tiers?"**

**Say:** Frontier models give the best quality but cost the most and may be slower. Fast models give the best latency and cost but may lack reasoning depth. Economy models give the best cost but may fail on complex tasks. The trade-off depends on the task: interactive chat optimizes for latency, batch analysis optimizes for cost, high-stakes decisions optimize for quality. I use cascading to get the best of all three — cheap by default, escalate when needed.

**If asked: "Why multi-provider?"**

**Say:** Single-provider is a risk. Provider outages happen. Rate limits get hit. Prices change. Models get deprecated. A multi-provider strategy with an abstraction layer lets you fall back on outage, route by cost when quality allows, and swap providers without rewriting application code. Enterprises using an abstraction layer report 60–80% lower migration costs compared to hardcoded integrations. The abstraction layer is the foundation; routing logic sits on top.

**If asked: "How do you verify outputs for cascading?"**

**Say:** Verification depends on task type. For structured output, JSON schema validation. For extraction, field completeness checks. For classification, a confidence score threshold. For generation, a quality heuristic or LLM-as-judge. For tool calling, schema validation plus a check that the tool is available. The verification gate is what makes cascading safe — without it, you're escalating on hope, not on failure.

**If asked: "What's the biggest routing mistake?"**

**Say:** Routing everything to the frontier model because it's "safest." That's the most expensive pattern and it doesn't improve quality on simple tasks. The second is no verification gate — escalating without knowing whether the cheap model succeeded. And the third is no cost visibility — you can't tell if routing is helping. Routing should be measured: cost per request, quality per task, escalation rate, and quality degradation versus a frontier baseline.

## 🪤 Interview Traps

- **"Use the best model."** No — use the cheapest capable model. "Best" is a portfolio decision.
- **"Benchmark scores tell you which model to use."** No — task affinity matters more than aggregate scores.
- **"Cascading degrades quality."** No — with a verification gate, it retains 96–100% on structured tasks.
- **"Routing is a config file."** No — it's a service with health monitoring, circuit breakers, and observability.
- **"Single provider is fine."** No — provider outages are a matter of when, not if.
- **"Escalate on every failure."** No — cap escalation at two or three tiers.
- **"No verification needed."** No — verification is what makes cascading safe.
- **"Cost tracking is optional."** No — you can't optimize what you don't measure.
- **"Fallbacks are just configuration."** No — they must be tested regularly.

## 🔑 Key Interview Tips

- Lead with **"benchmark per task, not per model."** It signals you route on data, not preference.
- Name the **six tiers** — frontier, flagship, balanced, fast, economy, edge — and their cost ranges.
- Say **"cascading is the most cost-efficient pattern"** and quote **40–85% cost reduction** from production deployments.
- For verification, say **"schema validation for structured, confidence for classification, quality heuristics for generation."** It shows you match verification to task type.
- Bring up the **abstraction layer** and **60–80% lower migration costs**. It's the architectural answer to vendor lock-in.
- Say **"the routing layer is a first-class component, not a config file."** It reframes routing as architecture.
- For multi-provider, say **"fallbacks are tested, not just documented."** It's the operational distinction that matters.
- Mention **classifier latency** — ~35–65ms for encoder-only models. It shows you've thought about the routing overhead.
- When asked "when to use ensemble?", say **"high-stakes batch, rarely real-time."** It shows judgment about cost and latency.

## ⚠️ Common Pitfalls

- **Routing everything to frontier.** Most expensive pattern; no quality benefit on simple tasks.
- **No verification gate.** Cascading escalates on hope, not failure.
- **No escalation cap.** Requests loop through tiers.
- **No cost visibility.** Can't tell if routing helps.
- **No quality measurement.** Can't tell if routing degrades quality.
- **Untested fallbacks.** Fallback fails when needed.
- **Single provider.** Outage means total failure.
- **Stale routing rules.** New models available; rules unchanged.
- **Classifier drift.** Routing decisions degrade over time.
- **No observability.** Can't explain routing decisions.
- **Hardcoded provider integration.** Migration cost is high.
- **No data residency awareness.** Compliance violations.
- **No per-tenant cost tracking.** Can't bill or detect abuse.
- **Over-escalation from loose verification.** Everything routes to expensive tiers.
- **Under-escalation from tight verification.** Quality degrades.
