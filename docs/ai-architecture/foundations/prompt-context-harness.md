# 🧠 Prompt, Context & Harness

> The three-layer stack that defines modern AI system design — prompt (how you ask), context (what the model sees), harness (what happens after).

!!! abstract "TL;DR"
    - **Prompt** is *how* you ask.
    - **Context** is *what the model sees* when it answers.
    - **Harness** is *what happens after* the model decides.
    - The industry has shifted: 2023 was prompt engineering, 2024 was context engineering, 2026 is harness engineering.
    - An **agent = model + harness**. Remove the harness and you have a chatbot, not a system.

## 🧠 Concept

Most engineers entering AI treat the LLM call as the system. It is not. The LLM call is one component — a probabilistic one — inside a deterministic shell. The shell is what makes the system enterprise-grade. That shell has three layers, and interviewers use them to test depth.

### The three layers

| Layer | Question it answers | Owned by | Failure mode if missing |
|-------|--------------------|----------|------------------------|
| **Prompt** | *How do I phrase this request?* | Prompt engineer | Ambiguous output, format drift |
| **Context** | *What information does the model see?* | Context engineer / architect | Hallucination, staleness, context rot |
| **Harness** | *What happens after the model decides?* | Architect | Silent corruption, runaway cost, unsafe actions |

The layers stack. A great prompt inside a garbage context produces garbage. A great prompt and great context inside a missing harness produces a demo, not a product.

### Layer 1 — Prompt

Prompt engineering is the craft of shaping a single request: instructions, format, examples, role, tone. The techniques are well understood:

- **Zero-shot** — instruction only
- **Few-shot** — instruction + 2–5 examples
- **Chain-of-Thought** — "think step by step"
- **ReAct** — Thought → Action → Observation interleaving (the basis of agents)
- **Structured output** — force JSON, then validate

Prompt engineering is necessary but no longer sufficient. It plateaus quickly. Once you have a good prompt, the next 80% of quality comes from *what the model sees*.

### Layer 2 — Context

Context is everything the model sees on a single call: system prompt, conversation history, retrieved documents, tool definitions, tool results, user message. Context engineering is the discipline of **curating that window** so the model has exactly the information it needs — no more, no less.

Why "no more"? Because of **context rot**: as the context fills, model accuracy degrades. Chroma's research across 18 frontier models found performance drops significantly on long inputs, even when the model claims a 1M-token window. The practical ceiling for coding tasks is around 100K tokens, regardless of advertised size. Advertised context window ≠ usable context window.

Three strategies tame long-horizon context:

1. **Compaction** — summarize the history, restart with the summary
2. **Structured note-taking** — persist state to files or a DB outside the window
3. **Sub-agent decomposition** — isolate subtasks in their own clean contexts

For cross-session work, full context resets with structured handoffs beat compaction, because compaction carries context rot forward. This is a classic interview question.

### Layer 3 — Harness

The harness is every piece of code, configuration, and execution logic that is **not the model**: tool execution, retries, state management, guardrails, verification gates, human-in-the-loop injection points, cost controls, audit logging.

The industry shorthand is **Agent = Model + Harness**. The model decides; the harness makes the decision *safe, observable, and recoverable*.

Why the harness matters — the compounding reliability problem:

> If a single step succeeds 95% of the time, a 20-step agent succeeds `0.95^20 ≈ 36%` of the time.

You cannot prompt your way out of this. You architect out of it: checkpoints, rollbacks, verification gates, deterministic checks before side-effecting actions, and human approval for high-risk steps. This is where your backend instincts — idempotency, dead-letter queues, circuit breakers, state machines — transfer directly.

### The 2023 → 2026 arc

| Year | Dominant discipline | What it optimized |
|------|--------------------|--------------------|
| 2023 | Prompt engineering | The wording of a single request |
| 2024 | Context engineering | What the model sees per call |
| 2026 | Harness engineering | What happens around and after the call |

The reason for the shift: raw model capability is hitting a scaling wall. The leverage moved to the layer *around* the model. The hard problems in applied AI are the ones operating systems have always had — concurrency, state, policy, identity, failure recovery. Which is good news for you.

## 📐 Diagram

```d2
direction: right

user: User / Client
prompt: Prompt Layer\n(how you ask)
context: Context Layer\n(what the model sees)
model: LLM\n(probabilistic core)
harness: Harness Layer\n(what happens after)

user -> prompt: request
prompt -> context: shaped request
context -> model: assembled window
model -> harness: decision / tool call
harness -> user: verified, safe result

harness -> context: feedback / retry
harness -> model: re-prompt on failure

harness_stack: {
  label: "Inside the Harness"
  tools: Tool execution
  retries: Retries + backoff
  state: State store / checkpoints
  guard: Guardrails + verification gates
  hitl: Human-in-the-loop
  audit: Audit log + cost tracking
}
```

## 🎯 Interview Answer

**If asked: "What's the difference between prompt engineering, context engineering, and harness engineering?"**

**Say:** They're layers of the same system. Prompt engineering is how you phrase a single request. Context engineering is what the model actually sees on that call — system prompt, retrieved docs, history, tool results — and curating it, because context rot degrades accuracy as the window fills. Harness engineering is everything after the model decides: tool execution, verification, retries, checkpoints, human-in-the-loop, audit. The industry shorthand is *Agent = Model + Harness*. Prompt engineering plateaued; the leverage moved to context and harness.

**If asked: "Why does a 95% reliable agent fail in production?"**

**Say:** Reliability compounds multiplicatively. `0.95^20` is about 36% for a 20-step task. You can't prompt your way out of that — you architect out of it with checkpoints, rollbacks, verification gates before side effects, and human approval at high-risk steps. That's the harness.

**If asked: "What is context rot?"**

**Say:** Model accuracy degrades as the context window fills, even on models that advertise 1M tokens. Chroma's research across 18 frontier models showed significant degradation on long inputs. The practical ceiling for coding tasks is around 100K tokens. That's why context engineering — retrieval precision, compaction, sub-agents — matters more than the advertised window size.

## 🪤 Interview Traps

- **"Context is the prompt."** No — the prompt is a *subset* of context. Context includes retrieved docs, history, tool definitions, and tool results.
- **"A harness is the agent."** No — the harness is what *makes* the model into an agent. `Agent = Model + Harness`.
- **"An agent is a chatbot with tools."** A chatbot with tools is a chatbot with tools. An agent has a harness: state, retries, verification, recovery.
- **"Bigger context window = better."** Advertised ≠ usable. Context rot is real and measurable.
- **"Compaction is always the answer."** For cross-session work, full resets with structured handoffs beat compaction because compaction carries rot forward.
- **"Prompt engineering is dead."** It's table stakes, not dead. It just isn't the differentiator anymore.

## 🔑 Key Interview Tips

- Lead with the three-layer model in any AI architecture answer. It signals you think in systems, not tricks.
- Quote the compounding reliability number (`0.95^20 ≈ 36%`) — it lands hard and is memorable.
- Bring up **context rot** unprompted. Most candidates don't know it exists.
- Frame the harness as **OS-like concerns**: concurrency, state, policy, identity, recovery. This resonates with backend interviewers.
- Tie back to your background: **Resilience4j, Kafka, Spring Security, virtual threads** — the harness is just your existing toolkit applied to a probabilistic core.
- When asked "how do you improve output quality?", answer in layers: better prompt → better context → better harness. Most candidates stop at layer one.

## ⚠️ Common Pitfalls

- **Treating the LLM call as the system.** It's one component. The system is the shell around it.
- **Over-stuffing the context.** More retrieved docs ≠ better answers. Precision beats volume.
- **No verification before side effects.** "Be careful" in the prompt does not work. Deterministic gates do.
- **Self-evaluation as verification.** Agents score their own output too high. Separate generator from evaluator.
- **No checkpointing.** A 30-minute agent run that dies at step 28 with no state is a 30-minute loss.
- **No cost controls.** Runaway loops burn tokens silently. Cap iterations, cap tokens, log spend per session.
- **Skipping the audit trail.** When compliance asks "why did the agent do that?", you need a reconstructable chain.
