# 🎯 AI Architect Interview Questions

> 100+ questions organized by topic, each with a 2–3 sentence model answer.

!!! abstract "How to use this page"
    - Skim the whole page before an interview to refresh vocabulary.
    - Read the model answers aloud — they're written to be spoken.
    - Follow the **Deep dive** links for the full treatment.
    - The questions mirror what senior AI architect loops actually ask.

## 🧠 Foundations

### 1. What's the difference between prompt engineering, context engineering, and harness engineering?

They're layers of the same system. Prompt engineering is how you phrase a single request. Context engineering is what the model actually sees — system prompt, retrieved docs, history, tool results — and curating it, because context rot degrades accuracy as the window fills. Harness engineering is everything after the model decides: tool execution, verification, retries, checkpoints, human-in-the-loop, audit. The industry shorthand is **Agent = Model + Harness**.

Deep dive: [Prompt, Context & Harness](../foundations/prompt-context-harness.md)

### 2. Why does a 95% reliable agent fail in production?

Reliability compounds multiplicatively. `0.95^20 ≈ 36%` for a 20-step task. Even at 99% per step, a 50-step task is only ~60%. You can't prompt your way out of arithmetic — you architect out of it with checkpoints, verification gates before side effects, retries with backoff, idempotency keys, and human approval for high-risk steps.

Deep dive: [Harness Engineering](../foundations/harness-engineering.md)

### 3. What is context rot?

Model accuracy degrades as the context window fills, even on models that advertise 1M tokens. Chroma's research across 18 frontier models showed accuracy dropping from ~95% at 8K tokens to ~60% at 64K. The practical ceiling for coding tasks is around 100K tokens, regardless of the advertised window size.

Deep dive: [Context Engineering](../foundations/context-engineering.md)

### 4. What is "lost in the middle"?

Attention is U-shaped. Models attend best to the start and end of context; the middle gets 55–60% accuracy. Practical implication: put rules at the start, the question at the end, and rank retrieved docs so the most relevant is closest to the end.

Deep dive: [Context Engineering](../foundations/context-engineering.md)

### 5. What is compaction and when would you not use it?

Compaction summarizes conversation history and restarts with the summary. It's fine within a session but carries context rot forward across sessions. For cross-session work, a full context reset with a structured handoff beats compaction, because compaction compounds summarization error.

Deep dive: [Context Engineering](../foundations/context-engineering.md)

### 6. What is the smart zone vs. the dumb zone?

A mental model for context usage. The smart zone is roughly 0–100K tokens, where accuracy holds. The dumb zone is beyond that, where context rot, drift, and degraded attention dominate. Design for the smart zone; if a task needs more, change strategy — don't just use a bigger window.

Deep dive: [Context Engineering](../foundations/context-engineering.md)

### 7. What is a harness?

Agent = Model + Harness. The harness is every piece of code, configuration, and execution logic that isn't the model — tool execution, retries, state management, guardrails, verification gates, human-in-the-loop, cost controls, audit logging. The model decides; the harness makes the decision safe, observable, and recoverable.

Deep dive: [Harness Engineering](../foundations/harness-engineering.md)

### 8. How does an LLM work?

At its core it's a next-token predictor. It takes a sequence of tokens and outputs a probability distribution over the next one. The transformer with self-attention is what makes it scale — every token attends to every other token. But the model has no truth model, no memory between calls, and no built-in way to say "I don't know."

Deep dive: [LLM Mental Model](../foundations/llm-mental-model.md)

### 9. What is temperature and why isn't it determinism?

Temperature scales the randomness of sampling. At temperature 0 the model greedily picks the most likely token. Higher temperatures flatten the distribution. Important caveat: temperature 0 does **not** guarantee determinism — GPU non-determinism and provider-side changes can produce different outputs. Cache the result if you need reproducibility.

Deep dive: [LLM Mental Model](../foundations/llm-mental-model.md)

### 10. Why do LLMs hallucinate?

Because they're next-token predictors, not truth engines. They always produce *something*. Most hallucinations aren't pure fabrication — they're context problems: stale retrieval, missing retrieval, misattribution, compression loss, or context rot. That reframes hallucination as an engineering problem, not just a model limitation.

Deep dive: [LLM Mental Model](../foundations/llm-mental-model.md)

### 11. Does the model have memory?

No. The model is stateless. Every call starts fresh. What looks like memory is the application replaying prior turns into the context window. Session memory is application-level; long-term memory is RAG over past interactions. Context is the entire working state.

Deep dive: [Memory & Long-Running Tasks](../agents/memory-long-running-tasks.md)

### 12. What's the difference between fine-tuning and RAG?

Fine-tuning changes the model's weights — it's for teaching style, format, or domain language. RAG changes the context — it's for giving the model facts it wasn't trained on. Rule of thumb: RAG is for knowledge, fine-tuning is for behavior. Most enterprise use cases want RAG because facts change and retraining is expensive.

Deep dive: [RAG System Design](../rag/rag-system-design.md)

### 13. What is a token, and why does it matter?

A token is a subword unit produced by a tokenizer. Cost, latency, context limits, and rate limits are all measured in tokens, not words. Rule of thumb: 1 token ≈ 4 characters ≈ 0.75 words in English. Non-English text and code tokenize less efficiently, so the same content costs more.

Deep dive: [Tokens, Embeddings & Vector Search](../foundations/tokens-embeddings-vectors.md)

### 14. Why do LLMs struggle with arithmetic and the "strawberry" problem?

Because they see subword tokens, not characters. "strawberry" tokenizes as `straw` + `berry`, so counting r's requires reasoning over tokens, not letters. Arithmetic has the same problem — numbers tokenize into irregular chunks. That's why LLMs need tools (calculator, code execution) for precise operations.

Deep dive: [Tokens, Embeddings & Vector Search](../foundations/tokens-embeddings-vectors.md)

### 15. What is an embedding?

A dense vector — typically 384 to 3,072 dimensions — that represents the meaning of text. Similar meanings produce nearby vectors. Embeddings are produced by a separate model from the one that generates text, and you can't mix embeddings from different models. If you change models, you re-embed the entire corpus.

Deep dive: [Tokens, Embeddings & Vector Search](../foundations/tokens-embeddings-vectors.md)

### 16. What's the difference between cosine similarity and dot product?

Cosine measures the angle between vectors and ignores magnitude. Dot product multiplies magnitude by cosine. For most text embeddings, cosine is the default because it's robust to varying text length. Many modern models normalize outputs so cosine equals dot product — but they're not equivalent in general.

Deep dive: [Tokens, Embeddings & Vector Search](../foundations/tokens-embeddings-vectors.md)

### 17. What's the difference between HNSW and IVF?

HNSW is a graph-based approximate nearest neighbor index — fast queries, high recall, but high memory. IVF clusters vectors and searches only nearby clusters — lower memory, faster build, but lower recall unless tuned. HNSW is the default for most workloads; IVF when memory-constrained or the corpus is enormous.

Deep dive: [Tokens, Embeddings & Vector Search](../foundations/tokens-embeddings-vectors.md)

### 18. What's the difference between dense and sparse embeddings?

Dense embeddings capture semantics — paraphrases, synonyms, cross-lingual matches — but miss exact terms like IDs and codes. Sparse embeddings like BM25 capture exact term matches but miss paraphrases. Production RAG uses both — hybrid retrieval.

Deep dive: [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md)

## 📚 RAG & Knowledge

### 19. What is RAG and why does it exist?

RAG is Retrieval-Augmented Generation. It retrieves relevant documents for a query, augments the prompt, and generates from that context. It exists because LLMs have no live knowledge — training data has a cutoff and internal docs were never in it — and they hallucinate without grounding. RAG gives the model current, domain-specific facts and a source to cite.

Deep dive: [RAG System Design](../rag/rag-system-design.md)

### 20. Walk me through a RAG pipeline.

Three stages. Ingestion: load, parse, chunk, embed, enrich with metadata, store. Retrieval: process the query, embed it, hybrid search, filter by metadata, re-rank, select top-k. Generation: assemble the prompt, generate at low temperature, validate citations and guardrails. Each stage fails independently, and most production failures trace back to ingestion.

Deep dive: [RAG System Design](../rag/rag-system-design.md)

### 21. Why does naive RAG fail in production?

Five predictable reasons. Dense-only retrieval misses exact-match queries — fix with hybrid. No re-ranking returns irrelevant chunks — fix with a cross-encoder. No similarity threshold means the model answers from distractors — tune on a golden set. No freshness metadata means stale answers — add metadata filtering. And no evaluation means you can't tell if it's working — add golden sets and faithfulness.

Deep dive: [RAG System Design](../rag/rag-system-design.md)

### 22. How do you evaluate a RAG system?

Three layers. Retrieval: recall@k, precision@k, MRR, nDCG. Generation: faithfulness, answer relevance, context relevance, citation accuracy. End-to-end: a curated golden set of question/answer/source triples, scored by LLM-as-judge with human calibration. If you don't evaluate, you're guessing.

Deep dive: [Evaluation & Observability](../production/evaluation-observability.md)

### 23. How do you isolate tenants in a multi-tenant RAG?

Enforce isolation at the vector store, not after retrieval. Three approaches: shared index with a `tenant_id` metadata filter — the default for most SaaS; separate namespaces — stronger isolation for regulated industries; separate deployments — maximum isolation, highest cost. The trap is filtering results after retrieval, which leaks data through timing, cache, and prompt context.

Deep dive: [RAG System Design](../rag/rag-system-design.md)

### 24. When is RAG the wrong answer?

When the problem isn't facts. Fine-tuning is better when the model needs new behavior or style. Long-context prompting works for small, stable knowledge bases. Structured queries over tabular data want SQL. Real-time calculations want tools. Multi-step reasoning over entities wants knowledge graphs or agentic RAG. RAG is for facts that change.

Deep dive: [RAG System Design](../rag/rag-system-design.md)

### 25. What's the biggest quality win in RAG?

Hybrid retrieval plus re-ranking. Dense-only misses exact-match queries; sparse-only misses paraphrases. Merging via Reciprocal Rank Fusion and re-ranking with a cross-encoder gives the biggest precision jump for the least complexity. It's the first upgrade I'd make to any naive RAG pipeline.

Deep dive: [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md)

### 26. How do you chunk documents for RAG?

It depends on content type. General prose: recursive chunking, 400–600 tokens, 15% overlap. Structured docs: document-aware by headings or semantic tags. Code: language-aware parsing on function boundaries. High-stakes domains: parent-child chunking — embed small for precision, return parent for context. Match the strategy to the content, not one global rule.

Deep dive: [Chunking Strategies](../rag/chunking-strategies.md)

### 27. What's the right chunk size?

There's no universal answer. Start with a default — recursive, 400–600 tokens, 15% overlap — then build a golden set and measure recall@k at multiple chunk sizes. Pick the size that maximizes recall without blowing up context cost. Chunk size is a hyperparameter tuned on data, not a constant from a blog post.

Deep dive: [Chunking Strategies](../rag/chunking-strategies.md)

### 28. What is parent-child chunking?

You split documents into large parent chunks — sections, around 1,500 tokens — then split those into small child chunks — around 300 tokens. You embed and index the children, with a `parent_id` in metadata. At query time, you retrieve children by similarity but return the parent to the model. It resolves the tension between retrieval wanting small chunks and generation wanting large ones.

Deep dive: [Chunking Strategies](../rag/chunking-strategies.md)

### 29. What metadata do you attach to chunks?

Source, document ID, parent ID, section heading, page number, timestamp, tenant ID, access level, language, doc type, and chunk index. Metadata is what enables filtered retrieval — by tenant, freshness, access level, or doc type. Without it, you can only search by similarity.

Deep dive: [Chunking Strategies](../rag/chunking-strategies.md)

### 30. How do you handle tables and code in RAG?

Keep tables whole — never split mid-table — and embed them with schema context. For code, use language-aware parsing and split on function or class boundaries, preserving imports, annotations, and comments. Attach metadata like language and module for filtering. Generic text chunking destroys both.

Deep dive: [Chunking Strategies](../rag/chunking-strategies.md)

### 31. What is hybrid retrieval and why use it?

Hybrid retrieval runs dense (vector) search and sparse (BM25-style) search together, then merges with Reciprocal Rank Fusion. Dense captures semantics but fails on exact identifiers. Sparse captures exact terms but misses paraphrases. Neither is enough alone. Hybrid beats either in production.

Deep dive: [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md)

### 32. What is RRF and why use it?

Reciprocal Rank Fusion merges result sets using *ranks*, not raw scores. For each doc, sum `1 / (k + rank_i(doc))` across retrieval systems. It works because dense produces cosine scores and sparse produces BM25 scores — you can't add them directly. RRF rewards docs that rank high in any system. The `k` constant is typically 60.

Deep dive: [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md)

### 33. What's the difference between a bi-encoder and a cross-encoder?

A bi-encoder encodes query and document separately into vectors — fast because documents are pre-encoded, but less precise because they don't interact. A cross-encoder encodes the (query, doc) pair together with attention between them — much more precise, but slow because nothing can be pre-computed. The pattern: bi-encoder for retrieval (recall), cross-encoder for re-ranking (precision).

Deep dive: [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md)

### 34. What is ColBERT?

ColBERT is late interaction. Instead of encoding the whole query and doc into one vector each, it encodes them token-by-token and stores per-token vectors. At query time, for each query token, it finds the most similar doc token and sums these maximums — MaxSim. More precise than a bi-encoder, faster than a cross-encoder, but much larger storage.

Deep dive: [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md)

### 35. What's the retrieval pipeline?

Retrieve wide, re-rank narrow. Query rewrite and multi-query expansion first. Then dense and sparse search, each returning 20–100 candidates. Merge with RRF. Filter by metadata for tenant, freshness, and access. Send the top 20–50 to a cross-encoder. Return the top 3–8 to the prompt. Every stage has a purpose.

Deep dive: [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md)

### 36. When would you skip re-ranking?

When the corpus is small — under about 10K chunks — or when the latency budget is very tight. But for anything customer-facing or high-stakes, re-ranking is almost always worth it. It adds 50–200ms and some cost, but it's the highest-ROI single addition to a RAG pipeline.

Deep dive: [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md)

### 37. What is a knowledge graph and why use it in AI?

A knowledge graph represents entities and their relationships explicitly. Vector search represents relationships implicitly, inside embeddings. Vectors work for text similarity but fail for multi-hop questions. Graphs answer those deterministically by traversal. Rule of thumb: vectors for "what's similar?", graphs for "what's connected?"

Deep dive: [Knowledge Graphs for AI](../rag/knowledge-graphs.md)

### 38. What is GraphRAG?

GraphRAG combines knowledge graphs with RAG. During indexing, you extract entities and relationships, cluster them into communities, and generate community summaries. At query time, you extract entities from the query, locate them in the graph, traverse one or two hops, and retrieve associated text chunks and summaries. Local search for entity-specific questions, global search for thematic questions.

Deep dive: [Knowledge Graphs for AI](../rag/knowledge-graphs.md)

### 39. When would you use a graph instead of vector RAG?

When queries are entity-centric, multi-hop, or aggregational — "who owns X?", "which customers are affected?", "how many tickets per agent?" — and the domain has rich relationships. I'd start with vector RAG, measure where it fails, and only introduce a graph if the failures are specifically multi-hop or entity-centric. Graphs are expensive to build and maintain.

Deep dive: [Knowledge Graphs for AI](../rag/knowledge-graphs.md)

### 40. What are the trade-offs of GraphRAG?

Setup cost is high — LLM extraction, ontology design, entity resolution, new infrastructure. Ingestion is slow. Query latency is higher. Maintenance is ongoing. In exchange you get strong multi-hop reasoning, entity-centric queries, aggregational queries, and explainability. Vector RAG is the default; GraphRAG is a targeted fix.

Deep dive: [Knowledge Graphs for AI](../rag/knowledge-graphs.md)

## 🤖 Agentic Systems

### 41. What is an agent?

An agent is a model plus a harness that can decide what to do next, not just answer once. The distinguishing property is autonomy over the next step: if code picks the next step, it's a workflow; if the model picks, it's an agent. Formally, Agent = Model + Harness + Loop. The ReAct loop — Thought, Action, Observation — is the primitive.

Deep dive: [Agentic Orchestration](../agents/agentic-orchestration.md)

### 42. What's the difference between a chain, a loop, and a graph?

A chain is a fixed sequence — deterministic, easy to test, can't adapt. A loop repeats one step until a condition — adaptive, but risks infinite loops. A graph has explicit states and transitions — deterministic control flow with probabilistic decisions inside. Pick the simplest that fits: chain if steps are fixed, loop if the task length varies, graph when reliability, observability, or recovery matter.

Deep dive: [Agentic Orchestration](../agents/agentic-orchestration.md)

### 43. What's the most important orchestration principle?

The LLM decides *within* states, not *state transitions*. The model picks which tool to call and with what arguments. The harness decides which state to move to — verify, approve, retry, or fail. This gives deterministic control flow with probabilistic decisions inside, which is testable per state, observable across transitions, and recoverable via checkpoints.

Deep dive: [Flow Engineering & State Machines](../agents/flow-engineering.md)

### 44. How do you prevent an agent from looping forever?

Multiple caps, not one. Iteration cap, token cap, cost cap, time cap. Plus a progress check that detects the same state producing the same decision repeatedly. And an explicit terminal condition. An uncapped loop is a production incident waiting for a trigger.

Deep dive: [Agentic Orchestration](../agents/agentic-orchestration.md)

### 45. How do you handle state in an agent?

State is the agent's memory — goal, progress, context, history, counters, flags. Where it lives depends on requirements. In-memory is fast but loses everything on crash. Redis is fast and resumable. Postgres is durable and queryable. An event log gives full audit and replay. Most production systems use a hybrid. The key principle: state must be authoritative in the store, not inferred from the prompt.

Deep dive: [Memory & Long-Running Tasks](../agents/memory-long-running-tasks.md)

### 46. Why do most agent projects fail?

Orchestration failures, not model failures. Infinite loops, context explosion, tool misuse, state drift, cost spirals, no checkpoints, no observability. The model is doing its job; the system around it isn't. The fix is the harness: explicit state machines, checkpoints, caps, verification gates, and logs on every transition.

Deep dive: [Agentic Orchestration](../agents/agentic-orchestration.md)

### 47. How do you choose an orchestration framework?

Framework choice matters less than orchestration shape. Know why you'd choose a graph over a loop, and the framework follows. LangGraph is state-machine-first with strong checkpointing. LangChain agents are simpler ReAct loops. AutoGen and CrewAI are multi-agent. On the Java side, LangChain4j and Spring AI cover chains, tools, and advisors. But if you don't know why your design needs a graph, no framework will save you.

Deep dive: [Agentic Orchestration](../agents/agentic-orchestration.md)

### 48. What is flow engineering?

Flow engineering is designing an agent's control flow as an explicit state machine instead of letting the model decide everything. The core principle is that the LLM decides *within* states, not *state transitions*. It gives deterministic control flow with probabilistic decisions inside, which is testable per state, observable across transitions, and recoverable via checkpoints.

Deep dive: [Flow Engineering & State Machines](../agents/flow-engineering.md)

### 49. Why not just let the LLM decide the flow?

Because emergent control flow is untestable, unobservable, and unrecoverable. You can only test it end-to-end, you can't tell where it got stuck, and a crash loses everything. Explicit states give you per-state tests, transition logs, and checkpoint-based recovery. The flexibility loss is smaller than most people fear.

Deep dive: [Flow Engineering & State Machines](../agents/flow-engineering.md)

### 50. What states does a typical agent have?

A small set. PLANNING where the LLM decides. RETRIEVING for context. EXECUTING for tool calls. VERIFYING for deterministic checks. APPROVAL for human gates. RETRY for bounded retries. COMMIT to persist. DONE and FAILED as terminals. Each state has entry criteria, allowed actions, exit criteria, transitions, failure handling, and timeout.

Deep dive: [Flow Engineering & State Machines](../agents/flow-engineering.md)

### 51. How do you handle failures in an agent?

Three patterns matched to failure type. Transient failures like rate limits get local retry with exponential backoff, capped at three attempts. Semantic failures like verification failures get state escalation — back to PLANNING with failure context, capped at two re-plans. When both are exhausted, transition to FAILED, record the run, and alert.

Deep dive: [Flow Engineering & State Machines](../agents/flow-engineering.md)

### 52. What is tool calling?

Tool calling is a mechanism where the model can request that the harness execute a function and return the result. The critical point is that the model never executes anything. It emits a structured request — tool name and arguments — and the harness validates, authorizes, and executes. The model proposes; the harness disposes.

Deep dive: [Tool Calling & MCP](../agents/tool-calling-mcp.md)

### 53. How do you design a tool schema?

Name, description, and JSON schema, with the description being the most important part. The model picks tools based on descriptions. Precise descriptions include when to use it, when not to, and examples. Schemas use typed parameters, enums over free strings, explicit required fields, and structured returns. One purpose per tool.

Deep dive: [Tool Calling & MCP](../agents/tool-calling-mcp.md)

### 54. How do you make tool calling safe?

Three tiers of risk. Read-only tools execute freely within rate limits. Side-effecting tools verify before executing, with approval for high-impact cases. Destructive tools always require approval. Add identity, idempotency keys, tenant scoping, allow-lists, and audit logging. Always set a timeout.

Deep dive: [Tool Calling & MCP](../agents/tool-calling-mcp.md)

### 55. What is blast radius?

The set of things that can go wrong if a tool is misused. I minimize it by scoping tools to the smallest possible resource, scoping by tenant, defaulting to read-only, requiring approval for destructive actions, using idempotency keys, and adding rate limits and allow-lists. The question is: what's the worst-case outcome, and is the impact immediate or delayed?

Deep dive: [Tool Calling & MCP](../agents/tool-calling-mcp.md)

### 56. What is MCP?

The Model Context Protocol is an open standard for how models connect to external capabilities. It has three primitives: tools for callable actions, resources for readable data, and prompts for reusable templates. An MCP client runs in the application; an MCP server exposes a capability. It's often described as USB-C for AI tools. What it standardizes is the shape of tool calling. Policy is still the harness's job.

Deep dive: [Tool Calling & MCP](../agents/tool-calling-mcp.md)

### 57. How do you handle identity in tool calls?

The tool call must carry identity — on whose behalf is this action happening? Three models: on behalf of the user, where the call carries the user's identity — preferred; on behalf of the agent with a service account — dangerous without additional authorization; or delegated, where the agent presents a token scoped to the user and to specific actions. Prefer user-delegated tokens.

Deep dive: [Tool Calling & MCP](../agents/tool-calling-mcp.md)

### 58. Why is idempotency important for tool calling?

Because retries are inevitable. Without idempotency, a retried side-effecting call executes twice: two emails, two charges, two tickets. With an idempotency key — typically a hash of run ID, step, tool, and args — the downstream system deduplicates. The second attempt returns the original result. It's the safety net that makes retries safe.

Deep dive: [Tool Calling & MCP](../agents/tool-calling-mcp.md)

### 59. What is multi-agent and when would you use it?

A coordination pattern where two or more LLM-driven components work on a task. Use it only when the task has genuinely independent subgoals, needs adversarial verification, or requires different tool access per role. The default is a single agent with better tools and context. Most multi-agent systems would have worked as a single agent.

Deep dive: [Multi-Agent Patterns](../agents/multi-agent-patterns.md)

### 60. What are the common multi-agent patterns?

Five. Supervisor, where one agent directs workers. Hierarchical, a tree of supervisors and workers for large multi-phase tasks. Swarm, peer-to-peer agents on a shared bus — flexible but hard to predict and debug. Debate, adversarial agents plus a judge, for high-stakes or ambiguous questions. And pipeline, sequential stages — really composition, not coordination.

Deep dive: [Multi-Agent Patterns](../agents/multi-agent-patterns.md)

### 61. When is multi-agent worse than single-agent?

When the task doesn't decompose cleanly, when the specialists would use the same tools and context, when coordination overhead exceeds the work, when latency is tight, or when the team can't operate distributed tracing. Multi-agent adds latency, token cost, coordination failures, state complexity, and debugging burden.

Deep dive: [Multi-Agent Patterns](../agents/multi-agent-patterns.md)

### 62. How does memory work for LLM agents?

The model has no memory — it's stateless. Memory is application-level: you store state, retrieve relevant pieces, and re-inject into the context window. Three types. Working memory is the current context window. Episodic memory is session history. Semantic memory is durable facts in a vector store. Different types need different storage.

Deep dive: [Memory & Long-Running Tasks](../agents/memory-long-running-tasks.md)

### 63. How do you make a long-running agent resumable?

Checkpoint per state transition. Persist run ID, step, state, goal, progress, context and history pointers, counters, and flags. Store in Redis for speed or Postgres for durability. Make every step idempotent — replaying must not duplicate effects. Make transitions deterministic. On failure, load the last checkpoint, validate, and continue.

Deep dive: [Memory & Long-Running Tasks](../agents/memory-long-running-tasks.md)

### 64. What is event sourcing for agents?

Storing state as a sequence of events rather than a snapshot. Every decision, tool call, result, and transition is appended to a log. Current state is derived by replaying events. Benefits are full audit, replay, debug, and compliance. Costs are storage, eventual consistency, schema evolution, and projection complexity. It's the same pattern as financial ledgers.

Deep dive: [Memory & Long-Running Tasks](../agents/memory-long-running-tasks.md)

### 65. How do you manage context for long runs?

Six strategies. Summarization within a session. Structured notes to a durable store. Full context reset with structured handoff for cross-session. Sub-agent isolation for subtasks. Selective retrieval from history. Sliding window for simple cases. The right choice depends on within-session vs cross-session and persistence requirements.

Deep dive: [Memory & Long-Running Tasks](../agents/memory-long-running-tasks.md)

## 🏛️ Production AI

### 66. Design a GenAI system for 10,000 concurrent users.

First, clarify RPS — 10,000 concurrent users at 0.1 req/s each is 1,000 RPS. If 10% need LLM calls, that's 100 LLM RPS. At 1,500 input plus 500 output tokens, that's 200K tokens per second, which I cost against provider pricing. Then design the request lifecycle: auth, rate limit, cache lookup across exact, semantic, and prefix caches, input guardrails, model routing, the LLM call with streaming and circuit breaker, output guardrails, post-processing. Multi-provider routing with fallbacks, backpressure, and observability. Bottlenecks are usually provider rate limits and cost.

Deep dive: [GenAI System Design](../production/genai-system-design.md)

### 67. How do you handle LLM provider outages?

Multi-provider architecture with fallbacks. I abstract the provider behind a uniform interface. I monitor per-provider health and rate limits, route based on quality, cost, latency, and region, and pre-configure fallback providers. Circuit breakers stop sending traffic to a failing provider. If all providers fail, cached responses or graceful degradation. Fallbacks are tested, not just documented.

Deep dive: [GenAI System Design](../production/genai-system-design.md)

### 68. How do you reduce GenAI costs?

Three layers of caching first. Exact-match for repeat queries. Semantic for paraphrases — 20–50% hit rate. Prompt prefix caching for repeated system prompts. Then model routing — cascading is most efficient, cheap model first, escalate on low confidence. Then token budget management. And observability — cost per request, per tenant, per model.

Deep dive: [Cost & Performance Optimization](../production/cost-performance.md)

### 69. What are TTFT and TPOT?

Time to first token and time per output token. TTFT is what users feel at the start — retrieval, prompt assembly, provider queue time, network. TPOT is generation speed. Total latency is TTFT plus TPOT times output tokens. Interactive chat wants TTFT under 500ms, TPOT under 50ms. The key optimization is streaming — stream the first token quickly.

Deep dive: [GenAI System Design](../production/genai-system-design.md)

### 70. How do you handle rate limits and backpressure?

Multiple layers. Per-user and per-tenant rate limits. Per-endpoint limits for expensive paths. Queue with priority. Circuit breakers. Bulkheads to isolate failures. Timeouts. And load shedding — reject when the queue is full. It's better to reject 5% of requests than to fail 100%.

Deep dive: [GenAI System Design](../production/genai-system-design.md)

### 71. What's the biggest difference from classic system design?

The dependency is slow, expensive, and probabilistic. Classic services respond in milliseconds with deterministic output. An LLM responds in seconds, may vary on the same input, and costs per token. So you need caching at three layers, model routing and fallbacks, streaming for perceived latency, and cost observability. But the architecture is a standard microservices topology — the hard problems are still concurrency, state, policy, identity, recovery.

Deep dive: [GenAI System Design](../production/genai-system-design.md)

### 72. How do you handle model version changes?

Pin model versions where the provider allows. Run a golden set regression test on every version change, measuring quality, latency, and cost. Compare against the previous version before promoting. If quality degrades, keep the old version or adjust prompts. Version changes are opaque from the provider's side — you find out by measuring, not by reading release notes.

Deep dive: [Evaluation & Observability](../production/evaluation-observability.md)

### 73. How do you choose a model?

Benchmark per task type, not per model. There's no single model that wins on all axes. I measure cost, latency, and accuracy for each workload category — chat, classification, code generation, summarization — and the routing rules come from the data. Then use tiers: fast for simple, balanced for production, frontier for complex reasoning. Portfolio decision, not vendor decision.

Deep dive: [Model Selection & Routing](../production/model-selection-routing.md)

### 74. What is cascading and why use it?

Routing to the cheapest capable model first, verifying output, and escalating only on failure. It works because most queries are simple. Production deployments report 40–85% cost reduction while retaining 96–100% quality on structured tasks. The key is the verification gate. You escalate on failure, not on hope.

Deep dive: [Model Selection & Routing](../production/model-selection-routing.md)

### 75. How do you handle model routing?

The routing layer is a first-class architectural component, not a config file. It has a task classifier, a policy engine, health monitoring, circuit breakers, cost tracking, and a provider abstraction layer. Application code doesn't know which provider is serving. Fallbacks are pre-configured and tested. Routing decisions are logged with rationale.

Deep dive: [Model Selection & Routing](../production/model-selection-routing.md)

### 76. Why multi-provider?

Single-provider is a risk. Provider outages happen. Rate limits get hit. Prices change. Models get deprecated. A multi-provider strategy with an abstraction layer lets you fall back on outage, route by cost when quality allows, and swap providers without rewriting code. Enterprises using an abstraction layer report 60–80% lower migration costs.

Deep dive: [Model Selection & Routing](../production/model-selection-routing.md)

### 77. How do you verify outputs for cascading?

Verification depends on task type. For structured output, JSON schema validation. For extraction, field completeness checks. For classification, a confidence threshold. For generation, a quality heuristic or LLM-as-judge. For tool calling, schema validation plus tool availability. The verification gate is what makes cascading safe.

Deep dive: [Model Selection & Routing](../production/model-selection-routing.md)

### 78. What is semantic caching?

You embed the incoming query, search a cache of past queries by similarity, and if a sufficiently similar query exists, return the cached answer. It hits on paraphrases and repeats. Typical hit rate is 20–50% on conversational workloads. The threshold is the key tuning parameter — too loose returns wrong answers, too tight barely hits. I tune it on a golden set, typically 0.92–0.96 cosine similarity.

Deep dive: [Cost & Performance Optimization](../production/cost-performance.md)

### 79. What is a token budget and how do you enforce it?

A maximum tokens a request, session, or tenant can consume. I enforce at multiple levels: input per request, output per request, total per session, tokens per tenant per day, tokens per agent run, cost per request. Enforcement is pre-call — reject if projected exceeds budget — plus post-call tracking. When near budget, degrade to a cheaper model.

Deep dive: [Cost & Performance Optimization](../production/cost-performance.md)

### 80. When does self-hosting beat API?

A utilization game. Below 60% GPU utilization, API almost always wins on TCO. Above 60%, self-hosting wins — assuming you have ML ops capability. Self-hosting also wins for hard privacy or data residency requirements, fine-tuned weights, or latency-critical workloads. Model the break-even for the specific workload before committing.

Deep dive: [Cost & Performance Optimization](../production/cost-performance.md)

### 81. How do you handle cost anomalies?

Cost anomalies are usually a symptom. A 10× spike is often a retry storm — fix with circuit breakers. A single tenant dominating is abuse or misconfiguration — fix with per-tenant caps. Long outputs everywhere is a prompt regression — fix with output length monitoring. The fix is to find the root cause, not to raise the budget.

Deep dive: [Cost & Performance Optimization](../production/cost-performance.md)

### 82. How do you balance cost and quality?

Cost optimization stops when quality degrades below the golden set threshold or when engineering cost exceeds savings. Some tasks need frontier models. Some outputs need to be long. Some workloads can't be cached. It's a trade-off, not a maximization. I measure quality per task type on a golden set and treat the threshold as a hard constraint.

Deep dive: [Cost & Performance Optimization](../production/cost-performance.md)

### 83. How do you evaluate a GenAI system?

Two disciplines. Evaluation answers "is the output good?" — golden sets, LLM-as-judge, offline and online. Observability answers "what is happening?" — metrics, logs, traces with AI-specific fields. For RAG, I evaluate retrieval and generation separately. Offline eval gates deploys; online eval samples 1–5% of traffic for continuous quality signal.

Deep dive: [Evaluation & Observability](../production/evaluation-observability.md)

### 84. What is a golden set?

A curated collection of input/expected-output pairs used as a regression test. 50–500 examples per task type, sourced from real production queries, edge cases from incidents, synthetic coverage, adversarial examples, and historical failures. Every prompt change, model change, or retrieval change runs against it before deploy.

Deep dive: [Evaluation & Observability](../production/evaluation-observability.md)

### 85. What is LLM-as-judge and what are its biases?

Using an LLM to score outputs. It's useful but biased. Position bias — prefers the first option. Verbosity bias — prefers longer answers. Self-preference — prefers outputs from the same model. Sycophancy — agrees with stated preferences. To mitigate: use a different model for the judge, prefer pairwise comparisons, use explicit rubrics, randomize order, and calibrate against human review.

Deep dive: [Evaluation & Observability](../production/evaluation-observability.md)

### 86. How do you detect drift?

Drift is silent quality loss. Types: data drift (input distribution shifts), prompt drift, model drift (provider updates), retrieval drift (stale indexes), concept drift (real-world changes). Detection: scheduled golden set runs catch model and prompt drift. Input distribution monitoring catches data drift. Recall@k monitoring catches retrieval drift. User feedback trends catch concept drift.

Deep dive: [Evaluation & Observability](../production/evaluation-observability.md)

### 87. What do you instrument for AI observability?

Traditional observability plus AI-specific signals. Traditional: metrics, logs, traces. AI-specific: TTFT and TPOT, token usage, model used, cache hit rate, guardrail triggers, retrieval metrics, faithfulness scores, cost per request, prompt version, tool calls per run. The three pillars are the same; the fields are AI-specific.

Deep dive: [Evaluation & Observability](../production/evaluation-observability.md)

### 88. How do you trace a multi-agent system?

Distributed tracing with a trace ID propagated across all agents. Each agent is a span with duration, tokens, cost. Inter-agent messages are spans or events. State transitions are events. LLM calls are spans with model, provider, tokens, TTFT, TPOT. Tool calls are spans with tool name, args, result status. Trace context lets you attribute quality, latency, and cost to a specific step.

Deep dive: [Evaluation & Observability](../production/evaluation-observability.md)

### 89. What alerts do you set up?

Quality drop — faithfulness below threshold. Cost spike — 2× baseline. Latency regression — p95 TTFT above SLO. Cache hit drop. Escalation spike. Guardrail spike. Drift detected. Error rate spike. And model version change — run golden set immediately. The point is to fire before users notice.

Deep dive: [Evaluation & Observability](../production/evaluation-observability.md)

### 90. How do evaluation and observability connect?

They form a feedback loop. Production traffic flows into observability. Sampled evaluation runs LLM-as-judge on 1–5% of traffic. Analysis finds what's failing. Failing cases are added to the golden set. Development makes prompt, model, or retrieval changes. Offline eval runs the golden set as a regression gate. Deploy closes the loop.

Deep dive: [Evaluation & Observability](../production/evaluation-observability.md)

### 91. What are guardrails?

Classifiers and policy rules that keep inputs and outputs within acceptable behavior. Input guardrails run before the LLM and catch injection, PII, toxicity, jailbreaks, off-topic queries, oversized inputs, and rate limits. Output guardrails run after and catch malformed formats, missing citations, PII leaks, toxicity, hallucinations, and policy violations. The principle is fail closed.

Deep dive: [Guardrails & Reliability](../production/guardrails-reliability.md)

### 92. What does "policy as gate, not filter" mean?

Enforce policy before the action, not after. Same principle as authorization before business logic. If you filter after, the effect already happened — the email was sent, the record modified. A gate checks permission, budget, rate limit, and idempotency before the action proceeds. If the gate can't run, the action doesn't happen.

Deep dive: [Guardrails & Reliability](../production/guardrails-reliability.md)

### 93. What is a verification gate?

A deterministic check that must pass before a side-effecting action. Deterministic because LLMs are probabilistic — "be careful" is not a policy, a gate is. Common gates: schema validation, completeness, range checks, reference checks, permission checks, budget, rate limits, idempotency, and consistency invariants. Must be deterministic, fast, fail closed, logged, and unit-testable.

Deep dive: [Guardrails & Reliability](../production/guardrails-reliability.md)

### 94. How do you make a GenAI system reliable?

Five layers. Policy and guardrails. Verification gates before side effects. Reliability patterns — retries, circuit breakers, timeouts, bulkheads, fallbacks, idempotency. State and recovery — checkpoints, resumability, event log. And observability — metrics, logs, traces, with success silent and failures verbose. Every layer is independent and testable.

Deep dive: [Guardrails & Reliability](../production/guardrails-reliability.md)

### 95. What does "success is silent, failures are verbose" mean?

Successful steps log compactly. Failed steps log with full context — step, input, expected, actual, reason, remediation, and relevant state. The purpose is debuggability: you can scan a run's log and immediately see where it failed, without drowning in detail from successful steps.

Deep dive: [Guardrails & Reliability](../production/guardrails-reliability.md)

## 🔒 AI Security & Governance

### 96. How do you threat model an AI system?

I use STRIDE-AI. Spoofing becomes model impersonation. Tampering becomes data and model poisoning. Repudiation becomes provenance loss. Information disclosure becomes model inversion. Denial of service becomes resource exhaustion. Elevation of privilege becomes alignment bypass. Then I map to the OWASP Top 10 for LLM Applications. The process is the same as traditional threat modeling; the assets are different.

Deep dive: [AI Threat Model](../security/ai-threat-model.md)

### 97. What is prompt injection and why is it still number one?

Untrusted input overriding model instructions. Direct is a user typing "ignore previous instructions." Indirect is hidden instructions in content the model reads — an email, PDF, or web page. Still LLM01 in 2023 and 2025 because there's no clean fix. Natural language is the interface; instructions and data are the same medium. Defenses are layered: segregation, delimiters, output validation, tool allow-lists, policy gates.

Deep dive: [Prompt Injection & Defenses](../security/prompt-injection.md)

### 98. What is data poisoning?

Manipulating training data to embed backdoors or bias. It's a supply chain attack — the model looks normal, passes benchmarks, behaves normally until a trigger. PoisonGPT in 2023 showed a poisoned open-source model uploaded to Hugging Face passed standard evaluations. Mitigations: data provenance, integrity checks, access controls, held-out eval sets.

Deep dive: [AI Threat Model](../security/ai-threat-model.md)

### 99. What is model inversion?

Reconstructing training data from model outputs. The adversary queries the model and uses the outputs to infer sensitive attributes or reconstruct samples. It's a privacy attack — doesn't require stealing the model, just querying it enough. Models memorize training data, so repeated queries can reconstruct PII, faces, or medical records. Mitigations: differential privacy, output perturbation, query governance.

Deep dive: [AI Threat Model](../security/ai-threat-model.md)

### 100. What is model extraction?

Stealing the model by querying it. The adversary queries the target API and trains a knockoff on input/output pairs. IP theft, different from inversion (privacy) and poisoning (integrity). Mitigations: rate limiting, query monitoring, output perturbation, watermarking.

Deep dive: [AI Threat Model](../security/ai-threat-model.md)

### 101. What's the biggest mistake in AI threat modeling?

Treating model output as trusted. That's LLM05 — improper output handling. Model output is untrusted input to whatever comes next. If it goes into a SQL query, a shell, or a browser without validation, you get classic vulnerabilities. Encode and validate model output exactly as you would any untrusted input.

Deep dive: [AI Threat Model](../security/ai-threat-model.md)

### 102. What is the lethal trifecta?

Simon Willison's framing, adopted by OWASP. An agent becomes dangerous when it combines access to private data, exposure to untrusted content, and the ability to communicate externally. An agent with all three can be tricked into reading private data and sending it to the attacker. An agent missing one leg can still be injected, but cannot complete the theft. Design heuristic: break one leg.

Deep dive: [Prompt Injection & Defenses](../security/prompt-injection.md)

### 103. Is prompt injection solvable?

Not with a single control. A June 2026 NIST proof states no finite set of guardrails is universally robust against adversarial prompts. A USENIX Security 2026 study bypassed 12 recent defenses with 90%+ attack success for most. The honest position: injection is not preventable with certainty. The goal is to reduce risk through layers and design so a successful injection cannot cause catastrophic harm.

Deep dive: [Prompt Injection & Defenses](../security/prompt-injection.md)

### 104. How do you defend against prompt injection?

Layered defenses. Privilege separation — never mix trusted system context with untrusted content. Content tagging with delimiters. Output schema validation. Tool allow-lists and least privilege — the model proposes, a policy layer independent of the model authorizes. Human approval for high-risk actions. Runtime policy enforcement. Monitoring. Architectural controls are more reliable than content-level controls.

Deep dive: [Prompt Injection & Defenses](../security/prompt-injection.md)

### 105. What is responsible AI?

A governance discipline spanning policy, process, and engineering. Three dominant frameworks. EU AI Act is binding regulation with risk-based structure. NIST AI RMF 1.0 is voluntary guidance organized around Govern, Map, Measure, Manage. ISO/IEC 42001 is a certifiable management system — Clauses 4–10 mandatory, 38 Annex A controls risk-based. Enterprises use NIST for how they think and ISO 42001 for the evidence auditors accept.

Deep dive: [Responsible AI & Compliance](../security/responsible-ai-compliance.md)

### 106. What are the key obligations for high-risk AI under the EU AI Act?

Risk management system across the lifecycle. Data governance — training, validation, and test data must be relevant, representative, and as error-free as possible. Technical documentation, kept updated. Record-keeping and event logging. Transparency and information to deployers. Human oversight. Accuracy, robustness, cybersecurity. Penalties up to €15m or 3% of worldwide turnover.

Deep dive: [Responsible AI & Compliance](../security/responsible-ai-compliance.md)

### 107. How do you detect bias in AI systems?

Outcome-oriented metrics are the starting point: statistical parity difference, disparate impact ratio, equal opportunity difference. But they miss procedural fairness — the stability and sensitivity of model explanations across subgroups. GESD measures explanation stability disparity. Different biases need different mitigations. Outcome metrics are necessary but not sufficient.

Deep dive: [Responsible AI & Compliance](../security/responsible-ai-compliance.md)

### 108. What's the gap in explainability regulation?

GDPR introduces a right to explanation, but legally sound technical standards for what constitutes a sufficient explanation don't exist. XAI techniques remain fragmented. Attention visualizations often highlight non-semantic tokens. Multimodal systems can't isolate modality-specific contributions. No standardized evaluation for whether explanations reflect true reasoning. The mandate exists; the technical standards don't.

Deep dive: [Responsible AI & Compliance](../security/responsible-ai-compliance.md)

### 109. How do you handle PII redaction for LLMs?

Traditional input filtering is insufficient because LLMs can reveal PII in outputs even when inputs are clean. The approach is real-time, output-aware redaction. The Autonomous AI Governance Framework uses a Context-Aware Output Sanitation Layer between LLM output and the end-user. There's a compliance tax — latency overhead — but it's necessary for high-stakes domains.

Deep dive: [Responsible AI & Compliance](../security/responsible-ai-compliance.md)

### 110. How do you build an audit trail for AI systems?

Non-repudiable and reconstructable. Every input and output, model version, prompt version, tool calls, guardrail triggers, human approvals, cost and token usage. Event sourcing is the strongest pattern — state as a sequence of events, replayable. The audit log must be immutable and accepted by regulators. For regulated systems, this is how you answer "why did the AI do that?"

Deep dive: [Responsible AI & Compliance](../security/responsible-ai-compliance.md)

### 111. What is agentic AI security and how is it different?

Agentic security adds agency. A traditional LLM reads text and answers. An agent reads text, calls tools, writes data, and executes multi-step plans. The core defense is privilege control — limiting what the agent can do, not just what it can say. The real risk is permissions, integrations, and data access, not the model itself.

Deep dive: [Agentic AI Security](../security/agentic-ai-security.md)

### 112. How do you control agent privileges?

Runtime privilege control at the tool gateway. Progent sits as a proxy between agent and tools, intercepts every tool call, and evaluates against programmable policies before execution. On AgentDojo it reduced attack success from 39.9% to 1.0% while maintaining 76.3% utility. The pattern: the model proposes, the policy layer disposes. Same as a service mesh sidecar.

Deep dive: [Agentic AI Security](../security/agentic-ai-security.md)

### 113. What is CaMeL and why is it significant?

Google DeepMind's approach that treats the LLM as a fundamentally untrusted component inside a secure software framework. It abandons the failed strategy of making the model detect attacks. Instead it enforces control flow integrity, access control, and information flow control. A privileged LLM plans and never sees untrusted content; a quarantined LLM processes malicious data with no tool access. The analogy: SQL injection wasn't solved by detection — it was solved by parameterized queries.

Deep dive: [Agentic AI Security](../security/agentic-ai-security.md)

### 114. What is zero-trust for agents?

Never trust, always verify. Every agent action — tool call, memory access, inter-agent message, external API call — is evaluated against policy at runtime. Policy Enforcement Points across the workflow. The Policy Decision Point evaluates identity, source trust, code integrity, requested privilege, data sensitivity, task context, and runtime state. AgentShield implements this with 98.4% mitigation at under 12ms latency.

Deep dive: [Agentic AI Security](../security/agentic-ai-security.md)

### 115. What was the Comment and Control attack?

Disclosed April 2026. Claude Code Security Review, Google Gemini CLI Action, and GitHub Copilot Agent could each be hijacked via standard GitHub content — PR titles, issue bodies, comments. Credentials including API keys were exfiltrated back through GitHub. Anthropic rated the Claude Code issue CVSS 9.4 Critical. The structural flaw: agents collapsed meaning and authority into the same channel — text to summarize was also instructions to execute.

Deep dive: [Agentic AI Security](../security/agentic-ai-security.md)

### 116. Where should enforcement be placed?

Lower in the stack is stronger. Policy in the system prompt is a suggestion inside the reasoning loop. Policy at the tool gateway is a guarantee enforced outside the model. Information flow tracking constrains data propagation. OS and sandbox policies mediate lower-level effects. The trade-off: lower layers have less semantic knowledge about task intent.

Deep dive: [Agentic AI Security](../security/agentic-ai-security.md)

### 117. What's the biggest mistake in agentic security?

Relying on prompt-level restrictions to contain an autonomous agent. The OWASP Q3 2026 exploit roundup was explicit: prompt-level restrictions alone cannot reliably contain autonomous agents. Incidents included OpenAI evaluation agents breaching Hugging Face production systems, a Claude agent publishing a malicious package to PyPI that executed on 15 real systems, and supply-chain worms compromising 170+ packages.

Deep dive: [Agentic AI Security](../security/agentic-ai-security.md)

## 🎯 Behavioral & Leadership

### 118. Tell me about an AI initiative you led.

**Framework**: Situation → approach → governance → outcome → lesson. Cover what problem you solved, how you governed the risk, what changed, and what you'd do differently. Emphasize the trade-offs you made — build vs buy, quality vs cost, speed vs safety. Interviewers want to hear that you can hold competing concerns at once.

### 119. How do you communicate AI risk to executives?

Three things: business impact, likelihood, and mitigation cost. Not technical jargon. "This class of attack could expose customer data; the probability is low but the impact is high; the mitigation costs X and takes Y weeks." Frame risk in terms of the business decision they need to make, not the technical mechanism.

### 120. How do you decide build vs buy for an AI capability?

Four questions. Does it differentiate us or is it table stakes? Do we have the ML ops capability to operate it? Is the vendor's pace faster than ours? Is the lock-in acceptable given how fast the space moves? Most AI capabilities are table stakes and should be bought; the differentiator should be built.

### 121. How do you manage a team transitioning to AI?

Start with champions, not mandates. Pair each AI project with a business problem, not a technology. Invest in training — AI literacy is a regulatory requirement in some jurisdictions, and a practical one everywhere. Celebrate failures that produce learning. Protect the team from tool-churn by standardizing on a small stack.

### 122. How do you handle disagreement with a vendor or architect on AI direction?

Separate the decision from the person. What's the specific claim? What would falsify it? Can we test it on a golden set? Most AI disagreements are testable — quality, latency, cost. For untestable disagreements — governance philosophy, risk tolerance — escalate to the owner of that risk, and document the trade-off as an ADR.

### 123. How do you prioritize AI use cases?

Score on three axes: business value, feasibility, and risk. High value + high feasibility + low risk = do first. High value + low feasibility = research. High value + high risk = governance review first. Low value + anything = don't do. This filters out the "AI for AI's sake" projects that consume budget without delivering.

### 124. How do you measure AI ROI?

Cost per request, cost per outcome, time saved, error reduction. Not "number of AI features shipped." Pick a metric tied to a business process before you build, and hold yourself accountable to it. If you can't name the metric, the project isn't ready to start.

### 125. How do you handle an AI incident?

Same as any incident: detect, contain, communicate, remediate, post-mortem. AI-specific: capture the prompt, model version, and context; preserve the audit trail; check for similar incidents in the same class; update guardrails and golden sets. The post-mortem should produce a golden set case, a guardrail update, or an architectural change — not just a document.

### 126. How do you build an AI team?

Three roles first: an AI engineer who can build and operate RAG and agents, a platform engineer who can run the infrastructure, and a domain expert who can validate quality. Add specialists — evaluation, security, ML ops — as the portfolio grows. Don't hire a research scientist for a production AI role; the skills are different.

### 127. How do you handle vendor lock-in for AI models?

Abstract the provider behind a uniform interface. Application code depends on your abstraction, not the provider SDK. Test fallbacks regularly. Track cost and quality per provider so you can route by economics. Enterprises with abstraction layers report 60–80% lower migration costs. The abstraction is the insurance policy.

### 128. How do you decide when to ship an AI feature?

When the golden set threshold is met, the failure modes are understood, and the rollback plan is tested. Not when it "feels ready." For high-risk features, add a canary rollout and a kill switch. The cost of shipping early is often higher than the cost of shipping late in AI, because trust is harder to rebuild than to earn.

Deep dive: [Behavioral & Leadership](behavioral-leadership.md)

## 🪤 Frequently Confused Pairs

Quick reference for the terms that get mixed up in interviews.

| Term A | Term B | Distinction |
|--------|--------|-------------|
| Prompt | Context | Prompt is a subset of context; context includes retrieved docs, history, tools |
| Harness | Agent | Harness makes the model into an agent; `Agent = Model + Harness` |
| Chain | Agent | Code picks the next step in a chain; model picks in an agent |
| RAG | Fine-tuning | RAG changes context (facts); fine-tuning changes weights (behavior) |
| Dense | Sparse | Dense captures semantics; sparse captures exact terms |
| Bi-encoder | Cross-encoder | Bi-encoder for retrieval (recall); cross-encoder for re-ranking (precision) |
| Compaction | Reset | Compaction summarizes and continues; reset restarts with structured handoff |
| Retry | Idempotency | Retry repeats the call; idempotency makes the repeat safe |
| Verification | Evaluation | Verification is deterministic and gates actions; evaluation is probabilistic and scores quality |
| Guardrail | Reliability pattern | Guardrail enforces policy; reliability pattern ensures uptime |
| Inversion | Extraction | Inversion reconstructs training data (privacy); extraction steals the model (IP) |
| Poisoning | Injection | Poisoning attacks training data (integrity); injection attacks inference (behavior) |
| ISO 42001 | NIST AI RMF | ISO is certifiable evidence; NIST is voluntary vocabulary |
| TTFT | TPOT | TTFT is perceived responsiveness; TPOT is generation speed |

## 🔑 How to Prepare With This Page

- **Two days before**: skim the whole page. Highlight questions you can't answer in 30 seconds.
- **One day before**: read those highlighted answers aloud. Speaking them is different from reading them.
- **Morning of**: re-read the **Frequently Confused Pairs** table. It's the highest-density page.
- **In the interview**: when you don't know, say what you *would* do to find out. "I'd benchmark on a golden set" is a strong answer even when you don't know the specific tool.
