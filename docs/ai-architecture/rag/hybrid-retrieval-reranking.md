# 🔍 Hybrid Retrieval & Re-ranking

> Dense vs sparse, BM25, reciprocal rank fusion, cross-encoder re-rankers, and ColBERT.

!!! abstract "TL;DR"
    - **Dense retrieval** captures semantics; **sparse retrieval** captures exact terms. Neither is enough alone.
    - **Hybrid retrieval** merges both via **Reciprocal Rank Fusion (RRF)** and beats either in production.
    - **Re-ranking** takes the merged top-50 and scores (query, doc) pairs with a cross-encoder for precision.
    - **Bi-encoder** (fast, approximate) for retrieval; **cross-encoder** (slow, precise) for re-ranking.
    - **ColBERT** is a middle ground: late-interaction scoring with token-level matching.
    - Hybrid + re-rank is the **single biggest quality win** in RAG for the least complexity.

## 🧠 Concept

### Why dense retrieval alone fails

Dense (vector) retrieval compares the *meaning* of the query and document. It's excellent at:

- Paraphrases ("how do I reset my password" ↔ "password recovery steps")
- Synonyms ("car" ↔ "automobile")
- Cross-lingual matches ("dog" ↔ "chien")
- Conceptual queries ("what causes inflation")

But it fails at:

- **Exact identifiers** — error codes (`ERR_4032`), SKUs, ticket numbers, user IDs
- **Acronyms and jargon** — `JVM`, `OIDC`, `pgvector` when the embedding model hasn't seen them
- **Rare terms** — proper nouns, product names, internal codenames
- **Negation** — "not covered by warranty" retrieves "covered by warranty"
- **Numbers and dates** — `2024-01-15`, `v3.2.1`, monetary amounts

The reason: dense embeddings **compress meaning into a fixed-size vector**. That compression is lossy for exact tokens. Two documents with the same topic but different error codes may have nearly identical vectors.

**Interview framing**: dense retrieval is fuzzy matching. Sparse retrieval is exact matching. Production RAG needs both.

### What sparse retrieval is good at

Sparse retrieval (BM25 and friends) matches terms directly. It's excellent at:

- Exact term matches — IDs, codes, acronyms, names
- Rare terms — proper nouns, internal jargon
- High-precision queries — "find the doc that mentions `ERR_4032`"
- Interpretable scoring — you can see why a doc matched

BM25 is the classic algorithm: it scores documents by term frequency, inverse document frequency, and document length normalization. It's been the default in search engines for decades and remains a strong baseline.

Modern sparse variants:

- **BM25** — the classic; no training needed
- **SPLADE** — learned sparse; uses a model to produce sparse term weights
- **uniCOIL, DeepImpact** — other learned sparse variants

**Why sparse didn't die**: neural embeddings didn't replace BM25 because BM25 is *complementary*, not redundant. It catches what dense misses.

### Hybrid retrieval: merge dense and sparse

Hybrid retrieval runs both dense and sparse search, then merges the result sets.

**The merge problem**: dense produces cosine scores (0 to 1), sparse produces BM25 scores (unbounded). You can't just add them. You need a fusion method.

**Reciprocal Rank Fusion (RRF)** is the standard:

```
score(doc) = Σ  1 / (k + rank_i(doc))
             i
```

Where `i` ranges over the retrieval systems (dense, sparse), `rank_i(doc)` is the doc's rank in system `i`, and `k` is a constant (typically 60).

**Why RRF works**:
- Uses **rank**, not raw scores — so it doesn't need score normalization
- Rewards docs that rank high in **any** system
- Simple, robust, no tuning required
- Consistently outperforms score-based fusion in benchmarks

**Interview point**: RRF is the default fusion method. If asked "how do you merge dense and sparse results?", the answer is RRF.

### Re-ranking: the precision step

Hybrid retrieval returns a merged top-k (typically 20–50 candidates). That's still noisy. **Re-ranking** scores each (query, doc) pair more carefully and reorders them.

**The key distinction**:

| | Bi-encoder | Cross-encoder |
|--|-----------|--------------|
| **How it works** | Encode query and doc separately; compare vectors | Encode (query, doc) together; output a score |
| **Speed** | Fast — docs pre-encoded | Slow — every pair is a forward pass |
| **Precision** | Lower — no interaction between query and doc | Higher — full attention between query and doc |
| **Use** | Retrieval (over millions of docs) | Re-ranking (over top 20–50 candidates) |

The pipeline:

```
Query
  │
  ├─► Dense search ──┐
  │                  ├─► RRF merge ──► Top 50 ──► Cross-encoder re-rank ──► Top 5
  └─► Sparse search ─┘
```

**Why this works**: you can't run a cross-encoder over a million docs — too slow. But you can run it over 50 candidates in 50–200ms. So you use a bi-encoder for recall and a cross-encoder for precision.

**Interview framing**: bi-encoder for recall, cross-encoder for precision. This is the fundamental retrieval architecture.

### ColBERT: late interaction

ColBERT (Contextualized Late Interaction over BERT) is a middle ground between bi-encoders and cross-encoders.

**How it works**:
- Encode each token in the query and each token in the doc (not the whole text into one vector)
- Store per-token vectors
- At query time, compute **MaxSim**: for each query token, find the most similar doc token; sum these maxes

**Pros**:
- Better precision than bi-encoders (token-level matching)
- Faster than cross-encoders (no joint forward pass at query time)
- Good for exact-term matching without losing semantic matching

**Cons**:
- Storage is much larger (per-token vectors, not one vector per doc)
- More complex to operate
- Fewer managed options

**When to use**: when you need exact-term matching *and* semantic matching, and you can afford the storage.

**Interview point**: ColBERT is the answer to "how do you get token-level matching without cross-encoder latency?"

### The full retrieval pipeline

```
                    ┌───────────────────┐
Query ──► Rewrite ──┤  Dense search     ├──┐
                    ├───────────────────┤  │
                    │  Sparse search    │  ├─► RRF ─► Top 50 ─► Cross-encoder ─► Top 5
                    ├───────────────────┤  │           re-rank
                    │  Metadata filter  │  │
                    └───────────────────┘  │
                                           │
                    Multiple queries ──────┘
                    (multi-query expansion)
```

**Every stage has a purpose**:

- **Query rewrite**: resolve pronouns, expand abbreviations
- **Multi-query**: generate 3–5 variants, retrieve for each, merge
- **Dense search**: semantic recall
- **Sparse search**: exact-term recall
- **Metadata filter**: tenant, freshness, access, doc type
- **RRF**: merge result sets by rank
- **Cross-encoder**: precision re-rank
- **Top-k**: final selection for the prompt

### Tuning the pipeline

| Parameter | Typical range | Effect |
|-----------|--------------|--------|
| Dense top-k | 20–100 | Recall before merge |
| Sparse top-k | 20–100 | Recall before merge |
| RRF `k` constant | 60 (default) | Higher = more uniform weighting |
| Pre-rerank top-N | 20–50 | Candidates sent to cross-encoder |
| Post-rerank top-k | 3–8 | Final context size |
| Similarity threshold | Corpus-dependent | Filters low-quality hits |

**Rule**: retrieve wide, re-rank narrow. Dense + sparse should each return 20–100; after RRF, send 20–50 to the cross-encoder; return 3–8 to the prompt.

**Interview framing**: "retrieve wide, re-rank narrow" is the one-line summary of the pipeline.

### When to skip re-ranking

Re-ranking adds latency (50–200ms) and cost (cross-encoder inference). Skip it when:

- The corpus is small (< 10K chunks) — dense alone may suffice
- Latency budget is tight (< 200ms end-to-end)
- Queries are simple and unambiguous
- You can't afford a re-ranker model (self-hosted or API)

**But**: for anything customer-facing or high-stakes, re-ranking is almost always worth it. It's the highest-ROI single addition to a RAG pipeline.

### Evaluation

Retrieval quality is measured separately from generation:

| Metric | What it measures |
|--------|-----------------|
| **Recall@k** | Was the right doc in the top k? |
| **Precision@k** | How many of the top k were relevant? |
| **MRR** | Mean reciprocal rank of the first relevant doc |
| **nDCG** | Normalized discounted cumulative gain |
| **Hit rate** | Fraction of queries with at least one relevant doc in top k |

**Measurement plan**:
1. Build a golden set of (query, relevant doc IDs) pairs
2. Measure dense-only, sparse-only, hybrid, and hybrid+rerank
3. Report each stage's contribution
4. Tune on the metric that matters for your use case

**Interview point**: if you don't measure retrieval separately from generation, you can't tell whether failures come from retrieval or the model.

### Common failures and fixes

| Failure | Root cause | Fix |
|---------|-----------|-----|
| Misses exact IDs | Dense-only retrieval | Add sparse (hybrid) |
| Returns irrelevant chunks | No re-ranking | Cross-encoder re-rank |
| Misses paraphrases | Sparse-only retrieval | Add dense (hybrid) |
| Duplicate results | Overlap in chunking | Deduplicate by `document_id` |
| Stale results | No freshness filter | Metadata filter on timestamp |
| Leaks tenant data | No tenant filter | Filter at query time, always |
| Multi-hop questions fail | Single-shot retrieval | Multi-query or agentic retrieval |
| Ambiguous queries | Single query embedding | Multi-query expansion |
| Negation fails | Dense compresses negation | Sparse helps; explicit query rewrite |
| Numbers/dates fail | Dense loses exact values | Sparse matches them; metadata filter |

**Interview framing**: match the failure to the stage. "Misses exact IDs" → hybrid. "Returns irrelevant chunks" → re-rank. "Multi-hop fails" → agentic retrieval.

## 📐 Diagram

```d2
direction: down

query: Query
rewrite: Query rewrite\n(pronouns, acronyms)
multi: Multi-query expansion\n(3–5 variants)

dense: Dense search\n(bi-encoder, cosine)
sparse: Sparse search\n(BM25 / SPLADE)
filter: Metadata filter\n(tenant, freshness)

rrf: RRF merge\n(rank-based)
candidates: Top 50 candidates
rerank: Cross-encoder\n(re-rank)
topk: Top 3–8
prompt: Insert into prompt

query -> rewrite -> multi
multi -> dense
multi -> sparse
dense -> filter
sparse -> filter
dense -> rrf
sparse -> rrf
rrf -> candidates -> rerank -> topk -> prompt

alt1: ColBERT\n(late interaction)
dense -> alt1: alternative
```

## 🎯 Interview Answer

**If asked: "What is hybrid retrieval and why use it?"**

**Say:** Hybrid retrieval runs dense (vector) search and sparse (BM25-style) search together, then merges the results with Reciprocal Rank Fusion. Dense captures semantics — paraphrases, synonyms, cross-lingual matches — but fails on exact identifiers like error codes and acronyms. Sparse captures exact terms but misses paraphrases. Neither is enough alone. Hybrid beats either in production, and it's the single biggest quality win in RAG for the least complexity.

**If asked: "What is RRF and why use it?"**

**Say:** Reciprocal Rank Fusion merges result sets from multiple retrieval systems using their *ranks*, not their raw scores. For each doc, you sum `1 / (k + rank_i(doc))` across systems. It works because it doesn't need score normalization — dense produces cosine scores, sparse produces BM25 scores, and you can't add them directly. RRF rewards docs that rank high in any system. The `k` constant is typically 60. It's simple, robust, and consistently beats score-based fusion.

**If asked: "What's the difference between a bi-encoder and a cross-encoder?"**

**Say:** A bi-encoder encodes the query and document separately into vectors, then compares them. It's fast because documents are pre-encoded — you can search over millions of docs. But it's less precise because the query and doc never interact. A cross-encoder encodes the (query, doc) pair *together*, letting them attend to each other, so it's much more precise — but you can't pre-compute anything, so it's slow. The pattern is: bi-encoder for retrieval (recall), cross-encoder for re-ranking (precision).

**If asked: "What's the retrieval pipeline?"**

**Say:** Retrieve wide, re-rank narrow. Query rewrite and multi-query expansion first. Then dense and sparse search, each returning 20–100 candidates. Merge with RRF. Filter by metadata for tenant, freshness, and access. Send the top 20–50 to a cross-encoder for re-ranking. Return the top 3–8 to the prompt. Every stage has a purpose, and each one fails independently.

**If asked: "When would you skip re-ranking?"**

**Say:** When the corpus is small — under about 10K chunks — or when the latency budget is very tight. But for anything customer-facing or high-stakes, re-ranking is almost always worth it. It adds 50–200ms and some cost, but it's the highest-ROI single addition to a RAG pipeline. I'd skip it only after measuring that it doesn't help on my golden set.

**If asked: "What is ColBERT?"**

**Say:** ColBERT is late interaction. Instead of encoding the whole query and doc into one vector each, it encodes them token-by-token and stores per-token vectors. At query time, for each query token, it finds the most similar doc token and sums these maximums — that's MaxSim. It's more precise than a bi-encoder because it does token-level matching, but faster than a cross-encoder because there's no joint forward pass. The cost is much larger storage. It's the answer when you need exact-term matching *and* semantic matching, and you can afford the storage.

**If asked: "How do you evaluate retrieval?"**

**Say:** Separately from generation. Recall@k, precision@k, MRR, and nDCG on a golden set of (query, relevant doc IDs) pairs. I'd measure dense-only, sparse-only, hybrid, and hybrid+rerank, and report each stage's contribution. Without measuring retrieval independently, you can't tell whether failures come from retrieval or the model.

## 🪤 Interview Traps

- **"Dense retrieval handles everything."** No — exact IDs, acronyms, and rare terms fail. Add sparse.
- **"Sparse retrieval is obsolete."** No — it's complementary, not redundant. Hybrid beats either alone.
- **"Just add the scores."** Dense and sparse scores aren't comparable. Use RRF.
- **"Re-ranking is always worth it."** Usually yes, but not always — small corpora and tight latency budgets are exceptions.
- **"Cross-encoder can be used for retrieval."** Too slow over millions of docs. Bi-encoder for retrieval, cross-encoder for re-ranking.
- **"ColBERT replaces cross-encoders."** It's a middle ground, not a replacement. Different trade-offs.
- **"More candidates is better."** Diminishing returns and higher latency. Retrieve wide, but bounded.
- **"Metadata filtering is optional."** Without it, you can't enforce tenant, freshness, or access control.
- **"Evaluate end-to-end only."** You need retrieval metrics separately to isolate failures.

## 🔑 Key Interview Tips

- Lead with **"dense captures semantics, sparse captures exact terms."** One sentence, signals you understand the complement.
- Say **"RRF merges by rank, not score."** It's the correct fusion method and most candidates don't know why.
- Use the phrase **"bi-encoder for recall, cross-encoder for precision."** It's the cleanest way to describe the architecture.
- Say **"retrieve wide, re-rank narrow."** It summarizes the pipeline and shows judgment about parameters.
- Bring up **ColBERT** for token-level matching without cross-encoder latency. It's a senior-level signal.
- Mention **metadata filtering** as part of the retrieval pipeline, not as an afterthought. Tenant isolation depends on it.
- When asked "what's the biggest RAG quality win?", answer **hybrid + re-rank**. It's the correct engineering answer.
- For evaluation, say **"measure retrieval separately from generation."** It shows you debug by stage, not by vibe.
- Mention that **dense fails on negation and numbers**. It's a subtle but real limitation.

## ⚠️ Common Pitfalls

- **Dense-only retrieval.** Misses exact-match queries. Add sparse.
- **Sparse-only retrieval.** Misses paraphrases. Add dense.
- **Adding scores directly.** Dense and sparse scores aren't comparable. Use RRF.
- **No re-ranking.** Top-k by vector similarity alone is noisy.
- **Re-ranking too many candidates.** Latency grows linearly. Cap at 20–50.
- **No metadata filtering.** Tenant, freshness, and access control all fail.
- **No deduplication.** Same parent retrieved via multiple chunks wastes context budget.
- **No evaluation of retrieval separately.** Can't isolate retrieval failures from generation failures.
- **Ignoring negation and numbers.** Dense compresses them; sparse or explicit rewrite helps.
- **Over-tuning parameters without a golden set.** Optimizing on vibes.
- **Skipping query rewriting.** Pronouns and abbreviations cause retrieval failures that look like model failures.
- **Using a cross-encoder for initial retrieval.** Too slow at scale. Wrong tool for the job.
