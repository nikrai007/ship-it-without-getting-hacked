# Ship It Without Getting Hacked

**12 copy-paste security audits for apps built with AI coding agents — run them before you launch.**

*A practitioner whitepaper (v1.0) by Nikhil Kumar · July 2026 · Free resource · Not peer-reviewed*

---

AI coding agents let anyone build and deploy a working app in hours — but the code they
produce is insecure by default. 2025–2026 studies put the vulnerability rate of AI-generated
code between **38% and 62%**, and scans of production "vibe-coded" apps found roughly
**two-thirds carried at least one serious flaw**.

This guide distils the most common breach causes into **twelve self-contained audit prompts**.
Paste each one into your AI coding agent, and it finds and fixes a specific class of
vulnerability — then reports back what it changed, so you can verify the work instead of
trusting a narration.

The prompts are **tool-agnostic**. They work with:

> Claude Code · OpenAI Codex · Google Jules · Gemini CLI · Cursor · Windsurf ·
> GitHub Copilot · Replit Agent · Lovable · Bolt · v0 · Emergent · Devin · JetBrains Junie —
> and any future agent that can read and edit a codebase.

## 📄 Get the guide

- **[Read the full whitepaper (PDF)](./Ship-It-Without-Getting-Hacked-v1.0.pdf)** — designed, with context, data, and references.
- **[Copy-paste prompts (Markdown)](./PROMPTS.md)** — all 12 prompts, ready to grab.
- **[One-page launch checklist](./CHECKLIST.md)** — tick every box before you ship.

## The twelve checks

They follow the **development-to-deployment lifecycle** — run each at the stage where its risk first appears.

| Phase | # | Check | What it catches |
|---|---|---|---|
| **1 · Build** | 01 | Secret & Credential Sweep | Hardcoded keys, tokens, DB URLs; client-exposed secrets |
| | 02 | Access Control & IDOR | Users reading each other's data by changing an ID |
| | 03 | Personal Data Flow Audit | PII leaking into logs, third parties, localStorage |
| | 04 | Input, Injection & Output | SQLi, XSS, unsafe file uploads, unsanitised output |
| **2 · Pre-Deploy** | 05 | Pre-Deploy Production Audit | Debug code, error leakage, security headers, CORS |
| | 06 | Rate Limiting & Abuse | Brute force, mass signup, spam, resource exhaustion |
| | 07 | Supply Chain & Dependencies | Malicious/outdated packages, slopsquatting, lockfiles |
| **3 · Deploy** | 08 | Environment, Backups & Agent Guardrails | Agents or bugs destroying production data |
| **4 · Features** | 09 | Deep Auth & Payment Logic | JWT flaws, price tampering, webhook forgery |
| | 10 | AI / LLM Feature Security | Prompt injection, excessive agency, output execution |
| **5 · Operate** | 11 | Logging, Monitoring & Incident Readiness | Breaches running unnoticed for months |
| **6 · Validate** | 12 | Attacker's Perspective Pass | End-to-end red-team of the whole app |

## How to use it

1. **Run in order.** Later checks assume the earlier fixes are in place.
2. **Edit the brackets.** Check 09 has a bracketed line you customise to describe your app.
3. **Read the summaries.** Every prompt makes the agent list what it changed — skim it.
4. **Trust evidence, not narration.** Ask for the diff, test, or config — not "it's handled."
5. **Re-run after big changes.** Re-run Check 12 (the attacker pass) after any major feature.

## ⚠️ One honest limit

These prompts catch the mistakes behind most real-world breaches in AI-built apps. **They are
not a substitute for professional penetration testing.** If your app handles real money, health
data, or sensitive personal data at scale, run these **and** commission a human security review
before launch.

## Attribution

This guide builds on and expands the original 5-prompt "Emergent Security Prompts" resource by
[Mayank Shah](https://instagram.com/mayankshah_ai), and references open-source tooling
including **Gitleaks**, **TruffleHog**, **Bearer**, and the **Trail of Bits** and **ECC**
security-review skill sets. All referenced tools are open source and belong to their respective
maintainers. Framework names (OWASP and others) belong to their respective organisations.
See the [references](#references) in the PDF for full sources.

## Citation

If you find this useful, you can cite it as:

```
Kumar, N. (2026). Ship It Without Getting Hacked: Twelve Copy-Paste Security Audits
for Apps Built with AI Coding Agents (Version 1.0). Practitioner whitepaper.
```

## License

- **Documentation & whitepaper:** [CC BY 4.0](./LICENSE) — share and adapt freely, with attribution.
- **The prompts themselves:** use, adapt, and embed in your own workflows without restriction.

---

*© 2026 Nikhil Kumar. This document is an educational aid and does not constitute legal or
professional security advice, nor does it replace professional security testing.*
