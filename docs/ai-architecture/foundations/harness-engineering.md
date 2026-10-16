# 🛡️ Harness Engineering

> Agent = Model + Harness. Verification gates, checkpointing, and the compounding reliability problem.

!!! abstract "TL;DR"
    - **Agent = Model + Harness.** The model decides; the harness makes the decision safe, observable, and recoverable.
    - The harness is every piece of code, config, and execution logic that is *not* the model.
    - Reliability **compounds multiplicatively**: `0.95^20 ≈ 36%` for a 20-step agent.
    - You cannot prompt your way out of this. You architect out of it.
    - The hard problems in applied AI are OS problems: concurrency, state, policy, identity, recovery.
    - The biggest harness failure mode is **verification** — "be careful" doesn't work; deterministic gates do.

## 🧠 Concept

### The equation

**Agent = Model + Harness.**

The model is the probabilistic core. The harness is everything around it: tool execution, retries, state management, guardrails, verification gates, human-in-the-loop injection points, cost controls, audit logging.

Remove the harness and you have a chatbot, not a system. This is the single most important framing in applied AI architecture.

### What the harness owns

| Concern | Question it answers | Without it |
|---------|--------------------|-----------|
| **Tool execution** | How does the model act on the world? | Model can only talk |
| **Retries + backoff** | What if the LLM call fails or rate-limits? | Flaky, expensive failures |
| **State store** | Where does agent state live between steps? | No resumability |
| **Checkpointing** | Can we restart from step N? | A 30-min run dies at step 28 |
| **Verification gates** | Is this decision safe to execute? | Silent corruption, unsafe actions |
| **Human-in-the-loop** | When must a human approve? | High-risk actions execute unchecked |
| **Guardrails** | Input/output classifiers, policy enforcement | Prompt injection, PII leaks |
| **Cost controls** | Iteration caps, token budgets, spend logging | Runaway loops burn money silently |
| **Audit log** | Why did the agent do that? | No reconstructable chain for compliance |
| **Idempotency** | Can we safely retry a side-effecting tool? | Duplicate payments, duplicate emails |

### The compounding reliability problem

This is the number that wins interviews:

> If a single step succeeds 95% of the time, a 20-step agent succeeds `0.95^20 ≈ 36%` of the time.

Even at 99% per step, a 20-step task is `0.99^20 ≈ 82%`. At 50 steps, `0.99^50 ≈ 60%`. Reliability **compounds multiplicatively**, and it compounds *down*.

You cannot prompt your way out of this. "Be careful" and "double-check your work" do not fix arithmetic. You architect out of it:

- **Checkpoints** after every step, so failures are recoverable
- **Verification gates** before side-effecting actions, so bad decisions don't execute
- **Retries with backoff** for transient failures
- **Circuit breakers** to stop hammering a failing dependency
- **Human approval** for high-risk steps
- **Idempotency keys** so retries don't duplicate effects

This is exactly the toolkit you already use for distributed systems. The harness is the OS around a stochastic CPU.

### Verification: the biggest harness failure mode

In a benchmark of 105 multi-file coding tasks, the strongest pairing produced work that was both correct and secure only **15.2% of the time**.

Telling the agent "be careful" does not work. What works:

- **Deterministic gates** — compile, run tests, lint, type-check, schema-validate — before any action that commits state.
- **Generator / evaluator separation** — never let the same model instance grade its own work. Self-evaluation bias inflates scores.
- **Policy as gate** — authorization checks *before* the tool call, not filtering after. Same rule as putting auth before business logic, not after.
- **Fail closed** — if verification cannot run, the action does not execute.

### Why this is exploding now

Raw model capability is hitting a scaling wall. The leverage moved to the layer *around* the model: reasoning, memory, tooling, harnesses.

The field is discovering that the hard problems in applied AI are the ones operating systems have always had:

- **Concurrency** — multiple agents, shared state, race conditions
- **State** — what's authoritative, what's derived, what's persistent
- **Policy** — who's allowed to do what, enforced where
- **Identity** — which agent acted, on whose behalf
- **Failure recovery** — checkpoints, rollbacks, resumability

Twelve years of backend architecture is twelve years of harness engineering under a different name.

### The harness as a state machine

The most important harness design principle: **the LLM decides *within* states, not *state transitions***.

```
   ┌──────────┐   tool call   ┌───────────┐   verify    ┌───────────┐
   │ PLANNING ├──────────────►│ EXECUTING ├────────────►│ VERIFYING │
   └────▲─────┘               └───────────┘             └─────┬─────┘
        │                                                     │
        │              ┌──────────┐   approve                 │
        └──────────────┤ APPROVAL │◄──────────────────────────┘
                       └──────────┘
                            │ reject
                            ▼
                       ┌──────────┐
                       │  FAILED  │
                       └──────────┘
```

The LLM picks *which tool* inside `EXECUTING`. The harness decides *whether to move to `VERIFYING`, `APPROVAL`, or `FAILED`*. This is deterministic control flow with probabilistic decisions inside it — the only pattern that survives production.

### The six-layer harness architecture

A useful decomposition for interviews:

| Layer | Purpose | Example concerns |
|-------|---------|-----------------|
| **1. Model layer** | The probabilistic core | Provider, model, sampling params |
| **2. Context layer** | What the model sees | Retrieval, history, ordering, budget |
| **3. Action layer** | How the model acts | Tool execution, MCP, sandboxing |
| **4. State layer** | What persists | Checkpoints, memory, resumability |
| **5. Control layer** | When to proceed | Verification gates, approval, policy |
| **6. Observability layer** | What happened | Audit log, cost tracking, tracing, metrics |

Each layer is independently testable. Each layer fails independently. Interviewers love this decomposition because it forces concrete answers instead of hand-waving.

### Success is silent, failures are verbose

A design principle borrowed from build pipelines and CI/CD:

- **Successful** steps produce compact, structured output
- **Failed** steps produce rich diagnostics — inputs, decision, expected vs. actual, remediation hint

This is what makes agent debugging tractable. If every step logs equally verbose output, you drown. If failures are rich and successes are terse, you scan fast and drill deep.

## 📐 Diagram

```d2
direction: down

request: Agent Request

harness: Harness {
  load: Load / init state
  checkpoint: Checkpoint
  call_model: Call model\n(circuit-broken, retried)
  verify: Verify decision\n(deterministic gates)
  approve: Approval needed?
  execute: Execute tool\n(idempotent)
  audit: Audit log\n(Kafka)
  advance: Advance state
}

request -> harness.load
harness.load -> harness.checkpoint
harness.checkpoint -> harness.call_model
harness.call_model -> harness.verify
harness.verify -> harness.approve: pass
harness.verify -> harness.checkpoint: reject (retry)
harness.approve -> hitl: yes
harness.approve -> harness.execute: no
hitl: Human-in-the-loop
hitl -> harness.execute: approved
hitl -> harness.checkpoint: rejected
harness.execute -> harness.audit
harness.audit -> harness.advance
harness.advance -> harness.checkpoint: not terminal
harness.advance -> done: terminal

done: Terminal state
```

## 🎯 Interview Answer

**If asked: "What is a harness?"**

**Say:** Agent = Model + Harness. The harness is every piece of code, configuration, and execution logic that isn't the model — tool execution, retries, state management, guardrails, verification gates, human-in-the-loop, cost controls, audit logging. The model decides; the harness makes the decision safe, observable, and recoverable. Remove the harness and you have a chatbot, not a system.

**If asked: "Why does a 95% reliable agent fail in production?"**

**Say:** Reliability compounds multiplicatively. `0.95^20 ≈ 36%` for a 20-step task. Even at 99% per step, a 50-step task is only ~60%. You can't prompt your way out of arithmetic. You architect out of it with checkpoints, verification gates before side effects, retries with backoff, idempotency keys, and human approval for high-risk steps.

**If asked: "What's the biggest harness failure mode?"**

**Say:** Verification. In a 105-task multi-file coding benchmark, the strongest model pairing produced work that was both correct and secure only 15.2% of the time. Telling the agent "be careful" doesn't work. You need deterministic gates — compile, test, lint, schema-validate — before any action that commits state, plus generator/evaluator separation so the model doesn't grade its own work.

**If asked: "Why is harness engineering suddenly the hot topic?"**

**Say:** Because raw model capability is hitting a scaling wall. The leverage moved to the layer around the model. The field is rediscovering that the hard problems in applied AI — concurrency, state, policy, identity, failure recovery — are the same problems operating systems have always had. Backend architects are well-positioned for exactly this.

**If asked: "How do you design agent control flow?"**

**Say:** Explicit state machines, not emergent behavior. The LLM decides *within* states — which tool to call, what arguments — but the harness decides *state transitions*: move to verification, request approval, retry, or fail. Deterministic control flow with probabilistic decisions inside it.

**If asked: "How do you decompose the harness?"**

**Say:** Six layers: model, context, action, state, control, observability. Each is independently testable and fails independently. That decomposition forces concrete answers instead of hand-waving.

## 🪤 Interview Traps

- **"A harness is the agent."** No — the harness is what *makes* the model into an agent. `Agent = Model + Harness`.
- **"Better prompts fix reliability."** Prompts don't fix arithmetic. `0.95^20` is still 36%.
- **"The model should verify its own output."** Self-evaluation bias. Separate generator from evaluator.
- **"Verification is a filter after the action."** No — it's a gate *before* the action. Auth before business logic, not after.
- **"Retries are enough."** Retries without idempotency duplicate side effects. Retries without backoff amplify load.
- **"Human-in-the-loop is a fallback."** It's a designed injection point at specific, high-risk transitions.
- **"The harness is boilerplate."** The harness is the product. The model is a dependency.

## 🔑 Key Interview Tips

- Lead with **Agent = Model + Harness**. It's the cleanest framing and immediately signals systems thinking.
- Quote `0.95^20 ≈ 36%`. It's memorable and it reframes the problem from "prompting" to "architecture."
- Say **"policy as gate, not filter."** It's the same principle as putting auth before business logic — interviewers recognize the parallel.
- Bring up **generator/evaluator separation** and self-evaluation bias. Most candidates don't know agents overrate their own output.
- Frame harness problems as **OS problems**: concurrency, state, policy, identity, recovery. This lands hard with backend interviewers.
- Mention **checkpointing + idempotency keys** together. One is resumability, the other is safe retry. They're complementary.
- Use the phrase **"deterministic control flow with probabilistic decisions inside."** It's the single best one-line description of a well-designed harness.
- Offer the **six-layer decomposition** (model / context / action / state / control / observability) when asked for architecture. It signals you can break a system into independently testable parts.
- Say **"success is silent, failures are verbose."** It shows you understand agent debuggability.

## ⚠️ Common Pitfalls

- **No checkpointing.** A long agent run that dies near the end with no persisted state is a total loss.
- **No verification before side effects.** "Be careful" doesn't work. Deterministic gates do.
- **Self-verification.** The same model instance grading its own work inflates quality scores.
- **Retries without idempotency.** Duplicate payments, duplicate emails, duplicate tickets.
- **No circuit breaker around LLM calls.** A degraded provider becomes a cascading outage.
- **No iteration cap.** A confused agent loops forever, burning tokens silently.
- **No audit trail.** When compliance asks "why did the agent do that?", you need a reconstructable chain.
- **Approval as an afterthought.** Human-in-the-loop must be designed into specific state transitions, not bolted on.
- **Implicit state.** If state lives only in the prompt, there is no resumability and no observability.
- **Verbose success logging.** If every step logs equally, you drown. Successes should be terse; failures should be rich.
