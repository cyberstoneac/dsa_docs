# 🔀 Flow Engineering & State Machines

> Explicit state machines for agent control flow — the LLM decides within states, not state transitions.

!!! abstract "TL;DR"
    - **Flow engineering** is designing agent control flow as an explicit state machine, not emergent behavior.
    - The core principle: **the LLM decides *within* states, not *state transitions*.**
    - Every state has: entry criteria, allowed actions, exit criteria, and failure handling.
    - States make agents **testable per unit**, **observable per transition**, and **recoverable via checkpoints**.
    - Common states: `PLANNING`, `EXECUTING`, `VERIFYING`, `APPROVAL`, `RETRY`, `FAILED`, `DONE`.
    - Flow engineering is where backend architecture experience compounds most directly.

## 🧠 Concept

### What flow engineering is

**Flow engineering** is the discipline of designing an agent's control flow explicitly — as a state machine — instead of letting the model decide everything.

The alternative — "give the LLM all the tools and let it figure out what to do" — produces demos that look magical and systems that fail unpredictably. Flow engineering trades some flexibility for **determinism at the control layer**.

**Interview framing**: flow engineering is the difference between an agent that *works in production* and one that *works in a demo*.

### The core principle

**The LLM decides *within* states, not *state transitions*.**

This is the principle every other flow engineering decision follows from.

| Decision | Who decides | Why |
|----------|------------|-----|
| Which tool to call | **LLM** | Requires judgment, context |
| Which arguments to pass | **LLM** | Requires reasoning |
| When to stop reasoning | **LLM** (within state) | Fluency signal |
| Whether to move to VERIFYING | **Harness** | Deterministic transition |
| Whether to request APPROVAL | **Harness** | Policy-based |
| Whether to RETRY | **Harness** | Counter-based |
| Whether to FAIL | **Harness** | Cap-based |

The LLM is a probabilistic component *inside* a deterministic control flow. It never gets to decide the flow itself.

**Why this matters**:
- **Testable**: each state has clear inputs and expected behavior
- **Observable**: you can log state transitions and see where agents get stuck
- **Recoverable**: checkpoint per state, resume on failure
- **Safe**: policy enforced by the harness, not hoped for from the model
- **Bounded**: caps prevent infinite loops and cost spirals

### What every state must define

A well-designed state has six properties. Interviewers test whether you can enumerate them.

| Property | Question it answers | Example |
|----------|-------------------|---------|
| **Entry criteria** | When are we in this state? | `decision.pending == true` |
| **Allowed actions** | What can happen here? | LLM call, tool call, verify |
| **Exit criteria** | When do we leave? | Decision made, verified, or timed out |
| **Transitions** | Where can we go next? | `EXECUTING → VERIFYING` |
| **Failure handling** | What if it fails? | Retry, escalate, or fail |
| **Timeout** | What if it hangs? | 30s → transition to FAILED |
| **Observability** | What's logged? | State entry, exit, decision, result |

States without failure handling or timeouts are the most common design flaw.

### The canonical state set

Most agent systems use a small set of states. You don't need many; you need them well-defined.

```
┌─────────────┐
│   START     │
└──────┬──────┘
       ▼
┌─────────────┐   needs info   ┌─────────────┐
│  PLANNING   ├───────────────►│  RETRIEVING │
└──────┬──────┘                └──────┬──────┘
       │ decision ready               │ context loaded
       ▼                              ▼
┌─────────────┐                ┌─────────────┐
│  EXECUTING  │◄───────────────┤  PLANNING   │
└──────┬──────┘                └─────────────┘
       │ tool result
       ▼
┌─────────────┐   fail         ┌─────────────┐
│  VERIFYING  ├───────────────►│   RETRY     │
└──────┬──────┘                └──────┬──────┘
       │ pass                         │ attempts left
       ▼                              ▼
┌─────────────┐                ┌─────────────┐
│  APPROVAL   │                │  EXECUTING  │
└──────┬──────┘                └─────────────┘
       │ approved / rejected
       ▼
┌─────────────┐   done         ┌─────────────┐
│  COMMIT     ├───────────────►│    DONE     │
└─────────────┘                └─────────────┘
                                     ▲
                                     │ cap reached
                                ┌────┴────┐
                                │ FAILED  │
                                └─────────┘
```

**Each state has a single responsibility**:

| State | Responsibility | Transition out |
|-------|---------------|---------------|
| `PLANNING` | Decide next action or terminal | → `EXECUTING`, `RETRIEVING`, `DONE` |
| `RETRIEVING` | Fetch context for the decision | → `PLANNING` |
| `EXECUTING` | Run tool with validated args | → `VERIFYING` |
| `VERIFYING` | Deterministic checks | → `APPROVAL`, `RETRY`, `COMMIT`, `FAILED` |
| `APPROVAL` | Human-in-the-loop gate | → `COMMIT`, `RETRY`, `FAILED` |
| `RETRY` | Increment retry counter, re-plan | → `EXECUTING`, `FAILED` (cap) |
| `COMMIT` | Persist side effect, record | → `DONE` |
| `DONE` | Terminal success | — |
| `FAILED` | Terminal failure | — |

**Interview point**: name the states and their responsibilities. It signals you've designed agents, not just used them.

### Why explicit states beat emergent behavior

Emergent behavior — "the model figures out the flow" — looks elegant until it fails. Comparison:

| Concern | Emergent | Explicit states |
|---------|----------|-----------------|
| **Testability** | End-to-end only | Per-state unit tests |
| **Observability** | Opaque | Log transition events |
| **Debuggability** | "It failed somewhere" | "It's stuck in EXECUTING" |
| **Safety** | Hoped-for | Enforced by transitions |
| **Recoverability** | Restart | Resume from checkpoint |
| **Cost control** | Post-hoc | Per-state caps |
| **Policy** | Prompted | Enforced at transitions |
| **Human-in-the-loop** | Ad hoc | Designed injection points |

**Interview framing**: explicit states trade some flexibility for the properties that make production systems work. The flexibility loss is smaller than most people fear, because the LLM still drives decisions *within* each state.

### Failure handling per state

Every state must answer: what happens if this fails? Three patterns:

**1. Local retry**

Retry the same step with backoff. Use for transient failures (rate limits, network).

```
EXECUTING → (fail) → RETRY (n < max) → EXECUTING
```

**2. State escalation**

Move to a different state that can handle the failure. Use for semantic failures (tool returned wrong result, verification failed).

```
VERIFYING → (fail) → PLANNING (re-plan with failure context)
```

**3. Terminal failure**

Give up, record, alert. Use when retries and escalation are exhausted.

```
RETRY → (n >= max) → FAILED
```

**Interview point**: name the failure mode, the pattern, and the counter. "Tool call fails → local retry with exponential backoff, max 3; verification fails → re-plan with failure context, max 2 re-plans; both exhausted → FAILED with alert."

### Timeouts and caps

Every state must have both.

| Guardrail | Where | Purpose |
|-----------|-------|---------|
| **State timeout** | Per state | Prevent a state from hanging |
| **Global timeout** | Whole run | Prevent orphaned sessions |
| **Iteration cap** | Loop | Prevent infinite loops |
| **Retry cap** | Per step | Bound retries |
| **Token cap** | Per run | Bound context growth |
| **Cost cap** | Per run | Bound spend |
| **Tool call cap** | Per run | Bound side effects |

**Interview framing**: every state needs a timeout. Every loop needs a cap. No exceptions.

### Checkpointing per state

Checkpoint = persist state at every transition so you can resume.

**What to persist**:
- Current state name
- Step number and iteration count
- Accumulated context (or a pointer to it)
- Last decision and result
- Counters (tokens, cost, retries)
- Flags (approval pending, verification failed)

**When to persist**: on every state transition. Not just at the end.

**Where to persist**:
- **Redis** — fast, resumable, TTL for cleanup
- **Postgres** — durable, queryable, transactional
- **Kafka event log** — full audit and replay
- **Hybrid** — cache + durable log

**Interview point**: checkpointing is the agent equivalent of a transaction log. Every state transition writes a durable record. Crash at step 28 of 30 → resume at step 28.

### Human-in-the-loop as a state

Human approval is not a fallback. It's a designed state with its own concerns.

| Concern | Answer |
|---------|--------|
| **When** | When `decision.requiresApproval()` |
| **Who** | Role-based: manager, domain expert, security |
| **How long** | Timeout with default action (reject or proceed) |
| **What context** | The decision, the reasoning, the impact |
| **What options** | Approve, reject, modify, escalate |
| **Audit** | Who approved, when, on what basis |

**Common design flaw**: approval blocks the run indefinitely with no timeout. Production needs a default action after timeout — typically reject, sometimes proceed with logging.

### Observability per state

Every transition should produce a structured event:

```json
{
  "run_id": "abc-123",
  "step": 14,
  "from_state": "EXECUTING",
  "to_state": "VERIFYING",
  "decision": { "tool": "update_order", "args": { "id": "ORD-9" } },
  "result_summary": "order updated",
  "duration_ms": 342,
  "tokens": { "input": 1820, "output": 96 },
  "cost_usd": 0.0043,
  "timestamp": "2026-01-15T10:23:11Z"
}
```

**Why this matters**:
- Debug: "which state is this run stuck in?"
- Metrics: state dwell time, transition frequency, failure rate per state
- Cost: per-state cost attribution
- Audit: reconstructable chain for compliance
- SLO: latency per state, alerts on outlier dwell times

**Interview framing**: if you can't see the state transitions, you can't debug the agent. Observability is not optional.

### Flow engineering in practice

The design process:

1. **List the steps** the agent must accomplish (goal decomposition)
2. **Group steps into states** — each state should have one clear responsibility
3. **Define transitions** — where can each state go, under what conditions
4. **Add failure handling** — for each state, what if it fails?
5. **Add timeouts and caps** — every state, every loop
6. **Define checkpoints** — what persists on each transition
7. **Design observability** — what's logged per transition
8. **Write per-state tests** — mock inputs, assert transitions

**Interview point**: flow engineering is a design activity, not a coding activity. You draw the state machine first, then implement.

### Common flow engineering anti-patterns

| Anti-pattern | Symptom | Fix |
|--------------|---------|-----|
| **God state** | One `AGENT` state does everything | Split by responsibility |
| **Hidden transitions** | Transitions decided in prompts | Move to harness |
| **No failure path** | Any failure = crash | Per-state failure handling |
| **No timeout** | Runs hang indefinitely | Per-state and global timeouts |
| **State in prompt only** | No resumability | Checkpoint to store |
| **Implicit retry** | Retry logic in prompt | Counter-based retry in harness |
| **Approval as an afterthought** | Deadlocks | Design as a state with timeout |
| **No observability** | Can't debug | Transition log per state |
| **Unbounded loops** | Cost spirals | Iteration, token, cost caps |
| **State sprawl** | Dozens of states, unclear | Consolidate; one responsibility per state |

### The relationship to harness engineering

Flow engineering is a **subset of harness engineering**. The harness is everything around the model; the flow is *control* — which state, which transition, when to stop.

| Concern | Harness engineering | Flow engineering |
|---------|--------------------|-----------------|
| Scope | Everything around the model | Control flow only |
| Includes | Tools, state, guardrails, observability | States, transitions, failure handling |
| Focus | System composition | Control logic |

**Interview framing**: flow engineering is the control layer of the harness. It's where you decide *how* the agent moves, not *what* it can do.

### Why backend architects have an advantage

Flow engineering is where your 12 years of backend experience compounds most directly:

| Backend concept | Agent equivalent |
|-----------------|-----------------|
| State machine / workflow | Agent flow |
| Saga pattern | Multi-step agent with compensation |
| Idempotency keys | Safe tool retries |
| Transaction log | Checkpoints |
| Circuit breaker | LLM/tool call protection |
| Dead letter queue | Failed agent runs |
| Saga orchestration vs. choreography | Graph vs. loop orchestration |
| Event sourcing | Agent state as event stream |
| Policy as code | Verification gates |
| SLOs and metrics | Per-state observability |

**Interview framing**: "flow engineering is a state machine with a probabilistic action inside each state — which is the same problem as a saga with a non-deterministic step." That framing lands with backend interviewers.

## 📐 Diagram

```d2
direction: down

start: START
planning: PLANNING\n(LLM decides)
retrieving: RETRIEVING\n(fetch context)
executing: EXECUTING\n(run tool)
verifying: VERIFYING\n(deterministic gates)
approval: APPROVAL\n(human gate)
retry: RETRY\n(counter, backoff)
commit: COMMIT\n(persist effect)
done: DONE\n(terminal)
failed: FAILED\n(terminal)

start -> planning
planning -> retrieving: needs info
retrieving -> planning: context loaded
planning -> executing: decision ready
planning -> done: terminal
executing -> verifying: result
verifying -> approval: requires approval
verifying -> commit: verified
verifying -> retry: failed
verifying -> failed: retries exhausted
approval -> commit: approved
approval -> retry: rejected
approval -> failed: timeout
retry -> executing: attempts left
retry -> failed: cap reached
commit -> done
```

## 🎯 Interview Answer

**If asked: "What is flow engineering?"**

**Say:** Flow engineering is designing an agent's control flow as an explicit state machine instead of letting the model decide everything. The core principle is that the LLM decides *within* states, not *state transitions*. The model picks which tool to call and with what arguments; the harness decides which state to move to — verify, approve, retry, or fail. It gives you deterministic control flow with probabilistic decisions inside, which is testable per state, observable across transitions, and recoverable via checkpoints.

**If asked: "Why not just let the LLM decide the flow?"**

**Say:** Because emergent control flow is untestable, unobservable, and unrecoverable. You can only test it end-to-end, you can't tell where it got stuck, and a crash loses everything. Explicit states give you per-state tests, transition logs, and checkpoint-based recovery. The flexibility loss is smaller than most people fear, because the LLM still drives decisions within each state.

**If asked: "What states does a typical agent have?"**

**Say:** A small set. PLANNING where the LLM decides the next action. RETRIEVING when it needs context. EXECUTING where it runs a tool. VERIFYING where deterministic checks run. APPROVAL for human gates. RETRY for bounded retries. COMMIT to persist the side effect. DONE and FAILED as terminals. Each state has a single responsibility, and every state defines entry criteria, allowed actions, exit criteria, transitions, failure handling, and timeout.

**If asked: "How do you handle failures in an agent?"**

**Say:** Three patterns, matched to failure type. Transient failures like rate limits get local retry with exponential backoff, capped at three attempts. Semantic failures like verification failures get state escalation — move back to PLANNING with failure context, capped at two re-plans. When both are exhausted, transition to FAILED, record the run, and alert. Every state needs a timeout; every loop needs a cap. No exceptions.

**If asked: "How does flow engineering relate to harness engineering?"**

**Say:** Flow engineering is the control layer of the harness. The harness is everything around the model — tools, state, guardrails, observability. The flow is specifically the control logic: which state, which transition, when to stop. It's where you decide *how* the agent moves, not *what* it can do.

**If asked: "How do you make an agent debuggable?"**

**Say:** Emit a structured event on every state transition — run ID, step, from-state, to-state, decision, result summary, duration, tokens, cost, timestamp. That gives you debug ("which state is this stuck in?"), metrics (state dwell time, failure rate per state), cost attribution per state, and a reconstructable audit chain. If you can't see the state transitions, you can't debug the agent.

**If asked: "What's a common flow engineering mistake?"**

**Say:** The god state — one big AGENT state that does everything. It defeats the purpose: no per-state tests, no per-state failure handling, no transition observability. The fix is splitting by responsibility. Other common mistakes are hidden transitions decided in prompts, no failure paths, no timeouts, state living only in the prompt, and approval designed as an afterthought without a timeout.

## 🪤 Interview Traps

- **"Flow engineering is prompt engineering."** No — flow engineering is control logic. Prompts live *inside* states.
- **"Let the LLM decide transitions."** That's the failure mode. The harness decides transitions.
- **"A state machine is overkill."** It's the reason agents survive production. Chains are simpler but less capable.
- **"Retries can be implicit."** No — retries need counters, backoff, and caps in the harness.
- **"Timeout is optional."** A state without a timeout is a hung run waiting to happen.
- **"Checkpointing is the same as logging."** No — checkpoints restore execution; logs record events.
- **"Human approval is a fallback."** It's a designed state with role, timeout, default action, and audit.
- **"More states = better."** No — one responsibility per state, and consolidate when states blur.
- **"Observability is post-launch."** It's a design concern. Transitions must emit structured events from day one.

## 🔑 Key Interview Tips

- Lead with **"the LLM decides within states, not state transitions."** It's the single best one-line principle.
- Name the **canonical states** — PLANNING, EXECUTING, VERIFYING, APPROVAL, RETRY, COMMIT, DONE, FAILED — and their responsibilities. It signals real design work.
- For each state, enumerate the **six properties**: entry criteria, allowed actions, exit criteria, transitions, failure handling, timeout.
- Say **"every state needs a timeout; every loop needs a cap."** It's an operational rule interviewers recognize.
- Bring up **checkpoint per transition**. It's the agent equivalent of a transaction log.
- Describe **observability as structured transition events**. It shows you design for debuggability, not just correctness.
- Use the **backend mapping** — saga, idempotency, circuit breaker, dead letter, event sourcing. It shows your experience transfers.
- Say **"flow engineering is a design activity, not a coding activity."** You draw the state machine before you write the code.
- Mention **human-in-the-loop as a state with a timeout and default action.** Most candidates forget the timeout.

## ⚠️ Common Pitfalls

- **God state.** One state does everything. Split by responsibility.
- **Hidden transitions.** Transitions decided in prompts. Move them to the harness.
- **No failure path.** Any failure = crash. Design per-state failure handling.
- **No timeout.** Runs hang indefinitely. Add per-state and global timeouts.
- **State in prompt only.** No resumability. Checkpoint to a store.
- **Implicit retry.** Retry logic in prompt. Use counters in the harness.
- **Approval without timeout.** Deadlocks the run.
- **No transition observability.** Can't debug or attribute cost.
- **Unbounded loops.** Cost spirals. Add iteration, token, cost caps.
- **State sprawl.** Dozens of unclear states. Consolidate.
- **Skipping per-state tests.** Testing only end-to-end. Unit-test each state.
- **Checkpointing only at the end.** Crash mid-run loses everything. Checkpoint per transition.
- **No audit trail.** When asked "why did the agent do that?", no reconstructable chain.
- **No cost attribution per state.** Can't optimize what you can't see.
