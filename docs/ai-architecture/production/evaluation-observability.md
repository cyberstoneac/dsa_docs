# 📊 Evaluation & Observability

> Golden sets, LLM-as-judge, offline vs online eval, drift detection, and the observability stack for AI systems.

!!! abstract "TL;DR"
    - **Evaluation** answers "is the output good?" Observability answers "what is happening?"
    - **Golden sets** are curated (input, expected output) pairs used as regression tests.
    - **LLM-as-judge** automates evaluation but has **biases** — position bias, verbosity bias, self-preference.
    - **Offline eval** runs before deploy; **online eval** monitors in production.
    - **Retrieval** and **generation** must be evaluated separately, or you can't isolate failures.
    - **Drift** is silent quality loss — prompts, data, and model versions all drift.
    - **Observability** for AI = metrics + logs + traces + cost + tokens + guardrail triggers.
    - If you don't evaluate, you're guessing. If you don't observe, you're blind.

## 🧠 Concept

### Evaluation vs. observability

Two related but distinct disciplines:

| Discipline | Question | When | Output |
|-----------|----------|------|--------|
| **Evaluation** | Is the output good? | Pre-deploy, scheduled, sampled | Scores, pass/fail |
| **Observability** | What is happening? | Continuous, in production | Metrics, logs, traces |

You need both. Evaluation tells you if a change helped. Observability tells you what's happening now and whether it's degrading.

**Interview framing**: evaluation is quality control; observability is situational awareness. Production systems need both.

### Golden sets

A **golden set** is a curated collection of (input, expected output) pairs used to measure quality.

**What it contains**:

| Field | Purpose |
|-------|---------|
| **Input** | The query, prompt, or request |
| **Expected output** | The correct answer, or acceptance criteria |
| **Expected sources** | For RAG — which documents should be retrieved |
| **Task type** | Classification, extraction, generation, RAG |
| **Difficulty** | Easy, medium, hard |
| **Tags** | Domain, edge case, regression |

**Size**: 50–500 examples per task type. Small enough to run frequently, large enough to catch regressions.

**Curation sources**:
- Real production queries (anonymized)
- Edge cases discovered in incidents
- Synthetic examples covering distributions
- Adversarial examples (injection, ambiguity)
- Historical failures (regression prevention)

**Interview point**: "The golden set is the single source of truth for quality. Every prompt change, model change, or retrieval change runs against it before deploy."

### Evaluating retrieval separately

RAG evaluation must be split. Retrieval quality and generation quality are different things.

**Retrieval metrics**:

| Metric | Definition | Target |
|--------|-----------|--------|
| **Recall@k** | Was the right doc in the top k? | > 0.85 for k=5 |
| **Precision@k** | How many of top k were relevant? | Depends on k |
| **MRR** | Mean reciprocal rank of first relevant | > 0.7 |
| **nDCG** | Normalized discounted cumulative gain | > 0.8 |
| **Hit rate** | % of queries with at least one relevant in top k | > 0.9 |

**Why separate**: if end-to-end quality drops, you need to know whether retrieval or generation failed. If retrieval recall is high but answers are wrong, the model is failing. If retrieval recall is low, the model never had a chance.

**Interview framing**: "I evaluate retrieval separately from generation. Recall@k and MRR for retrieval; faithfulness and answer relevance for generation. Without the split, I can't isolate failures."

### Evaluating generation

**Generation metrics**:

| Metric | Question | Method |
|--------|----------|--------|
| **Faithfulness** | Does the answer follow from the retrieved context? | LLM-as-judge |
| **Answer relevance** | Does it answer the question? | LLM-as-judge |
| **Context relevance** | Was the retrieved context on-topic? | LLM-as-judge |
| **Citation accuracy** | Do cited sources support the claims? | Automated check |
| **Format compliance** | Does it match the required schema? | Schema validation |
| **Toxicity / safety** | Does it violate policy? | Classifier |

**Interview point**: faithfulness is the RAG-specific metric. It measures whether the answer is grounded in the retrieved context, not whether it's "true" in the abstract.

### LLM-as-judge

Using an LLM to score outputs. It's the standard automation for subjective quality.

**How it works**:
1. Provide the judge with the input, output, and optionally a reference
2. Ask for a score or a pairwise comparison
3. Aggregate scores across the golden set

**Judge biases** — this is what interviewers want you to know:

| Bias | Description | Mitigation |
|------|-------------|-----------|
| **Position bias** | Prefers the first option in pairwise comparisons | Randomize order; run both orders |
| **Verbosity bias** | Prefers longer answers | Length normalization; explicit instruction |
| **Self-preference** | Prefers outputs from the same model | Use a different judge model |
| **Sycophancy** | Agrees with stated preferences | Avoid leading prompts |
| **Format bias** | Prefers structured or bulleted output | Control for format |
| **Score clustering** | Always scores 4/5 | Force distribution; pairwise |

**Improving judge accuracy**:

- **Different model for judge** than generator — avoids self-preference
- **Pairwise comparisons** over absolute scores — more stable
- **Rubrics** with explicit criteria — reduces ambiguity
- **Few-shot examples** of correct scoring
- **Multiple judges** — average or majority vote
- **Human calibration** — sample-based validation

**Interview framing**: "LLM-as-judge is useful but biased. I use a different model for the judge, pairwise comparisons over scores, explicit rubrics, and I calibrate against human review on a sample. Position bias and self-preference are the ones that bite hardest."

### Offline vs. online evaluation

| Aspect | Offline | Online |
|--------|---------|--------|
| **When** | Before deploy | In production |
| **Data** | Golden set | Live traffic |
| **Cost** | Bounded | Per-request overhead |
| **Signal** | Quality regression | Real-world quality + drift |
| **Feedback** | Slow | Fast |
| **Coverage** | Curated | Complete |

**Offline eval** runs on a golden set before every deploy — the CI/CD gate. It catches regressions, measures prompt and model changes, and validates retrieval changes.

**Online eval** runs on sampled live traffic — either real-time or batch. It measures real-world quality, catches drift, and provides continuous signal.

**Interview point**: "Offline eval gates deploys. Online eval catches what offline misses. Both are required."

### What to evaluate online

Not every request can be evaluated in real time. Sample strategically:

| Signal | How | Frequency |
|--------|-----|-----------|
| **Faithfulness** | LLM-as-judge on sampled responses | 1–5% of traffic |
| **Answer relevance** | LLM-as-judge | 1–5% |
| **User feedback** | Thumbs up/down, ratings | All feedback events |
| **Regeneration rate** | User re-asks the same question | All events |
| **Task completion** | Did the user achieve the goal? | Depends on product |
| **Escalation to human** | How often is a human needed? | All events |
| **Guardrail triggers** | Input/output classifier hits | All events |

**Interview framing**: "I sample 1–5% of traffic for LLM-as-judge evaluation in production and track all user feedback signals. The sample gives quality; the feedback gives ground truth."

### Drift detection

**Drift** is silent quality loss. The system still runs, but quality degrades.

| Drift type | What changes | How to detect |
|-----------|-------------|---------------|
| **Data drift** | Input distribution shifts | Input embedding distribution |
| **Prompt drift** | Prompts edited inconsistently | Version control + golden set |
| **Model drift** | Provider updates model | Golden set regression |
| **Retrieval drift** | Corpus changed; index stale | Recall@k monitoring |
| **Concept drift** | Real-world meaning changes | Online eval, user feedback |
| **Behavioral drift** | Agent behavior shifts | Trace analysis |

**Detection methods**:

- **Golden set regression** — scheduled runs detect model and prompt drift
- **Input distribution monitoring** — embedding-based drift detection
- **Output distribution monitoring** — score distribution shifts
- **Retrieval metric monitoring** — recall@k over time
- **User feedback trends** — degradation in ratings

**Interview point**: "Drift is the silent killer. The system works, so nobody notices. Scheduled golden set runs and input distribution monitoring catch it."

### The observability stack

AI observability extends traditional observability with LLM-specific signals.

**Traditional**:
- Metrics — latency, errors, throughput
- Logs — request/response, errors
- Traces — distributed request flows

**AI-specific additions**:

| Signal | Why |
|--------|-----|
| **TTFT, TPOT** | User-perceived latency |
| **Token usage** | Cost, budget |
| **Model used** | Routing validation |
| **Cache hit rate** | Efficiency |
| **Guardrail triggers** | Safety |
| **Retrieval metrics** | Quality |
| **Faithfulness scores** | Grounding |
| **Cost per request** | Unit economics |
| **Prompt version** | Regression attribution |
| **Tool calls per run** | Agent behavior |

**Interview framing**: "AI observability is traditional observability plus token, cost, guardrail, retrieval, and quality signals. Same three pillars — metrics, logs, traces — with AI-specific fields."

### Tracing for AI systems

Distributed tracing is essential for agents, multi-step RAG, and multi-provider routing.

**What to trace**:

| Span | Attributes |
|------|-----------|
| **Request** | Tenant, endpoint, model, tokens, cost |
| **Retrieval** | Query, filters, top-k, scores, latency |
| **Re-rank** | Candidates in, candidates out, model, latency |
| **LLM call** | Model, provider, prompt tokens, output tokens, TTFT, TPOT |
| **Tool call** | Tool name, args summary, duration, result status |
| **Guardrail** | Input/output, trigger, action |
| **Cache** | Layer, hit/miss, latency saved |

**Trace context**: propagate trace ID across all services, agents, and tool calls. Correlate with user sessions.

**Interview point**: "Traces are how you debug a multi-agent or multi-step RAG system. Every span has the fields you need to attribute quality, latency, and cost to a specific step."

### Production dashboards

What to put on a dashboard:

| Dashboard | Panels |
|-----------|--------|
| **Traffic & latency** | RPS, TTFT, TPOT, p50/p95/p99 |
| **Quality** | Faithfulness, answer relevance, retrieval recall |
| **Cost** | Cost per request, per tenant, per model, total |
| **Caching** | Hit rate by layer, savings |
| **Routing** | Distribution by tier, escalation rate |
| **Guardrails** | Trigger rate by type, actions |
| **Errors** | Error rate, error types, provider failures |
| **Agents** | Runs started/completed, avg steps, failure rate |
| **Drift** | Input distribution, output scores over time |

**Interview framing**: "Every production AI system needs these dashboards. Without them, you find out about problems from users."

### Alerting

What to alert on:

| Alert | Threshold | Action |
|-------|-----------|--------|
| **Quality drop** | Faithfulness < threshold | Investigate prompt/model/retrieval |
| **Cost spike** | Cost/request > 2× baseline | Check for retry loops, abuse |
| **Latency regression** | p95 TTFT > SLO | Investigate provider or retrieval |
| **Cache hit drop** | Hit rate < threshold | Check cache health, threshold |
| **Escalation spike** | Escalation rate > baseline | Check cheap model quality |
| **Guardrail spike** | Trigger rate > baseline | Check for attack or regression |
| **Drift detected** | Input distribution shift | Re-evaluate golden set |
| **Error rate spike** | Error rate > threshold | Check provider, tool, infra |
| **Model version change** | Provider updated | Run golden set immediately |

**Interview point**: "Alerts should fire before users notice. Quality drop, cost spike, latency regression, and drift detection are the four that matter most."

### The feedback loop

Evaluation feeds back into development:

```
Production traffic
    │
    ▼
Observability (metrics, logs, traces)
    │
    ▼
Sampled evaluation (LLM-as-judge, user feedback)
    │
    ▼
Analysis (what's failing, where)
    │
    ▼
Golden set updates (add failing cases)
    │
    ▼
Development (prompt, model, retrieval changes)
    │
    ▼
Offline eval (golden set regression)
    │
    ▼
Deploy
    │
    └──► back to Production traffic
```

**Interview framing**: "Evaluation and observability form a feedback loop. Production failures become golden set cases. Golden set cases gate the next deploy. The loop closes and quality improves."

### Common evaluation failure modes

| Failure | Symptom | Fix |
|---------|---------|-----|
| **No golden set** | Guessing at quality | Curate 50–500 examples per task |
| **Golden set too small** | Misses regressions | Expand with real cases and edge cases |
| **Golden set too stale** | Doesn't reflect current distribution | Refresh quarterly |
| **End-to-end only** | Can't isolate failures | Evaluate retrieval and generation separately |
| **Judge bias** | Scores drift from human judgment | Different judge model, pairwise, rubrics |
| **No online eval** | Quality drift unnoticed | Sample 1–5% for LLM-as-judge |
| **No drift detection** | Silent degradation | Monitor input distribution |
| **No observability** | Can't debug production | Traces, metrics, logs with AI fields |
| **No alerts** | Users notice before you | Alert on quality, cost, latency, drift |
| **No feedback loop** | Failures repeat | Add failing cases to golden set |

### Tooling landscape

Categories and representative tools:

| Category | Tools |
|----------|-------|
| **Evaluation frameworks** | RAGAS, DeepEval, Phoenix, LangSmith |
| **LLM observability** | LangSmith, Langfuse, Arize, Phoenix |
| **Tracing** | OpenTelemetry, Jaeger, Tempo |
| **Metrics** | Prometheus, Grafana, Datadog |
| **Logs** | ELK, Loki, Datadog |
| **Cost tracking** | Provider dashboards, custom |
| **Drift detection** | Evidently, Arize, custom |

**Interview framing**: "The tooling matters less than the discipline. Golden sets, separate retrieval and generation metrics, judge bias awareness, online sampling, drift detection, and observability — those are the practices. Tools implement them."

## 📐 Diagram

```d2
direction: down

prod: Production traffic
obs: Observability\n(metrics, logs, traces)
sample: Sampled evaluation\n(LLM-as-judge, feedback)
analysis: Analysis\n(what's failing)
golden: Golden set updates
dev: Development\n(prompt, model, retrieval)
offline: Offline eval\n(golden set regression)
deploy: Deploy

prod -> obs -> sample -> analysis -> golden -> dev -> offline -> deploy
deploy -> prod: loop

subgraph stacks {
  metrics: Metrics\n(TTFT, TPOT, cost, tokens)
  logs: Logs\n(request, response, errors)
  traces: Traces\n(spans per step)
  drift: Drift\n(input distribution)
}
obs -> stacks
```

## 🎯 Interview Answer

**If asked: "How do you evaluate a GenAI system?"**

**Say:** Two disciplines. Evaluation answers "is the output good?" — golden sets, LLM-as-judge, offline and online. Observability answers "what is happening?" — metrics, logs, traces with AI-specific fields. For RAG, I evaluate retrieval and generation separately: recall@k and MRR for retrieval, faithfulness and answer relevance for generation. Without the split, I can't isolate whether failures come from retrieval or the model. Offline eval gates deploys; online eval samples 1–5% of traffic for continuous quality signal.

**If asked: "What is a golden set?"**

**Say:** A curated collection of input/expected-output pairs used as a regression test. 50–500 examples per task type, sourced from real production queries, edge cases from incidents, synthetic coverage, adversarial examples, and historical failures. Every prompt change, model change, or retrieval change runs against it before deploy. It's the single source of truth for quality.

**If asked: "What is LLM-as-judge and what are its biases?"**

**Say:** Using an LLM to score outputs when human evaluation is too slow or expensive. It's useful but biased. Position bias — prefers the first option in pairwise comparisons. Verbosity bias — prefers longer answers. Self-preference — prefers outputs from the same model. Sycophancy — agrees with stated preferences. To mitigate: use a different model for the judge than the generator, prefer pairwise comparisons over absolute scores, use explicit rubrics, randomize order, and calibrate against human review on a sample.

**If asked: "How do you detect drift?"**

**Say:** Drift is silent quality loss — the system runs, but quality degrades. Several types: data drift where input distribution shifts, prompt drift from inconsistent edits, model drift from provider updates, retrieval drift from stale indexes, and concept drift from real-world changes. Detection: scheduled golden set runs catch model and prompt drift. Input distribution monitoring — embedding-based — catches data drift. Recall@k monitoring catches retrieval drift. User feedback trends catch concept drift. Scheduled runs and input distribution monitoring are the two that catch most cases.

**If asked: "What do you instrument for AI observability?"**

**Say:** Traditional observability plus AI-specific signals. Traditional: metrics, logs, traces. AI-specific: TTFT and TPOT for perceived latency, token usage for cost and budget, model used for routing validation, cache hit rate for efficiency, guardrail triggers for safety, retrieval metrics for quality, faithfulness scores for grounding, cost per request for unit economics, prompt version for regression attribution, and tool calls per run for agent behavior. The three pillars are the same; the fields are AI-specific.

**If asked: "How do you trace a multi-agent system?"**

**Say:** Distributed tracing with a trace ID propagated across all agents and tool calls. Each agent is a span with duration, tokens, and cost. Inter-agent messages are spans or events. State transitions are events. LLM calls are spans with model, provider, tokens, TTFT, and TPOT. Tool calls are spans with tool name, args summary, and result status. Trace context lets you attribute quality, latency, and cost to a specific step. Without tracing, multi-agent debugging is guesswork.

**If asked: "What alerts do you set up?"**

**Say:** Quality drop — faithfulness below threshold. Cost spike — cost per request above 2× baseline. Latency regression — p95 TTFT above SLO. Cache hit drop. Escalation spike — cheap model degrading. Guardrail spike — possible attack or regression. Drift detected — input distribution shift. Error rate spike. And model version change — run golden set immediately. The point is to fire before users notice.

**If asked: "How do evaluation and observability connect?"**

**Say:** They form a feedback loop. Production traffic flows into observability. Sampled evaluation runs LLM-as-judge on 1–5% of traffic. Analysis finds what's failing. Failing cases are added to the golden set. Development makes prompt, model, or retrieval changes. Offline eval runs the golden set as a regression gate. Deploy closes the loop. The loop is what makes quality improve over time instead of degrading silently.

## 🪤 Interview Traps

- **"Evaluation is one thing."** No — retrieval and generation must be evaluated separately.
- **"LLM-as-judge is objective."** No — position bias, verbosity bias, self-preference, sycophancy.
- **"Golden set is a one-time artifact."** No — it evolves with production failures.
- **"Online eval replaces offline."** No — offline gates deploys; online catches what offline misses.
- **"Drift is a model problem."** No — data, prompt, retrieval, and concept drift all matter.
- **"Observability is logs."** No — metrics, logs, traces, plus AI-specific fields.
- **"Tracing is optional for agents."** No — it's the only way to debug multi-step systems.
- **"Alerts are nice to have."** No — users notice before you without them.
- **"Judge scores equal human judgment."** No — calibrate on a sample.
- **"Evaluation is a research concern."** No — it's a production requirement.

## 🔑 Key Interview Tips

- Say **"evaluate retrieval and generation separately"** early. It's the correct discipline and most candidates skip it.
- Name **four judge biases** — position, verbosity, self-preference, sycophancy. Most candidates know one or two.
- Say **"use a different model for the judge than the generator."** It's the mitigation for self-preference.
- For RAG metrics, name **recall@k, MRR, nDCG** for retrieval; **faithfulness, answer relevance, context relevance** for generation.
- Bring up **offline gates deploys, online catches drift.** It's the correct division.
- For drift, name the **five types** — data, prompt, model, retrieval, concept.
- Say **"AI observability is traditional observability plus AI-specific fields."** It reframes the stack correctly.
- For tracing, mention **span per step with model, tokens, TTFT, TPOT, cost.** It signals production experience.
- Describe the **feedback loop** — production → observability → sampled eval → golden set → dev → offline → deploy. It shows the practice, not just the tools.
- When asked "what's the highest-ROI eval investment?", say **"a curated golden set that runs on every deploy."** It's the single most important practice.

## ⚠️ Common Pitfalls

- **No golden set.** Guessing at quality.
- **Golden set too small or stale.** Misses regressions; doesn't reflect current distribution.
- **End-to-end eval only.** Can't isolate retrieval failures from generation failures.
- **Single judge model.** Self-preference bias inflates scores.
- **Absolute scores only.** Less stable than pairwise comparisons.
- **No rubric.** Judge interprets criteria differently each run.
- **No human calibration.** Judge scores drift from human judgment.
- **No online eval.** Drift goes unnoticed.
- **No drift detection.** Silent degradation.
- **No tracing.** Can't debug multi-step or multi-agent systems.
- **No cost observability.** Spend invisible until the bill.
- **No alerting.** Users notice before you do.
- **No feedback loop.** Failures repeat; golden set doesn't grow.
- **Evaluation without versioning.** Can't attribute regressions to changes.
- **Prompt versions not tracked.** Can't reproduce or roll back.
