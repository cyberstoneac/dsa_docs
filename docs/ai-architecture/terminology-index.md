# 📖 AI Terminology Index

> Every AI term used across this section, with a link to the doc where it's explained.

!!! abstract "How to use this page"
    - Scan before an interview to refresh vocabulary.
    - Each term has a one-line definition and a link to the full treatment.
    - Grouped alphabetically for quick lookup; also grouped by theme below the main list.

## A

| Term | Definition | Where |
|------|-----------|-------|
| **Agent** | Model + harness + loop that can decide what to do next, not just answer once | [Agentic Orchestration](../agents/agentic-orchestration.md) |
| **Agent = Model + Harness** | The industry shorthand for what makes a model into an agent | [Harness Engineering](../foundations/harness-engineering.md) |
| **Agentic orchestration** | Coordinating multi-step agent execution — chain, loop, or graph | [Agentic Orchestration](../agents/agentic-orchestration.md) |
| **Agentic security** | Security discipline for agents with tools, state, and side effects | [Agentic AI Security](../security/agentic-ai-security.md) |
| **ANN (Approximate Nearest Neighbor)** | Index technique that trades small recall loss for large speed gains | [Tokens, Embeddings & Vectors](../foundations/tokens-embeddings-vectors.md) |
| **Attention** | The transformer mechanism where every token weighs every other token | [LLM Mental Model](../foundations/llm-mental-model.md) |
| **Audit trail** | Non-repudiable, reconstructable log of every AI decision | [Responsible AI & Compliance](../security/responsible-ai-compliance.md) |

## B

| Term | Definition | Where |
|------|-----------|-------|
| **Backpressure** | Shedding load when overloaded — reject 5% instead of failing 100% | [GenAI System Design](../production/genai-system-design.md) |
| **Batch API** | Provider endpoint for non-urgent workloads, typically 50% cheaper | [Cost & Performance](../production/cost-performance.md) |
| **Bi-encoder** | Encodes query and doc separately — fast for retrieval | [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md) |
| **Blast radius** | The set of things that can go wrong if a tool is misused | [Tool Calling & MCP](../agents/tool-calling-mcp.md) |
| **BM25** | Classic sparse retrieval algorithm based on term frequency and IDF | [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md) |

## C

| Term | Definition | Where |
|------|-----------|-------|
| **CaMeL** | Google DeepMind approach that treats the LLM as untrusted, enforces data flow control | [Agentic AI Security](../security/agentic-ai-security.md) |
| **Cascading** | Route to cheapest capable model first, escalate on failure | [Model Selection & Routing](../production/model-selection-routing.md) |
| **ChatClient** | Spring AI's fluent entry point for LLM calls | [Spring AI Integration](../java-bridge/spring-ai.md) |
| **ChatMemory** | Gives the stateless model conversational context by replaying history | [Spring AI Integration](../java-bridge/spring-ai.md) |
| **Checkpointing** | Persisting agent state per step so runs are resumable | [Memory & Long-Running Tasks](../agents/memory-long-running-tasks.md) |
| **Chunking** | Splitting documents into embedding-sized units for retrieval | [Chunking Strategies](../rag/chunking-strategies.md) |
| **Circuit breaker** | Stop calling a failing dependency to prevent cascading failure | [Guardrails & Reliability](../production/guardrails-reliability.md) |
| **Citation accuracy** | Does the cited source actually support the claim? | [Evaluation & Observability](../production/evaluation-observability.md) |
| **ColBERT** | Late-interaction retrieval — token-level matching between bi-encoder and cross-encoder | [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md) |
| **Compaction** | Summarize history and continue — carries context rot forward | [Context Engineering](../foundations/context-engineering.md) |
| **Context** | Everything the model sees on a call — system prompt, docs, history, tools | [Prompt, Context & Harness](../foundations/prompt-context-harness.md) |
| **Context engineering** | Curating what the model sees per call | [Context Engineering](../foundations/context-engineering.md) |
| **Context rot** | Accuracy degrades as the context window fills | [Context Engineering](../foundations/context-engineering.md) |
| **Context window** | The token limit of a single model call | [LLM Mental Model](../foundations/llm-mental-model.md) |
| **Cosine similarity** | Angle between vectors — default for text embeddings | [Tokens, Embeddings & Vectors](../foundations/tokens-embeddings-vectors.md) |
| **Cross-encoder** | Encodes (query, doc) together — slow but precise for re-ranking | [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md) |

## D

| Term | Definition | Where |
|------|-----------|-------|
| **Dense retrieval** | Vector similarity search — captures semantics, misses exact terms | [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md) |
| **Direct injection** | Prompt injection from user input | [Prompt Injection](../security/prompt-injection.md) |
| **Draft-and-approve** | Pattern where agent drafts, human approves before send | [Agentic AI Security](../security/agentic-ai-security.md) |
| **Drift** | Silent quality loss over time — data, prompt, model, retrieval, concept | [Evaluation & Observability](../production/evaluation-observability.md) |
| **Dot product** | Magnitude × cosine — equivalent to cosine when vectors are normalized | [Tokens, Embeddings & Vectors](../foundations/tokens-embeddings-vectors.md) |

## E

| Term | Definition | Where |
|------|-----------|-------|
| **Embedding** | Dense vector representing the meaning of text | [Tokens, Embeddings & Vectors](../foundations/tokens-embeddings-vectors.md) |
| **Event sourcing** | Store state as a sequence of events; derive current state by replay | [Memory & Long-Running Tasks](../agents/memory-long-running-tasks.md) |
| **Exact cache** | Same input → same output; 10–40% hit rate | [Cost & Performance](../production/cost-performance.md) |
| **Excessive agency** | OWASP LLM06 — model has more permissions than needed | [AI Threat Model](../security/ai-threat-model.md) |

## F

| Term | Definition | Where |
|------|-----------|-------|
| **Faithfulness** | Does the answer follow from the retrieved context? | [Evaluation & Observability](../production/evaluation-observability.md) |
| **Fine-tuning** | Changing model weights — for style, format, behavior | [RAG System Design](../rag/rag-system-design.md) |
| **Flow engineering** | Designing agent control flow as an explicit state machine | [Flow Engineering](../agents/flow-engineering.md) |

## G

| Term | Definition | Where |
|------|-----------|-------|
| **Golden set** | Curated (input, expected output) pairs for regression testing | [Evaluation & Observability](../production/evaluation-observability.md) |
| **GraphRAG** | Combines knowledge graphs with RAG — local and global search | [Knowledge Graphs](../rag/knowledge-graphs.md) |
| **Guardrails** | Classifiers and policy rules for inputs and outputs | [Guardrails & Reliability](../production/guardrails-reliability.md) |

## H

| Term | Definition | Where |
|------|-----------|-------|
| **Hallucination** | Model produces plausible-sounding false output | [LLM Mental Model](../foundations/llm-mental-model.md) |
| **Harness** | Everything around the model — tools, retries, state, verification, audit | [Harness Engineering](../foundations/harness-engineering.md) |
| **Harness engineering** | Designing the harness that makes agents safe and recoverable | [Harness Engineering](../foundations/harness-engineering.md) |
| **HNSW** | Graph-based ANN index — fast queries, high recall, high memory | [Tokens, Embeddings & Vectors](../foundations/tokens-embeddings-vectors.md) |
| **Hybrid retrieval** | Dense + sparse search merged via RRF | [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md) |

## I

| Term | Definition | Where |
|------|-----------|-------|
| **Idempotency key** | Deduplication key that makes retries safe for side-effecting calls | [Tool Calling & MCP](../agents/tool-calling-mcp.md) |
| **Indirect injection** | Prompt injection hidden in content the model reads | [Prompt Injection](../security/prompt-injection.md) |
| **ISO/IEC 42001** | Certifiable AI management system standard | [Responsible AI & Compliance](../security/responsible-ai-compliance.md) |
| **IVF** | Inverted file index — clusters vectors, lower memory, lower recall | [Tokens, Embeddings & Vectors](../foundations/tokens-embeddings-vectors.md) |

## J

| Term | Definition | Where |
|------|-----------|-------|
| **Jailbreak** | Attempt to bypass system prompt or safety guardrails | [Prompt Injection](../security/prompt-injection.md) |

## K

| Term | Definition | Where |
|------|-----------|-------|
| **Knowledge graph** | Structured representation of entities and relationships | [Knowledge Graphs](../rag/knowledge-graphs.md) |

## L

| Term | Definition | Where |
|------|-----------|-------|
| **Lethal trifecta** | Private data + untrusted content + outbound channel | [Prompt Injection](../security/prompt-injection.md) |
| **LLM** | Large Language Model — next-token predictor over a transformer | [LLM Mental Model](../foundations/llm-mental-model.md) |
| **LLM-as-judge** | Using an LLM to score outputs — biased, needs mitigation | [Evaluation & Observability](../production/evaluation-observability.md) |
| **Lost in the middle** | U-shaped attention — middle of context gets 55–60% accuracy | [Context Engineering](../foundations/context-engineering.md) |

## M

| Term | Definition | Where |
|------|-----------|-------|
| **MCP (Model Context Protocol)** | Open standard for tool, resource, and prompt connections | [Tool Calling & MCP](../agents/tool-calling-mcp.md) |
| **Memory (working / episodic / semantic)** | Context window / session history / durable facts | [Memory & Long-Running Tasks](../agents/memory-long-running-tasks.md) |
| **Model extraction** | Stealing a model by querying it — IP theft | [AI Threat Model](../security/ai-threat-model.md) |
| **Model inversion** | Reconstructing training data from outputs — privacy attack | [AI Threat Model](../security/ai-threat-model.md) |
| **Model routing** | Selecting model per request by complexity, cost, latency, region | [Model Selection & Routing](../production/model-selection-routing.md) |
| **Multi-agent** | Coordination pattern with 2+ LLM components | [Multi-Agent Patterns](../agents/multi-agent-patterns.md) |

## N

| Term | Definition | Where |
|------|-----------|-------|
| **NIST AI RMF** | Voluntary risk framework — Govern, Map, Measure, Manage | [Responsible AI & Compliance](../security/responsible-ai-compliance.md) |

## O

| Term | Definition | Where |
|------|-----------|-------|
| **Overlap** | Shared tokens between adjacent chunks — prevents boundary meaning loss | [Chunking Strategies](../rag/chunking-strategies.md) |
| **OWASP Top 10 for LLMs** | Standard taxonomy of AI application risks | [AI Threat Model](../security/ai-threat-model.md) |

## P

| Term | Definition | Where |
|------|-----------|-------|
| **Parent-child chunking** | Embed small children, return parent context | [Chunking Strategies](../rag/chunking-strategies.md) |
| **Policy as gate, not filter** | Enforce policy before the action, not after | [Guardrails & Reliability](../production/guardrails-reliability.md) |
| **Prefix cache** | Provider-side caching of repeated prompt prefixes | [Cost & Performance](../production/cost-performance.md) |
| **Progent** | Runtime privilege control framework for LLM agents | [Agentic AI Security](../security/agentic-ai-security.md) |
| **Prompt** | How you phrase a request — a subset of context | [Prompt, Context & Harness](../foundations/prompt-context-harness.md) |
| **Prompt injection** | Untrusted input overriding model instructions — LLM01 | [Prompt Injection](../security/prompt-injection.md) |

## Q

| Term | Definition | Where |
|------|-----------|-------|
| **Quantization** | Reducing model precision (FP16 → INT8/INT4) for throughput | [Cost & Performance](../production/cost-performance.md) |

## R

| Term | Definition | Where |
|------|-----------|-------|
| **RAG** | Retrieval-Augmented Generation — retrieve, augment, generate | [RAG System Design](../rag/rag-system-design.md) |
| **ReAct** | Thought → Action → Observation loop — the agent primitive | [Agentic Orchestration](../agents/agentic-orchestration.md) |
| **Recall@k** | Was the right doc in the top k? | [Evaluation & Observability](../production/evaluation-observability.md) |
| **Re-ranking** | Cross-encoder second pass for precision after retrieval | [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md) |
| **Recursive Advisors** | Spring AI pattern for agentic loops via the advisor chain | [Spring AI Integration](../java-bridge/spring-ai.md) |
| **Right to explanation** | GDPR requirement — mandate exists, technical standards don't | [Responsible AI & Compliance](../security/responsible-ai-compliance.md) |
| **RRF** | Reciprocal Rank Fusion — merges result sets by rank, not score | [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md) |

## S

| Term | Definition | Where |
|------|-----------|-------|
| **Self-evaluation bias** | Agents score their own output too high | [Harness Engineering](../foundations/harness-engineering.md) |
| **Semantic cache** | Embed query, search past queries by similarity — 20–50% hit rate | [Cost & Performance](../production/cost-performance.md) |
| **Semantic chunking** | Split where meaning shifts, detected via embedding similarity | [Chunking Strategies](../rag/chunking-strategies.md) |
| **Sparse retrieval** | Term-matching retrieval (BM25, SPLADE) — captures exact terms | [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md) |
| **SPLADE** | Learned sparse retrieval — model produces sparse term weights | [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md) |
| **Streaming** | Emit tokens as generated — the TTFT optimization | [GenAI System Design](../production/genai-system-design.md) |
| **STRIDE-AI** | STRIDE adapted for AI: spoofing → impersonation, tampering → poisoning, etc. | [AI Threat Model](../security/ai-threat-model.md) |
| **Success is silent, failures are verbose** | Debuggability principle for agent logging | [Guardrails & Reliability](../production/guardrails-reliability.md) |
| **System prompt** | The trusted instruction layer — a subset of context | [Prompt, Context & Harness](../foundations/prompt-context-harness.md) |
| **System prompt leakage** | OWASP LLM07 — system prompt extracted, exposing logic | [AI Threat Model](../security/ai-threat-model.md) |

## T

| Term | Definition | Where |
|------|-----------|-------|
| **Temperature** | Sampling randomness — 0 is greedy, but not deterministic | [LLM Mental Model](../foundations/llm-mental-model.md) |
| **Token** | Subword unit — cost, latency, limits measured in tokens | [Tokens, Embeddings & Vectors](../foundations/tokens-embeddings-vectors.md) |
| **Token budget** | Maximum tokens per request, session, or tenant | [Cost & Performance](../production/cost-performance.md) |
| **Tool calling** | Model emits a structured request; harness validates and executes | [Tool Calling & MCP](../agents/tool-calling-mcp.md) |
| **Top-k / top-p** | Sampling strategies that limit which tokens are considered | [LLM Mental Model](../foundations/llm-mental-model.md) |
| **TPOT** | Time per output token — generation speed | [GenAI System Design](../production/genai-system-design.md) |
| **Transformer** | The architecture behind modern LLMs — attention-based | [LLM Mental Model](../foundations/llm-mental-model.md) |
| **TTFT** | Time to first token — perceived responsiveness | [GenAI System Design](../production/genai-system-design.md) |

## U

| Term | Definition | Where |
|------|-----------|-------|
| **Unbounded consumption** | OWASP LLM10 — resource exhaustion, denial-of-wallet | [AI Threat Model](../security/ai-threat-model.md) |

## V

| Term | Definition | Where |
|------|-----------|-------|
| **Vector database** | Stores embeddings with ANN indexes — pgvector, Qdrant, Weaviate | [Tokens, Embeddings & Vectors](../foundations/tokens-embeddings-vectors.md) |
| **Verification gate** | Deterministic check before a side-effecting action | [Guardrails & Reliability](../production/guardrails-reliability.md) |
| **VectorStore** | Spring AI's abstraction over vector databases | [Spring AI Integration](../java-bridge/spring-ai.md) |

## W

| Term | Definition | Where |
|------|-----------|-------|
| **Webhook** | Event-driven trigger for agent workflows | [GenAI System Design](../production/genai-system-design.md) |
| **Working memory** | The current context window | [Memory & Long-Running Tasks](../agents/memory-long-running-tasks.md) |

## Z

| Term | Definition | Where |
|------|-----------|-------|
| **Zero-trust for agents** | Verify every action at runtime — never trust, always verify | [Agentic AI Security](../security/agentic-ai-security.md) |

---

## 📚 Terms by Theme

### The Three-Layer Stack

Prompt, Context, Harness, Context engineering, Harness engineering, Agent = Model + Harness, Context rot, Lost in the middle, Smart zone, Compaction, Reset + handoff.

### RAG & Retrieval

RAG, Chunking, Overlap, Parent-child chunking, Hybrid retrieval, Dense, Sparse, BM25, SPLADE, RRF, Bi-encoder, Cross-encoder, ColBERT, Re-ranking, Recall@k, MRR, nDCG, Faithfulness, Citation accuracy.

### Agents & Orchestration

Agent, Agentic orchestration, Chain, Loop, Graph, ReAct, Flow engineering, State machine, Tool calling, MCP, Blast radius, Idempotency key, Checkpointing, Multi-agent, Supervisor, Hierarchical, Swarm, Debate.

### Production & Reliability

Harness, Verification gate, Guardrails, Policy as gate, Success is silent, Self-evaluation bias, Circuit breaker, Backpressure, Rate limit, Timeout, Caps, Checkpoint, Resumability.

### Cost & Performance

Token budget, Exact cache, Semantic cache, Prefix cache, Cascading, Model routing, Batch API, Quantization, Spot GPU, TTFT, TPOT, Streaming.

### Security & Governance

Prompt injection, Direct injection, Indirect injection, Lethal trifecta, CaMeL, Progent, Zero-trust for agents, Excessive agency, Model inversion, Model extraction, Data poisoning, Audit trail, Golden set, LLM-as-judge, EU AI Act, NIST AI RMF, ISO 42001, Responsible AI, PII redaction, Right to explanation.

---

**Found a term that's missing?** [Edit this page](https://github.com/cyberstoneac/dsa_docs/edit/main/docs/ai-architecture/terminology-index.md) and add it.