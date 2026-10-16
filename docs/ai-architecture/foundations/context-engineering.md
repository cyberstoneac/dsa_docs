# 🧩 Context Engineering Deep Dive

> Context rot, the smart zone, token budgeting, and the three long-horizon strategies.

!!! abstract "TL;DR"
    - **Context engineering** is curating what the model sees on each call — nothing more, nothing less.
    - **Context rot**: accuracy degrades as the window fills, even on 1M-token models.
    - Practical ceiling for coding tasks is ~100K tokens, regardless of advertised window.
    - **Lost in the middle**: models attend best to the start and end of context; the middle gets 55–60% accuracy.
    - Three long-horizon strategies: **compaction**, **structured note-taking**, **sub-agent decomposition**.
    - For cross-session work, **full reset + structured handoff** beats compaction.

## 🧠 Concept

The prompt is a subset of context. Context is everything the model sees on a single call:

```
┌─────────────────────────────────────────────┐
│  System prompt        (role, rules, format)  │
│  Tool definitions     (schemas, descriptions)│
│  Retrieved documents  (RAG hits)             │
│  Conversation history (prior turns)          │
│  Tool results         (observations)         │
│  User message         (the actual ask)       │
└─────────────────────────────────────────────┘
```

Context engineering is the discipline of deciding what goes in that box, in what order, at what size. It replaced prompt engineering as the dominant lever because *what the model sees* matters more than *how you phrase the ask*.

### Why it matters: context rot

Chroma's research across 18 frontier models tested a simple task: find a needle in a haystack, then answer a question about it. The models were told they had large context windows. They did. Performance still degraded as input length grew.

Representative findings (paraphrased):

| Input length | Accuracy |
|--------------|----------|
| 8K tokens | ~95% |
| 32K tokens | ~85% |
| 64K tokens | ~60% |
| 128K+ tokens | continues to fall |

The advertised context window ≠ usable context window. For coding tasks, the practical ceiling where quality holds is around **100K tokens**, regardless of what the model card says.

This is **context rot**: as you stuff more into the window, the model's ability to attend to any specific part degrades.

### Lost in the middle

Related finding: attention is **U-shaped**. Models attend best to the **beginning** (system prompt, task framing) and the **end** (the actual question). Content in the middle gets 55–60% accuracy compared to start/end.

Practical implication:

- Put the task and question at the **end**.
- Put critical instructions at the **start** (system prompt).
- Put retrieved docs in the middle, and **rank them so the most relevant is closest to the end**.
- Never bury a critical constraint in the middle of a long context.

### The smart zone vs. the dumb zone

A useful mental model for interviews:

```
Tokens:   0 ──────────── 100K ──────────────── 1M
          │                │                     │
          │  SMART ZONE    │   DUMB ZONE         │
          │  (high quality)│   (rot, drift)      │
          │                │                     │
```

Stay in the smart zone. If the task needs more than ~100K tokens of context, you need a different strategy — not a bigger window.

### Token budgeting

Every call has a token cost, and every model has a limit. Budgeting is deciding how to spend the window:

| Component | Typical allocation | Notes |
|-----------|-------------------|-------|
| System prompt | 200–800 tokens | Rules, format, role — keep tight |
| Tool definitions | 500–3,000 tokens | Verbose schemas eat budget fast |
| Retrieved docs | 2,000–8,000 tokens | Precision beats volume |
| History | 500–2,000 tokens | Trim aggressively |
| User question | 50–500 tokens | Usually small |
| **Output reserve** | 500–4,000 tokens | Always reserve; truncation is silent |

Rule of thumb: if tool definitions plus system prompt exceed 20% of your budget, you have a problem before the user even asks a question.

### Ordering discipline

Because of the U-shaped attention curve, ordering matters:

1. **System prompt first** — rules and format are attended to
2. **Tool definitions next** — schemas need to be visible
3. **Retrieved docs in the middle** — best doc closest to the end
4. **History** — trimmed, recent turns only
5. **User question last** — attention peak

Never bury a critical constraint in the middle. If it matters, it goes at the start or the end.

### The three long-horizon strategies

**1. Compaction**
Summarize the conversation so far, replace history with the summary, continue. Cheap, fast, but lossy. Repeated compaction compounds summarization error.

**2. Structured note-taking**
The agent writes durable notes to an external store — files, a database, a key-value store — and reads them back when needed. Survives context resets and session restarts. This is the pattern behind "memory" in long-running agents.

**3. Sub-agent decomposition**
Isolate subtasks in their own clean context windows. The parent passes a small structured handoff — not the full history. Each sub-agent starts fresh, does its job, returns a compact result. This is the pattern behind multi-agent systems that actually work.

### Compaction vs. reset — the cross-session rule

For **within-session** work, compaction is fine. For **cross-session** work, prefer a **full context reset with a structured handoff**:

```
## Handoff
Goal:        <what we're trying to achieve>
Completed:   <what's done>
In progress: <what's underway>
Blockers:    <what's stuck>
Next action: <what to do next>
```

Why? Because compaction carries context rot forward. Each summary inherits the degradation of the prior context. A clean reset with structured state avoids the compounding.

This is the same principle as a saga step or a workflow checkpoint — you don't replay the whole history, you carry the essential state.

### What causes hallucination (the context angle)

Not all hallucination is model fabrication. Common context-driven causes:

- **Stale retrieval** — the doc was true six months ago
- **Missing retrieval** — the answer exists but wasn't fetched
- **Misattribution** — the model conflated two retrieved passages
- **Compression loss** — a summary dropped a critical qualifier
- **Context rot** — the answer was there, the model couldn't attend to it

Interviewers like this framing because it reframes hallucination as a *context engineering* problem, not just a *model* problem.

## 📐 Diagram

```d2
direction: down

call: Single LLM Call
call -> window: assembles

window: Context Window {
  system: System prompt\n(rules, format)
  tools: Tool definitions
  docs_top: Top-ranked retrieved docs
  docs_mid: Lower-ranked docs
  history: Conversation history
  question: User question\n(at the end)

  system -> tools -> docs_top -> docs_mid -> history -> question
}

question -> model: attention peaks
system -> model: attention peaks
docs_mid -> rot: middle content\n55–60% accuracy

rot: Context Rot
```

## 🎯 Interview Answer

**If asked: "What is context engineering and why does it matter?"**

**Say:** Context engineering is curating everything the model sees on a call — system prompt, tool definitions, retrieved docs, history, tool results, user message. It matters because context rot degrades accuracy as the window fills. Chroma's research across 18 frontier models showed accuracy dropping from ~95% at 8K tokens to ~60% at 64K. Advertised context windows are much larger than usable ones. So the leverage moved from *how you phrase the ask* to *what the model actually sees*.

**If asked: "What's the practical context window ceiling?"**

**Say:** Around 100K tokens for coding tasks, regardless of what the model card says. The advertised window is a limit, not a target. Stay in the smart zone — below ~100K — or change strategy.

**If asked: "How do you handle long-running agents that exceed the window?"**

**Say:** Three strategies. **Compaction** — summarize history and continue. **Structured note-taking** — persist state outside the window so the agent can read it back. **Sub-agent decomposition** — isolate subtasks in their own clean contexts. Critically, for cross-session work, a full reset with a structured handoff beats compaction, because compaction carries context rot forward.

**If asked: "What is 'lost in the middle'?"**

**Say:** Attention is U-shaped. Models attend best to the start and end of context; the middle gets 55–60% accuracy. So I put rules at the start, the question at the end, and rank retrieved docs so the most relevant is closest to the end.

**If asked: "How does context cause hallucination?"**

**Say:** Most hallucination isn't pure fabrication — it's context-driven. Stale retrieval, missing retrieval, misattribution across passages, compression loss in summaries, or context rot where the answer was present but unattendable. That reframes hallucination as an engineering problem, not just a model limitation.

## 🪤 Interview Traps

- **"Just use a bigger context window."** Advertised ≠ usable. Rot is real.
- **"More retrieved docs = better answers."** Precision beats volume. Top-3 well-chosen docs beat top-20.
- **"Compaction is always the answer."** For cross-session work, full reset + handoff wins.
- **"History should always be included."** Long histories carry rot. Trim aggressively.
- **"Context engineering is just RAG."** RAG is one input to context. Context includes system prompt, tools, history, and results.
- **"Order doesn't matter."** It does. U-shaped attention is measurable.
- **"Hallucination is a model problem."** Often it's a context problem — stale, missing, misattributed, or compressed information.

## 🔑 Key Interview Tips

- Quote the Chroma numbers: ~95% at 8K → ~60% at 64K. It signals you read primary sources, not blog summaries.
- Bring up **lost in the middle** unprompted. It explains why your retrieval ranking puts the best doc last.
- Use the **smart zone / dumb zone** framing. It's memorable and shows judgment.
- For long-horizon questions, answer with all three strategies and explain *when* each wins. The compaction-vs-reset distinction is a senior-level signal.
- Mention the **structured handoff** pattern. It's the same idea as a saga step or a workflow checkpoint.
- Reframe hallucination as a **context engineering** problem. It shows you understand retrieval quality, not just model choice.
- When discussing token budgets, mention **output reserve**. Most candidates forget that output tokens count against the window.

## ⚠️ Common Pitfalls

- **No budget enforcement.** Unbounded context is unbounded cost and silent quality loss.
- **Ignoring ordering.** Burying the question or a critical rule in the middle.
- **Compacting forever.** Repeated compaction compounds summarization error. Reset eventually.
- **Retrieving by similarity only.** Add re-ranking and freshness filters.
- **Mixing tenant data in context.** Always filter at the vector store, not after retrieval.
- **Persisting raw history in memory across sessions.** It rots and it costs. Persist structured state instead.
- **Forgetting tool definitions cost tokens.** A dozen verbose tool schemas can eat thousands of tokens before the user even asks a question.
- **No output reserve.** If you fill the window with input, the model truncates output silently.
- **Treating all retrieved docs as equally useful.** Rank, re-rank, and drop aggressively.
