# Leif Næss

**Hands-on agentic-AI builder and industrial strategist: process, energy and manufacturing.**
Founder of [just Results Consulting](https://justresults.no), Norway.

I design, build and run agentic AI systems for industry: guardrailed agents, on-premises knowledge
search and predictive maintenance. I build them test-first, on infrastructure I run myself. Before
AI, I spent four decades in process simulation and R&D at Norsk Hydro, in Lean turnarounds and
corporate strategy in global automotive, and in systems engineering and industrial clusters.

## How I build

- **The LLM proposes; deterministic code decides.** Guardrails pass, clamp, block or escalate.
- **Autonomy is earned.** Observe → recommend → approve → bounded autonomy, each step backed by a
  measured record.
- **Spec before code, test before code.** Sprint specs with acceptance criteria, and a red test
  first.
- **A prompt is advice; a hook is enforcement.** Hooks enforce the rules, there is one quality gate
  for CI and pre-push, and an independent review runs before risky changes ship.
- **Regulation built in.** Calibration, explanations, drift monitoring, human oversight and audit
  trails mapped to the EU AI Act, NIS2 and IEC 62443.

## Selected work

| Repo | What it shows |
| --- | --- |
| [ops-pred](https://github.com/BigCandyBunny/ops-pred) | Trusted Operational AI: predictive maintenance on the public Petrobras 3W well data, calibrated, explained, drift-monitored, human-gated, with a tamper-evident audit trail |
| [ops-pred-demo](https://github.com/BigCandyBunny/ops-pred-demo) | The same case as a demo for operations managers: what it takes before a model may touch a real maintenance decision |
| [agentic-guardrails](https://github.com/BigCandyBunny/agentic-guardrails) | A control room for agentic AI on Nordic grid data, with deterministic guardrails and regulatory reporting |
| [agent-value](https://github.com/BigCandyBunny/agent-value) | Five agentic demo apps on one shared chassis, each with schema-validated steps and deterministic gates |
| [predictive-failure-agent](https://github.com/BigCandyBunny/predictive-failure-agent) | A reference architecture for an industrial AI service: OpenTofu → Ansible → Docker Compose + Caddy |
| [knowledge-system](https://github.com/BigCandyBunny/knowledge-system) | Turns document collections into interactive maps of knowledge |
| [wiki-engine](https://github.com/BigCandyBunny/wiki-engine) | Compiles a corpus of Markdown notes into a queryable knowledge wiki |
| [newsletter](https://github.com/BigCandyBunny/newsletter) | A CLI that researches a topic and writes a citation-grounded newsletter issue |
| [homepage-app](https://github.com/BigCandyBunny/homepage-app) | The source of justresults.no: Svelte 5, TypeScript and Vite, built for human readers and for visitors who arrive through LLM agents |
| [aios](https://github.com/BigCandyBunny/aios) | My own agentic AI system: Gmail, Telegram and web chat, a knowledge store of 8,600+ categorized articles, daily briefings, a model router across cloud and local LLMs, and a read-only Proxmox inspector |
| [claude-vm-standard](https://github.com/BigCandyBunny/claude-vm-standard) | One Claude Code baseline pushed to every VM with Ansible: hooks that enforce the rules, one quality gate for CI and pre-push, preflight and drift checks |
| [proxmox-estate](https://github.com/BigCandyBunny/proxmox-estate) | My VM estate described in OpenTofu, adopted rather than rebuilt, with VMIDs that determine addresses |

My client work and real-time trading systems are private.

## Stack

Python · TypeScript (Vue, Svelte) · FastAPI · PostgreSQL / pgvector · Redis · Docker · OpenTofu ·
Ansible · Proxmox · Linux · Claude Code

## Contact

[justresults.no](https://justresults.no)
