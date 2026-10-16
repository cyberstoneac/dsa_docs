# 👥 Multi-Agent Patterns

> Supervisor, hierarchical, swarm, and debate patterns — plus when multi-agent is worse than single-agent.

!!! abstract "TL;DR"
    - **Multi-agent** means two or more LLM-driven components coordinating on a task.
    - Five common patterns: **supervisor**, **hierarchical**, **swarm**, **debate**, **pipeline**.
    - Multi-agent is **not automatically better**. It adds cost, latency, and coordination failure modes.
    - Use it when the task has **genuinely independent subgoals** or needs **adversarial checks**.
    - Don't use it when a single agent with more tools and better context would solve the problem.
    - The most common production failure: **multi-agent where single-agent would have worked**.

## 🧠 Concept

### What multi-agent means

**Multi-agent** describes a system where two or more LLM-driven components coordinate to complete a task. Each component may have:

- Its own system prompt and persona
- Its own tool access
- Its own context window
- Its own role in the workflow

The coordination can be:

- **Hierarchical** — one agent directs others
- **Peer-to-peer** — agents communicate as equals
- **Adversarial** — agents critique or compete
- **Sequential** — agents pass output along a pipeline

**Interview framing**: multi-agent is a *coordination pattern*, not a capability upgrade. It's how you compose specialists, not how you make the model smarter.

### The default: don't use multi-agent

This is the most important thing to say in an interview.

Multi-agent systems add real costs:

| Cost | Why |
|------|-----|
| **Latency** | Sequential calls compound; parallel calls need coordination |
| **Token cost** | Each agent has its own context; overhead multiplies |
| **Coordination failures** | Agents disagree, loop, or deadlock |
| **State complexity** | Shared state must be designed, not assumed |
| **Debuggability loss** | "Which agent failed?" becomes non-trivial |
| **Observability burden** | Every inter-agent message must be logged |
| **Emergent behavior** | Multi-agent systems can do unexpected things |

**The rule**: start with a single agent. Add tools. Improve context. Only go multi-agent when you can name the specific problem multi-agent solves that a single agent cannot.

**Interview framing**: "I'd start with a single agent and only split into multiple agents if the task has genuinely independent subgoals or needs adversarial verification. Most multi-agent systems I've seen would have worked as a single agent with better tools."

### When multi-agent earns its complexity

Multi-agent is justified when at least one of these is true:

| Justification | Example |
|--------------|---------|
| **Genuinely independent subgoals** | Research one topic while writing another |
| **Different skill sets** | A code agent and a test agent with different tooling |
| **Different tool access** | One agent has production read; another has only staging |
| **Adversarial verification** | Generator and critic; never the same model instance |
| **Parallelism** | Many similar tasks that can run in parallel |
| **Different context scopes** | Each agent needs its own clean window |
| **Fault isolation** | One agent's failure shouldn't take down the rest |
| **Role separation** | Planner, executor, reviewer have different prompts and constraints |

If none apply, a single agent with better tools and context is almost always the right answer.

### Pattern 1 — Supervisor

One agent (the supervisor) directs other agents (workers). The supervisor breaks down the task, assigns subgoals, and synthesizes results.

```
              ┌──────────────┐
              │  Supervisor  │
              │  (planner,   │
              │   router)    │
              └──────┬───────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   ┌─────────┐  ┌─────────┐  ┌─────────┐
   │ Worker1 │  │ Worker2 │  │ Worker3 │
   │ search  │  │ code    │  │ review  │
   └─────────┘  └─────────┘  └─────────┘
```

**How it works**:
- Supervisor receives the request
- Decomposes into subgoals
- Routes each subgoal to the appropriate worker
- Collects results, resolves conflicts
- Produces the final answer or decides to iterate

**Pros**:
- Clear control flow
- Single point of observability
- Easy to reason about

**Cons**:
- Supervisor becomes a bottleneck
- Supervisor's context grows with every interaction
- Supervisor quality limits the whole system

**Use for**: tasks that decompose cleanly into subtasks with a natural orchestrator.

### Pattern 2 — Hierarchical

A multi-level tree of supervisors and workers. The top-level supervisor delegates to sub-supervisors, each of which manages its own workers.

```
                    ┌──────────────┐
                    │  Top         │
                    │  Supervisor  │
                    └──────┬───────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
       ┌─────────────┐            ┌─────────────┐
       │  Research   │            │  Execution  │
       │  Supervisor │            │  Supervisor │
       └──────┬──────┘            └──────┬──────┘
              │                          │
       ┌──────┴──────┐            ┌──────┴──────┐
       ▼             ▼            ▼             ▼
   ┌───────┐   ┌───────┐    ┌───────┐    ┌───────┐
   │Search │   │Read   │    │Code   │    │Test   │
   └───────┘   └───────┘    └───────┘    └───────┘
```

**How it works**:
- Top-level supervisor manages a small set of sub-supervisors
- Each sub-supervisor manages its own workers
- Communication is hierarchical, not flat

**Pros**:
- Scales to complex tasks
- Each supervisor has bounded context
- Clear escalation paths

**Cons**:
- More coordination overhead
- Deeper failure propagation paths
- Requires a well-designed hierarchy

**Use for**: large, multi-phase tasks where phases are genuinely independent.

### Pattern 3 — Swarm

Peer-to-peer agents with no central supervisor. They communicate directly, often via a shared message bus or blackboard.

```
   ┌─────────┐  ◄─────►  ┌─────────┐
   │ Agent A │           │ Agent B │
   └────┬────┘           └────┬────┘
        │                     │
        ▼                     ▼
   ┌─────────────────────────────────┐
   │      Shared message bus /       │
   │      blackboard                 │
   └─────────────────────────────────┘
        ▲                     ▲
        │                     │
   ┌────┴────┐           ┌────┴────┐
   │ Agent C │           │ Agent D │
   └─────────┘           └─────────┘
```

**How it works**:
- Agents read from and write to a shared medium
- Each agent decides when to act based on the shared state
- Emergent coordination, no central planner

**Pros**:
- Flexible; handles unpredictable tasks
- No single point of failure
- Can be parallel and reactive

**Cons**:
- **Emergent behavior is hard to predict**
- **Loops and deadlocks** are common
- **Debugging is very hard**
- **Cost is hard to bound**

**Use for**: research-oriented or exploration tasks where the path is unknown. **Rarely for production.**

**Interview framing**: "swarm is the pattern most likely to produce surprising behavior, in both good and bad senses. I'd use it for research, rarely for production."

### Pattern 4 — Debate

Two or more agents take opposing positions on a question. A judge (or a final round) synthesizes the answer.

```
   ┌─────────┐              ┌─────────┐
   │ Agent A │              │ Agent B │
   │ (pro)   │              │ (con)   │
   └────┬────┘              └────┬────┘
        │                        │
        └───────────┬────────────┘
                    ▼
              ┌──────────┐
              │  Judge   │
              │ (synthesis)│
              └──────────┘
```

**How it works**:
- Agents are given opposing instructions
- Each produces an argument
- Judge evaluates and synthesizes
- Optionally multiple rounds of rebuttal

**Pros**:
- Reduces single-model bias
- Surfaces disagreements
- Better for ambiguous or high-stakes questions

**Cons**:
- Expensive (2× or more tokens)
- Slower
- Judge quality becomes the limiting factor
- Can converge to a confident wrong answer if both agents share a bias

**Use for**: high-stakes decisions, ambiguous questions, or when you need an adversarial check.

**Interview framing**: "debate is a way to reduce single-model bias, but it's not a truth oracle. If both agents share the same training bias, they'll converge on the same wrong answer. Use it when the question is genuinely ambiguous and you can afford the cost."

### Pattern 5 — Pipeline

Agents arranged in a sequence, each processing the output of the previous.

```
[Extract] → [Analyze] → [Critique] → [Revise] → [Finalize]
```

**How it works**:
- Each agent has one clearly defined role
- Output of stage N is input to stage N+1
- Deterministic sequence

**Pros**:
- Simple to reason about
- Testable per stage
- Bounded cost per stage

**Cons**:
- No adaptation to unexpected inputs
- Errors propagate forward
- Not really "multi-agent" in the coordination sense — more like a chain

**Use for**: content pipelines, extraction-and-validation workflows, structured generation.

**Interview framing**: "pipeline is a chain with different prompts per stage. It's not coordination — it's composition. Sometimes people call it multi-agent, but the control flow is deterministic."

### Choosing a pattern

| Pattern | Coordination | Predictability | Cost | Debuggability | Best for |
|---------|-------------|----------------|------|---------------|----------|
| **Supervisor** | Central | High | Medium | High | Decomposable tasks |
| **Hierarchical** | Tree | Medium | High | Medium | Large multi-phase tasks |
| **Swarm** | Emergent | Low | Unbounded | Low | Research, exploration |
| **Debate** | Adversarial | Medium | High | Medium | High-stakes decisions |
| **Pipeline** | Sequential | Very high | Bounded | Very high | Structured generation |

**Interview rule**: name the pattern, justify it against single-agent, name the coordination mechanism and the failure modes.

### Coordination mechanisms

How agents communicate:

| Mechanism | Description | When to use |
|-----------|-------------|-------------|
| **Direct message** | Agent A calls Agent B | Supervisor patterns |
| **Shared state** | All agents read/write a shared store | Hierarchical, swarm |
| **Message bus** | Agents publish and subscribe | Swarm, event-driven |
| **Blackboard** | Shared workspace, agents contribute | Swarm, collaborative |
| **Pipeline** | Output of N is input to N+1 | Pipeline pattern |

**Interview point**: the coordination mechanism is a design decision, not an implementation detail. It determines failure modes.

### Shared state and the coordination problem

Multi-agent systems need **shared state**, and shared state is hard.

| Problem | Symptom | Fix |
|---------|---------|-----|
| **Race conditions** | Two agents act on stale state | Locks, optimistic concurrency |
| **State divergence** | Agents disagree on current state | Single source of truth |
| **Stale reads** | Agent acts on outdated data | Versioning, TTLs |
| **Lost updates** | One agent's write overwrites another | Merge strategy, event log |
| **Conflicting decisions** | Agents produce contradictory outputs | Supervisor reconciliation |

**Interview framing**: multi-agent is a distributed systems problem. The same problems — consistency, coordination, failure recovery — apply.

### Failure modes specific to multi-agent

| Failure | What happens | Fix |
|---------|-------------|-----|
| **Infinite ping-pong** | Agents pass a task back and forth | Iteration cap; progress check |
| **Deadlock** | Each agent waits for another | Timeouts; designated tie-breaker |
| **Cost explosion** | Each agent adds tokens | Per-agent and total cost caps |
| **Context divergence** | Agents have different views of state | Single source of truth |
| **Role confusion** | Agents do overlapping work | Clear role definitions |
| **Supervisor bottleneck** | Supervisor context grows unbounded | Summarization; hierarchy |
| **Judge bias** | Shared training bias across agents | Diverse prompts; external checks |
| **Silent failure** | An agent fails; others proceed | Explicit failure propagation |
| **Circular reasoning** | Agents reinforce each other's errors | Adversarial roles; external verification |

**Interview point**: multi-agent failures are coordination failures. They're the same problems distributed systems have always had — and they need the same solutions: timeouts, caps, idempotency, single source of truth, explicit failure handling.

### The single-agent baseline

Before designing multi-agent, define the single-agent baseline:

| Question | Single-agent answer |
|----------|-------------------|
| What tools does it need? | List them |
| What context does it need? | Retrieval strategy |
| What's the control flow? | Chain, loop, or graph |
| What are the failure modes? | State-by-state |
| What's the cost per run? | Token estimate |

Then ask: **what specifically does multi-agent add?**

If the answer is "specialization," ask whether a single agent with a better prompt and more tools would suffice.

If the answer is "parallelism," ask whether parallel tool calls in a single agent would suffice.

If the answer is "adversarial verification," ask whether a separate verification state in a single-agent graph would suffice.

**Interview framing**: "I always design the single-agent version first, then justify multi-agent against it. If I can't name what multi-agent adds, I don't build it."

### Observability for multi-agent

Multi-agent systems require **distributed tracing**, not just per-agent logs.

What to capture:

| Signal | Purpose |
|--------|---------|
| **Trace ID** | Correlate across agents |
| **Span per agent** | Duration, tokens, cost per agent |
| **Inter-agent messages** | What was sent, what was returned |
| **State transitions** | Which agent acted when |
| **Decision points** | Where the supervisor routed |
| **Failure attribution** | Which agent failed, why |

**Interview point**: without distributed tracing, multi-agent debugging is guesswork.

### When multi-agent is worse

Multi-agent is worse than single-agent when:

- The task doesn't decompose cleanly
- The "specialists" would use the same tools and context
- Coordination overhead exceeds the work
- Latency budget is tight
- The team can't operate distributed tracing
- The failure modes aren't understood
- The cost isn't bounded

**Interview framing**: "I've seen more multi-agent systems fail from over-engineering than from under-capability. The discipline is to prove single-agent can't do the job before splitting."

## 📐 Diagram

```d2
direction: down

single: Single Agent\n(baseline first)

supervisor: Supervisor {
  sup: Supervisor
  w1: Worker 1
  w2: Worker 2
  w3: Worker 3
  sup -> w1
  sup -> w2
  sup -> w3
}

hier: Hierarchical {
  top: Top Supervisor
  sub1: Sub-supervisor A
  sub2: Sub-supervisor B
  top -> sub1
  top -> sub2
}

swarm: Swarm {
  a: Agent A
  b: Agent B
  c: Agent C
  bus: Shared bus
  a <-> bus
  b <-> bus
  c <-> bus
}

debate: Debate {
  pro: Agent Pro
  con: Agent Con
  judge: Judge
  pro -> judge
  con -> judge
}

pipeline: Pipeline {
  s1: Stage 1
  s2: Stage 2
  s3: Stage 3
  s1 -> s2 -> s3
}

single -> supervisor: if decomposable
single -> debate: if adversarial
single -> pipeline: if sequential
single -> swarm: rarely
single -> hier: if multi-phase
```

## 🎯 Interview Answer

**If asked: "What is multi-agent and when would you use it?"**

**Say:** Multi-agent is a coordination pattern where two or more LLM-driven components work on a task. I'd use it only when the task has genuinely independent subgoals, needs adversarial verification, or requires different tool access or context scopes per role. The default is a single agent with better tools and context. Most multi-agent systems I've seen would have worked as a single agent. I always design the single-agent baseline first and justify multi-agent against it.

**If asked: "What are the common multi-agent patterns?"**

**Say:** Five. Supervisor, where one agent directs workers. Hierarchical, a tree of supervisors and workers for large multi-phase tasks. Swarm, peer-to-peer agents on a shared bus — flexible but hard to predict and debug. Debate, adversarial agents plus a judge, for high-stakes or ambiguous questions. And pipeline, sequential stages with different prompts — really composition, not coordination. Each has a different coordination mechanism and different failure modes.

**If asked: "When is multi-agent worse than single-agent?"**

**Say:** When the task doesn't decompose cleanly, when the specialists would use the same tools and context, when coordination overhead exceeds the work, when latency is tight, or when the team can't operate distributed tracing. Multi-agent adds latency, token cost, coordination failures, state complexity, and debugging burden. It's worth it only when the specific problem it solves — independent subgoals, adversarial checks, or role-based tool access — is real.

**If asked: "How do you coordinate multiple agents?"**

**Say:** Four mechanisms. Direct message for supervisor patterns. Shared state for hierarchical and swarm. Message bus for event-driven or swarm. Blackboard for collaborative work. The mechanism is a design decision, not an implementation detail — it determines the failure modes. Shared state is the hardest: race conditions, state divergence, stale reads, lost updates. These are distributed systems problems, and they need distributed systems solutions — locks, versioning, single source of truth, event logs.

**If asked: "What's the most common multi-agent failure?"**

**Say:** Over-engineering — building multi-agent where single-agent would have worked. The second most common is coordination failure: infinite ping-pong between agents, deadlocks, cost explosions, context divergence. These are the same problems distributed systems have always had. Fixes are iteration caps, progress checks, timeouts, single source of truth, and explicit failure propagation.

**If asked: "How do you reduce bias in multi-agent systems?"**

**Say:** Debate patterns help — adversarial agents plus a judge reduce single-model bias. But it's not a truth oracle. If both agents share the same training bias, they'll converge on the same wrong answer. To reduce shared bias, use diverse prompts, different model families for the debaters, or external deterministic checks as a tiebreaker. The judge becomes the limiting factor, so its prompt and constraints matter as much as the debaters'.

**If asked: "How do you observe a multi-agent system?"**

**Say:** Distributed tracing, not just per-agent logs. Trace ID across all agents, a span per agent with duration, tokens, and cost, inter-agent messages with payloads, state transitions, decision points where the supervisor routed, and explicit failure attribution — which agent failed and why. Without distributed tracing, multi-agent debugging is guesswork.

## 🪤 Interview Traps

- **"Multi-agent is more capable."** No — it's more coordinated. Capability comes from the model and tools.
- **"More agents = better."** No — more agents = more cost, latency, and coordination failure modes.
- **"Swarm is production-ready."** Rarely — emergent behavior is hard to bound and debug.
- **"Debate gives truth."** No — it reduces single-model bias. Shared bias converges on shared errors.
- **"Pipeline is multi-agent."** It's composition, not coordination. Control flow is deterministic.
- **"Shared state is easy."** It's a distributed systems problem: race conditions, divergence, stale reads.
- **"A supervisor can grow unbounded."** No — its context must be summarized or the hierarchy deepened.
- **"Coordination overhead is negligible."** It compounds with every agent and every round trip.
- **"Debugging is the same as single-agent."** No — it requires distributed tracing.

## 🔑 Key Interview Tips

- Lead with **"design the single-agent baseline first"** when asked about multi-agent. It signals discipline, not enthusiasm.
- Say **"most multi-agent systems would have worked as single-agent"** when asked about trade-offs. It's the honest, senior answer.
- Name the **five patterns** — supervisor, hierarchical, swarm, debate, pipeline — and their coordination mechanisms.
- For swarm, say **"flexible but hard to predict, debug, and bound — rarely for production."** It's the correct nuance.
- For debate, say **"reduces single-model bias, but shared bias converges on shared errors."** It shows you understand the limits.
- Bring up **distributed tracing** unprompted. Multi-agent needs it; most candidates don't mention it.
- Say **"coordination failures are distributed systems problems"** and name them: race conditions, divergence, deadlocks, cost explosions.
- Mention **coordination mechanism as a design decision** — direct, shared state, message bus, blackboard.
- When justifying multi-agent, name the **specific problem**: independent subgoals, adversarial verification, different tool access, fault isolation.

## ⚠️ Common Pitfalls

- **Skipping the single-agent baseline.** Building multi-agent because it sounds impressive.
- **No clear role separation.** Agents overlap and duplicate work.
- **No shared state design.** Race conditions, divergence, stale reads.
- **No coordination mechanism chosen.** Ad hoc message passing.
- **No iteration cap.** Agents ping-pong forever.
- **No timeouts.** Deadlocks hang the system.
- **No cost caps.** Token spend grows with every agent and round trip.
- **Supervisor context grows unbounded.** Summary or hierarchy needed.
- **Judge bias unaddressed.** Shared bias across agents produces confident wrong answers.
- **No distributed tracing.** Cannot debug or attribute cost.
- **Emergent behavior in swarm left unchecked.** Surprising outcomes, unbounded cost.
- **Pipeline called multi-agent.** It's a chain; design it like one.
- **Failure propagation ignored.** One agent fails silently; others proceed.
- **Cost not attributed per agent.** Can't optimize what you can't see.
