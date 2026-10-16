# 🔢 Tokens, Embeddings & Vector Search

> Tokenization, embedding models, cosine similarity, and vector databases.

!!! abstract "TL;DR"
    - **Tokens** are the atomic units of LLM input/output. Cost, latency, and limits are all measured in tokens.
    - **Embeddings** are dense vector representations of meaning. Similar meaning → nearby vectors.
    - **Cosine similarity** is the default distance metric; **dot product** and **Euclidean** are alternatives.
    - **Vector databases** store and index embeddings for fast approximate nearest-neighbor (ANN) search.
    - **HNSW** and **IVF** are the two dominant index types; HNSW is the default for most use cases.
    - **Dense vs. sparse** embeddings capture different things. Production RAG uses **both** (hybrid retrieval).

## 🧠 Concept

### Tokens: the atomic unit

A **token** is a subword unit produced by a tokenizer. Modern LLMs use BPE (Byte Pair Encoding), WordPiece, or SentencePiece — all variants of "split text into the most frequent subword units."

Examples (approximate, tokenizer-dependent):

| Text | Tokens | Count |
|------|--------|-------|
| "Java" | `Java` | 1 |
| "unbelievable" | `un` + `believ` + `able` | 3 |
| "ChatGPT" | `Chat` + `GPT` | 2 |
| "Hello, world!" | `Hello` + `,` + ` world` + `!` | 4 |

Rules of thumb (English):

- 1 token ≈ 4 characters
- 1 token ≈ 0.75 words
- 100 tokens ≈ 75 words
- 1,000 tokens ≈ 750 words

**Non-English text and code tokenize less efficiently.** The same content in Japanese, Arabic, or Python code may cost 2–3× more tokens. This matters for global products and cost forecasting.

Why tokens matter:

| Concern | Measured in |
|---------|-------------|
| Cost | Tokens (input + output, priced separately) |
| Latency | Output tokens (time per output token, TPOT) |
| Context limit | Tokens (input + output combined) |
| Rate limits | Tokens per minute (TPM) |
| Budget enforcement | Tokens per request / session |

**Interview point**: when asked "how do you estimate cost?", answer in tokens. Never in words or characters.

### Tokenization gotchas

Tokenization causes real production bugs:

- **Arithmetic**: `1234 + 5678` may tokenize as `123` + `4` + ` +` + ` 56` + `78`, making arithmetic unreliable. This is why LLMs need a calculator tool.
- **String manipulation**: reversing "strawberry" requires reasoning over `straw` + `berry`, not characters. Hence the famous "how many r's in strawberry" failures.
- **Code**: identifiers like `getUserById` may split as `get` + `User` + `By` + `Id`, which is usually fine, but `UUID`-style strings tokenize poorly.
- **JSON**: structured output is token-expensive. Whitespace and quotes add up.
- **Non-English**: costs and limits shift significantly.

### Embeddings: meaning as vectors

An **embedding** is a dense vector (typically 384–3,072 dimensions) that represents the meaning of text. Produced by an embedding model (not the same model that generates text).

Properties:

- **Semantic similarity**: "dog" and "puppy" are close; "dog" and "airplane" are far
- **Fixed size per model**: a 1,536-dim model always outputs 1,536-dim vectors
- **Not interpretable**: individual dimensions don't map to concepts
- **Language-agnostic**: good models place "dog" and "chien" near each other
- **Multimodal**: some models embed text, images, and audio into the same space

Common embedding models:

| Model | Dimensions | Notes |
|-------|-----------|-------|
| OpenAI `text-embedding-3-small` | 1,536 | Cheap, fast, good default |
| OpenAI `text-embedding-3-large` | 3,072 | Higher quality, 6× cost |
| Cohere `embed-v3` | 1,024 | Strong multilingual |
| Voyage `voyage-3` | 1,024 | Strong on code and legal |
| BGE, E5, Nomic (open) | 384–1,024 | Self-hostable, competitive |
| Sentence-Transformers (open) | 384–768 | Classic baseline, fast |

**Interview point**: you cannot mix embedding models. A vector from model A is meaningless in model B's space. If you change models, you must re-embed the entire corpus.

### Vector similarity: how "close" is measured

Three common metrics:

| Metric | Formula intuition | When to use |
|--------|------------------|-------------|
| **Cosine similarity** | Angle between vectors; ignores magnitude | Default for text; robust to length |
| **Dot product** | Magnitude × cosine | When vectors are normalized (equivalent to cosine) |
| **Euclidean (L2)** | Straight-line distance | When magnitude matters |

For most text embeddings, **cosine similarity** is the default. Most modern embedding models are trained to be used with cosine, and often normalize outputs so cosine == dot product.

Similarity is typically reported as a score between -1 and 1 (cosine) or 0 and 1 (normalized). Higher = more similar.

**Threshold discipline**: retrieval quality depends on a similarity threshold. Too low → noise. Too high → missed hits. Tune on a golden set, not by feel.

### Vector databases: storing and searching embeddings

A **vector database** stores embeddings and supports fast similarity search over millions or billions of vectors. Naive search is O(n) per query — too slow at scale. Vector DBs use **Approximate Nearest Neighbor (ANN)** indexes to trade a small amount of recall for large speed gains.

Two dominant index types:

| Index | How it works | Trade-off |
|-------|-------------|-----------|
| **HNSW** (Hierarchical Navigable Small World) | Graph-based; navigates layers from coarse to fine | Fast queries, high recall, high memory, slower build |
| **IVF** (Inverted File Index) | Clusters vectors; searches only nearby clusters | Lower memory, faster build, lower recall unless tuned |

**Default choice**: HNSW. It gives the best query latency/recall trade-off for most workloads, at the cost of memory. IVF is preferred when memory is constrained or the corpus is enormous.

Other index types:

- **Flat** (brute force) — exact but slow; fine for <100K vectors
- **PQ** (Product Quantization) — compresses vectors; lower memory, lower recall
- **DiskANN** — disk-based; scales to billions of vectors with acceptable latency

### Vector database options

| Category | Examples | Notes |
|----------|----------|-------|
| **Dedicated** | Pinecone, Weaviate, Qdrant, Milvus | Built for scale; managed or self-hosted |
| **Extension** | pgvector (Postgres), Redis Vector, MongoDB Atlas Vector | Reuse existing infra; simpler ops |
| **Search engine** | Elasticsearch, OpenSearch | Hybrid retrieval built-in |
| **In-process** | FAISS, Annoy, HNSWlib | Library, not a DB; embed in your app |

**Architect's rule**: if you already run Postgres and your corpus is under a few million vectors, **pgvector** is almost always the right first choice. Move to a dedicated vector DB when scale, latency, or hybrid retrieval demands it.

### Dense vs. sparse embeddings

**Dense** embeddings (the ones above) capture semantics. **Sparse** embeddings (like BM25, SPLADE) capture exact term matches.

| Type | Strength | Weakness |
|------|---------|----------|
| **Dense** | Paraphrase, synonyms, cross-lingual | Misses exact terms, IDs, codes |
| **Sparse** | Exact match, rare terms, acronyms | Misses paraphrases |

**Production RAG uses both** — this is **hybrid retrieval**. The two result sets are merged (typically via Reciprocal Rank Fusion) and optionally re-ranked. See [Hybrid Retrieval & Re-ranking](../rag/hybrid-retrieval-reranking.md).

Interview point: if someone asks "how do you handle exact-match queries in a vector search system?", the answer is hybrid retrieval, not bigger embeddings.

### Chunking: how text becomes vectors

You don't embed whole documents — you embed **chunks**. Chunking strategy determines retrieval quality more than most people expect.

| Strategy | How | When |
|----------|-----|------|
| **Fixed-size** | Every N tokens, with overlap | Simple, uniform text |
| **Recursive** | Split by paragraphs → sentences → words | General-purpose default |
| **Semantic** | Split by meaning shifts (embedding-based) | Dense prose, long articles |
| **Document-aware** | Split by headings, sections, code blocks | Structured docs (Markdown, HTML) |
| **Parent-child** | Embed small chunks, retrieve parent context | Precision retrieval + rich context |

**Chunk size trade-off**:
- Too small → loses context, poor retrieval
- Too large → dilutes meaning, embeds noise

Typical range: 200–800 tokens per chunk, with 10–20% overlap. Tune on your golden set. See [Chunking Strategies](../rag/chunking-strategies.md) for depth.

### The full pipeline

```
Documents
   │
   ├─► Chunking ──► Chunks
   │                    │
   │                    ▼
   │              Embedding model
   │                    │
   │                    ▼
   │              Vectors + metadata
   │                    │
   │                    ▼
   └──────────────► Vector DB (HNSW index)
                        ▲
                        │
Query ──► Embed query ──┘
                        │
                        ▼
              Top-k similar chunks
                        │
                        ▼
                  (Optional) Re-rank
                        │
                        ▼
                  Insert into prompt
```

Every stage has quality and cost implications. Interviewers test whether you know where retrieval failures originate: chunking, embedding model, index type, similarity threshold, or re-ranking.

## 📐 Diagram

```d2
direction: down

docs: Documents
chunk: Chunking\n(200–800 tokens)
embed: Embedding model
vectors: Vectors + metadata
db: Vector DB\n(HNSW / IVF)

query: User query
qembed: Embed query
search: ANN search\n(top-k)
rerank: (Optional) Re-rank
prompt: Insert into prompt

docs -> chunk -> embed -> vectors -> db
query -> qembed -> search
db -> search
search -> rerank -> prompt

sparse: Sparse index\n(BM25)
query -> sparse
sparse -> rerank: hybrid merge
```

## 🎯 Interview Answer

**If asked: "What is an embedding?"**

**Say:** It's a dense vector — typically 384 to 3,072 dimensions — that represents the meaning of text. Similar meanings produce nearby vectors, so "dog" and "puppy" are close while "dog" and "airplane" are far. Embeddings are produced by a separate model from the one that generates text, and you can't mix embeddings from different models — if you change models, you re-embed the entire corpus.

**If asked: "How does vector search work?"**

**Say:** You embed documents in chunks, store the vectors in a vector database, and at query time embed the query and find the nearest vectors. Naive search is O(n), so production systems use Approximate Nearest Neighbor indexes. The two dominant types are HNSW — a graph-based index, fast queries and high recall but high memory — and IVF, which clusters vectors and searches only nearby clusters, lower memory but lower recall unless tuned. HNSW is the default for most workloads.

**If asked: "What's the difference between dense and sparse embeddings?"**

**Say:** Dense embeddings capture semantics — paraphrases, synonyms, cross-lingual matches — but miss exact terms like IDs and codes. Sparse embeddings like BM25 capture exact term matches but miss paraphrases. Production RAG uses both, merging the result sets via Reciprocal Rank Fusion and optionally re-ranking. This is hybrid retrieval.

**If asked: "What is cosine similarity and why use it?"**

**Say:** Cosine similarity measures the angle between two vectors and ignores magnitude. It's the default for text because it's robust to varying text length — a short sentence and a long paragraph about the same topic have similar directions even if their magnitudes differ. Most modern embedding models are trained for cosine similarity and often normalize outputs so cosine equals dot product.

**If asked: "How do you choose a vector database?"**

**Say:** Depends on scale and existing infra. If you already run Postgres and your corpus is under a few million vectors, pgvector is almost always the right first choice — simpler ops, transactional consistency, one fewer system. Move to a dedicated vector DB like Qdrant, Weaviate, or Pinecone when you need scale, lower latency, or built-in hybrid retrieval. The index type matters more than the database brand: HNSW by default, IVF when memory-constrained.

**If asked: "Why does tokenization matter for architecture?"**

**Say:** Because cost, latency, context limits, and rate limits are all measured in tokens, not words. Non-English text and code tokenize less efficiently, which changes cost forecasts for global products. Tokenization also causes real bugs — arithmetic and string manipulation fail because the model sees subword units, not characters. That's why LLMs need tools for math and why "how many r's in strawberry" trips them up.

## 🪤 Interview Traps

- **"Tokens = words."** No — subword units. Cost and limits are token-based.
- **"You can mix embedding models."** No — vectors from different models live in different spaces.
- **"Dense embeddings handle everything."** No — they miss exact-match queries. Use hybrid retrieval.
- **"Cosine and dot product are always equivalent."** Only when vectors are normalized. Otherwise they differ.
- **"Bigger embeddings are always better."** Higher dimensions cost more to store and query; quality gains are often marginal.
- **"Any vector DB will do."** Index type (HNSW vs. IVF) and hybrid support matter more than brand.
- **"Chunking is an implementation detail."** Chunking strategy drives retrieval quality more than most people expect.
- **"Higher similarity score = better match."** Not necessarily — thresholds must be tuned on a golden set.

## 🔑 Key Interview Tips

- Always answer cost and latency questions **in tokens**. It signals operational awareness.
- Mention the **tokenization gotchas** (arithmetic, strawberry) when discussing model limitations. It shows you understand *why* LLMs need tools.
- Say **"you cannot mix embedding models"** early. It's a common production mistake and interviewers test for it.
- Explain **HNSW vs. IVF** with the trade-off (latency/recall vs. memory) rather than just naming them.
- Recommend **pgvector first** if the org already runs Postgres. It signals pragmatic architecture, not resume-driven design.
- Bring up **hybrid retrieval** unprompted when discussing exact-match queries. Most candidates jump to "bigger embeddings."
- Mention **chunk size trade-off** (too small loses context, too large dilutes) and the typical range (200–800 tokens, 10–20% overlap).
- For similarity, say **"tune the threshold on a golden set, not by feel."** It shows you treat retrieval as an engineering problem.

## ⚠️ Common Pitfalls

- **Mixing embedding models** across ingestion and query. Re-embed everything if you switch.
- **No similarity threshold.** Retrieval returns noise; the model answers from distractors.
- **Skipping chunk overlap.** Splits mid-sentence, breaking meaning at boundaries.
- **Embedding whole documents.** Dilutes meaning; retrieval precision collapses.
- **Ignoring non-English token costs.** Cost forecasts are wrong for global products.
- **Choosing a vector DB before choosing an index strategy.** Index type drives latency and recall more than the DB brand.
- **No metadata filtering.** Tenant isolation, freshness, and access control all require metadata filters at query time.
- **Never re-embedding after a model upgrade.** Stale vectors in an old space degrade retrieval silently.
- **Assuming dense-only retrieval is enough.** Exact-match queries (IDs, error codes, acronyms) need sparse or hybrid.
- **No evaluation.** Retrieval quality is measured with recall@k, MRR, and nDCG — not by eyeballing results.
