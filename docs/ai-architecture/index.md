# 🤖 AI Architecture

> Java-first AI architecture for senior architects and tech leads pivoting from backend.

!!! abstract "Start here"
    - This section is written for **experienced backend architects** moving into AI architect roles.
    - It assumes you already know distributed systems, state management, and reliability patterns.
    - It does **not** assume prior AI/ML experience.
    - Every doc is self-contained. Read in any order; the recommended path is below.
    - The interview bank at the end has **100+ questions** and **8 system design prompts** with model answers.

## 🎯 Who this is for

You've spent years building production systems. You know concurrency, state, policy, identity, recovery. You understand trade-offs, failure modes, and interfaces. You've led teams and shipped systems that run critical workloads.

Now you want to move into AI architecture — not AI research, not ML engineering, but the architectural discipline of designing systems around probabilistic models.

**This section is your bridge.**

The core insight: **the hard problems in applied AI are the ones operating systems have always had** — concurrency, state, policy, identity, failure recovery. The model is a new component inside a familiar architectural pattern. Your existing experience is the foundation; AI adds a probabilistic dependency and a wider attack surface.

## 🧭 How to read this section

### If you have 30 minutes

Read these three docs in order:

1. **[Prompt, Context & Harness](foundations/prompt-context-harness.md)** — the three-layer mental model
2. **[Harness Engineering](foundations/harness-engineering.md)** — why 95% reliability fails, and what to do
3. **[RAG System Design](rag/rag-system-design.md)** — the dominant enterprise AI pattern

You'll have the vocabulary and the framing for any AI architect conversation.

### If you have a weekend

Read the full **Foundations** block (5 docs), then **RAG & Knowledge** (4 docs), then **Agentic Systems** (5 docs).

That covers 80% of interview questions and the architecture you'll design in your first 90 days on the job.

### If you're preparing for interviews

Read in this order:

1. **Foundations** — vocabulary and mental models
2. **RAG & Knowledge** — the most-tested enterprise pattern
3. **Agentic Systems** — the 2026 hot topic
4. **Production AI** — the "10K users" and cost questions
5. **Security & Governance** — regulatory and risk questions
6. **Interview Bank** — 100+ questions, 8 design prompts, behavioral stories

Skim the **[Terminology Index](terminology-index.md)** the morning of the interview.

### If you're designing a system right now

Jump directly to:

- **RAG** → [RAG System Design](rag/rag-system-design.md)
- **Agents** → [Agentic Orchestration](agents/agentic-orchestration.md) and [Flow Engineering](agents/flow-engineering.md)
- **Production** → [GenAI System Design](production/genai-system-design.md)
- **Security** → [Agentic AI Security](security/agentic-ai-security.md)

## 📚 What's in this section

### 🧠 Foundations

The mental models that everything else builds on.

| Doc | What it covers |
|-----|---------------|
| [Prompt, Context & Harness](foundations/prompt-context-harness.md) | The three-layer stack; why harness engineering replaced prompt engineering |
| [Context Engineering Deep Dive](foundations/context-engineering.md) | Context rot, lost in the middle, token budgets, long-horizon strategies |
| [Harness Engineering](foundations/harness-engineering.md) | Agent = Model + Harness; verification gates, checkpoints, compounding reliability |
| [LLM Mental Model](foundations/llm-mental-model.md) | Next-token prediction, attention, sampling, hallucination, memory |
| [Tokens, Embeddings & Vector Search](foundations/tokens-embeddings-vectors.md) | Tokenization, embeddings, cosine similarity, HNSW vs IVF, dense vs sparse |

### 📚 RAG & Knowledge

The dominant enterprise AI pattern.

| Doc | What it covers |
|-----|---------------|
| [RAG System Design](rag/rag-system-design.md) | Ingestion, retrieval, generation, evaluation, tenant isolation, the 52 variants |
| [Chunking Strategies](rag/chunking-strategies.md) | Fixed, recursive, semantic, document-aware, code-aware, parent-child |
| [Hybrid Retrieval & Re-ranking](rag/hybrid-retrieval-reranking.md) | Dense vs sparse, BM25, RRF, cross-encoders, ColBERT |
| [Knowledge Graphs for AI](rag/knowledge-graphs.md) | GraphRAG, entity extraction, ontology design, when graphs earn their cost |

### 🤖 Agentic Systems

The 2026 hot topic — agents that decide, act, and recover.

| Doc | What it covers |
|-----|---------------|
| [Agentic Orchestration](agents/agentic-orchestration.md) | ReAct loop, chain vs loop vs graph, state management, checkpointing |
| [Flow Engineering & State Machines](agents/flow-engineering.md) | The LLM decides within states, not state transitions |
| [Tool Calling & MCP](agents/tool-calling-mcp.md) | Function calling, tool schemas, MCP, blast radius, three risk tiers |
| [Multi-Agent Patterns](agents/multi-agent-patterns.md) | Supervisor, hierarchical, swarm, debate — and when single-agent wins |
| [Memory & Long-Running Tasks](agents/memory-long-running-tasks.md) | Working/episodic/semantic memory, checkpointing, event sourcing, resumability |

### 🏛️ Production AI

What it takes to run GenAI at scale.

| Doc | What it covers |
|-----|---------------|
| [GenAI System Design](production/genai-system-design.md) | The 10K users answer, request lifecycle, TTFT/TPOT, backpressure |
| [Model Selection & Routing](production/model-selection-routing.md) | Model tiers, cascading, multi-provider, the routing layer as architecture |
| [Cost & Performance Optimization](production/cost-performance.md) | Three cache layers, token budgets, batch vs streaming, self-hosting break-even |
| [Evaluation & Observability](production/evaluation-observability.md) | Golden sets, LLM-as-judge biases, drift detection, the feedback loop |
| [Guardrails & Reliability](production/guardrails-reliability.md) | Policy as gate, verification gates, the five-layer reliability stack |

### 🔒 AI Security & Governance

The threat model and the controls.

| Doc | What it covers |
|-----|---------------|
| [AI Threat Model](security/ai-threat-model.md) | STRIDE-AI, OWASP Top 10 for LLMs, poisoning, inversion, extraction |
| [Prompt Injection & Defenses](security/prompt-injection.md) | Direct vs indirect, the lethal trifecta, defense in depth |
| [Responsible AI & Compliance](security/responsible-ai-compliance.md) | EU AI Act, NIST AI RMF, ISO 42001, bias, explainability, PII |
| [Agentic AI Security](security/agentic-ai-security.md) | Progent, CaMeL, zero-trust PEPs, privilege control, the 5-layer stack |

### 🎯 Interview Bank

Everything you need to prepare.

| Doc | What it covers |
|-----|---------------|
| [AI Architect Interview Questions](interview/questions-bank.md) | 117 questions with 2–3 sentence model answers, plus confused-pairs table |
| [System Design Prompts](interview/system-design-prompts.md) | 8 full design prompts with clarify → estimate → design → trade-offs |
| [Behavioral & Leadership](interview/behavioral-leadership.md) | 8 STAR+ stories, delivery tips, the two questions to ask |

### 📖 Reference

| Doc | What it covers |
|-----|---------------|
| [AI Terminology Index](terminology-index.md) | Every term, alphabetical, with links to where it's explained |

## 🎓 The six themes

If you read nothing else, remember these six ideas. They appear in every doc and answer most interview questions.

### 1. Agent = Model + Harness

The model is one component. The harness — tool execution, retries, state, verification, audit — is what makes the decision safe, observable, and recoverable. Remove the harness and you have a chatbot, not a system.

### 2. Context rot is real

Advertised context windows are much larger than usable ones. Accuracy degrades as the window fills. The practical ceiling for reasoning tasks is ~100K tokens. Design for the effective window, not the advertised one.

### 3. Reliability compounds down

`0.95^20 ≈ 36%`. A 20-step agent at 95% per step succeeds only a third of the time. You can't prompt your way out of arithmetic — you architect out of it with checkpoints, verification gates, and idempotency keys.

### 4. Policy as gate, not filter

Enforce policy before the action, not after. Same as authorization before business logic. If you filter after, the effect already happened.

### 5. Vectors for similar, graphs for connected

Dense retrieval answers "what's similar?" Knowledge graphs answer "what's connected?" Production systems use both. Don't propose a graph without measuring that vector RAG fails on multi-hop queries.

### 6. The hard problems are OS problems

Concurrency, state, policy, identity, failure recovery. The model is a new dependency inside a familiar architectural pattern. Twelve years of backend architecture is twelve years of harness engineering under a different name.

## 🧩 How this maps to your existing knowledge

| You already know | AI architect equivalent |
|------------------|------------------------|
| Stateless services | Stateless model |
| Session state | Episodic memory |
| Database | Semantic memory (vector store) |
| Transaction log | Checkpoint store |
| Event sourcing | Agent event log |
| Saga pattern | Multi-step agent with compensation |
| Idempotency keys | Safe tool retries |
| Circuit breakers | LLM and tool call protection |
| Dead letter queue | Failed agent runs |
| Policy as code | Verification gates |
| CQRS | Read model for agent state |
| Distributed tracing | Multi-agent trace IDs |
| SLOs | TTFT, TPOT, faithfulness targets |
| Auth before business logic | Policy as gate, not filter |

The mapping is the whole point. You're not starting over.

## 🚀 Getting started

Pick your entry point:

- **New to AI?** Start with [Prompt, Context & Harness](foundations/prompt-context-harness.md).
- **Interview next week?** Start with the [Questions Bank](interview/questions-bank.md) and work backward.
- **Designing a system?** Jump to [RAG System Design](rag/rag-system-design.md) or [GenAI System Design](production/genai-system-design.md).
- **Leading a team?** Read [Harness Engineering](foundations/harness-engineering.md) then [Behavioral & Leadership](interview/behavioral-leadership.md).

Use the **search bar** (press `/`) to find any term. The [Terminology Index](terminology-index.md) lists everything alphabetically.

## ✨ What makes this section different

- **Java-first, not Python-first.** Every architectural concept maps to Spring, Resilience4j, Kafka, and the tooling you already use.
- **Written for architects, not researchers.** No gradient descent. No hyperparameter tuning. Architecture, trade-offs, and failure modes.
- **Current to 2026.** Progent, CaMeL, the EU AI Act, the OWASP Top 10 for LLMs (2025), and the Comment and Control attack.
- **Interview-oriented.** Every doc ends with "Key Interview Tips" and "Common Pitfalls." The interview bank has 100+ questions with model answers.
- **Self-contained.** Read any doc in isolation. Cross-links exist but aren't required.

## 📬 Feedback

Found something wrong, missing, or unclear? [Edit the page](https://github.com/cyberstoneac/dsa_docs/edit/main/docs/ai-architecture/index.md) or open an issue.

---

**Next step**: [Prompt, Context & Harness →](foundations/prompt-context-harness.md)