# ✂️ Chunking Strategies

> Fixed, recursive, semantic, document-aware, and code-aware chunking — and how chunk size affects recall.

!!! abstract "TL;DR"
    - **Chunking** is how documents become embedding-sized units. It drives retrieval quality more than most teams expect.
    - Too small → loses context, retrieval misses. Too large → dilutes meaning, embeds noise.
    - Typical range: **200–800 tokens per chunk**, **10–20% overlap**.
    - **Recursive** splitting is the safe default. **Semantic** for dense prose. **Document-aware** for structured docs. **Code-aware** for source code.
    - **Parent-child** chunking gives precision retrieval with rich context — embed small, retrieve parent.
    - **Overlap** prevents mid-sentence breaks but adds cost and can cause duplicate hits.
    - **There is no universal chunk size.** Tune on a golden set, per corpus.

## 🧠 Concept

### Why chunking matters

You don't embed whole documents — you embed **chunks**. Chunking decides:

- What gets retrieved (the unit of search)
- How much context the model sees per hit
- How much noise enters the prompt
- How many vectors you store (cost, latency)
- Whether cross-paragraph meaning survives

When retrieval fails, most teams blame the embedding model or the vector DB. In practice, **chunking is the more common root cause** — bad splits break meaning at boundaries, dilute topic signal, or lose the context needed to answer.

**Interview framing**: chunking is an *information architecture* problem, not a preprocessing detail.

### The chunk size trade-off

| Chunk size | Strength | Weakness |
|-----------|----------|----------|
| **Too small** (< 100 tokens) | Precise matching | Loses context; retrieval returns fragments that can't answer |
| **Small** (200–400) | Good precision, fast | May miss multi-sentence reasoning |
| **Medium** (400–800) | Balanced default | Still needs tuning per corpus |
| **Large** (800–2,000) | More context per hit | Dilutes meaning; embeds off-topic content |
| **Too large** (> 2,000) | — | Embedding averages over too much; retrieval precision collapses |

The tension:

- **Retrieval wants small chunks** — precise matching, low noise
- **Generation wants large chunks** — enough context to answer

**Parent-child chunking** resolves this: embed small chunks for retrieval, but return the parent chunk (or full document section) to the model. You get precision *and* context.

### Overlap

Overlap means consecutive chunks share some tokens (typically 10–20%).

**Why it helps**:
- Prevents meaning loss at boundaries
- Preserves sentences that would otherwise be split
- Improves recall for queries that straddle chunk edges

**Why it costs**:
- More vectors to store and search (10–20% overhead)
- Duplicate hits in top-k (same content retrieved twice)
- Higher embedding API cost during ingestion

**Rule**: overlap 10–20% for prose. Skip overlap for structured docs (Markdown, code) where boundaries are meaningful.

### Strategy 1 — Fixed-size chunking

Split every N tokens, with overlap.

**How it works**: count tokens, split at N, restart at N − overlap.

**Pros**:
- Simple, predictable
- Uniform vector sizes
- Fast to implement

**Cons**:
- Ignores structure — splits mid-sentence, mid-table, mid-code-block
- Breaks meaning at boundaries
- No semantic awareness

**When to use**: prototyping, uniform text (logs, transcripts), or as a fallback when no structure exists.

**Interview framing**: fixed-size is the baseline, not the answer. If you only have one strategy, it's not fixed-size — it's recursive.

### Strategy 2 — Recursive chunking

Split by structure hierarchy: paragraphs → sentences → words, stopping when chunks fit the target size.

**How it works**:
1. Try splitting on paragraph breaks (`\n\n`)
2. If a piece is still too large, split on sentence boundaries (`. `)
3. If still too large, split on words
4. Merge adjacent small pieces up to the target size
5. Apply overlap at merge boundaries

**Pros**:
- Respects natural boundaries
- Works on any text with paragraphs
- Safe default for general-purpose RAG

**Cons**:
- Still ignores document semantics (headings, sections)
- Can produce uneven chunk sizes
- Paragraph boundaries aren't always meaning boundaries (e.g., lists)

**When to use**: **default for most text corpora**. It's the safest choice when you don't know the document structure.

### Strategy 3 — Semantic chunking

Split at points where meaning shifts, detected via embedding similarity between adjacent sentences.

**How it works**:
1. Split into sentences
2. Embed each sentence
3. Compute similarity between adjacent sentences
4. Split where similarity drops below a threshold
5. Merge into chunks of target size

**Pros**:
- Chunks are semantically coherent
- Handles long prose with topic shifts
- Better retrieval precision on narrative content

**Cons**:
- Expensive (embedding every sentence during ingestion)
- Slower ingestion
- Threshold tuning is non-trivial
- Diminishing returns on structured docs

**When to use**: dense prose — legal contracts, research papers, long articles — where topic shifts are meaningful and structure is weak.

**Interview framing**: semantic chunking is the "smart" option, but the cost is real. Only reach for it when you've measured that recursive chunking is failing on your corpus.

### Strategy 4 — Document-aware chunking

Split by document structure: Markdown headings, HTML sections, code blocks, tables.

**How it works**:
- **Markdown**: split on `#`, `##`, `###`; keep code blocks intact
- **HTML**: parse DOM; split on semantic tags (`<section>`, `<article>`)
- **PDFs**: detect headings, tables, columns; keep tables as units
- **Legal/contracts**: split on numbered clauses

**Pros**:
- Chunks align with meaning (a section, a clause, a function)
- Preserves structure the model can reason about
- Metadata (section heading) is naturally available

**Cons**:
- Parser-dependent; PDFs are especially hard
- Uneven chunk sizes (some sections are tiny, some huge)
- Requires per-format logic

**When to use**: structured documents — API docs, knowledge bases, legal contracts, technical manuals.

**Interview point**: document-aware chunking is where most enterprise RAG wins happen, because enterprise content is usually structured.

### Strategy 5 — Code-aware chunking

Split source code by language-aware boundaries: functions, classes, methods.

**How it works**:
- Parse with a language parser (tree-sitter, JavaParser)
- Split on function/class/method boundaries
- Preserve imports, annotations, and comments with their target
- Include file path, package, class name as metadata

**Pros**:
- Chunks are complete units of code
- Retrieval matches on function semantics, not fragments
- Metadata enables filtering (`language=java`, `module=auth`)

**Cons**:
- Requires language-specific parsers
- Doesn't handle generated or minified code well
- Cross-file dependencies are hard to capture

**When to use**: code search, code assistants, documentation that includes code.

### Strategy 6 — Parent-child chunking

Embed small chunks; return the parent (larger) chunk to the model.

**How it works**:
1. Split into large "parent" chunks (sections, ~1,500 tokens)
2. Split parents into small "child" chunks (~300 tokens)
3. Embed and index children, with a `parent_id` in metadata
4. At query time, retrieve children by similarity
5. Return the parent chunk (or a window around the child) to the model

**Pros**:
- **Precision** from child retrieval
- **Context** from parent chunks
- Best of both small and large chunking

**Cons**:
- More complex ingestion and storage
- Retrieval returns larger context → higher token cost
- Requires parent-child relationship management

**When to use**: when retrieval precision and answer quality are both critical — legal, medical, technical support.

**Interview framing**: parent-child is the pattern that resolves the small-vs-large tension. Most production-grade RAG eventually moves here.

### Strategy 7 — Sliding window and sentence-window

Variants of parent-child:

- **Sliding window**: embed fixed-size windows with overlap, retrieve the window + surrounding context
- **Sentence-window**: embed individual sentences, retrieve the sentence + N sentences around it

**Pros**: precise matching, contextual return
**Cons**: more vectors, more complex retrieval
**When to use**: conversational content, transcripts, or any corpus where sentences are the natural unit.

### Metadata: what to attach to every chunk

Chunking isn't just about splitting. It's about **what metadata you attach** to each chunk.

| Metadata | Why it matters |
|----------|---------------|
| `source` | Citation, debugging |
| `document_id` | Parent retrieval, re-indexing |
| `parent_id` | Parent-child chunking |
| `section_heading` | Context for the model, filtering |
| `page_number` | PDFs, legal citations |
| `timestamp` | Freshness filtering |
| `tenant_id` | Multi-tenant isolation |
| `access_level` | Permission filtering |
| `language` | Code vs. prose, multilingual |
| `doc_type` | API docs vs. policies vs. tickets |
| `chunk_index` | Reconstructing order |

**Interview point**: metadata is what enables *filtered retrieval*. Without it, you can only search by similarity, which fails for tenant, freshness, and access control.

### Chunking for different content types

| Content | Best strategy | Notes |
|---------|--------------|-------|
| **Prose / articles** | Recursive, then semantic if needed | Paragraph boundaries usually suffice |
| **Markdown docs** | Document-aware (headings) | Preserve code blocks |
| **HTML / web** | Document-aware (semantic tags) | Strip boilerplate first |
| **PDFs** | Document-aware + OCR if needed | Tables and columns are hard |
| **Legal / contracts** | Document-aware (clauses) + parent-child | Precision is critical |
| **Source code** | Code-aware (functions/classes) | Metadata: language, module |
| **Chat / transcripts** | Sentence-window or fixed | Preserve speaker turns |
| **Tables** | Keep whole, embed with schema context | Never split mid-table |
| **JSON / structured data** | Field-aware, embed per record | Metadata from fields |

**Interview framing**: match the strategy to the content type. A single global strategy is a smell — it means you haven't looked at your corpus.

### The chunking pipeline in practice

A realistic ingestion pipeline:

```
1. Load        → raw documents
2. Parse       → clean text + structure hints
3. Route       → by content type (prose, code, table, PDF)
4. Split       → strategy per type
5. Attach      → metadata (source, tenant, section, timestamp)
6. Embed       → one model, batched
7. Store       → vectors + metadata + original text
8. Index       → HNSW (default), metadata indexes for filters
```

**Step 3 (route)** is often skipped and shouldn't be. Different content types need different strategies, and a single pipeline that treats everything the same underperforms.

### How to choose a chunk size

There is no universal answer. The process:

1. **Start with a default** — recursive, 400–600 tokens, 15% overlap
2. **Build a golden set** — 20–50 (query, expected source) pairs
3. **Measure recall@k** at multiple chunk sizes (200, 400, 600, 800, 1,200)
4. **Pick the size that maximizes recall** without blowing up context cost
5. **Re-tune** when the corpus or embedding model changes

**Interview point**: chunk size is a *hyperparameter tuned on a golden set*, not a constant picked from a blog post.

### Common chunking failure modes

| Failure | Symptom | Fix |
|---------|---------|-----|
| **Splitting mid-sentence** | Retrieved chunks are fragments | Recursive or sentence-aware splitting |
| **Splitting tables** | Model can't read tabular data | Keep tables whole; embed with schema |
| **Losing section context** | Model answers out of context | Document-aware chunking; section metadata |
| **Duplicated hits** | Same content in top-k twice | Reduce overlap; deduplicate by `document_id` |
| **Diluted embeddings** | Chunks retrieve for the wrong topic | Smaller chunks; parent-child |
| **Uneven chunk sizes** | Some chunks are 50 tokens, some 2,000 | Normalize by merging or splitting |
| **No metadata** | Can't filter by tenant, freshness | Attach metadata at chunk time |
| **Ignoring code blocks** | Code split mid-function | Code-aware parsing |

## 📐 Diagram

```d2
direction: down

raw: Raw documents
parse: Parse + structure hints
route: Route by type

prose: Prose\n(recursive / semantic)
markdown: Markdown\n(headings)
pdf: PDF\n(sections, tables)
code: Code\n(functions, classes)
table: Tables\n(keep whole)

chunks: Chunks
enrich: Attach metadata\n(source, tenant, section)
embed: Embed\n(one model)
store: Vector DB\n(vectors + metadata)

raw -> parse -> route
route -> prose
route -> markdown
route -> pdf
route -> code
route -> table
prose -> chunks
markdown -> chunks
pdf -> chunks
code -> chunks
table -> chunks
chunks -> enrich -> embed -> store
```

## 🎯 Interview Answer

**If asked: "How do you chunk documents for RAG?"**

**Say:** It depends on the content type. For general prose, recursive chunking — split by paragraphs, then sentences, then words — with 400–600 token chunks and 15% overlap is the safe default. For structured docs like Markdown or HTML, document-aware chunking by headings or semantic tags. For code, language-aware parsing on function and class boundaries. For high-stakes domains like legal or medical, parent-child chunking — embed small chunks for precision, return parent chunks for context. The key is matching the strategy to the content, not using one global rule.

**If asked: "What's the right chunk size?"**

**Say:** There's no universal answer. Start with a default — recursive, 400–600 tokens, 15% overlap — then build a golden set of query/source pairs and measure recall@k at multiple chunk sizes. Pick the size that maximizes recall without blowing up context cost. Chunk size is a hyperparameter tuned on data, not a constant from a blog post.

**If asked: "Why is chunking important?"**

**Say:** Because it drives retrieval quality more than most teams expect. When retrieval fails, people blame the embedding model or the vector DB, but chunking is usually the root cause. Bad splits break meaning at boundaries, dilute topic signal, or lose the context needed to answer. Chunking is an information architecture problem, not a preprocessing detail.

**If asked: "What is parent-child chunking?"**

**Say:** You split documents into large parent chunks — sections, around 1,500 tokens — then split those into small child chunks — around 300 tokens. You embed and index the children, with a `parent_id` in metadata. At query time, you retrieve children by similarity but return the parent to the model. It resolves the tension between retrieval wanting small chunks for precision and generation wanting large chunks for context. Most production-grade RAG eventually moves here.

**If asked: "What metadata do you attach to chunks?"**

**Say:** Source, document ID, parent ID, section heading, page number, timestamp, tenant ID, access level, language, doc type, and chunk index. Metadata is what enables filtered retrieval — by tenant, freshness, access level, or doc type. Without it, you can only search by similarity, which fails for multi-tenant, compliance, and freshness requirements.

**If asked: "How do you handle tables and code in RAG?"**

**Say:** Keep tables whole — never split mid-table — and embed them with schema context so the model knows what columns mean. For code, use language-aware parsing and split on function or class boundaries, preserving imports, annotations, and comments with their target. Attach metadata like language and module for filtering. Generic text chunking destroys both.

## 🪤 Interview Traps

- **"One chunk size fits all."** No — tune per corpus, per content type.
- **"Fixed-size is fine."** It's a prototype baseline, not production.
- **"Bigger chunks are better because more context."** Dilutes embeddings; retrieval precision collapses.
- **"Smaller chunks are better because more precise."** Loses context; retrieval returns unanswerable fragments.
- **"Semantic chunking is always worth it."** Expensive; diminishing returns on structured docs.
- **"Overlap is free."** It costs storage, embedding API calls, and causes duplicate hits.
- **"Metadata is optional."** Without it, you can't filter by tenant, freshness, or access.
- **"Chunking is a preprocessing detail."** It's information architecture. It drives retrieval quality.
- **"Same pipeline for all content types."** A smell — it means you haven't looked at your corpus.

## 🔑 Key Interview Tips

- Lead with **"it depends on the content type"** when asked how to chunk. One global strategy is a red flag.
- Give the **default numbers**: 200–800 tokens, 10–20% overlap, recursive split. Concrete numbers signal experience.
- Bring up **parent-child chunking** unprompted. It resolves the precision-vs-context tension and most candidates miss it.
- Say **"chunk size is a hyperparameter tuned on a golden set."** It reframes chunking as an engineering problem.
- Mention **metadata** (tenant, freshness, access, section) as part of chunking, not as an afterthought.
- Call out **document-aware chunking** as where enterprise RAG wins happen. Enterprise content is structured.
- For code, say **"language-aware parsing on function boundaries."** It signals you've built code RAG, not just doc RAG.
- When discussing failures, name the **specific failure mode** (mid-sentence splits, diluted embeddings, duplicated hits) and its fix.

## ⚠️ Common Pitfalls

- **Splitting mid-sentence or mid-table.** Breaks meaning at boundaries.
- **No overlap.** Loses sentences that straddle chunk edges.
- **Too much overlap.** Duplicate hits in top-k, higher cost.
- **Embedding whole documents.** Dilutes meaning; retrieval precision collapses.
- **No metadata.** Can't filter by tenant, freshness, access, or doc type.
- **One strategy for all content.** Prose, code, tables, and PDFs need different handling.
- **No routing step.** Mixed corpora get a lowest-common-denominator pipeline.
- **Ignoring parser quality.** Bad PDF parsing ruins everything downstream.
- **Never re-chunking after an embedding model change.** Stale vectors degrade retrieval silently.
- **No golden set.** You can't tune chunk size or strategy without measurement.
- **Splitting code mid-function.** Produces unanswerable fragments; use a parser.
- **Forgetting to deduplicate.** Same parent retrieved via multiple children wastes context budget.
