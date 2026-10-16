# 🧠 LLM Mental Model

> Transformers, attention, sampling, hallucination, and why bigger context is not better.

!!! abstract "TL;DR"
    - An LLM is a **next-token predictor** — it samples the most plausible continuation, not the truth.
    - **Transformers** and **attention** are why it works at scale, not why it's correct.
    - **Temperature**, **top-p**, and **top-k** control randomness. Lower = deterministic, higher = creative.
    - **Hallucination** is a feature of the architecture, not a bug — the model always produces *something*.
    - **Context window ≠ memory.** The model has no memory between calls; context is its entire working state.
    - Bigger context ≠ better answers. Attention degrades as context grows (context rot).

## 🧠 Concept

### What an LLM actually is

At its core, a Large Language Model is a **next-token predictor**. Given a sequence of tokens, it outputs a probability distribution over the next token. That's it. Everything else — reasoning, coding, summarizing, tool calling — emerges from that single operation, repeated.

This is the most important framing for interviews. When someone asks "how does the model know X?", the honest answer is: it doesn't *know* anything. It has learned statistical patterns from training data that make certain continuations more probable than others.

Key implication: **the model always produces an output.** There is no "I don't know" state built into the architecture. If you don't give it a way to say "insufficient context," it will invent a plausible answer. This is why guardrails, retrieval, and verification exist.

### Tokens, not words

The model doesn't see characters or words. It sees **tokens** — subword units produced by a tokenizer (BPE, SentencePiece, tiktoken).

- "unbelievable" might be `un` + `believ` + `able` → 3 tokens
- "Java" might be 1 token
- "ChatGPT" might be 2 tokens

Why it matters:

- **Cost** is measured in tokens (input + output)
- **Latency** scales with output tokens
- **Context limits** are token counts, not word counts
- **Rule of thumb**: 1 token ≈ 4 characters ≈ 0.75 words in English

Non-English languages and code often tokenize less efficiently, meaning the same content costs more tokens. This is a real cost factor for global products.

### The transformer and attention

The **transformer** architecture (2017, "Attention Is All You Need") is what made LLMs possible. Its key mechanism is **self-attention**: every token in the input can "look at" every other token and weight its relevance.

Why this matters:

- **Long-range dependencies**: the model can connect a pronoun to a noun 500 tokens earlier
- **Parallelism**: unlike RNNs, transformers process all tokens at once — this is why they train on GPUs/TPUs efficiently
- **Emergent behavior**: at scale, attention patterns produce what looks like reasoning

But attention has limits:

- **Quadratic cost**: attention is O(n²) in sequence length. Doubling context quadruples compute.
- **U-shaped attention**: models attend best to the start and end of context (see [Context Engineering](context-engineering.md))
- **Attention ≠ understanding**: the model weights relevance statistically, not semantically

### Sampling: how the model picks the next token

The model outputs a probability distribution. How you pick from it is **sampling**, controlled by:

| Parameter | What it does | When to use |
|-----------|-------------|-------------|
| **Temperature** | Scales randomness. 0 = greedy (most likely), 1+ = more random | Low for code/facts; higher for creative writing |
| **Top-p (nucleus)** | Sample from the smallest set of tokens whose cumulative probability ≥ p | General-purpose; often better than temperature alone |
| **Top-k** | Sample from the top k most likely tokens | Simpler, less flexible than top-p |
| **Repetition penalty** | Discourage repeated tokens | Long-form generation |
| **Stop sequences** | Halt generation on specific tokens | Structured output, JSON |

Key interview point: **temperature 0 does not guarantee determinism.** Even at temperature 0, GPU non-determinism, batching, and provider-side changes can produce different outputs. If you need true determinism, cache the result.

### Why LLMs hallucinate

Hallucination is not a bug — it's the natural output of a next-token predictor with no grounded truth model. Common causes:

| Cause | What's happening | Fix |
|-------|-----------------|-----|
| **No grounding** | Model has no source of truth | RAG — retrieve and cite |
| **Stale training data** | Model's knowledge has a cutoff | Retrieval from live sources |
| **Context rot** | Answer was in context but unattendable | Better context engineering |
| **Misattribution** | Model conflates two passages | Re-ranking, citation enforcement |
| **Compression loss** | Summary dropped a critical qualifier | Structured handoffs, not lossy summaries |
| **Overconfident sampling** | Model produces plausible-sounding falsehoods | Guardrails, verification gates |
| **Prompt pressure** | User implies an answer exists | Explicit "say INSUFFICIENT_CONTEXT" instructions |

The interview-grade framing: **hallucination is a context engineering problem more often than a model problem.** Most hallucinations come from missing, stale, or misattributed context — not from the model inventing facts from nothing.

### Context window vs. memory

The model has **no memory between calls.** Every call starts fresh. What looks like memory is the application replaying prior turns into the context window.

Implications:

- **Stateless core**: the model itself is stateless; state lives in your application
- **Context is the entire working state**: if it's not in the context, the model doesn't know it
- **Session memory is application-level**: you persist, retrieve, and re-inject
- **Long-term memory is retrieval**: it's RAG over past interactions

This is why "add memory to my agent" is really "add a state store + retrieval to my harness."

### Why bigger context is not better

Advertised context windows are large (100K, 200K, 1M+ tokens). Usable context is smaller because:

1. **Context rot** — accuracy degrades as the window fills (see [Context Engineering](context-engineering.md))
2. **Quadratic attention cost** — longer context is disproportionately expensive
3. **Latency** — time-to-first-token grows with input length
4. **Noise** — more retrieved content means more distractors
5. **Lost in the middle** — middle content is attended to least

Practical rule: **treat the advertised window as a hard ceiling, and the effective window as roughly 100K tokens for reasoning-heavy tasks.** Design for the effective window, not the advertised one.

### Model families and trade-offs

At the architecture level, the useful mental model is a spectrum:

| Dimension | One end | Other end |
|-----------|---------|-----------|
| **Size** | Small (7B) — fast, cheap | Large (400B+) — smarter, slower |
| **Hosting** | API (managed) | Self-hosted (control, cost at scale) |
| **Weights** | Closed (GPT, Claude, Gemini) | Open (Llama, Mistral, Qwen) |
| **Modality** | Text-only | Multimodal (text, image, audio, video) |
| **Specialization** | General-purpose | Fine-tuned for a domain |

No model wins on all axes. The architect's job is to pick per use case, not per organization. This is where **model routing** and **cascading** come in (see [Model Selection & Routing](../production/model-selection-routing.md)).

### What LLMs are good and bad at

**Good at:**
- Pattern completion, summarization, translation
- Code generation with clear specs
- Classification and extraction with examples
- Reasoning when given time and structure (CoT, ReAct)

**Bad at:**
- Arithmetic without tools
- Precise factual recall without retrieval
- Consistent long-horizon planning without a harness
- Knowing when they don't know
- Determinism (even at temperature 0)

Design accordingly: **use the model for what it's good at, and put the rest in the harness.**

## 📐 Diagram

```d2
direction: right

tokens: Input tokens
embed: Embeddings
attention: Self-attention\n(Transformer layers)
dist: Probability distribution\nover next token
sample: Sampling\n(temp, top-p, top-k)
out: Next token

tokens -> embed
embed -> attention
attention -> dist
dist -> sample
sample -> out
out -> tokens: appended, repeat

note1: "No memory between calls.\nContext = entire working state."
note2: "O(n²) attention cost.\nBigger context ≠ better."
note3: "Always produces output.\nNo built-in 'I don't know'."
```

## 🎯 Interview Answer

**If asked: "How does an LLM work?"**

**Say:** At its core it's a next-token predictor. It takes a sequence of tokens and outputs a probability distribution over the next one. The transformer architecture with self-attention is what makes it scale — every token can attend to every other token, which captures long-range dependencies. But the model has no truth model, no memory between calls, and no built-in way to say "I don't know." Everything else — RAG, agents, guardrails — is architecture around that core.

**If asked: "What is temperature?"**

**Say:** It scales the randomness of sampling. At temperature 0, the model greedily picks the most likely token. Higher temperatures flatten the distribution, producing more varied output. Important caveat: temperature 0 does *not* guarantee determinism — GPU non-determinism and provider-side changes can produce different outputs even at the same temperature.

**If asked: "Why do LLMs hallucinate?"**

**Say:** Because they're next-token predictors, not truth engines. They always produce *something*. Most hallucinations aren't pure fabrication — they're context problems: stale retrieval, missing retrieval, misattribution across passages, compression loss, or context rot. That reframes hallucination as an engineering problem you can solve with RAG, citation enforcement, verification gates, and explicit "say INSUFFICIENT_CONTEXT" instructions.

**If asked: "Does the model have memory?"**

**Say:** No. The model is stateless. Every call starts fresh. What looks like memory is the application replaying prior turns into the context window. Session memory is application-level; long-term memory is RAG over past interactions. Context is the entire working state — if it's not in the context, the model doesn't know it.

**If asked: "Why not just use a bigger context window?"**

**Say:** Three reasons. First, context rot — accuracy degrades as the window fills, even on 1M-token models; effective ceiling for reasoning tasks is around 100K. Second, attention is O(n²), so longer context is disproportionately expensive and slow. Third, noise — more retrieved content means more distractors. Design for the effective window, not the advertised one.

**If asked: "What's the difference between fine-tuning and RAG?"**

**Say:** Fine-tuning changes the model's weights — it's for teaching *style*, *format*, or *domain language*. RAG changes the context — it's for giving the model *facts* it wasn't trained on. Most enterprise use cases want RAG: the facts change, and you don't want to retrain every time a document updates. Fine-tuning is for behavior, RAG is for knowledge.

## 🪤 Interview Traps

- **"The model understands."** It predicts. Understanding is a useful metaphor, not a mechanism.
- **"Temperature 0 means deterministic."** No — GPU non-determinism and provider changes still apply. Cache if you need exact reproducibility.
- **"Bigger context window = better."** Advertised ≠ usable. Rot is measurable.
- **"Fine-tuning is how you add knowledge."** Fine-tuning changes behavior; RAG adds facts. Most use cases want RAG.
- **"The model knows when it doesn't know."** It doesn't. You have to give it an explicit out (e.g., "INSUFFICIENT_CONTEXT").
- **"Hallucination is a model bug."** It's an architectural property. Fix it with context engineering and harness.
- **"Tokens = words."** Tokens are subword units. Cost, latency, and limits are all measured in tokens, not words.

## 🔑 Key Interview Tips

- Lead with **"next-token predictor"** when asked how LLMs work. It's the correct level of abstraction and immediately signals you don't anthropomorphize.
- Say **"context window ≠ memory"** early. It reframes every memory-related question correctly.
- Quote the **token rule of thumb**: 1 token ≈ 4 characters ≈ 0.75 words. It shows practical awareness of cost and limits.
- Bring up **temperature 0 ≠ deterministic**. Most candidates assume it is. Correcting this signals depth.
- Reframe **hallucination as a context problem** more often than a model problem. It shows you think in systems.
- Distinguish **fine-tuning (behavior) vs. RAG (knowledge)**. It's one of the most common interview questions and most candidates conflate them.
- Mention **O(n²) attention cost** when discussing context limits. It shows you understand the compute dimension, not just the quality dimension.
- When discussing model choice, say **"no model wins on all axes — route per use case."** It signals architectural thinking, not fanboyism.

## ⚠️ Common Pitfalls

- **Anthropomorphizing the model.** It doesn't "want," "believe," or "know." It predicts.
- **Assuming determinism.** Temperature 0 is not reproducible. Cache outputs if you need stability.
- **Filling the context window.** Advertised ≠ usable. Stay in the smart zone.
- **Using fine-tuning for facts.** Facts change; retraining is expensive. Use RAG.
- **No "I don't know" path.** Without an explicit out, the model invents answers.
- **Ignoring token economics.** Non-English text and code tokenize less efficiently; costs vary by content.
- **Treating all models as interchangeable.** Sizes, modalities, and hosting models have real trade-offs.
- **Expecting arithmetic or precise recall without tools.** The model approximates both. Use a calculator or retrieval.
- **Assuming the model will follow instructions perfectly.** Instructions are probabilistic hints, not contracts. Verify in the harness.
