# AI Security Career Roadmap

My path from cybersecurity engineer → AI / LLM security. Tailored to my background
(4 yrs security, MSc IT Security, ISO 27001 Lead Implementer + Auditor, SIEM/Elastic),
pivoting into AI security. Tick items off as I go.

> Positioning: I'm not entering from zero. AI security is a specialization *on top of*
> general security, and most LLM/ML risks are extensions of classic security problems.
> Experienced security engineers are exactly who the field is recruiting.

## Target roles (titles vary — read the description)
AI/LLM Security Engineer · AI Red Teamer · AI Trust & Safety · LLM Security Architect.
Adjacent lane that fits my SIEM background: AI-powered SOC / detection engineering.

---

## Phase 0 — Foundation (already have ✅)
- [x] Security fundamentals, threat modeling, audits (ISO 27001 LI + LA)
- [x] SIEM / monitoring (Elastic Stack), network security
- [x] Python basics, C

## Phase 1 — Python stack (near-term)
- [ ] **NumPy** — arrays, shapes, broadcasting, indexing
      - ⭐ Official docs: "NumPy: the absolute basics for beginners"
      - freeCodeCamp NumPy full course (YouTube); W3Schools NumPy (interactive)
- [ ] **pandas** — loading/filtering/grouping tabular data
      - ⭐ Kaggle "Pandas" micro-course (free, in-browser exercises)
      - Official "10 minutes to pandas"; freeCodeCamp "Data Analysis with Python"
- [ ] **requests + JSON / APIs** — call LLM endpoints, send payloads, parse responses
      → the unlock for building and testing real guardrails
      - ⭐ Real Python: "Python's requests library"
      - `requests` docs → Quickstart; Python `json` module docs
      - Practice on: JSONPlaceholder, httpbin.org; explore with Postman
      - Then: an LLM API quickstart (OpenAI or Anthropic docs)
- [ ] Core fluency as needed: classes/OOP, error handling, venv+pip, argparse
      (free: *Automate the Boring Stuff with Python*)
- [ ] Later: regex, pytest (→ evals), Pydantic (validation)

  Flow: NumPy basics → Kaggle Pandas → Real Python requests (practice on JSONPlaceholder)
  → LLM API quickstart. Stop at "I can send a request and parse the JSON back."

## Phase 2 — AI security core skills
- [x] OWASP LLM Top 10 (LLM01, LLM02 + core concepts)
- [ ] Finish OWASP LLM Top 10 (remaining items) + OWASP Agentic Top 10
- [ ] MITRE ATLAS (ATT&CK for AI)
- [x] Prompt injection — attack side (Gandalf, PortfolioIQ CTFs)
- [ ] Prompt injection — **defense side** (input/output guardrails, system-prompt design)
- [ ] Threat modeling for LLM apps (prompt injection, data exfiltration)
- [ ] Enough PyTorch to load/run/inspect models ✅ (done — not going deeper for now)
- [ ] MCP security (agent/tool security) — emerging, high demand

## Phase 3 — Tooling employers name
- [ ] **Garak** — LLM vulnerability scanner (red team)
- [ ] **PyRIT** (Microsoft) — red-teaming framework
- [ ] A guardrail framework: **Llama Guard**, NeMo Guardrails, or Guardrails AI
- [ ] Moderation APIs (e.g. OpenAI moderation) as safety classifiers
- [ ] Inspect (UK AISI) — writing evals (later)

## Phase 4 — Portfolio (the proof — most important)
- [ ] Ship **Muaid safety guardrails**: input + output filtering around an LLM API,
      prompt-injection defense, age-appropriate content controls (kids audience)
- [ ] **Red-team my own guardrails** and document what gets through + how I'd fix it
- [ ] Polish the **GitHub repo**: CTF writeups, notes, OWASP/MITRE mappings
- [ ] One strong **LinkedIn post** per finished piece (learning in public)
- [ ] Optional showpiece: a model-poisoning or backdoor demo

## Phase 5 — Credentials (signal)
- [ ] **AWS Security Specialty** (in progress — finish it; cloud+AI security is in demand)
- [ ] One AI-specific cert: **HTB AI Red Teamer path** (SAIF-aligned) *or*
      **Microsoft SC-500** (Cloud & AI Security Engineer — pairs with AWS direction)

## Phase 6 — Job search
- [ ] Resume reworked to foreground the AI-security pivot (AI skills line, Muaid guardrails,
      red-team projects, repo link)
- [ ] LinkedIn headline + "Open to Work" (recruiter-only) set
- [ ] Apply broadly; search hidden titles: AI Safety Engineer, LLM Security Researcher,
      Adversarial ML Analyst, AI Trust & Safety Specialist, Prompt Security Analyst
- [ ] Network: AI security communities, local (Seattle/Bellevue) meetups, LinkedIn
- [ ] Also target AI-SOC / detection roles (leverages SIEM/Elastic background)

---

## My one-line story (lead with this)
"Experienced security engineer (SIEM, ISO 27001, audits) now building and red-teaming
safety guardrails for a children's AI product (Muaid)." Ties past + project + in-demand
skills into one narrative.

## Sequencing
Finish AWS cert + Python API skills → build Muaid guardrails + repo (portfolio) →
learn Garak/PyRIT/Llama Guard → one AI cert → apply. Build, don't over-study:
one shipped project beats three more courses.

## Market notes (2026, for motivation)
- AI security postings up sharply YoY; large unfilled skills gap.
- Avg US AI security engineer ~$153K; red-team roles $100K–$300K+.
- Agentic-AI safety skills command a premium.
- Bellevue/Seattle is a top market (Microsoft, Amazon, startups).
