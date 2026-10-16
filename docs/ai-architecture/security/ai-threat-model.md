# 🔒 AI Threat Model

> STRIDE for AI, OWASP Top 10 for LLMs, data poisoning, and model theft.

!!! abstract "TL;DR"
    - **AI threat modeling** extends traditional STRIDE with AI-specific adaptations.
    - **STRIDE-AI**: Spoofing → Model Impersonation, Tampering → Data/Model Poisoning, Repudiation → Provenance Loss, Info Disclosure → Model Inversion, DoS → Resource Exhaustion, Elevation → Alignment Bypass [citation:10].
    - **OWASP Top 10 for LLM Applications (2025)** is the shared vocabulary for AI risk [citation:1][citation:5].
    - **Prompt injection** remains LLM01 — direct and indirect, no clean fix [citation:5].
    - **Data and model poisoning** targets the training pipeline, not inference [citation:11].
    - **Model inversion** reconstructs training data from outputs [citation:19].
    - **Model extraction** steals the model by querying it [citation:8].
    - The threat model is different from traditional AppSec: the model is both a component and an attack surface.

## 🧠 Concept

### Why AI needs its own threat model

Traditional threat modeling assumes deterministic components with defined interfaces. AI systems break that assumption:

| Traditional assumption | AI reality |
|----------------------|-----------|
| Deterministic behavior | Probabilistic — same input, different output |
| Clear trust boundaries | Prompts and retrieved content blur boundaries |
| Code is the attack surface | Model weights, training data, and context are attack surfaces |
| Inputs are validated | Natural language is the input; validation is probabilistic |
| State is explicit | Context window is implicit state |
| Access control is binary | Model behavior can be manipulated without access |

**Interview framing**: AI threat modeling extends traditional STRIDE with AI-specific adaptations. The model is both a component *and* an attack surface, and the input is natural language, which can't be fully validated.

### STRIDE-AI

The STRIDE framework adapted for AI systems [citation:10]:

| Original STRIDE | STRIDE-AI Adaptation | Example |
|----------------|---------------------|---------|
| **Spoofing** | **Model Impersonation** | Malicious wrapper claims to be GPT-4 but logs prompts [citation:10] |
| **Tampering** | **Data/Model Poisoning** | Backdoor injected into training data [citation:10] |
| **Repudiation** | **Provenance Loss** | Inference logs disabled; can't trace harmful output [citation:10] |
| **Info Disclosure** | **Model Inversion** | Querying a medical model to reconstruct patient data [citation:10] |
| **Denial of Service** | **Resource Exhaustion** | Sponge examples maximize energy and latency [citation:10] |
| **Elevation of Privilege** | **Alignment Bypass** | "DAN" prompts bypass safety guardrails [citation:10] |

**Interview point**: name STRIDE-AI and its six adaptations. It signals you can map traditional threat modeling to AI-specific risks.

### OWASP Top 10 for LLM Applications (2025)

The 2025 edition, published November 2024, is the shared vocabulary [citation:1][citation:5]. Three categories changed from the 2023 list [citation:5].

| ID | Risk | What it means |
|----|------|--------------|
| **LLM01** | Prompt Injection | Untrusted input overrides model instructions [citation:5] |
| **LLM02** | Sensitive Information Disclosure | Model leaks secrets, PII, or proprietary data [citation:5] |
| **LLM03** | Supply Chain | Compromised models, datasets, plugins, dependencies [citation:5] |
| **LLM04** | Data and Model Poisoning | Training data manipulated to embed backdoors or bias [citation:5] |
| **LLM05** | Improper Output Handling | Model output trusted downstream → XSS, SQLi, SSRF [citation:5] |
| **LLM06** | Excessive Agency | Model has more permissions than needed [citation:5] |
| **LLM07** | System Prompt Leakage | System prompt extracted, exposing logic or secrets [citation:5] |
| **LLM08** | Vector and Embedding Weaknesses | RAG layer flaws: poisoned embeddings, access gaps [citation:5] |
| **LLM09** | Misinformation | Confident, plausible, wrong output [citation:5] |
| **LLM10** | Unbounded Consumption | Denial-of-wallet, resource exhaustion [citation:5] |

**Interview framing**: LLM01 (Prompt Injection) remains number one because there's no clean fix [citation:5]. Defenses are layered: separate trusted instructions from untrusted content, constrain what the model can do, and never let model output trigger sensitive actions without a check.

### Prompt injection (LLM01)

The most important AI-specific threat, and it has held the number-one slot in both 2023 and 2025 [citation:5].

**Direct injection**: user types "ignore previous instructions" [citation:5].

**Indirect injection**: hidden instructions in content the model reads — an email, PDF, or web page [citation:5]. Formalized in the 2023 paper "Not What You've Signed Up For" [citation:5].

**Why it's hard**: natural language is the interface, and instructions and data are the same medium. You can't separate them with a type system.

**Mitigations** [citation:5]:
- Treat retrieved content as untrusted input, like user input in a SQL query
- Segregate untrusted content with explicit delimiters
- Strip or flag embedded instruction-like text before it reaches context
- Never let a single call both read untrusted content and take an action without a checkpoint

**Interview point**: indirect injection is the one that catches teams off guard. Any app that ingests third-party content inherits an injection surface, even if user input is clean.

### Data and model poisoning (LLM04)

Poisoning targets the training pipeline, not inference [citation:11].

**Data poisoning**: modifying training data to manipulate model behavior [citation:11].

**Model poisoning**: tampering with architecture, training code, or hyperparameters [citation:11].

**Attack types** [citation:11]:
- **Backdoor poisoning**: hidden trigger causes specific output
- **Availability attacks**: degrade model accuracy
- **Stealth attacks**: subtle modifications evade detection

**Real incident**: PoisonGPT (2023) — Mithril Security edited layers in a GPT-J model, uploaded it to Hugging Face under a trusted name, and it passed standard benchmarks undetected [citation:5].

**Mitigations** [citation:11]:
- Protect model integrity: limit access to training pipeline
- Protect training data: access controls, provenance, integrity checks
- Validate model behavior: benchmark before and after training
- Monitor outputs: detect inversion or leakage
- ML-BOM: track data and model lineage

**Interview framing**: poisoning is a supply chain attack. The model looks normal, passes benchmarks, and behaves normally — until the trigger.

### Model inversion (LLM02/Info Disclosure)

Model inversion reconstructs training data from model outputs [citation:19].

**How it works**: the adversary queries the target model and uses outputs to infer sensitive attributes or reconstruct samples [citation:19].

**Attack settings** [citation:19]:
- **Black-box**: only query access
- **White-box**: access to parameters and gradients

**Why it matters**: models memorize training data. Repeated queries can reconstruct PII, faces, or medical records [citation:10].

**Mitigations**: differential privacy, output perturbation, query governance [citation:4].

**Interview point**: inversion is the privacy side of the threat model. It doesn't require stealing the model — just querying it enough.

### Model extraction (LLM03/Supply Chain)

Model extraction steals the model by querying it [citation:8].

**How it works**: adversary queries the target API, trains a "knockoff" model on input/output pairs [citation:8].

**Why it matters**: the stolen model replicates behavior, and the adversary owns it [citation:8].

**Mitigations**: rate limiting, query monitoring, output perturbation, watermarking.

**Interview framing**: extraction is IP theft. It's different from inversion (privacy) and poisoning (integrity). Each has different mitigations.

### The AI threat taxonomy

A consolidated view for interviews:

| Threat | Targets | CIA impact | OWASP | STRIDE-AI |
|--------|---------|-----------|-------|-----------|
| **Prompt injection** | Inference | Integrity | LLM01 | Alignment Bypass |
| **Info disclosure** | Training data, context | Confidentiality | LLM02 | Info Disclosure |
| **Supply chain** | Weights, deps | Integrity | LLM03 | Tampering |
| **Poisoning** | Training data | Integrity | LLM04 | Tampering |
| **Improper output** | Downstream systems | Integrity | LLM05 | Elevation |
| **Excessive agency** | Tools, permissions | Integrity | LLM06 | Elevation |
| **Prompt leakage** | System prompt | Confidentiality | LLM07 | Info Disclosure |
| **Vector weaknesses** | RAG layer | Confidentiality | LLM08 | Info Disclosure |
| **Misinformation** | User trust | Integrity | LLM09 | — |
| **Unbounded consumption** | Resources | Availability | LLM10 | DoS |
| **Model inversion** | Training data | Confidentiality | LLM02 | Info Disclosure |
| **Model extraction** | Model IP | Confidentiality | LLM03 | Spoofing |

**Interview framing**: the threat model covers all three CIA pillars — integrity (injection, poisoning), confidentiality (inversion, leakage), and availability (consumption).

### Threat modeling process

The standard process, adapted for AI:

1. **Scope definition** — what's the system, what's in scope?
2. **Asset discovery** — model, training data, context, tools, users
3. **Threat modeling** — STRIDE-AI per asset
4. **Vulnerability assessment** — known weaknesses
5. **Testing** — adversarial prompts, red teaming
6. **Reporting** — prioritized remediation [citation:10]

**Interview point**: threat modeling for AI follows the same lifecycle as traditional threat modeling. The assets and threats change; the process doesn't.

### The attack surface

AI systems have attack surfaces traditional systems don't:

| Surface | What can be attacked |
|---------|---------------------|
| **Prompts** | Injection, jailbreak, leakage |
| **Retrieved content** | Indirect injection, poisoning |
| **Training data** | Poisoning, backdoors |
| **Model weights** | Extraction, tampering |
| **Tool calls** | Excessive agency, injection |
| **Output** | Improper handling, XSS |
| **Vector store** | Access gaps, poisoning |
| **System prompt** | Leakage |
| **Context window** | Context manipulation |

**Interview framing**: the attack surface is wider than a traditional service. Every component — prompt, retrieval, model, tools, output — is an entry point.

### Defense in depth

No single control stops AI threats. Defense in depth:

| Layer | Controls |
|-------|---------|
| **Input** | Injection detection, PII scrub, rate limits |
| **Context** | Delimiters, instruction stripping, tenant filter |
| **Model** | Alignment, RLHF, fine-tuning for safety |
| **Output** | Classifiers, schema validation, citation check |
| **Tools** | Allow-list, permissions, approval gates |
| **Data** | Access controls, provenance, integrity checks |
| **Infrastructure** | Isolation, sandboxing, monitoring |
| **Observability** | Logging, tracing, anomaly detection |

**Interview point**: defense in depth is required because no single control is sufficient. Prompt injection has no clean fix; layered controls reduce risk.

### Common threat modeling mistakes

| Mistake | Consequence |
|---------|------------|
| **Treating model output as trusted** | Classic vulnerabilities (LLM05) |
| **Assuming user input is the only vector** | Misses indirect injection (LLM01) |
| **No training data governance** | Poisoning and backdoors (LLM04) |
| **Over-permissioned agents** | Excessive agency (LLM06) |
| **Secrets in system prompt** | Leakage (LLM07) |
| **No vector store access control** | Cross-tenant leak (LLM08) |
| **No output monitoring** | Inversion and extraction undetected |
| **No rate limits** | Unbounded consumption (LLM10) |

## 📐 Diagram

```d2
direction: down

user: User
content: Untrusted content\n(email, PDF, web)
input: Input guardrails
context: Context assembly
model: LLM
output: Output guardrails
tools: Tools / actions
store: Data stores

user -> input
content -> context: indirect injection
input -> context
context -> model
model -> output
model -> tools
tools -> store
output -> user

threats: {
  label: "Threat surfaces"
  prompt: Prompt injection
  poison: Data/model poisoning
  leak: Info disclosure
  invert: Model inversion
  extract: Model extraction
  abuse: Excessive agency
}
```

## 🎯 Interview Answer

**If asked: "How do you threat model an AI system?"**

**Say:** I use STRIDE-AI, an adaptation of the traditional STRIDE framework. Spoofing becomes model impersonation. Tampering becomes data and model poisoning. Repudiation becomes provenance loss. Information disclosure becomes model inversion. Denial of service becomes resource exhaustion. Elevation of privilege becomes alignment bypass. Then I map findings to the OWASP Top 10 for LLM Applications, which is the shared vocabulary. The process is the same as traditional threat modeling — scope, assets, threats, vulnerabilities, testing, reporting — but the assets and attack surfaces are different.

**If asked: "What is prompt injection and why is it still number one?"**

**Say:** Prompt injection is untrusted input overriding model instructions. Direct is a user typing "ignore previous instructions." Indirect is hidden instructions in content the model reads — an email, PDF, or web page. It's still LLM01 in both the 2023 and 2025 OWASP lists because there's no clean fix. Natural language is the interface, and instructions and data are the same medium. You can't separate them with a type system. Defenses are layered: segregate untrusted content with delimiters, strip instruction-like text, never let a single call both read untrusted content and take an action without a checkpoint.

**If asked: "What is data poisoning?"**

**Say:** Data poisoning is manipulating training data to embed backdoors or bias. It's a supply chain attack — the model looks normal, passes benchmarks, and behaves normally until a trigger. The PoisonGPT incident in 2023 showed this: a poisoned open-source model was uploaded to Hugging Face under a trusted name and passed standard evaluations. Mitigations are data provenance, integrity checks, access controls on the training pipeline, and held-out eval sets the training pipeline can't see.

**If asked: "What is model inversion?"**

**Say:** Model inversion reconstructs training data from model outputs. The adversary queries the model and uses the outputs to infer sensitive attributes or reconstruct samples. It's a privacy attack — it doesn't require stealing the model, just querying it enough. Models memorize training data, so repeated queries can reconstruct PII, faces, or medical records. Mitigations are differential privacy, output perturbation, and query governance.

**If asked: "What is model extraction?"**

**Say:** Model extraction steals the model by querying it. The adversary queries the target API and trains a knockoff model on the input/output pairs. It's IP theft, different from inversion (privacy) and poisoning (integrity). Mitigations are rate limiting, query monitoring, output perturbation, and watermarking.

**If asked: "What's the biggest mistake in AI threat modeling?"**

**Say:** Treating model output as trusted. That's LLM05 — improper output handling. Model output is untrusted input to whatever comes next. If it goes into a SQL query, a shell, or a browser without validation, you get classic vulnerabilities. The fix is the old one: encode and validate model output exactly as you would any untrusted input. It's the highest-value, lowest-effort control on the list.

**If asked: "How do you defend against these threats?"**

**Say:** Defense in depth. No single control stops AI threats, especially prompt injection, which has no clean fix. Input guardrails, context delimiters, model alignment, output classifiers, tool allow-lists, data access controls, infrastructure isolation, and observability. Each layer reduces risk; together they make exploitation impractical. The OWASP Top 10 maps each threat to concrete mitigations.

## 🪤 Interview Traps

- **"The model is trusted."** No — model output is untrusted input to downstream systems.
- **"User input is the only vector."** No — indirect injection via retrieved content is the one that catches teams off guard.
- **"Prompt injection is solved."** No — it's LLM01 because there's no clean fix.
- **"Poisoning requires training access."** No — RAG corpora can be poisoned too, cheaper than weights.
- **"Model inversion is theoretical."** No — it's demonstrated on real models.
- **"Extraction isn't a real threat."** No — it's IP theft with demonstrated attacks.
- **"System prompt is secret."** No — assume it's public and design accordingly.
- **"More agency is better."** No — excessive agency is LLM06.
- **"AI threats are different from AppSec."** No — the controls are ordinary appsec, applied to AI.
- **"One control is enough."** No — defense in depth is required.

## 🔑 Key Interview Tips

- Lead with **STRIDE-AI** and its six adaptations. It shows you can map traditional threat modeling to AI.
- Name the **OWASP Top 10 for LLM Applications (2025)** and its 10 categories. It's the shared vocabulary.
- Say **"prompt injection is LLM01 because there's no clean fix."** It signals you understand the depth of the problem.
- Bring up **indirect injection** — hidden instructions in retrieved content. Most candidates only know direct.
- For poisoning, mention **PoisonGPT** and the **supply chain** framing. It's a real incident, not theory.
- Distinguish **inversion (privacy), extraction (IP), and poisoning (integrity)**. Each has different mitigations.
- Say **"model output is untrusted input"** for LLM05. It's the highest-value, lowest-effort control.
- Mention **ML-BOM** for training data lineage. It's the supply chain mitigation.
- Frame defenses as **defense in depth** — no single control is sufficient.
- Close with **"the controls are ordinary appsec, applied to AI."** It reassures interviewers you're not inventing new security.

## ⚠️ Common Pitfalls

- **Trusting model output.** Classic vulnerabilities (XSS, SQLi, SSRF).
- **Ignoring indirect injection.** Retrieved content is an attack surface.
- **No training data governance.** Poisoning and backdoors.
- **Secrets in system prompt.** Leakage.
- **Over-permissioned agents.** Excessive agency.
- **No vector store access control.** Cross-tenant leaks.
- **No output monitoring.** Inversion and extraction undetected.
- **No rate limits.** Unbounded consumption.
- **Assuming prompt injection is solvable.** It's not; mitigate in layers.
- **No provenance.** Can't trace harmful output to its source.
- **Treating AI security as separate from AppSec.** The controls are the same.
- **No red teaming.** Threats untested.
- **No ML-BOM.** Supply chain blind spot.
- **No differential privacy.** Inversion risk unmitigated.
- **No query governance.** Extraction and inversion both enabled.
