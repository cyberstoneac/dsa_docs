# 🤖 Agentic Orchestration

> The ReAct loop, when to use a graph vs a chain vs a loop, and the orchestration architecture that survives production.

!!! abstract "TL;DR"
    - An **agent** is a model + harness that can decide *what to do next*, not just answer once.
    - The **ReAct loop** — Thought → Action → Observation — is the primitive. Everything else is a variation.
    - Three orchestration shapes: **chain**, **loop**, **graph**. Pick the simplest that fits the task.
    - **Chains** are deterministic. **Loops** add retry and reflection. **Graphs** add explicit state transitions.
    - The most important design principle: **the LLM decides *within* states, not *state transitions***.
    - Orchestration is where most agent projects die — not model quality, not tool availability.

## 🧠 Concept

### What makes something an "agent"

A chatbot answers once. An agent **decides what to do next**.

Formally: **Agent = Model + Harness + Loop**. The model proposes, the harness executes and verifies, the loop continues until a terminal condition.

The distinguishing property is **autonomy over the next step**. If the next step is fixed by code, it's a workflow. If the next step is chosen by the model, it's an agent.

**Interview framing**: "workflow" vs. "agent" is not about sophistication — it's about who picks the next step. Code picks → workflow. Model picks → agent.

### The ReAct loop

The foundational agent pattern. ReAct = **Reasoning + Acting**.

```
Thought   → what should I do?
Action    → call a tool
Observation → what did the tool return?
Thought   → what does that tell me?
Action    → next tool call
Observation → ...
... repeat until terminal condition
```

The model outputs a Thought, then an Action (tool + args). The harness executes the tool, returns the Observation. The loop continues until the model outputs a terminal action (final answer) or the harness stops it.

**Why ReAct works**: interleaving reasoning with action lets the model adapt. It plans, sees results, replans. Pure planning without feedback is brittle; pure action without reasoning is random.

**Why ReAct fails in production**: without iteration caps, timeout limits, and cost controls, it loops forever or spirals in cost. The loop is the primitive; the *harness* makes it safe.

**Interview framing**: ReAct is the primitive. Production agents are ReAct inside a harness with caps, checkpoints, and verification.

### The three orchestration shapes

Every agent system is one of three shapes, or a composition of them.

**Shape 1 — Chain**

A fixed sequence of steps. Step A → Step B → Step C. The model may run at each step, but the *sequence* is code.

```
[Extract] → [Summarize] → [Classify] → [Route]
```

- **Deterministic control flow**
- **Easiest to test, observe, and debug**
- **Predictable cost and latency**
- **Cannot adapt to unexpected inputs**

Use for: classification pipelines, ETL-style LLM workflows, structured extraction.

**Shape 2 — Loop**

A single step repeated until a condition. The model chooses the tool each iteration.

```
while not done:
    decision = model(state)
    result = execute(decision)
    state = update(state, result)
```

- **Adaptive**: handles variable-length tasks
- **Risk**: infinite loops, cost spirals, no progress
- **Requires**: iteration caps, timeouts, cost caps, progress checks

Use for: research tasks, iterative refinement, tool-using assistants.

**Shape 3 — Graph**

Explicit states and transitions. The model chooses tools *within* states; the harness controls *transitions between* states.

```
    ┌─────────┐   tool call   ┌───────────┐   verify    ┌───────────┐
    │ PLANNING├──────────────►│ EXECUTING ├────────────►│ VERIFYING │
    └────▲────┘               └───────────┘             └─────┬─────┘
         │                                                     │
         │              ┌──────────┐   approve                 │
         └──────────────┤ APPROVAL │◄──────────────────────────┘
                        └──────────┘
                             │ reject
                             ▼
                        ┌──────────┐
                        │  FAILED  │
                        └──────────┘
```

- **Deterministic control flow with probabilistic decisions inside**
- **Testable per state**
- **Observable**: you can see which state the agent is in
- **Recoverable**: checkpoint per state; resume on failure
- **More upfront design cost**

Use for: anything production-grade, multi-step, or high-stakes.

**Interview framing**: pick the simplest shape that fits. Chain if steps are fixed. Loop if the task is variable-length. Graph if reliability, observability, or recovery matter.

### Choosing the shape

| Question | If yes → | If no → |
|----------|----------|---------|
| Are the steps fixed and known? | Chain | Continue |
| Does the number of steps vary per input? | Loop or Graph | Chain |
| Does the task have distinct phases (plan, execute, verify)? | Graph | Loop |
| Do you need per-step observability? | Graph | Loop |
| Do you need checkpointing and recovery? | Graph | Loop |
| Is failure costly or irreversible? | Graph | Loop |
| Is latency tight? | Chain | Loop or Graph |

**Rule**: start with a chain. Add a loop if the task length varies. Move to a graph when reliability, observability, or recovery become requirements. Most projects skip straight to graphs and pay for complexity they don't need.

### The critical design principle

**The LLM decides *within* states, not *state transitions*.**

This is the single most important orchestration principle.

Bad design:
```
"Here are 5 tools. Decide what to do next, then decide if you're done,
then decide if you should ask for approval, then decide if you should retry."
```

Good design:
```
State: EXECUTING  → LLM picks a tool and arguments
State: VERIFYING  → Harness runs deterministic checks
State: APPROVAL   → Harness asks human if decision.requiresApproval()
State: RETRY      → Harness retries if verify failed and retries < max
```

The model picks *what tool*. The harness picks *what state*. Deterministic control flow with probabilistic decisions inside.

**Why this matters**:
- **Testability**: each state has clear inputs and expected behavior
- **Observability**: you can log state transitions and see where agents get stuck
- **Reliability**: transitions can't loop infinitely; the harness caps them
- **Debuggability**: "the agent failed" becomes "the agent got stuck in EXECUTING"

### State management

Agent state is what persists across steps. It includes:

- **Goal** — what the agent is trying to achieve
- **Progress** — what's done, what's in progress
- **Context** — retrieved documents, tool results
- **History** — prior thoughts, actions, observations
- **Counters** — iterations, tokens, cost
- **Flags** — approval requested, verification failed, terminal reached

Where state lives:

| Location | Pros | Cons |
|----------|------|------|
| **In-memory** | Fast, simple | Lost on crash; no resumability |
| **Redis** | Fast, resumable, TTL | Ephemeral; needs persistence layer |
| **Postgres** | Durable, queryable, transactional | Slower than Redis |
| **Event log (Kafka)** | Full audit, replay | Eventual consistency; more infra |
| **Hybrid** | Fast cache + durable log | More complex |

**Interview framing**: state is the agent's memory. If it lives only in the prompt, you have no resumability, no observability, no recovery.

### Checkpointing

Checkpointing = persisting state after every step so you can resume.

**Why it's essential**:
- LLM calls fail (rate limits, timeouts, provider outages)
- Tool calls fail (external API down)
- Human approval can take hours or days
- Processes crash

**What to checkpoint**:
- Current state
- Step number
- Accumulated context and history
- Counters (tokens, cost, iterations)
- Last decision and result

**When to checkpoint**: after every state transition. Not just at the end.

**Interview point**: checkpointing is the agent equivalent of a database transaction log. Without it, a 30-minute run that dies at step 28 is a 30-minute loss.

### Guardrails for the loop

A loop without limits is a liability. Every production loop needs:

| Guardrail | Purpose |
|-----------|---------|
| **Iteration cap** | Prevents infinite loops |
| **Token cap** | Prevents runaway context growth |
| **Cost cap** | Prevents runaway spend |
| **Time cap** | Prevents hung sessions |
| **Progress check** | Detects no-progress cycles (same state, same decision) |
| **Tool allow-list** | Restricts which tools can be called |
| **Rate limits** | Prevents hammering external APIs |
| **Circuit breakers** | Stops calling failing dependencies |

**Interview framing**: caps are not optional. An uncapped loop is a production incident waiting for a trigger.

### Multi-step planning patterns

Three common planning approaches:

**1. Plan-then-execute**
- Model produces a full plan upfront
- Harness executes each step
- Cheap, predictable, brittle to unexpected results

**2. Interleaved (ReAct)**
- Model plans one step at a time
- Executes, observes, replans
- Adaptive, but slower and costlier

**3. Hierarchical**
- High-level planner produces subgoals
- Sub-agents execute each subgoal
- Scales complexity, adds coordination cost

**Interview framing**: plan-then-execute for well-understood tasks; interleaved for adaptive tasks; hierarchical when subgoals are genuinely independent.

### When orchestration becomes the problem

Common failure modes:

| Failure | Symptom | Fix |
|---------|---------|-----|
| **Infinite loop** | Agent repeats same step | Progress check + iteration cap |
| **Premature termination** | Agent stops before done | Explicit terminal criteria |
| **Context explosion** | Each step adds huge context | Summarize observations; cap history |
| **Tool misuse** | Wrong tool, wrong args | Tool schemas with examples; verification |
| **State drift** | State and reality diverge | Authoritative state in DB, not prompt |
| **Approval deadlock** | Waiting forever for human | Approval timeout + default action |
| **Cascading failure** | One tool failure kills the run | Circuit breakers; retry with backoff |
| **Cost spiral** | Spend grows without progress | Cost cap; cheap model for routine steps |
| **Observability gap** | Can't tell where it's stuck | Log every state transition |
| **No recovery** | Crash loses all progress | Checkpoint after every step |

**Interview point**: most agent failures are orchestration failures, not model failures. The model is doing its job; the system around it isn't.

### The minimal production orchestration

A realistic minimum for a production agent:

```
┌──────────────────────────────────────────────────────┐
│                    Agent Orchestrator                 │
│                                                       │
│  ┌────────────┐  ┌────────────┐  ┌────────────────┐  │
│  │ State      │  │ Checkpoint │  │ Guardrails     │  │
│  │ Machine    │  │ Store      │  │ (caps, limits) │  │
│  └────────────┘  └────────────┘  └────────────────┘  │
│                                                       │
│  ┌────────────┐  ┌────────────┐  ┌────────────────┐  │
│  │ LLM Call   │  │ Tool       │  │ Verification   │  │
│  │ (retry, CB)│  │ Executor   │  │ Gates          │  │
│  └────────────┘  └────────────┘  └────────────────┘  │
│                                                       │
│  ┌────────────┐  ┌────────────┐  ┌────────────────┐  │
│  │ Human      │  │ Audit Log  │  │ Observability  │  │
│  │ Approval   │  │ (Kafka)    │  │ (metrics, logs)│  │
│  └────────────┘  └────────────┘  └────────────────┘  │
└──────────────────────────────────────────────────────┘
```

Every component exists for a reason. Remove any and you have a demo, not a system.

### Orchestration frameworks

Patterns to know regardless of framework:

| Framework | Shape | Notes |
|-----------|-------|-------|
| **LangGraph (Python)** | Graph | State-machine-first; strong checkpointing |
| **LangChain Agents** | Loop | ReAct + tools; simpler |
| **AutoGen (Microsoft)** | Multi-agent | Conversation-based coordination |
| **CrewAI** | Multi-agent | Role-based; higher-level |
| **Semantic Kernel (Microsoft)** | Chain + planners | .NET and Java |
| **LangChain4j (Java)** | Chain + agents + tools | Java-native |
| **Spring AI** | Chain + advisors | Java-native; Spring-idiomatic |
| **Custom** | Any | Full control; more work |

**Interview framing**: framework choice is less important than orchestration shape. Know why you'd choose a graph over a loop, and the framework follows.

## 📐 Diagram

```d2
direction: down

request: Agent Request

orchestrator: Orchestrator {
  state: State Machine
  checkpoint: Checkpoint Store
  guardrails: Guardrails\n(caps, limits)
  llm: LLM Call\n(retry, CB)
  tools: Tool Executor
  verify: Verification Gates
  approval: Human Approval
  audit: Audit Log
}

request -> orchestrator.state
orchestrator.state -> orchestrator.checkpoint
orchestrator.checkpoint -> orchestrator.llm
orchestrator.llm -> orchestrator.verify
orchestrator.verify -> orchestrator.approval: requires approval
orchestrator.verify -> orchestrator.tools: verified
orchestrator.approval -> orchestrator.tools: approved
orchestrator.approval -> orchestrator.state: rejected
orchestrator.tools -> orchestrator.audit
orchestrator.audit -> orchestrator.guardrails
orchestrator.guardrails -> orchestrator.state: continue
orchestrator.guardrails -> done: cap reached
done: Terminal
```

## 🎯 Interview Answer

**If asked: "What is an agent?"**

**Say:** An agent is a model plus a harness that can decide what to do next, not just answer once. The distinguishing property is autonomy over the next step: if code picks the next step, it's a workflow; if the model picks, it's an agent. Formally, Agent = Model + Harness + Loop. The ReAct loop — Thought, Action, Observation — is the primitive. Production agents are that loop inside a harness with caps, checkpoints, and verification.

**If asked: "What's the difference between a chain, a loop, and a graph?"**

**Say:** A chain is a fixed sequence of steps — deterministic, easy to test, can't adapt. A loop repeats one step until a condition — adaptive, but risks infinite loops and cost spirals. A graph has explicit states and transitions — deterministic control flow with probabilistic decisions inside. I pick the simplest that fits: chain if steps are fixed, loop if the task length varies, graph when reliability, observability, or recovery become requirements. Most projects skip straight to graphs and pay for complexity they don't need.

**If asked: "What's the most important orchestration principle?"**

**Say:** The LLM decides *within* states, not *state transitions*. The model picks which tool to call and with what arguments. The harness decides which state to move to — verify, approve, retry, or fail. This gives you deterministic control flow with probabilistic decisions inside, which is testable per state, observable across transitions, and recoverable via checkpoints. It's the pattern that survives production.

**If asked: "How do you prevent an agent from looping forever?"**

**Say:** Multiple caps, not one. Iteration cap, token cap, cost cap, time cap. Plus a progress check that detects the same state producing the same decision repeatedly — that's a no-progress cycle and the harness should break it. And an explicit terminal condition so the agent knows when it's done. An uncapped loop is a production incident waiting for a trigger.

**If asked: "How do you handle state in an agent?"**

**Say:** State is the agent's memory — goal, progress, context, history, counters, flags. Where it lives depends on requirements. In-memory is fast but loses everything on crash. Redis is fast and resumable. Postgres is durable and queryable. An event log gives full audit and replay. Most production systems use a hybrid: fast cache plus durable log. The key principle is that state must be authoritative in the store, not inferred from the prompt. If state lives only in the prompt, you have no resumability and no observability.

**If asked: "Why do most agent projects fail?"**

**Say:** Orchestration failures, not model failures. Infinite loops, context explosion, tool misuse, state drift, cost spirals, no checkpoints, no observability. The model is doing its job; the system around it isn't. The fix is the harness: explicit state machines, checkpoints after every step, caps on iterations and cost, deterministic verification gates before side effects, and logs on every state transition.

**If asked: "How do you choose an orchestration framework?"**

**Say:** Framework choice matters less than orchestration shape. Know why you'd choose a graph over a loop, and the framework follows. LangGraph is state-machine-first with strong checkpointing. LangChain agents are simpler ReAct loops. AutoGen and CrewAI are multi-agent. On the Java side, LangChain4j and Spring AI cover chains, tools, and advisors. But if you don't know why your design needs a graph, no framework will save you.

## 🪤 Interview Traps

- **"Agent means sophisticated."** No — it means the model picks the next step. A simple ReAct loop is an agent.
- **"Graphs are always better."** No — chains are simpler and sufficient for fixed sequences. Start simple.
- **"Let the LLM decide state transitions."** No — that's the failure mode. LLM decides within states.
- **"Checkpointing is optional."** A crash without a checkpoint loses all progress.
- **"Iteration cap is enough."** You also need token, cost, and time caps, plus a progress check.
- **"State can live in the prompt."** Then it's not state; it's context, and it rots.
- **"Better models fix agent failures."** Most failures are orchestration. Better models don't fix infinite loops or missing checkpoints.
- **"Frameworks make agents production-ready."** Frameworks make patterns easier. The harness is still your job.
- **"ReAct is outdated."** It's the primitive. Everything else is a variation.

## 🔑 Key Interview Tips

- Lead with **"Agent = Model + Harness + Loop"** and the workflow-vs-agent distinction. It signals precise thinking.
- Say **"the LLM decides within states, not state transitions."** It's the single best one-line principle and most candidates miss it.
- Use the **three shapes** framing — chain, loop, graph — and say "pick the simplest that fits." It shows judgment, not framework enthusiasm.
- Bring up **checkpointing after every step**. It's the agent equivalent of a transaction log.
- List **four caps** — iteration, token, cost, time — plus a progress check. Most candidates name one.
- Say **"most agent failures are orchestration failures, not model failures."** It reframes the problem correctly.
- Mention **state must be authoritative in a store, not inferred from the prompt.** It's the key to resumability and observability.
- For framework questions, say **"shape matters more than framework."** It shows you're not chasing tools.
- Bring up **per-state observability** — you can see where an agent is stuck. It's the operational win of graphs.

## ⚠️ Common Pitfalls

- **No iteration cap.** Infinite loops burn tokens and time.
- **No progress check.** Same state, same decision, forever.
- **No checkpoints.** Crash loses everything.
- **State only in the prompt.** No resumability, no observability.
- **Letting the LLM decide state transitions.** Unpredictable control flow, untestable.
- **Skipping verification before side effects.** Bad decisions execute.
- **No observability per state.** Can't tell where the agent is stuck.
- **No terminal condition.** Agent doesn't know when to stop.
- **Skipping the chain step.** Jumping to graphs for problems a chain would solve.
- **Tool allow-list missing.** Agent can call anything, including dangerous tools.
- **No approval timeout.** Human-in-the-loop deadlocks the run.
- **Over-relying on the framework.** The framework provides patterns; the harness is still your design.
- **No cost visibility.** Spend grows silently until the bill arrives.
