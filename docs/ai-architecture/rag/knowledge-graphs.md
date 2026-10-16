# 🕸️ Knowledge Graphs for AI

> When graphs are worth the construction cost — GraphRAG, entity extraction, and traversal patterns.

!!! abstract "TL;DR"
    - **Knowledge graphs** represent entities and relationships explicitly. Vector search represents them implicitly.
    - Use graphs when **relationships matter more than text similarity** — multi-hop, entity-centric, or hierarchical questions.
    - **GraphRAG** combines graph traversal with RAG: retrieve entities, traverse relationships, generate from structured context.
    - **Construction is expensive** — entity extraction, ontology design, and ongoing maintenance are real costs.
    - Graphs don't replace vector search. **Production systems use both**: vector for text similarity, graph for entity relationships.
    - If you can't name the queries that need multi-hop traversal, you don't need a graph yet.

## 🧠 Concept

### What a knowledge graph is

A **knowledge graph (KG)** is a structured representation of entities and their relationships. Formally, it's a graph where:

- **Nodes** are entities — people, products, concepts, events, documents
- **Edges** are relationships — `works_at`, `owns`, `references`, `depends_on`, `caused_by`
- **Properties** are attributes on nodes and edges — name, date, confidence, source

Example for a customer support KG:

```
(Customer:Alice) ──[placed]──► (Order:12345)
                                     │
                                     ├──[contains]──► (Product:WidgetPro)
                                     │                     │
                                     │                     └──[has_issue]──► (Issue:ERR_4032)
                                     │
                                     └──[shipped_via]──► (Carrier:FedEx)

(Ticket:789) ──[about]──► (Order:12345)
             ──[reported_by]──► (Customer:Alice)
             ──[resolved_by]──► (Agent:Bob)
```

Unlike a vector index, a KG makes the *structure* explicit. You can traverse it, query it, and reason over it deterministically.

### Why graphs exist in RAG

Vector retrieval answers "what text is similar to this query?" That works for a large class of questions. It fails for:

| Query type | Example | Why vector fails |
|-----------|---------|-----------------|
| **Multi-hop** | "Which products are affected by the issue Alice reported?" | Needs to traverse customer → order → product → issue |
| **Entity-centric** | "Who owns the service that depends on the auth module?" | Needs entity resolution and dependency traversal |
| **Hierarchical** | "What are all sub-categories under Electronics?" | Needs taxonomy traversal |
| **Aggregational** | "How many customers reported ERR_4032 last month?" | Needs structured counting over relationships |
| **Relational** | "Which agents resolved tickets for the same customer?" | Needs joins across entities |
| **Causal** | "What change caused the latency regression?" | Needs dependency and timeline traversal |

Vector search *can* answer some of these if the right text exists and retrieval is perfect. But it does so probabilistically. A graph answers them **deterministically** — you traverse the exact path, you get the exact answer.

**Interview framing**: vectors for "what's similar?", graphs for "what's connected?"

### GraphRAG

**GraphRAG** combines knowledge graphs with RAG. The pipeline has two phases:

**Indexing phase (offline)**:

1. **Extract entities** from documents — people, products, concepts
2. **Extract relationships** between entities — typed edges
3. **Build communities** — cluster related entities (Leiden algorithm, Louvain)
4. **Summarize communities** — generate text summaries per cluster
5. **Store graph** — nodes, edges, community summaries

**Query phase (online)**:

1. **Extract entities** from the query
2. **Locate entities** in the graph
3. **Traverse** relationships (N hops)
4. **Retrieve** associated text chunks and community summaries
5. **Generate** from structured context

The two query modes:

| Mode | When | What it does |
|------|------|-------------|
| **Local search** | Entity-specific questions | Traverse from named entities |
| **Global search** | Thematic, aggregational questions | Use community summaries |

**Interview framing**: local search for "who is X?", global search for "what are the themes in this corpus?"

### Entity and relationship extraction

This is where most GraphRAG cost lives. Options:

**LLM-based extraction**:
- Prompt the model: "Extract entities and relationships from this text"
- Highest quality, highest cost
- Works on unstructured text
- Slower; needs batching and caching

**NER (Named Entity Recognition) models**:
- spaCy, Hugging Face NER models
- Fast, cheap, deterministic
- Limited to predefined entity types (person, org, location, date)

**Rule-based extraction**:
- Regex for IDs, dates, codes
- Domain-specific patterns
- Fast, high-precision, low-recall

**Hybrid**:
- Rules for structured fields (IDs, codes, dates)
- NER for common types (person, org)
- LLM for domain-specific entities and relationships

**Interview point**: extraction quality determines graph quality. Garbage in, garbage out — and the graph amplifies errors because relationships propagate.

### Ontology design

An **ontology** defines the entity types, relationship types, and constraints the graph uses.

Good ontologies are:
- **Small** — a handful of entity types, not fifty
- **Typed** — `works_at` (employee → org), not a generic `related_to`
- **Directional** — `depends_on` is not symmetric
- **Domain-specific** — reflect the actual business, not a generic schema
- **Evolvable** — new entity and relationship types added as needed

Bad ontologies are:
- **Generic** — every edge is `related_to` (useless for traversal)
- **Over-modeled** — dozens of entity types nobody queries
- **Undocumented** — no one knows why a type exists
- **Rigid** — can't accommodate new domains

**Interview framing**: the ontology is the schema. Get it wrong and the graph is unusable, regardless of extraction quality.

### Graph traversal patterns

The common query patterns:

| Pattern | Description | Example |
|---------|-------------|---------|
| **Direct lookup** | Find entity by name/ID | "Find customer Alice" |
| **Neighborhood** | Retrieve N-hop neighbors | "All orders for Alice" |
| **Path finding** | Find paths between entities | "How is Alice connected to Bob?" |
| **Subgraph extraction** | Pull a relevant subgraph for context | "Everything about Order 12345" |
| **Community detection** | Cluster related entities | "What are the themes?" |
| **Aggregation** | Count, group, filter by relationships | "How many tickets per agent?" |

**Hop depth matters**:
- **1 hop** — direct neighbors; cheap, precise
- **2 hops** — neighbors of neighbors; catches most useful connections
- **3+ hops** — expensive, noisy; usually needs pruning

**Interview point**: most GraphRAG queries use **1–2 hops**. Beyond that, the context explodes and relevance drops.

### Graph databases

Options for storing and querying graphs:

| Database | Model | Query language | Notes |
|----------|-------|---------------|-------|
| **Neo4j** | Property graph | Cypher | Most popular; mature tooling |
| **Amazon Neptune** | Property graph / RDF | Gremlin, SPARQL | Managed; AWS-native |
| **ArangoDB** | Multi-model | AQL | Graph + document + key-value |
| **JanusGraph** | Property graph | Gremlin | Distributed; heavy operations |
| **TigerGraph** | Property graph | GSQL | High-performance; analytics-focused |
| **RDF stores** | Triple store | SPARQL | Standards-based; academic roots |
| **Postgres + recursive CTEs** | Relational | SQL | Pragmatic for small graphs |
| **In-memory (NetworkX, JGraphT)** | Library | Java/Python API | Analysis, not production queries |

**Pragmatic default**: if the graph is small (< 1M nodes) and you already run Postgres, **recursive CTEs** work surprisingly well. Move to a dedicated graph DB when traversal depth, throughput, or query complexity demands it.

### GraphRAG vs. vector RAG — the trade-offs

| Dimension | Vector RAG | GraphRAG |
|-----------|-----------|----------|
| **Setup cost** | Low | High (extraction, ontology) |
| **Ingestion speed** | Fast | Slow (LLM extraction) |
| **Query latency** | Low | Higher (traversal) |
| **Multi-hop** | Poor | Strong |
| **Entity-centric** | Weak | Strong |
| **Thematic / aggregational** | Poor | Strong (community summaries) |
| **Handles unstructured text** | Directly | Needs extraction |
| **Handles structured data** | Poorly | Natively |
| **Explainability** | Low (similarity) | High (traversal path) |
| **Maintenance** | Low | High (ontology, extraction drift) |
| **Cost** | Lower | Higher |

**Interview framing**: GraphRAG is a *complement*, not a replacement. It's worth the cost only when your queries need entity relationships.

### When to use a graph (and when not to)

**Use a graph when**:

- Queries are **entity-centric** ("who owns X?", "what depends on Y?")
- Queries need **multi-hop reasoning** ("which customers are affected?")
- Queries are **aggregational** ("how many X related to Y?")
- Your domain has **rich relationships** — org charts, supply chains, dependency graphs, knowledge taxonomies
- **Explainability matters** — you need to show *why* an answer was retrieved
- You have **structured data** — databases, APIs — that can feed the graph directly

**Don't use a graph when**:

- Queries are mostly **text similarity** ("find docs about X")
- Your corpus is **flat** — no meaningful entity relationships
- You can't afford **ongoing extraction and ontology maintenance**
- **Latency budget is tight** — graph traversal adds hops
- You haven't **measured** that vector RAG is failing on the specific query types a graph would fix

**Interview framing**: "I'd start with vector RAG, measure where it fails, and only introduce a graph if the failures are multi-hop or entity-centric."

### Common failure modes

| Failure | Root cause | Fix |
|---------|-----------|-----|
| **Entity duplication** | Same entity extracted with different names | Entity resolution / deduplication |
| **Over-connected graph** | Too many generic edges | Tighter ontology; typed relationships |
| **Sparse graph** | Extraction missed relationships | Better extraction prompts; hybrid NER |
| **Hop explosion** | Deep traversal returns too much | Cap hops at 2–3; prune by relevance |
| **Stale graph** | Source data changed, graph didn't | Incremental updates; re-extraction pipelines |
| **Ontology drift** | New entity types added ad hoc | Versioned ontology; governance |
| **Hallucinated edges** | LLM extracted relationships that don't exist | Validation against source; confidence scores |
| **Poor query entity linking** | Query mentions entity not in graph | Fuzzy matching; aliases; fallback to vector |

### Construction cost — the honest number

Building a GraphRAG pipeline is a **multi-week project** for a production corpus, not a weekend. Costs include:

- **Initial extraction** — LLM calls over every document (can be 10–100× the cost of vector embedding)
- **Ontology design** — domain modeling, iteration, validation with stakeholders
- **Entity resolution** — deduplication, aliasing, canonicalization
- **Infrastructure** — graph DB, query layer, monitoring
- **Ongoing maintenance** — re-extraction, ontology evolution, drift monitoring

**Interview point**: don't propose GraphRAG as a first step. Propose it as a targeted fix after measuring vector RAG failures.

### Hybrid architecture (the realistic answer)

Production systems that use graphs usually run **both**:

```
Query
  │
  ├─► Vector retrieval ──► Text chunks (semantic similarity)
  │
  ├─► Graph traversal ──► Entities + relationships (structural)
  │
  └─► Merge ──► Re-rank ──► Generate
```

The vector store handles "find text about X." The graph handles "find entities related to X." The generator sees both.

**Interview framing**: vector for text, graph for structure. Merge, re-rank, generate.

## 📐 Diagram

```d2
direction: down

subgraph indexing {
  docs: Documents
  extract: Entity + relationship\nextraction (LLM / NER)
  resolve: Entity resolution\n(dedup, aliases)
  ontology: Ontology\n(types, constraints)
  communities: Community detection\n(Leiden)
  summaries: Community summaries
  graphdb: Graph DB\n(Neo4j / Neptune / Postgres)

  docs -> extract -> resolve -> graphdb
  ontology -> extract
  graphdb -> communities -> summaries -> graphdb
}

subgraph query {
  q: Query
  qextract: Extract query entities
  link: Entity linking
  traverse: Traverse 1–2 hops
  subgraph: Extract subgraph
  merge: Merge with vector hits
  rerank: Re-rank
  gen: Generate

  q -> qextract -> link -> traverse -> subgraph -> merge -> rerank -> gen
}

graphdb -> link: entity lookup
```

## 🎯 Interview Answer

**If asked: "What is a knowledge graph and why use it in AI?"**

**Say:** A knowledge graph represents entities and their relationships explicitly — nodes for entities, typed edges for relationships. Vector search represents relationships implicitly, inside embeddings, which works for text similarity but fails for multi-hop questions like "which products are affected by the issue this customer reported?" Graphs answer those queries deterministically by traversal. Rule of thumb: vectors for "what's similar?", graphs for "what's connected?"

**If asked: "What is GraphRAG?"**

**Say:** GraphRAG combines knowledge graphs with RAG. During indexing, you extract entities and relationships from documents, cluster them into communities, and generate community summaries. At query time, you extract entities from the query, locate them in the graph, traverse one or two hops, and retrieve associated text chunks and community summaries. It has two modes: local search for entity-specific questions, and global search for thematic or aggregational questions.

**If asked: "When would you use a graph instead of vector RAG?"**

**Say:** When queries are entity-centric, multi-hop, or aggregational — "who owns X?", "which customers are affected?", "how many tickets per agent?" — and the domain has rich relationships like org charts, supply chains, or dependency graphs. I'd start with vector RAG, measure where it fails, and only introduce a graph if the failures are specifically multi-hop or entity-centric. Graphs are expensive to build and maintain, so they need to earn their place.

**If asked: "How do you build the graph?"**

**Say:** Three steps. Extract entities and relationships — LLM-based for quality, NER for speed, rules for structured fields, usually a hybrid. Design the ontology — a small, typed, directional set of entity and relationship types, not a generic `related_to` graph. Then resolve entities — deduplicate, alias, canonicalize — because extraction produces duplicates. Community detection and summarization follow for global queries. The ontology and extraction quality determine whether the graph is usable.

**If asked: "What are the trade-offs?"**

**Say:** Setup cost is high — LLM extraction, ontology design, entity resolution, new infrastructure. Ingestion is slow because extraction is expensive. Query latency is higher because of traversal. Maintenance is ongoing because the ontology evolves and extraction drifts. In exchange you get strong multi-hop reasoning, entity-centric queries, aggregational queries, and explainability — you can show the traversal path that produced the answer. Vector RAG is the default; GraphRAG is a targeted fix.

**If asked: "How do you prevent hop explosion?"**

**Say:** Cap traversal at one or two hops. Most useful graph queries are within two hops; beyond that, the context explodes and relevance drops. Prune by relevance — rank neighbors by edge weight, recency, or a relevance score. And prefer subgraph extraction over full neighborhood retrieval, so you pass a focused subgraph rather than everything connected.

**If asked: "What's a common GraphRAG failure?"**

**Say:** Entity duplication. The same entity gets extracted with different names across documents — "Alice", "Alice Smith", "A. Smith" — and the graph fragments. Entity resolution and aliasing are essential. Other common failures include over-connected graphs from generic edges, hallucinated relationships from LLM extraction without validation, and stale graphs when source data changes but re-extraction doesn't run.

## 🪤 Interview Traps

- **"Graphs replace vector search."** No — they're complementary. Production uses both.
- **"GraphRAG is a first step."** No — it's an expensive upgrade after measuring vector failures.
- **"More hops = more context = better."** No — beyond two hops, context explodes and relevance drops.
- **"The LLM extracts perfectly."** No — extraction produces duplicates, hallucinations, and missed relationships. Validate.
- **"Ontology doesn't matter."** It's the schema. A generic `related_to` graph is useless for traversal.
- **"Graphs are always more explainable."** Traversal paths are explainable; extraction errors are not.
- **"You don't need entity resolution."** Without it, the graph fragments into near-duplicates.
- **"Graph DB is required."** For small graphs, Postgres with recursive CTEs is often enough.
- **"GraphRAG is a research thing."** It's in production at scale, but it's expensive and targeted.

## 🔑 Key Interview Tips

- Lead with **"vectors for similar, graphs for connected."** One sentence, signals the complement.
- Say **"start with vector RAG, measure failures, then introduce a graph"** when asked about adoption. It shows judgment about cost.
- Bring up **entity resolution** unprompted. It's the failure most teams underestimate.
- Mention **local vs. global search** for GraphRAG. It's the correct framing and most candidates don't know it.
- Cap traversal at **1–2 hops**. Say it explicitly; it signals operational awareness.
- For ontology, say **"small, typed, directional."** Avoid generic `related_to` edges.
- Mention **construction cost honestly** — multi-week, not a weekend. It signals you've actually built one.
- When discussing databases, say **"Postgres with recursive CTEs for small graphs; Neo4j when traversal demands it."** Pragmatic, not resume-driven.
- Frame the architecture as **"vector + graph, merged and re-ranked."** It's the realistic production pattern.

## ⚠️ Common Pitfalls

- **Proposing GraphRAG as a first step.** It's an upgrade, not a baseline.
- **Generic ontology.** Every edge as `related_to` makes traversal useless.
- **No entity resolution.** Duplicates fragment the graph.
- **Unbounded hop depth.** Context explodes. Cap at 1–2.
- **No validation of extracted relationships.** Hallucinated edges propagate.
- **Stale graph.** Source data changes; graph doesn't. Incremental updates needed.
- **Ignoring extraction cost.** LLM extraction over a large corpus can be 10–100× vector embedding cost.
- **No query entity linking.** Query mentions entity not in graph; falls back silently.
- **Treating the graph as a replacement for vector search.** It's a complement.
- **Skipping community summaries.** Global queries need them; without, only local search works.
- **No measurement of vector RAG failures first.** Building a graph without proving it's needed.
- **Ontology drift.** New types added ad hoc without governance or versioning.
