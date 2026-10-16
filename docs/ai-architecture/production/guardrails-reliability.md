# 🛡️ Guardrails & Reliability

> Input/output classifiers, deterministic gates, and the success-is-silent principle.

!!! abstract "TL;DR"
    - **Guardrails** are classifiers and rules that keep inputs and outputs within policy.
    - Two positions: **input guardrails** (before the LLM) and **output guardrails** (after).
    - **Policy as gate, not filter** — enforce before the action, not after.
    - **Verification gates** are deterministic checks before side-effecting actions.
    - **Success is silent, failures are verbose** — the principle that makes agents debuggable.
    - Guardrails and reliability are the same discipline: **fail safe, fail loud, fail recoverable**.

## 🧠 Concept

### What guardrails are

**Guardrails** are the checks, classifiers, and policy rules that keep an AI system within acceptable behavior. They answer two questions:

1. **Is this input safe and allowed?** (input guardrails)
2. **Is this output safe and correct?** (output guardrails)

Guardrails are not a single tool. They're a **layer** — a set of independent checks that run at defined points in the request lifecycle.

**Interview framing**: guardrails are the policy enforcement layer of an AI system. They run before and after the model, and they fail safe by default.

### Input guardrails

Input guardrails run **before** the LLM call. They protect the model and the system from malicious or problematic inputs.

| Guardrail | What it catches | How |
|-----------|----------------|-----|
| **Prompt injection detection** | Instructions in retrieved content or user input | Classifier or pattern matching |
| **PII detection** | Personal data in the input | Regex, NER, or classifier |
| **Toxicity / abuse** | Harmful language | Classifier |
| **Jailbreak attempts** | Attempts to bypass system prompt | Classifier, pattern matching |
| **Topic restriction** | Off-domain queries | Classifier or allow-list |
| **Size limits** | Oversized inputs | Token count check |
| **Encoding anomalies** | Base64, unicode tricks | Pattern detection |
| **Rate limits** | Abuse patterns | Counter checks |

**Design principles**:

- **Run cheap checks first** — size, format, rate limits before ML classifiers
- **Fail closed** — if a check errors, reject the input
- **Log everything** — every trigger, with context, for analysis
- **Configurable policy** — thresholds change; keep them in config, not code

**Interview point**: input guardrails catch the inputs that would cause bad outputs. They're the first line of defense.

### Output guardrails

Output guardrails run **after** the LLM call, before the user sees the response.

| Guardrail | What it catches | How |
|-----------|----------------|-----|
| **Format validation** | Malformed JSON, missing fields | Schema validation |
| **Citation accuracy** | Claims without sources | Cross-check with retrieved context |
| **PII leak** | Model outputting sensitive data | Classifier, regex |
| **Toxicity** | Harmful language | Classifier |
| **Hallucination** | Claims not in context | Faithfulness check |
| **Policy violation** | Regulated content | Classifier |
| **System prompt leak** | Model revealing instructions | Pattern matching |
| **Brand safety** | Off-brand language | Classifier |

**Design principles**:

- **Validate structure first** — cheap and deterministic
- **Check semantics second** — classifiers
- **Fail closed** — if output fails, return safe fallback, not the raw output
- **Log triggers with context** — for debugging and policy tuning

**Interview framing**: output guardrails are the last chance to catch problems before they reach the user. They must be deterministic where possible.

### Policy as gate, not filter

The most important guardrail design principle:

**Enforce policy *before* the action, not *after*.**

This is the same principle as authorization in traditional systems: check permissions before executing business logic, not after.

| Approach | Example | Risk |
|----------|---------|------|
| **Filter after** | Run the tool, then check if it was allowed | Effect already happened |
| **Gate before** | Check permission, then run the tool | Effect prevented |

**Where gates apply**:

- **Tool calls** — verify the tool is allowed before executing
- **Data access** — filter by tenant before retrieval
- **Actions** — check policy before side effects
- **Content** — classify before publishing

**Interview point**: "Policy as gate, not filter. The same rule as auth before business logic. If you filter after, the effect already happened."

### Verification gates

A **verification gate** is a deterministic check that must pass before a side-effecting action proceeds.

**Why deterministic**: LLMs are probabilistic. "Be careful" is not a policy. A gate is.

| Gate type | Example |
|-----------|---------|
| **Schema** | JSON must parse and match schema |
| **Completeness** | All required fields present |
| **Range** | Numeric values within bounds |
| **Reference** | IDs must exist in the system |
| **Permission** | Identity must have access |
| **Budget** | Cost must be within limit |
| **Rate** | Rate limit not exceeded |
| **Idempotency** | Key must not have been used |
| **Consistency** | State must satisfy invariants |

**Gate design**:

1. **Deterministic** — same input always produces the same decision
2. **Fast** — milliseconds, not seconds
3. **Fail closed** — if the gate errors, reject
4. **Logged** — every gate evaluation is recorded
5. **Testable** — unit tests per gate

**Interview framing**: "A verification gate is a deterministic check before a side effect. If the gate can't run, the action doesn't proceed. Fail closed."

### The compounding failure problem (reliability)

The single most important number in production AI:

> If each step succeeds 95% of the time, a 20-step task succeeds `0.95^20 ≈ 36%`.

Reliability compounds **multiplicatively** and **down**. You can't prompt your way out of arithmetic.

**Reliability patterns**:

| Pattern | Purpose |
|---------|---------|
| **Retries with backoff** | Handle transient failures |
| **Circuit breakers** | Stop hitting failing dependencies |
| **Timeouts** | Bound waits |
| **Bulkheads** | Isolate failures |
| **Idempotency keys** | Safe retries |
| **Checkpoints** | Resumability |
| **Fallbacks** | Degrade gracefully |
| **Verification gates** | Prevent bad actions |
| **Caps** | Bound loops and cost |

**Interview point**: "Reliability compounds. I use checkpoints, verification gates, retries with backoff, circuit breakers, and idempotency keys. These are the same patterns I'd use for any distributed system."

### Success is silent, failures are verbose

A design principle for agent and AI system observability:

**Successful steps produce compact, structured output. Failed steps produce rich diagnostics.**

**Why this works**:

- You can scan a run's log and immediately see where it failed
- Successful runs don't drown you in detail
- Failures include enough context to debug without re-running

**What verbose failure looks like**:

| Field | Content |
|-------|---------|
| **Step** | Which step failed |
| **Input** | What was passed in |
| **Expected** | What was expected |
| **Actual** | What happened |
| **Reason** | Classification of the failure |
| **Remediation** | Hint for the fix |
| **Context** | Relevant state, tokens, cost |

**Interview framing**: "Success is silent, failures are verbose. Successful steps log compactly; failures log with full context. It's the principle that makes agent debugging tractable."

### Guardrails vs. reliability

They're related but distinct:

| Aspect | Guardrails | Reliability |
|--------|-----------|-------------|
| **Purpose** | Policy compliance | System uptime and correctness |
| **Focus** | Inputs and outputs | Steps and dependencies |
| **Examples** | Injection detection, PII | Retries, circuit breakers |
| **Failure mode** | Reject or sanitize | Retry, fallback, or fail |
| **Position** | Before/after LLM | Around every step |

They overlap: verification gates are both (policy + reliability). Fallbacks are both (degrade safely + stay available).

**Interview framing**: guardrails are policy; reliability is uptime. Both matter; both use the same discipline: fail safe, fail loud, fail recoverable.

### The four reliability properties

Every production AI system should have these:

| Property | What it means | How |
|----------|--------------|-----|
| **Fail safe** | On error, do nothing harmful | Gates fail closed |
| **Fail loud** | On error, log verbosely | Rich failure logging |
| **Fail recoverable** | On error, resume from checkpoint | State persisted per step |
| **Fail bounded** | On error, don't cascade | Circuit breakers, caps |

**Interview point**: "Fail safe, fail loud, fail recoverable, fail bounded. Every production system needs all four."

### Guardrail failure modes

Guardrails can fail in predictable ways:

| Failure | Cause | Fix |
|---------|-------|-----|
| **False positive** | Overly strict classifier | Tune thresholds on golden set |
| **False negative** | Classifier missed the case | Add patterns, retrain |
| **Latency overhead** | Classifier too slow | Async where possible; cheap-first |
| **Cost overhead** | Every check is an LLM call | Use local classifiers; cache |
| **Gate deadlock** | Gate depends on unavailable service | Timeout + fail closed |
| **Silent bypass** | Guardrail not enforced on some path | Centralize enforcement |
| **Policy drift** | Policy changed in code, not config | Config-driven policy |
| **Double enforcement** | Same check runs twice | Pipeline design |
| **Missing logs** | Trigger not recorded | Structured logging |
| **No feedback** | Triggers not analyzed | Weekly review of trigger patterns |

**Interview framing**: "Guardrails fail like any other system. False positives and false negatives need tuning on a golden set. Latency and cost overhead need cheap-first ordering. The worst failure is silent bypass — a path that doesn't enforce policy."

### Common guardrail patterns

| Pattern | When to use |
|---------|------------|
| **Input classifier** | Detect prompt injection, toxicity, off-topic |
| **Output classifier** | Detect PII, toxicity, brand violations |
| **Schema validation** | Structured output must parse |
| **Citation check** | RAG answers must cite sources |
| **Faithfulness check** | Answers must be grounded in context |
| **Tenant filter** | Enforce isolation at query time |
| **Tool allow-list** | Restrict which tools an agent can call |
| **Approval gate** | Human approves high-risk actions |
| **Rate limit** | Bound per-user and per-tenant usage |
| **Budget cap** | Bound token and cost spend |
| **Circuit breaker** | Stop calling failing dependencies |
| **Timeout** | Bound waits |
| **Idempotency key** | Safe retries |
| **Checkpoint** | Resumability |

**Interview point**: these are not alternatives. A production system uses multiple patterns together, each at a different layer.

### The reliability stack for AI systems

```
┌───────────────────────────────────────────┐
│         Policy & guardrails               │
│  input classifiers, output classifiers    │
│  schema validation, citation check        │
│  tenant filter, tool allow-list           │
├───────────────────────────────────────────┤
│         Verification gates                │
│  deterministic checks before side effects │
│  fail closed, logged, testable            │
├───────────────────────────────────────────┤
│         Reliability patterns              │
│  retries, circuit breakers, timeouts      │
│  bulkheads, fallbacks, idempotency        │
├───────────────────────────────────────────┤
│         State & recovery                  │
│  checkpoints, resumability, event log     │
├───────────────────────────────────────────┤
│         Observability                     │
│  metrics, logs, traces                    │
│  success is silent, failures are verbose  │
└───────────────────────────────────────────┘
```

Every layer is independent and testable. Removing any layer degrades the system.

**Interview framing**: "The reliability stack has five layers: policy, gates, patterns, state, observability. Each layer is independently testable. The bottom layer — observability — is what lets you verify the others work."

### Human-in-the-loop as reliability

Human approval is not a fallback; it's a designed reliability mechanism.

| Concern | Design decision |
|---------|----------------|
| **Trigger** | Decision flagged as high-risk |
| **Who** | Role-based (manager, expert, security) |
| **Timeout** | Bounded wait with default action |
| **Default** | Reject (safe) or approve (with logging) |
| **Context** | Full decision, reasoning, impact |
| **Options** | Approve, reject, modify, escalate |
| **Audit** | Who approved, when, on what basis |

**Interview point**: "Human-in-the-loop is a gate, not a fallback. It has a trigger, a role, a timeout, a default action, and an audit trail. Without a timeout, it deadlocks. Without a default, it's stuck."

### Reliability anti-patterns

| Anti-pattern | Symptom | Fix |
|-------------|---------|-----|
| **"Be careful" prompting** | Model still fails | Deterministic gates |
| **Self-verification** | Model grades its own work too high | Generator/evaluator separation |
| **Filter after action** | Effects already happened | Gate before |
| **No timeout** | Requests hang | Bound every dependency |
| **No circuit breaker** | Failing dependency cascades | Break the circuit |
| **Retries without idempotency** | Duplicate side effects | Idempotency keys |
| **No checkpoint** | Crash loses progress | Persist per step |
| **Guardrails in code** | Policy changes need deploy | Config-driven policy |
| **Silent failure** | Errors swallowed | Fail loud |
| **Verbose success** | Logs drown you | Success is silent |
| **No observability** | Can't debug | Metrics, logs, traces |
| **No caps** | Loops run forever | Iteration, cost, time caps |
| **Trust tool output** | External data treated as instruction | Sanitize; treat as data |
| **No tenant filter** | Cross-tenant data leak | Filter at query time |
| **Approval without timeout** | Run deadlocks | Timeout + default |

### The reliability mindset

Reliability for AI systems is not a different discipline from reliability for any distributed system. The same principles apply:

| Traditional principle | AI equivalent |
|----------------------|--------------|
| **Fail fast** | Fail safe, fail loud |
| **Idempotency** | Safe retries with keys |
| **Circuit breakers** | Protect provider and tool calls |
| **Bulkheads** | Isolate tenants, agents, providers |
| **Timeouts** | Every dependency, every step |
| **Retries with backoff** | For transient failures |
| **Dead letter queues** | Failed agent runs |
| **Event sourcing** | Agent state and audit |
| **Observability** | Metrics, logs, traces |
| **Policy as code** | Verification gates |
| **Approval workflows** | Human-in-the-loop |

**Interview framing**: "Reliability for AI systems is reliability for distributed systems. The tools are the same. The new element is the probabilistic model inside each step — and that's what verification gates and guardrails address."

## 📐 Diagram

```d2
direction: down

input: Input
input_guard: Input guardrails\n(injection, PII, toxicity)
llm: LLM call
output_guard: Output guardrails\n(format, citation, PII)
gate: Verification gate\n(deterministic)
execute: Execute action
audit: Audit log
output: Output

input -> input_guard -> llm -> output_guard -> gate -> execute -> audit -> output
gate -> reject: fail
reject: Rejected\n(fail closed)
gate -> approval: high risk
approval: Human approval
approval -> execute: approved
approval -> reject: rejected / timeout

reliability: Reliability patterns\n(retries, CB, timeout)
reliability -> llm: wraps
reliability -> execute: wraps
```

## 🎯 Interview Answer

**If asked: "What are guardrails?"**

**Say:** Guardrails are classifiers and policy rules that keep inputs and outputs within acceptable behavior. Input guardrails run before the LLM and catch prompt injection, PII, toxicity, jailbreaks, off-topic queries, oversized inputs, and rate limits. Output guardrails run after and catch malformed formats, missing citations, PII leaks, toxicity, hallucinations, and policy violations. They're not a single tool — they're a layer with independent checks at defined points. The principle is fail closed: if a guardrail errors, reject, don't proceed.

**If asked: "What does 'policy as gate, not filter' mean?"**

**Say:** Enforce policy before the action, not after. It's the same principle as authorization before business logic. If you filter after, the effect already happened — the email was sent, the record was modified, the tool executed. A gate checks permission, budget, rate limit, and idempotency before the action proceeds. If the gate can't run, the action doesn't happen.

**If asked: "What is a verification gate?"**

**Say:** A deterministic check that must pass before a side-effecting action. Deterministic because LLMs are probabilistic — "be careful" is not a policy, a gate is. Common gates: schema validation, completeness, range checks, reference checks, permission checks, budget checks, rate limits, idempotency, and consistency invariants. A gate must be deterministic, fast, fail closed, logged, and unit-testable. If the gate can't run, the action doesn't proceed.

**If asked: "How do you make a GenAI system reliable?"**

**Say:** Five layers. Policy and guardrails for compliance. Verification gates before side effects. Reliability patterns — retries with backoff, circuit breakers, timeouts, bulkheads, fallbacks, idempotency keys. State and recovery — checkpoints, resumability, event log. And observability — metrics, logs, traces, with the principle that success is silent and failures are verbose. Every layer is independent and testable. The numbers matter: if each step succeeds 95%, a 20-step task succeeds only 36%. You can't prompt your way out of arithmetic — you architect out of it.

**If asked: "What does 'success is silent, failures are verbose' mean?"**

**Say:** Successful steps log compact, structured output. Failed steps log with full context — step, input, expected, actual, reason, remediation, and relevant state. The purpose is debuggability: you can scan a run's log and immediately see where it failed, without drowning in detail from successful steps. It's the principle that makes agent debugging tractable.

**If asked: "How do you handle human-in-the-loop?"**

**Say:** As a designed gate, not a fallback. It has a trigger — decisions flagged high-risk. A role — manager, domain expert, security. A timeout — bounded wait. A default action — typically reject, sometimes proceed with logging. Full context — decision, reasoning, impact. Options — approve, reject, modify, escalate. And an audit trail — who approved, when, on what basis. Without a timeout, it deadlocks. Without a default, the run hangs forever.

**If asked: "What's the biggest reliability mistake in GenAI systems?"**

**Say:** Self-verification. Letting the same model instance grade its own work. Models score their own output too high — self-evaluation bias. The fix is generator/evaluator separation: a different model instance, or better, a deterministic gate. The second biggest mistake is "be careful" prompting. It doesn't work. Verification gates work. And the third is filtering after the action instead of gating before it.

## 🪤 Interview Traps

- **"Guardrails are one thing."** No — input and output, multiple checks.
- **"LLM-as-judge is verification."** No — it's evaluation. Verification gates are deterministic.
- **"Filtering after is fine."** No — the effect already happened.
- **"Be careful fixes reliability."** No — it doesn't. Deterministic gates do.
- **"Self-verification is acceptable."** No — self-evaluation bias. Separate generator and evaluator.
- **"Retries are enough."** No — retries without idempotency duplicate effects.
- **"Human-in-the-loop is a fallback."** No — it's a gate with trigger, role, timeout, default, and audit.
- **"Guardrails in code is fine."** No — policy changes need config-driven enforcement.
- **"Success logging should be verbose."** No — success is silent, failures are verbose.
- **"Reliability is a new discipline."** No — it's the same distributed systems discipline applied to a probabilistic core.

## 🔑 Key Interview Tips

- Lead with **"policy as gate, not filter."** It's the most important guardrail principle and interviewers recognize it.
- Say **"verification gates are deterministic."** It distinguishes gates from LLM evaluation and shows you understand the difference.
- Quote the compounding reliability number: **`0.95^20 ≈ 36%`**. It lands and it's memorable.
- Name the **four reliability properties** — fail safe, fail loud, fail recoverable, fail bounded. It's a clean framework.
- Say **"success is silent, failures are verbose."** It's the operational principle for agent debuggability.
- Mention **generator/evaluator separation** and **self-evaluation bias**. Most candidates don't know agents overrate their own output.
- For human-in-the-loop, list **trigger, role, timeout, default, audit.** Most candidates forget the timeout and default.
- Say **"guardrails fail like any system"** and name false positives, false negatives, and silent bypass. It shows you've operated them.
- Frame reliability as **distributed systems reliability applied to a probabilistic core**. It signals your backend experience transfers.
- For the reliability stack, name **five layers** — policy, gates, patterns, state, observability. It signals architectural thinking.

## ⚠️ Common Pitfalls

- **No input guardrails.** Prompt injection, PII, and abuse reach the model.
- **No output guardrails.** Malformed, unsafe, or hallucinated output reaches the user.
- **Filter after action.** Effects already happened. Gate before.
- **"Be careful" in prompt.** Doesn't work. Use deterministic gates.
- **Self-verification.** Model grades its own work too high.
- **No timeout on human approval.** Run deadlocks.
- **No default action on approval timeout.** Run hangs forever.
- **Guardrails in code.** Policy changes need deploys.
- **No idempotency keys.** Retries duplicate effects.
- **No circuit breaker.** Failing dependency cascades.
- **No checkpoints.** Crash loses progress.
- **No caps.** Loops run forever; cost spirals.
- **Verbose success logging.** Logs drown you; failures hidden.
- **Silent failure.** Errors swallowed; nothing to debug.
- **No audit trail.** Can't reconstruct decisions.
- **Trusting tool output.** External data treated as instruction.
- **No tenant filter at query time.** Cross-tenant data leak.
- **Guardrail bypass path.** Some route doesn't enforce policy.
