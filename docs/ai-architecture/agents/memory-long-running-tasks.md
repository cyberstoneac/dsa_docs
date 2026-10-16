# 💾 Memory & Long-Running Tasks

> Short-term vs long-term memory, checkpointing, event sourcing for agents, and resumability.

!!! abstract "TL;DR"
    - The model has **no memory**. Every call starts fresh. Memory is an application-level construct.
    - Three memory types: **working** (in-context), **episodic** (past interactions), **semantic** (facts).
    - Long-running agents need **checkpointing** — persist state per step, resume on failure.
    - **Event sourcing** gives full audit and replay: state is derived from an append-only log.
    - **Resumability** is the property that separates agents from demos.
    - Caps, timeouts, and TTLs are not optional — memory grows forever without them.

## 🧠 Concept

### The model has no memory

The most important fact: **the LLM is stateless.** Between calls, it remembers nothing.

Everything that looks like memory is the application:

1. Storing state in a database or file
2. Retrieving relevant pieces
3. Re-injecting them into the next call's context

**Interview framing**: memory is not a model feature. It's an application architecture. The model sees only what's in the current context window.

### Three types of memory

Borrowed from cognitive science, useful for interviews:

| Type | What it stores | Where it lives | Lifetime |
|------|---------------|----------------|----------|
| **Working** | Current task state, recent turns | Context window | Single call |
| **Episodic** | Past interactions, session history | DB / cache | Session to months |
| **Semantic** | Facts, documents, entity knowledge | Vector store / KG | Persistent |

**Working memory** is the context window. It's what the model sees right now. It's bounded by the token limit and degrades with context rot.

**Episodic memory** is session history. "What did the user ask last time?" "What did the agent try that failed?" Stored in a database or cache, retrieved selectively.

**Semantic memory** is durable knowledge. "What is the refund policy?" "Who is this customer?" Stored in a vector store or knowledge graph, retrieved via search.

**Interview point**: different memory types need different storage. Don't put episodic memory in the context window; don't put semantic memory in a session cache.

### Why long-running agents are different

Short-lived agents (single-turn, few steps) can rely on in-memory state. Long-running agents (minutes to days) can't:

| Challenge | Why it breaks short-lived patterns |
|-----------|-----------------------------------|
| **Duration** | Process may not survive; host may restart |
| **Human-in-the-loop** | Approval may take hours or days |
| **Failure** | Long runs are more likely to hit a transient failure |
| **Cost** | Long runs have more opportunities to burn tokens |
| **State growth** | Context grows with every step |
| **Observability** | Need to see progress without re-running |
| **Concurrency** | Multiple sessions may run simultaneously |

**Interview framing**: long-running agents are distributed systems. The problems — persistence, recovery, concurrency, observability — are the same ones backend engineers have solved for years.

### Checkpointing

**Checkpointing** = persisting agent state at each step so you can resume.

**What to persist**:

| Field | Purpose |
|-------|---------|
| `run_id` | Correlate all events and checkpoints |
| `step` | Where we are in the flow |
| `state` | Current state machine state |
| `goal` | What the agent is trying to accomplish |
| `progress` | What's done, in progress, blocked |
| `context_ref` | Pointer to accumulated context |
| `history_ref` | Pointer to conversation / action history |
| `counters` | Iterations, retries, tokens, cost |
| `flags` | Approval pending, verification failed, terminal |
| `timestamp` | When this checkpoint was written |
| `version` | For optimistic concurrency |

**When to persist**: after every state transition, not just at the end.

**Where to persist**:

| Store | Pros | Cons |
|-------|------|------|
| **Redis** | Fast, TTL, resumable | Ephemeral; needs persistence layer |
| **Postgres** | Durable, queryable, transactional | Slower than Redis |
| **Object store (S3)** | Cheap, durable | Higher latency; not transactional |
| **Event log (Kafka)** | Append-only, replayable | Eventual consistency |
| **Hybrid** | Redis for hot, Postgres for durable | More complex |

**Interview framing**: a checkpoint is the agent equivalent of a database transaction log. Every state transition writes a durable record. Crash at step 28 of 30 → resume at step 28.

### Resumability

**Resumability** = restarting a failed run from the last checkpoint, without re-executing completed steps.

**Requirements**:

1. **State persisted** at each transition
2. **Idempotent steps** — replaying a step doesn't duplicate effects
3. **Deterministic transitions** — same state + same input → same next state
4. **Failure detection** — know when to resume vs. restart
5. **Resume logic** — load checkpoint, validate, continue

**Without idempotency**: resume re-executes the last tool call → duplicate email, duplicate charge.

**Without deterministic transitions**: resume can't know what to do next.

**Interview point**: resumability is not a nice-to-have for long-running agents. It's the property that makes them production-viable.

### Event sourcing for agents

**Event sourcing** = storing state as a sequence of events, not as a current snapshot. Current state is derived by replaying events.

**For agents**:

```
Event 1: RUN_STARTED        { run_id, goal }
Event 2: PLAN_CREATED       { step: 1, plan: [...] }
Event 3: TOOL_CALLED        { tool: "search", args: {...} }
Event 4: TOOL_RETURNED      { result: {...} }
Event 5: VERIFICATION_FAILED { reason: "schema mismatch" }
Event 6: RETRY_STARTED      { attempt: 2 }
Event 7: TOOL_CALLED        { tool: "search", args: {...} }
Event 8: VERIFICATION_PASSED { }
Event 9: APPROVAL_REQUESTED { approver: "alice", decision: {...} }
Event 10: APPROVAL_GRANTED  { by: "alice", at: "..." }
Event 11: COMMITTED         { effect: "email_sent" }
Event 12: RUN_COMPLETED     { }
```

**Benefits**:

| Benefit | Why it matters |
|---------|---------------|
| **Full audit** | Every decision and its reasoning is recorded |
| **Replay** | Reconstruct state at any point in time |
| **Debug** | See exactly what happened, in order |
| **Compliance** | Reconstructable decision chain for external review |
| **Analytics** | Analyze patterns across runs |
| **Recovery** | Rebuild state from event log after a crash |

**Costs**:

- More storage (every event, forever)
- Eventual consistency (read model lags write model)
- Schema evolution (events must remain compatible)
- Complexity (event schema, projection logic)

**Interview framing**: event sourcing is the strongest form of agent auditability. It's the same pattern as financial ledgers, order systems, and audit logs — appropriate when reconstructable history matters.

### Context management for long runs

A long-running agent accumulates context. Without management, it explodes.

**Strategies**:

| Strategy | Description | When |
|----------|-------------|------|
| **Summarization** | Compress older context into a summary | Session within a run |
| **Structured notes** | Extract key facts to a store | Cross-session, durable |
| **Context reset + handoff** | Full reset with structured state | Cross-session, complex |
| **Sub-agent isolation** | Each subtask gets clean context | Multi-step tasks |
| **Selective retrieval** | Retrieve only relevant past context | Large history |
| **Sliding window** | Keep only recent N turns | Simple, lossy |

**Interview point**: context management is not just for RAG. Long-running agents need it too, and the strategies are the same — summarize, externalize, reset, retrieve.

### Memory retrieval

How does an agent retrieve the *right* memory at the *right* time?

| Approach | When |
|----------|------|
| **Recency** | Recent turns are most relevant |
| **Relevance** | Semantic search over past interactions |
| **Importance scoring** | Rank by importance, not just recency |
| **Hybrid** | Combine recency, relevance, and importance |
| **Structured lookup** | By session, user, entity |

**Interview point**: retrieval from memory has the same problems as retrieval from documents — precision, relevance, ranking. Use the same techniques: embedding, filtering, re-ranking.

### Memory decay and TTLs

Memory that grows forever becomes a liability.

| Concern | Approach |
|---------|----------|
| **Storage growth** | TTLs; archive after N days |
| **Relevance decay** | Weight recent memory higher |
| **Privacy** | Delete on request; GDPR compliance |
| **Compliance** | Retention policies; audit logs separately retained |
| **Cost** | Archive to cold storage |

**Interview framing**: memory is not a database dump. It needs lifecycle management: creation, retrieval, decay, deletion.

### Concurrency and multiple sessions

Long-running agents can run concurrently. Shared state must handle:

| Problem | Solution |
|---------|----------|
| **Race conditions** | Optimistic concurrency (version field) |
| **Lost updates** | Merge strategies; append-only logs |
| **Stale reads** | Versioned reads; TTLs |
| **Deadlocks** | Timeouts; lock ordering |
| **Fair scheduling** | Rate limits per session; queueing |

**Interview point**: multi-session agents are multi-threaded applications. The same concurrency discipline applies.

### Failure modes

| Failure | Symptom | Fix |
|---------|---------|-----|
| **No checkpoint** | Crash loses all progress | Checkpoint per transition |
| **Stale checkpoint** | Resume from wrong state | Version check; validation on load |
| **Non-idempotent retry** | Duplicate side effects | Idempotency keys |
| **Memory leak** | Storage grows forever | TTLs; lifecycle management |
| **Context explosion** | Token cost grows every step | Summarization; reset+handoff |
| **Lost events** | Gaps in audit log | At-least-once delivery; dedup |
| **Duplicate events** | Same event processed twice | Idempotent projections |
| **Schema drift** | Old events incompatible with new code | Versioned event schemas |
| **Stale reads** | Agent acts on outdated state | Versioned reads |
| **Deadlock** | Two agents wait for each other | Timeouts; tie-breaker |
| **Orphaned sessions** | Run started, never completed | Timeouts; cleanup jobs |
| **Privacy violation** | Memory retained past consent | TTLs; deletion APIs |

### Memory architecture — the practical pattern

Most production long-running agents use a hybrid:

```
┌──────────────────────────────────────────────────────┐
│                  Agent Orchestrator                   │
└──────┬────────────────────┬─────────────────────┬────┘
       │                    │                     │
       ▼                    ▼                     ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│  Working    │      │  Episodic   │      │  Semantic   │
│  Memory     │      │  Memory     │      │  Memory     │
│             │      │             │      │             │
│  Context    │      │  Session    │      │  Vector     │
│  window     │      │  store      │      │  store      │
│             │      │  (Redis,    │      │  (pgvector, │
│  Bounded    │      │   Postgres) │      │   Qdrant)   │
└─────────────┘      └─────────────┘      └─────────────┘
       │                    │                     │
       └────────────────────┴─────────────────────┘
                           │
                           ▼
              ┌─────────────────────────┐
              │  Checkpoint Store       │
              │  (Redis + Postgres)     │
              └─────────────────────────┘
                           │
                           ▼
              ┌─────────────────────────┐
              │  Event Log (Kafka)      │
              │  Audit + replay         │
              └─────────────────────────┘
```

- **Working memory** — the current context window
- **Episodic memory** — session history in Redis / Postgres
- **Semantic memory** — long-term facts in a vector store
- **Checkpoint store** — durable per-step state for resume
- **Event log** — append-only audit and replay

**Interview framing**: this is the same architecture as an event-sourced microservice with a cache — hot state, durable state, and an event log. Backend experience transfers directly.

### What this means for architects

The patterns for long-running agents are the patterns backend architects already know:

| Backend concept | Agent equivalent |
|-----------------|-----------------|
| Stateless services | Stateless model |
| Session state | Episodic memory |
| Database | Semantic memory |
| Transaction log | Checkpoint store |
| Event sourcing | Agent event log |
| CQRS | Read model for agent state |
| Idempotency keys | Safe retries |
| TTLs / lifecycle | Memory decay |
| Optimistic concurrency | Versioned checkpoints |
| Dead letter queue | Failed agent runs |
| Distributed tracing | Multi-agent trace IDs |

**Interview framing**: "memory for agents is a distributed systems problem — persistence, consistency, recovery, concurrency. The tools are the ones I've used for years. The new part is the model call inside each step."

### When memory is overkill

Not every agent needs durable memory. Skip it when:

- The agent completes in one call
- Sessions are stateless by design
- Cost of persistence exceeds value
- Latency budget is tight
- Data sensitivity prohibits storage

**Interview framing**: "I add memory when the use case needs it — cross-session context, resumability, or audit. Otherwise I keep the agent stateless and simpler."

## 📐 Diagram

```d2
direction: down

orchestrator: Agent Orchestrator

working: Working Memory\n(context window)
episodic: Episodic Memory\n(session store)
semantic: Semantic Memory\n(vector store)
checkpoint: Checkpoint Store\n(Redis + Postgres)
events: Event Log\n(Kafka)

orchestrator -> working: read/write per call
orchestrator -> episodic: load/store session
orchestrator -> semantic: retrieve facts
orchestrator -> checkpoint: persist per transition
orchestrator -> events: append every action

resume: Resume Flow {
  load: Load checkpoint
  validate: Validate state
  continue_: Continue from step N
}

checkpoint -> resume.load -> resume.validate -> resume.continue_
```

## 🎯 Interview Answer

**If asked: "How does memory work for LLM agents?"**

**Say:** The model has no memory — it's stateless. Every call starts fresh. Memory is an application-level construct: you store state, retrieve relevant pieces, and re-inject them into the context window. There are three types. Working memory is the current context window. Episodic memory is session history, stored in a database or cache. Semantic memory is durable facts, stored in a vector store or knowledge graph. Different memory types need different storage — don't put episodic memory in the context window, and don't put semantic memory in a session cache.

**If asked: "How do you make a long-running agent resumable?"**

**Say:** Checkpoint per state transition. Persist run ID, step, state name, goal, progress, pointers to context and history, counters, and flags. Store it in Redis for speed or Postgres for durability, often both. Then make every step idempotent — replaying a step must not duplicate effects, so use idempotency keys on side-effecting calls. Make transitions deterministic — same state and input produce the same next state. On failure, load the last checkpoint, validate it, and continue. Without idempotency and deterministic transitions, resume is unsafe.

**If asked: "What is event sourcing for agents?"**

**Say:** Storing agent state as a sequence of events rather than a snapshot. Every decision, tool call, result, and transition is appended to a log. Current state is derived by replaying events. The benefits are full audit — every decision and its reasoning; replay — reconstruct state at any point; debug — see exactly what happened; and compliance — a reconstructable decision chain. The costs are more storage, eventual consistency, schema evolution, and projection complexity. It's the same pattern as financial ledgers and audit logs, appropriate when reconstructable history matters.

**If asked: "How do you manage context for long runs?"**

**Say:** Six strategies. Summarization compresses older context within a session. Structured notes extract key facts to a durable store. Full context reset with structured handoff works cross-session — better than compaction because compaction carries rot forward. Sub-agent isolation gives each subtask a clean context. Selective retrieval pulls only relevant past context. And sliding window keeps only recent turns — simple but lossy. The right choice depends on whether the state is within-session or cross-session, and whether it needs to persist.

**If asked: "What's the biggest failure mode for long-running agents?"**

**Say:** Missing checkpoints. A 30-minute run that dies at step 28 with no persisted state is a 30-minute loss. The second is non-idempotent retries — replaying a side-effecting step duplicates effects, so you get duplicate emails or charges. And the third is unbounded memory — storage grows forever without TTLs and lifecycle management. All three are the same problems backend systems have: persistence, idempotency, and lifecycle.

**If asked: "How do you handle concurrency for multiple sessions?"**

**Say:** Treat it as a multi-threaded application. Optimistic concurrency with version fields prevents lost updates. Versioned reads prevent stale reads. Timeouts and lock ordering prevent deadlocks. Rate limits per session prevent unfair scheduling. A single source of truth prevents divergence. These are the same tools backend engineers use for any concurrent system. The agent-specific part is small — the concurrency discipline is standard.

**If asked: "When would you skip memory?"**

**Say:** When the agent completes in one call, when sessions are stateless by design, when the cost of persistence exceeds its value, when the latency budget is tight, or when data sensitivity prohibits storage. Memory is a design decision, not a default. I add it when the use case needs cross-session context, resumability, or audit — otherwise I keep the agent stateless and simpler.

## 🪤 Interview Traps

- **"The model has memory."** No — the model is stateless. Memory is application-level.
- **"Long-term memory is one thing."** No — episodic and semantic memory need different storage.
- **"Checkpointing is the same as logging."** No — checkpoints restore execution; logs record events.
- **"Resume just re-runs from the start."** No — resume continues from the last checkpoint, and requires idempotency.
- **"Event sourcing is overkill."** It's overkill for short agents; essential for auditable long-running ones.
- **"Memory grows forever."** No — TTLs, decay, and lifecycle management are required.
- **"Concurrency is a backend concern."** No — multi-session agents are concurrent systems.
- **"Memory is free."** It costs storage, retrieval latency, and context tokens.
- **"Always add memory."** No — many agents are better stateless.

## 🔑 Key Interview Tips

- Lead with **"the model has no memory."** It reframes every memory question correctly.
- Name the **three memory types** — working, episodic, semantic — and their storage. It signals architectural thinking.
- Say **"checkpoint per state transition."** It's the operational rule that makes agents resumable.
- Bring up **idempotency keys** alongside checkpointing. Both are required for safe resume.
- Mention **event sourcing** for audit and replay. It's the strongest form of agent auditability and matches backend patterns.
- For context management, list the six strategies and when each wins. The **reset + handoff over compaction** distinction is a senior signal.
- Say **"memory is a distributed systems problem"** and name the concerns: persistence, consistency, recovery, concurrency.
- For TTLs and decay, say **"memory needs lifecycle management."** It shows you think about cost and privacy, not just capability.
- When asked "always add memory?", say **"no — many agents are better stateless."** It shows judgment.

## ⚠️ Common Pitfalls

- **Assuming the model remembers.** It doesn't.
- **No checkpointing.** Crash loses everything.
- **Non-idempotent retries.** Duplicate side effects on resume.
- **Storing episodic memory in context.** It rots and it costs.
- **Storing semantic memory in a session cache.** It's not durable and not retrievable across sessions.
- **No TTLs or decay.** Storage grows forever; privacy violations become possible.
- **No version field.** Lost updates in concurrent sessions.
- **No timeouts.** Orphaned runs never clean up.
- **No event log.** Can't audit, can't replay, can't debug.
- **Event schema drift.** Old events become incompatible with new code.
- **No idempotency on checkpoint writes.** Duplicate checkpoints from retries.
- **Ignoring context growth.** Token cost compounds with every step.
- **Over-persisting.** Storing everything is as bad as storing nothing. Store what's needed.
- **No distinction between memory types.** One store for all memory types leads to compromises.
