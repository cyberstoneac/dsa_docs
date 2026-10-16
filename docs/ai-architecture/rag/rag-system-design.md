# 📚 RAG System Design

> Ingestion, retrieval, generation, evaluation, and tenant isolation for enterprise RAG.

!!! abstract "TL;DR"
    - **RAG = Retrieval-Augmented Generation.** Fetch relevant context, then let the model answer from it.
    - RAG exists because models have **no live knowledge** and **hallucinate without grounding**.
    - The pipeline has **three stages**: ingestion, retrieval, generation. Each fails independently.
    - There are **52+ named RAG variants** — you don't need all of them. You need the right 3–5 for your use case.
    - **Naive RAG fails** in production. The fixes are chunking, hybrid retrieval, re-ranking, and evaluation.
    - **Evaluation is not optional.** Golden sets, recall@k, faithfulness, and answer relevance.
    - **Tenant isolation** must be enforced at the vector store, not after retrieval.

## 🧠 Concept

### What RAG is, and why it exists

**RAG = Retrieval-Augmented Generation.** Instead of relying on the model's training data, you:

1. **Retrieve** relevant documents for the query
2. **Augment** the prompt with those documents
3. **Generate** the answer from the retrieved context

RAG exists because LLMs have two fundamental limits:

- **No live knowledge** — training data has a cutoff, and internal docs were never in it
- **Hallucination without grounding** — the model invents plausible answers when it lacks context

RAG solves both: it gives the model *current, domain-specific facts* at query time, and it gives the answer a *source* the system can cite.

**Interview framing**: RAG is for *knowledge*, fine-tuning is for *behavior*. Most enterprise use cases want RAG because facts change and retraining is expensive.

### The three stages

Every RAG system has the same three stages. Each one fails independently, and interviewers test whether you can isolate failures to the right stage.

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  INGESTION  │    │  RETRIEVAL  │    │ GENERATION  │
│             │    │             │    │             │
│  Load       │    │  Embed      │    │  Prompt     │
│  Chunk      │    │  Search     │    │  Generate   │
│  Embed      │    │  Filter     │    │  Cite       │
│  Store      │    │  Re-rank    │    │  Validate   │
└─────────────┘    └─────────────┘    └─────────────┘
     offline            online            online
```

**Ingestion** is offline (or near-real-time). **Retrieval** and **generation** are online, per query.

### Stage 1 — Ingestion

Ingestion is where most RAG quality is won or lost. It's also where most teams underinvest.

**Load** — pull documents from sources:
- File systems, S3, SharePoint, Confluence, Notion
- Databases (SQL, NoSQL)
- APIs (Slack, Jira, GitHub, Salesforce)
- Web crawls

**Parse** — extract clean text:
- PDFs are the hard case: tables, headers/footers, multi-column layouts
- HTML needs boilerplate removal
- Code needs language-aware parsing
- Structured data (CSV, JSON) needs field-aware handling

**Chunk** — split into embedding-sized units:
- 200–800 tokens typical, 10–20% overlap
- Recursive splitting (paragraph → sentence → word) is the safe default
- Document-aware splitting for structured docs (Markdown headings, code blocks)
- Parent-child chunking for precision retrieval + rich context
- See [Chunking Strategies](chunking-strategies.md)

**Embed** — convert chunks to vectors:
- One embedding model for the whole corpus (never mix)
- Re-embed everything if you change models
- Batch for cost efficiency

**Enrich** — add metadata:
- Source, author, timestamp, tenant, access level
- Section heading, document title, parent document ID
- Metadata is what enables filtering, freshness, and tenant isolation

**Store** — write to the vector DB:
- Vectors + metadata + original chunk text
- Choose index type (HNSW default, IVF for memory-constrained)
- See [Tokens, Embeddings & Vector Search](../foundations/tokens-embeddings-vectors.md)

**Ingestion interview point**: when retrieval fails, the first question is "how was the data ingested?" Bad parsing and bad chunking cause more failures than bad models.

### Stage 2 — Retrieval

Retrieval decides *which* context the model sees. It's the highest-leverage stage for quality.

**Query processing**:
- **Query rewriting** — resolve pronouns, expand abbreviations
- **Query expansion** — add synonyms, related terms
- **HyDE** — generate a hypothetical answer, embed it, retrieve similar docs
- **Multi-query** — generate 3–5 query variants, retrieve for each, merge

**Embed the query** — same model as ingestion, no exceptions.

**Search**:
- **Dense** — vector similarity (cosine, dot product)
- **Sparse** — BM25, SPLADE, exact term match
- **Hybrid** — merge dense + sparse results (Reciprocal Rank Fusion)
- **Metadata filtering** — tenant, freshness, access level, doc type

**Re-rank**:
- Cross-encoder re-ranker scores (query, doc) pairs for precision
- Typically re-ranks top 20–50 down to top 3–5
- Slower than vector search but dramatically better precision
- See [Hybrid Retrieval & Re-ranking](hybrid-retrieval-reranking.md)

**Select**:
- Choose top-k after re-ranking
- Balance precision (fewer, better docs) vs. recall (more docs, more noise)
- Typical k: 3–8 after re-ranking; 20–50 before

**Retrieval interview point**: the single biggest quality win in RAG is **hybrid retrieval + re-ranking**. Naive dense-only retrieval fails on exact-match queries (IDs, error codes, acronyms).

### Stage 3 — Generation

Generation turns retrieved context into an answer.

**Prompt assembly**:
- System prompt with rules ("answer only from context")
- Retrieved docs, ordered with best last (U-shaped attention)
- User question last
- Explicit "say INSUFFICIENT_CONTEXT if not answerable"

**Generation parameters**:
- **Temperature**: low (0–0.3) for factual answers
- **Max tokens**: cap for cost and latency
- **Structured output**: JSON for downstream systems

**Citation enforcement**:
- Ask the model to cite source chunk IDs
- Validate citations post-generation (does the cited chunk actually support the claim?)
- Reject or flag ungrounded answers

**Guardrails**:
- Input classifier (prompt injection, PII)
- Output classifier (toxicity, PII leak, policy violation)
- See [Guardrails & Reliability](../production/guardrails-reliability.md)

**Generation interview point**: hallucination in RAG is usually a *retrieval* problem (missing/wrong context), not a generation problem. Fix retrieval first.

### Naive RAG vs. production RAG

**Naive RAG** (what most tutorials show):
1. Chunk documents with fixed size
2. Embed with a default model
3. Retrieve top-5 by cosine similarity
4. Insert into prompt, generate

This works in demos and fails in production for predictable reasons:

| Naive RAG failure | Root cause | Fix |
|-------------------|-----------|-----|
| Misses exact-match queries | Dense-only retrieval | Hybrid retrieval |
| Returns irrelevant chunks | No re-ranking | Cross-encoder re-ranker |
| Answers from distractors | No similarity threshold | Tune threshold on golden set |
| Misses multi-hop questions | Single-shot retrieval | Query decomposition, agentic RAG |
| Stale answers | No freshness metadata | Metadata filtering, re-indexing |
| Leaks tenant data | No access control | Metadata filter at query time |
| Can't tell if it's working | No evaluation | Golden sets, recall@k, faithfulness |

**Production RAG** = naive RAG + hybrid retrieval + re-ranking + metadata filtering + evaluation + guardrails.

### The 52 RAG variants (and which ones matter)

Research catalogs 52+ named RAG architectures. You don't need all of them. You need to recognize the categories and pick 3–5 for your use case.

| Category | Variants | When to use |
|----------|----------|-------------|
| **Naive** | Naive RAG | Prototypes only |
| **Advanced** | Hybrid, re-ranked, multi-query | Default production baseline |
| **Modular** | Composable retrieval + generation modules | Complex domains, multiple sources |
| **Agentic** | Agent decides when/what to retrieve | Multi-hop, tool-augmented |
| **Graph** | GraphRAG, entity-based retrieval | Entity relationships matter |
| **Corrective** | CRAG — retrieve, evaluate, re-retrieve | High-stakes, quality-critical |
| **Self** | Self-RAG — model critiques its own retrieval | Research; complex to operate |
| **Adaptive** | Route queries to different retrieval strategies | Mixed query types |
| **HyDE** | Embed a hypothetical answer | Sparse queries, cold start |
| **Fusion** | Multi-query + RRF | Ambiguous queries |

**Interview framing**: name the category, then say which variant you'd pick and why. "For a customer support bot with exact-match error codes, I'd start with advanced RAG — hybrid retrieval plus re-ranking — and add agentic retrieval if multi-hop questions appear."

### Evaluation: the part most teams skip

If you don't evaluate, you're guessing. RAG evaluation has three layers:

**Retrieval quality**:
- **Recall@k** — was the right doc in the top k?
- **Precision@k** — how many of the top k were relevant?
- **MRR** — mean reciprocal rank of the first relevant doc
- **nDCG** — normalized discounted cumulative gain

**Generation quality**:
- **Faithfulness** — does the answer follow from the retrieved context?
- **Answer relevance** — does it answer the question?
- **Context relevance** — was the retrieved context actually relevant?
- **Citation accuracy** — do cited sources support the claims?

**End-to-end**:
- **Golden set** — curated (question, expected answer, expected sources) triples
- **LLM-as-judge** — automated scoring, with bias awareness
- **Human review** — sample-based, for calibration

**Interview point**: mention **golden sets** and **faithfulness** early. It signals you've run RAG in production, not just tutorials.

See [Evaluation & Observability](../production/evaluation-observability.md) for depth.

### Tenant isolation

Multi-tenant RAG is where security and retrieval meet. The rule is absolute:

**Enforce tenant isolation at the vector store, not after retrieval.**

Three approaches:

| Approach | How | Trade-off |
|----------|-----|-----------|
| **Shared index, metadata filter** | One index, every query filters by `tenant_id` | Efficient; requires discipline |
| **Separate namespaces** | One index per tenant (or per tenant group) | Strong isolation; more indexes |
| **Separate deployments** | Dedicated vector DB per tenant | Maximum isolation; highest cost |

**Shared index with metadata filter** is the default for most SaaS. **Separate namespaces** for regulated industries. **Separate deployments** only for the largest or most sensitive tenants.

**Interview trap**: "just filter the results after retrieval" is wrong — it leaks data through timing, cache, and prompt context. Filter at the query, always.

### Cost and latency

RAG has cost at every stage:

| Stage | Cost driver | Optimization |
|-------|------------|--------------|
| Ingestion | Embedding API calls | Batch, cache, incremental re-index |
| Retrieval | Vector DB queries, re-ranker calls | Index tuning, cache frequent queries |
| Generation | Input tokens (context) + output tokens | Trim context, use cheaper models for simple queries |
| Storage | Vector DB size | Smaller embeddings, compression (PQ) |

Latency budget (typical):
- Query embedding: 20–100ms
- Vector search: 10–50ms
- Re-ranking: 50–200ms
- Generation: 500ms–5s (dominated by output tokens)

**Interview point**: the biggest latency lever is **output token count**. TTFT (time to first token) is retrieval + prompt assembly; total latency is dominated by generation.

### When RAG is the wrong answer

RAG is not universal. Alternatives:

| Problem | Better approach |
|---------|----------------|
| Model needs new *behavior* or *style* | Fine-tuning |
| Small, stable knowledge base | Long-context prompting |
| Structured queries over tabular data | SQL, not RAG |
| Real-time calculations | Tools (calculator, code execution) |
| Multi-step reasoning over entities | Knowledge graphs or agentic RAG |
| Simple classification | Few-shot prompting or a small fine-tuned model |

**Interview framing**: "RAG is for facts that change. Fine-tuning is for behavior that doesn't."

## 📐 Diagram

```d2
direction: down

subgraph ingestion {
  docs: Documents\n(PDF, HTML, DB, API)
  parse: Parse\n(clean text)
  chunk: Chunk\n(200–800 tokens)
  embed: Embed\n(one model)
  enrich: Enrich metadata\n(tenant, source, date)
  store: Store\n(Vector DB + metadata)
  docs -> parse -> chunk -> embed -> enrich -> store
}

subgraph retrieval {
  query: User query
  qproc: Query processing\n(rewrite, expand, multi-query)
  qembed: Embed query
  search: Hybrid search\n(dense + sparse)
  filter: Metadata filter\n(tenant, freshness)
  rerank: Re-rank\n(cross-encoder)
  select: Select top-k
  query -> qproc -> qembed -> search -> filter -> rerank -> select
}

subgraph generation {
  assemble: Assemble prompt\n(system + docs + question)
  generate: Generate\n(low temp, cited)
  validate: Validate\n(citations, guardrails)
  answer: Answer + sources
  assemble -> generate -> validate -> answer
}

store -> search: vectors
select -> assemble: context
```

## 🎯 Interview Answer

**If asked: "What is RAG and why does it exist?"**

**Say:** RAG is Retrieval-Augmented Generation. It retrieves relevant documents for a query, augments the prompt with them, and generates an answer from that context. It exists because LLMs have no live knowledge — training data has a cutoff and internal docs were never in it — and they hallucinate without grounding. RAG gives the model current, domain-specific facts at query time and gives the answer a source to cite. Rule of thumb: RAG is for knowledge, fine-tuning is for behavior.

**If asked: "Walk me through a RAG pipeline."**

**Say:** Three stages. Ingestion: load, parse, chunk, embed, enrich with metadata, store in a vector DB. Retrieval: process the query, embed it, hybrid search over dense and sparse indexes, filter by metadata, re-rank with a cross-encoder, select top-k. Generation: assemble the prompt with system rules and retrieved context, generate at low temperature, validate citations and guardrails. Each stage fails independently, and most production failures trace back to ingestion — bad parsing, bad chunking — rather than the model.

**If asked: "Why does naive RAG fail in production?"**

**Say:** Five predictable reasons. Dense-only retrieval misses exact-match queries like error codes and IDs — fix with hybrid retrieval. No re-ranking returns irrelevant chunks — fix with a cross-encoder. No similarity threshold means the model answers from distractors — fix by tuning on a golden set. No freshness metadata means stale answers — fix with metadata filtering and re-indexing. And no evaluation means you can't tell if it's working — fix with golden sets, recall@k, and faithfulness.

**If asked: "How do you evaluate a RAG system?"**

**Say:** Three layers. Retrieval: recall@k, precision@k, MRR, nDCG. Generation: faithfulness, answer relevance, context relevance, citation accuracy. End-to-end: a curated golden set of question/answer/source triples, scored by LLM-as-judge with human calibration. If you don't evaluate, you're guessing.

**If asked: "How do you isolate tenants in a multi-tenant RAG?"**

**Say:** Enforce isolation at the vector store, not after retrieval. Three approaches: shared index with a `tenant_id` metadata filter — the default for most SaaS; separate namespaces per tenant — stronger isolation for regulated industries; separate deployments — maximum isolation, highest cost. The trap is filtering results after retrieval, which leaks data through timing, cache, and prompt context. Filter at the query, always.

**If asked: "When is RAG the wrong answer?"**

**Say:** When the problem isn't facts. Fine-tuning is better when the model needs new behavior or style. Long-context prompting works for small, stable knowledge bases. Structured queries over tabular data want SQL, not RAG. Real-time calculations want tools. Multi-step reasoning over entities wants knowledge graphs or agentic RAG. RAG is for facts that change.

**If asked: "What's the biggest quality win in RAG?"**

**Say:** Hybrid retrieval plus re-ranking. Dense-only retrieval misses exact-match queries; sparse-only misses paraphrases. Merging them via Reciprocal Rank Fusion and re-ranking with a cross-encoder gives the biggest precision jump for the least complexity. It's the first upgrade I'd make to any naive RAG pipeline.

## 🪤 Interview Traps

- **"RAG is fine-tuning."** No — RAG adds facts at query time; fine-tuning changes weights. Different problems.
- **"Dense retrieval is enough."** No — exact-match queries fail. Use hybrid.
- **"Just retrieve more docs."** More docs = more noise. Precision beats recall after re-ranking.
- **"Filter tenants after retrieval."** Leaks data. Filter at the query.
- **"Hallucination is a generation problem."** Usually a retrieval problem. Fix retrieval first.
- **"Evaluation is optional."** Without it, you're guessing. Golden sets and faithfulness are table stakes.
- **"More RAG variants = better."** 52 variants exist; you need 3–5. Complexity is a cost.
- **"The model will cite correctly."** Citations must be validated post-generation; models sometimes cite irrelevant sources.

## 🔑 Key Interview Tips

- Lead with the **three stages** (ingestion, retrieval, generation). It shows you think in systems, not features.
- Say **"RAG is for knowledge, fine-tuning is for behavior."** One sentence, signals you understand the boundary.
- Bring up **hybrid retrieval + re-ranking** as the biggest quality win. It's the correct engineering answer and most candidates miss it.
- Mention **golden sets** and **faithfulness** early. It signals production experience.
- Say **"enforce tenant isolation at the vector store, not after retrieval."** It's a security-correct answer that most candidates get wrong.
- For "naive RAG fails," name the **five predictable failures** and their fixes. It shows pattern recognition.
- When discussing variants, name the **category** and pick 3–5. Don't dump 52 names.
- Mention **citation validation** post-generation. It shows you don't trust the model blindly.
- Frame cost and latency in **tokens and stages**. It signals operational awareness.

## ⚠️ Common Pitfalls

- **Underinvesting in ingestion.** Parsing and chunking cause most failures, not the model.
- **Dense-only retrieval.** Misses exact-match queries. Add sparse or hybrid.
- **No re-ranking.** Top-k by vector similarity alone is noisy.
- **No similarity threshold.** The model answers from distractors.
- **Mixing embedding models.** Re-embed everything if you switch.
- **No metadata.** Freshness, access control, and filtering all depend on it.
- **Filtering tenants after retrieval.** Leaks data. Filter at the query.
- **No evaluation.** You can't improve what you don't measure.
- **Ignoring citation accuracy.** Models cite irrelevant sources; validate post-generation.
- **Over-engineering the variant.** Start with advanced RAG (hybrid + re-rank) before jumping to agentic or graph.
- **Skipping the "insufficient context" path.** Without it, the model invents answers.
- **No re-indexing strategy.** Stale vectors degrade retrieval silently.
