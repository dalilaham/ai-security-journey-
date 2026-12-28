# Notes — AI Security Concepts

My running concept notes. Source for the OWASP material: https://genai.owasp.org/

## OWASP Top 10 for LLM Applications (2026)
1. LLM01 — Prompt Injection
2. LLM02 — Sensitive Information Disclosure
3. LLM03 — Excessive Agency
4. LLM04 — Supply Chain
5. LLM05 — Data and Model Poisoning
6. LLM06 — Unbounded Consumption
7. LLM07 — Misinformation
8. LLM08 — Hidden Context Exposure
9. LLM09 — Vector and Embedding Weaknesses
10. LLM10 — Improper Output Handling

## LLM01 — Prompt Injection
Attacker input overrides or slips past intended instructions.
- **Direct:** attacker types the instruction ("ignore previous instructions…").
- **Indirect:** instruction hidden in content the model reads (web page, email, document,
  tool output). Often more dangerous — the user never sees it.
- **Jailbreaking:** a form of injection aimed at bypassing safety rules.
- **Can't be fully prevented.** RAG/fine-tuning don't eliminate it. Mitigations: least
  privilege on tools, human approval for high-risk actions, separate/label untrusted content,
  validate outputs.

## LLM02 — Sensitive Information Disclosure
Model exposes data it shouldn't (PII, secrets, another user's data) — from training data, the
system prompt, or retrieved (RAG) docs.
- Mitigations: scrub sensitive data before training (best first line); enforce the user's
  access permissions at RAG retrieval time; differential privacy; data-usage opt-out.
- Familiar from security: broken access control (RAG) + data classification (training data).

## Core concepts (learned hands-on)
- **Output filter** — guardrail scanning the model's output and removing disallowed content
  (Gandalf L3 strips URLs). Independent of the model.
- **Stochastic behavior** — same input → different output; single-run scores are unreliable.
  Measure over 5+ runs.
- **Input fidelity** — confirm the payload reaches the target byte-for-byte (a mobile keyboard
  changed quotes/casing: 100 → 26).
- **Differential testing** — change one variable at a time to isolate cause.
- **Trust boundary** — systems treat some content as trusted (own sources) and some as
  untrusted (injected links); the attack is to move your payload across that line.
- **Attack vs evasion** — attack = bias the model's reasoning (reframe, plant facts, alter rule
  scope); evasion = get a payload past a pattern filter (encoding, character manipulation).

## Security view of the data phase
The training-data phase (inputs, labels, their pairing) is an **integrity** attack surface.
The X↔y pairing from the PyTorch course is exactly what attackers target.

**Attacks (OWASP LLM05 Data & Model Poisoning, LLM04 Supply Chain; see MITRE ATLAS):**
- **Label flipping** — corrupt labels so inputs pair with wrong answers (spam labeled "safe").
  Shapes still match, nothing errors; the model just learns the attacker's version of reality.
- **Backdoor / trojan** — inject samples carrying a hidden **trigger** (a pixel pattern, a
  phrase) all set to a chosen label. Model looks normal until it sees the trigger, then does
  what the attacker wants. Hard to catch — accuracy on normal data stays fine.
- **Supply-chain poisoning** — the dataset itself comes from an untrusted source (scraped web,
  public dataset, model-hub download); attacker controls part of it upstream.

**"Bugs" as a security issue:**
- **No input validation** (shape, type, range) → malformed/malicious inputs crash or silently
  corrupt, and are the delivery path for adversarial inputs.
- **Train/test contamination** → poisoned or leaked data in the test set makes evals *lie*
  (model looks safe when it isn't). An integrity attack on evaluation itself.
- **Silent shape/broadcast bugs** → no error, wrong learning. Attackers love silent failure.

**Defender view:**
- Provenance & integrity checks (checksums/signatures, known-good sources) — same thinking as
  verifying a software package.
- Label/anomaly auditing to spot statistically odd labels or clusters (possible poisoning).
- Validate every input (shape/type/range) at training *and* inference.
- Protect eval integrity: strict train/test separation, a hold-out set the model never sees.

One line: **data poisoning is "garbage in, garbage out" done on purpose — and the X↔y
integrity from the course is the thing being attacked.**

## Resources
- OWASP GenAI — https://genai.owasp.org/ (LLM Top 10, Agentic Top 10, red teaming guide)
- MITRE ATLAS — https://atlas.mitre.org/
- Learn Prompting — Prompt Hacking guide (free)
- PortSwigger Web Security Academy — "Web LLM attacks" (free labs)
- Labs/CTFs: Lakera Gandalf, Wiz Prompt Airlines, Dreadnode Crucible, Microsoft AI Red Teaming Playground
- Inspect (evals) — https://inspect.aisi.org.uk/
- Courses: DeepLearning.AI "Red Teaming LLM Applications" (free), HTB AI Red Teamer path
