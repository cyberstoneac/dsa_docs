# 🔧 Tool Calling & MCP

> Function calling, tool schemas, Model Context Protocol, and blast-radius control.

!!! abstract "TL;DR"
    - **Tool calling** lets the model request actions: read a database, send an email, call an API.
    - Tools are declared with **name, description, and JSON schema** — the schema is a contract.
    - The model **never executes** tools. It returns a structured request; the harness executes.
    - **MCP (Model Context Protocol)** standardizes how models connect to tools, resources, and prompts.
    - **Blast radius** is the central design concern: what can a tool do, and what happens if it's misused?
    - **Read-only by default, side-effecting by approval, destructive by explicit grant.** Three tiers.

## 🧠 Concept

### What tool calling is

**Tool calling** (also called **function calling**) is a mechanism where the model can request that the harness execute a function and return the result.

The flow:

```
1. Harness declares tools   →  [search_docs, send_email, query_db, ...]
2. User sends a request     →  "Email Alice the latest order status"
3. Model returns a tool call →  { tool: "send_email", args: { to: "alice@...", body: "..." } }
4. Harness executes          →  SMTP call
5. Harness returns result    →  { status: "sent", message_id: "..." }
6. Model continues           →  "Done — email sent to Alice."
```

**The critical point**: the model never executes anything. It emits a **structured request**. The harness decides whether to run it, how, and with what safeguards. This separation is what makes tools safe.

**Interview framing**: tool calling is an intent protocol, not an execution mechanism. The model proposes; the harness disposes.

### Tool schemas: the contract

Every tool is declared with:

| Field | Purpose | Example |
|-------|---------|---------|
| **Name** | Identifier the model uses | `send_email` |
| **Description** | When to use it, when not to | "Send an email. Use only after user confirmation." |
| **Parameters** | JSON schema for arguments | `{ to: string, subject: string, body: string }` |
| **Required** | Which args are mandatory | `["to", "body"]` |
| **Returns** | What the tool returns | Structured result, not free text |

**Why descriptions matter more than names**: the model picks tools based on descriptions. A vague description → wrong tool called → cascading failure. Precise descriptions with examples ("use for X, not for Y") reduce misuse dramatically.

**Interview point**: tool schemas are API contracts with a probabilistic consumer. They need to be more precise than a typical internal API doc, because the caller might be creative.

### Schema design rules

Well-designed tool schemas share these properties:

| Rule | Why |
|------|-----|
| **One purpose per tool** | Multi-purpose tools confuse the model |
| **Small, typed parameters** | Enums over free strings; structured over prose |
| **Explicit required fields** | Ambiguity produces invalid calls |
| **Validation-friendly types** | `email` as a validated string; `id` as a pattern |
| **Examples in description** | "Use for refunds, not for general inquiries" |
| **Negative guidance** | "Do NOT use this tool for X" |
| **Idempotent when possible** | Safe retries |
| **Return structured data** | Not free text; parseable by the model and the harness |

**Anti-patterns**:
- `do_stuff(action: string, data: object)` — vague, untyped
- Description that restates the name — no guidance for the model
- Free-text parameters for structured data — the model invents formats
- Tools that overlap in purpose — the model picks arbitrarily

### The execution boundary

The harness is the execution layer. It does more than "run the function":

| Step | What happens |
|------|--------------|
| **Validate** | Schema check; reject malformed args |
| **Authorize** | Is this agent allowed to call this tool? On whose behalf? |
| **Rate limit** | Per-tool and per-run limits |
| **Check policy** | Tenant isolation, access control, allow-list |
| **Execute** | Call the actual function, with timeout |
| **Handle failure** | Retry, circuit break, escalate |
| **Record** | Audit log: who, what, when, args, result |
| **Return** | Structured result to the model |

**Interview framing**: the harness is the security boundary. The model doesn't get to skip the queue; every tool call goes through the harness's checks.

### The three tiers of tool risk

Every tool falls into one of three risk tiers. Design the harness around the tier, not per-tool ad hoc.

| Tier | Examples | Execution model |
|------|----------|-----------------|
| **Read-only** | Search, get, list, read | Execute freely, rate-limited |
| **Side-effecting** | Create, update, send, notify | Verify then execute, or require approval |
| **Destructive** | Delete, cancel, revoke, transfer funds | Explicit approval, often multi-party |

**Default policy**:
- **Read-only**: always allowed within rate limits
- **Side-effecting**: allowed after verification; approval for high-impact cases
- **Destructive**: always requires approval; never auto-executed

**Interview point**: name the tiers. "Read-only by default, side-effecting by approval, destructive by explicit grant." It's a clean, memorable policy and interviewers recognize it.

### Blast radius

**Blast radius** = the set of things that can go wrong if a tool is misused. Designing for minimal blast radius is the core of safe tool architecture.

Questions to ask about every tool:

- **What can this tool affect?** One row, one record, whole table, whole system?
- **Who can it affect?** Only the requesting tenant, or all tenants?
- **Can it be reversed?** Soft delete vs. hard delete; refund vs. charge.
- **What's the worst-case outcome?** Data loss, data leak, financial loss, reputational?
- **Is the impact immediate or delayed?** Email sends instantly; a scheduled task can be cancelled.

**Reducing blast radius**:

| Pattern | Effect |
|---------|--------|
| **Scope by tenant** | One tenant's action can't affect another |
| **Scope by resource** | Tool acts on a single ID, not a table |
| **Dry-run mode** | Simulate effect without committing |
| **Soft delete** | Reversible; restore if needed |
| **Idempotency keys** | Retries don't duplicate effects |
| **Rate limits** | Bounded damage per unit time |
| **Allow-list** | Only specific tools available to specific agents |
| **Approval gates** | High-impact actions require human sign-off |

**Interview framing**: "I minimize blast radius by scoping tools to the smallest possible resource, defaulting to read-only, requiring approval for destructive actions, and using idempotency keys so retries don't amplify mistakes."

### Tool permissions and identity

Two distinct questions:

1. **Which agent can call which tools?** (capability)
2. **On whose behalf is the agent acting?** (identity)

**Capability** is an allow-list per agent or agent role:

| Agent role | Allowed tools |
|-----------|--------------|
| `support_agent` | Read customer, read order, send email |
| `billing_agent` | Read invoice, issue refund (approval required) |
| `ops_agent` | Read logs, restart service (approval required) |

**Identity** is trickier. When an agent calls a tool that acts on user data:

- **On behalf of the user** — the tool call carries the user's identity and permissions. Preferred.
- **On behalf of the agent** — the agent has its own service account. Dangerous without additional authorization.
- **Delegated** — the agent presents a token scoped to the user and to specific actions.

**Interview point**: tool calls must carry identity. "Send email as whom?" matters for audit, compliance, and correctness. Prefer user-delegated tokens over agent service accounts.

### Idempotency

Retries are inevitable. Idempotency keys make retries safe.

**Without idempotency**: retry sends the same email twice.
**With idempotency**: retry sends it once; the second attempt returns the original result.

**Where to use it**:
- Any side-effecting tool call
- Any payment or financial operation
- Any notification (email, SMS, push)
- Any state-changing API call

**How it works**: the harness passes an idempotency key (typically a hash of run ID + step + tool + args). The downstream system uses the key to deduplicate.

**Interview framing**: idempotency keys are the safety net for retries. Without them, any retry doubles the effect.

### MCP: the Model Context Protocol

**MCP (Model Context Protocol)** is an open standard for how models connect to external capabilities. It's often described as "USB-C for AI tools" — a universal interface.

**MCP has three primitives**:

| Primitive | Purpose | Example |
|-----------|---------|---------|
| **Tools** | Callable actions | `send_email`, `query_db`, `search` |
| **Resources** | Readable data | Files, database schemas, docs |
| **Prompts** | Reusable templates | Slash commands, structured prompts |

**Architecture**:

```
┌────────────┐    MCP    ┌────────────┐
│ MCP Client │◄─────────►│ MCP Server │
│ (in app)   │           │ (tools,    │
│            │           │  resources,│
│            │           │  prompts)  │
└────────────┘           └────────────┘
```

- **MCP client** — runs in your application; exposes tools to the model
- **MCP server** — exposes a capability (filesystem, database, GitHub, Slack)
- **Transport** — stdio (local) or HTTP/SSE (remote)

**Why MCP matters**:
- **Standardization** — one protocol for all tools, regardless of vendor
- **Reusability** — an MCP server for GitHub works with any MCP-compatible client
- **Separation of concerns** — tool providers build servers; applications build clients
- **Ecosystem** — grows as more vendors expose MCP servers

**Interview framing**: MCP is the standardization layer for tool calling. Tools describe capabilities; clients connect them; the model sees a uniform interface.

### MCP in practice

An MCP server exposes:

- **Tool definitions** — JSON schemas, same as function calling
- **Resource URIs** — `file://`, `db://`, `github://`
- **Prompt templates** — parameterized, reusable

An MCP client:

- **Discovers** servers (config-driven)
- **Lists** tools, resources, prompts
- **Injects** tool definitions into the model's context
- **Routes** tool calls back to the correct server
- **Handles** transport, auth, retries

**Design considerations**:
- **Trust**: an MCP server can expose dangerous capabilities. Allow-list servers per agent.
- **Auth**: remote MCP servers need authentication; stdio servers run in the host process.
- **Isolation**: run untrusted servers in sandboxes or containers.
- **Versioning**: server tool schemas can change; client should tolerate and validate.

**Interview point**: MCP standardizes the *shape* of tool calling. It does not standardize *policy*. The harness still decides what's allowed, when approval is required, and how to audit.

### Common tool-calling failure modes

| Failure | Root cause | Fix |
|---------|-----------|-----|
| **Wrong tool called** | Vague descriptions | Precise descriptions with examples and negative guidance |
| **Invalid arguments** | Ambiguous schema | Typed schemas; enums; validation |
| **Overlapping tools** | Duplicated purpose | Consolidate; one purpose per tool |
| **Missing tool** | Capability not exposed | Add tool; update descriptions |
| **Tool call loops** | Model retries same call | Idempotency; progress check |
| **Runaway side effects** | No rate limit or cap | Per-tool and per-run caps |
| **Tenant leak** | Tool doesn't scope by tenant | Scope every tool by tenant |
| **Duplicate actions** | No idempotency | Idempotency keys |
| **Unauthorized action** | No allow-list | Allow-list per agent |
| **Blind execution** | No verification before side effect | Verify, then execute |
| **No audit** | Tool calls not logged | Structured audit log per call |
| **Injection via tool result** | External data treated as instruction | Sanitize; treat tool output as data, not instruction |

**Interview point**: most tool-calling failures are schema or policy failures, not model failures. Better descriptions and tighter policy fix most of them.

### Tool calling vs. agents

Tool calling is the *capability*. Agents are the *orchestration*.

| Aspect | Tool calling | Agents |
|--------|-------------|--------|
| Scope | One call | Multi-step loop |
| Control | Harness executes one call | Harness orchestrates states and calls |
| Failure handling | Per call | Per call + per state |
| Observability | Per call | Per call + per transition |

**Interview framing**: tool calling is one primitive inside an agent. The agent decides *when* to call tools; the harness decides *how* and *whether*.

### Designing for safe tool calling — checklist

Before exposing any tool to a model, answer:

1. **What tier?** Read-only, side-effecting, or destructive?
2. **What's the blast radius?** Scoped to one row, one tenant, or system-wide?
3. **Who is the identity?** Acting on behalf of whom?
4. **Is it idempotent?** Safe to retry?
5. **What's the rate limit?** Per minute, per run, per tenant?
6. **Is approval required?** Under what conditions?
7. **What's verified before execution?** Deterministic gates?
8. **What's logged?** Call, args, result, identity, timestamp?
9. **What's the failure path?** Retry, escalate, fail, alert?
10. **What's the timeout?** How long before it's considered stuck?

**Interview framing**: this checklist is the difference between a tool that's a feature and a tool that's an incident.

## 📐 Diagram

```d2
direction: down

model: Model\n(proposes)
harness: Harness\n(disposes)
tool_schema: Tool Schemas\n(name, description, schema)
tools: Tool Registry

validate: Validate schema
authorize: Authorize\n(allow-list, identity)
policy: Policy check\n(tenant, access, tier)
execute: Execute\n(timeout, idempotent)
audit: Audit log
result: Structured result

mcp_client: MCP Client
mcp_server: MCP Server\n(tools, resources, prompts)

model -> harness: tool call request
tool_schema -> harness: declares
harness -> validate -> authorize -> policy -> execute -> audit -> result
result -> model: observation

harness <-> mcp_client
mcp_client <-> mcp_server

tiers: {
  label: "Risk tiers"
  read: Read-only — free
  side: Side-effecting — verify
  destr: Destructive — approve
}
```

## 🎯 Interview Answer

**If asked: "What is tool calling?"**

**Say:** Tool calling is a mechanism where the model can request that the harness execute a function and return the result. The critical point is that the model never executes anything. It emits a structured request — tool name and arguments — and the harness validates, authorizes, and executes. It's an intent protocol, not an execution mechanism. The model proposes; the harness disposes.

**If asked: "How do you design a tool schema?"**

**Say:** Name, description, and JSON schema, with the description being the most important part. The model picks tools based on descriptions, so vague descriptions cause wrong-tool calls. Precise descriptions include when to use it, when not to, and examples. Schemas use typed parameters, enums over free strings, explicit required fields, and structured returns. One purpose per tool — multi-purpose tools confuse the model. Anti-patterns are vague names, descriptions that restate the name, free-text parameters for structured data, and overlapping tools.

**If asked: "How do you make tool calling safe?"**

**Say:** Three tiers of risk. Read-only tools execute freely within rate limits. Side-effecting tools verify before executing, with approval for high-impact cases. Destructive tools always require approval; never auto-executed. Add identity — the tool call carries the user's identity, preferably via delegated tokens, not an agent service account. Add idempotency keys so retries don't duplicate effects. Scope every tool by tenant. Add an allow-list per agent role. Log every call with args, result, identity, and timestamp. And always set a timeout.

**If asked: "What is blast radius?"**

**Say:** It's the set of things that can go wrong if a tool is misused. I minimize it by scoping tools to the smallest possible resource — one ID, not a table — scoping by tenant, defaulting to read-only, requiring approval for destructive actions, using idempotency keys so retries don't amplify mistakes, and adding rate limits and allow-lists. The question is: what's the worst-case outcome, and is the impact immediate or delayed?

**If asked: "What is MCP?"**

**Say:** The Model Context Protocol is an open standard for how models connect to external capabilities. It has three primitives: tools for callable actions, resources for readable data, and prompts for reusable templates. An MCP client runs in the application and exposes tools to the model; an MCP server exposes a capability like filesystem, database, or GitHub. It's often described as USB-C for AI tools — one protocol, any capability. What it standardizes is the *shape* of tool calling. Policy, approval, and audit are still the harness's job.

**If asked: "How do you handle identity in tool calls?"**

**Say:** The tool call must carry identity — "on whose behalf is this action happening?" Three models: on behalf of the user, where the call carries the user's identity and permissions, which I prefer; on behalf of the agent with a service account, which is dangerous without additional authorization; or delegated, where the agent presents a token scoped to the user and to specific actions. Prefer user-delegated tokens over agent service accounts. Identity matters for audit, compliance, and correctness.

**If asked: "Why is idempotency important for tool calling?"**

**Say:** Because retries are inevitable — rate limits, timeouts, transient failures. Without idempotency, a retried side-effecting call executes twice: two emails, two charges, two tickets. With an idempotency key — typically a hash of run ID, step, tool, and args — the downstream system deduplicates. The second attempt returns the original result. It's the safety net that makes retries safe.

**If asked: "What's the most common tool-calling failure?"**

**Say:** Wrong tool called, usually because the description was vague. The model picks tools based on descriptions, so precision matters more than in a typical internal API. Other common failures are invalid arguments from ambiguous schemas, overlapping tools with duplicated purpose, missing idempotency causing duplicates, no tenant scoping causing data leaks, and no audit trail. Most tool-calling failures are schema or policy failures, not model failures.

## 🪤 Interview Traps

- **"The model executes tools."** No — the model emits requests; the harness executes.
- **"Better models fix wrong-tool calls."** No — better descriptions fix wrong-tool calls.
- **"Tool calling is agentic."** No — it's the capability. Agents orchestrate multiple calls.
- **"MCP replaces the harness."** No — MCP standardizes shape. Policy is still the harness.
- **"All tools are equal."** No — three tiers: read-only, side-effecting, destructive.
- **"Idempotency is optional."** No — retries without idempotency duplicate effects.
- **"The agent acts as the user."** Only if you delegate identity. Otherwise it acts as itself.
- **"Blast radius is a security concern only."** It's also correctness: a tool that affects one row vs. the whole table changes the design.
- **"Tool results are trusted."** No — external data can contain injection. Treat tool output as data, not instruction.
- **"Rate limits are enough."** They bound damage per time; caps bound total damage.

## 🔑 Key Interview Tips

- Lead with **"the model proposes, the harness disposes"** when describing tool calling. It's precise and memorable.
- Say **"descriptions matter more than names"** for tool schemas. Most candidates focus on names and types; descriptions drive model behavior.
- Name the **three tiers** — read-only, side-effecting, destructive — and the default policy. It's a clean, interview-ready framework.
- Bring up **blast radius** early. It reframes tool design from "what does it do?" to "what happens if it's misused?"
- For identity, say **"prefer user-delegated tokens over agent service accounts."** It's the security-correct answer.
- Mention **idempotency keys** as the safety net for retries. One line, high signal.
- Describe **MCP** as "USB-C for AI tools" and list its three primitives — tools, resources, prompts.
- Say **"MCP standardizes the shape, not the policy."** It shows you understand the boundary.
- Use the **10-question checklist** when asked how to design a tool. It signals operational rigor.
- Mention **injection via tool results** — external data treated as instruction. It's a subtle but real risk.

## ⚠️ Common Pitfalls

- **Vague tool descriptions.** Model calls the wrong tool. Fix with precise descriptions and negative guidance.
- **Overlapping tools.** Model picks arbitrarily. Consolidate to one purpose per tool.
- **No allow-list.** Agent can call any tool, including destructive ones.
- **No identity on tool calls.** Can't audit or enforce per-user permissions.
- **No idempotency.** Retries duplicate effects.
- **No rate limits or caps.** Runaway side effects from loops.
- **No tenant scoping.** Cross-tenant data leaks.
- **No verification before side effects.** Bad decisions execute.
- **No timeout on tool execution.** Hung calls block the run.
- **No audit log.** Can't answer "what did the agent do?"
- **Trusting tool output blindly.** External data can carry injection. Sanitize; treat as data, not instruction.
- **No blast radius analysis.** A tool that affects one row and one that affects the whole table need different designs.
- **Treating all tools the same.** Risk tier should drive policy, not habit.
