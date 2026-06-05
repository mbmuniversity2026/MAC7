---
name: mac-7-architect
description: Design, plan, or implement MAC7 architecture for MBM AI Cloud, including desktop app, daemon, VS Code-like IDE, agents, skills, MPU heterogeneous scheduling, worker clusters, offline/online AI, compilers, distribution, academic workflows, guardrails, RAG, and project handoff memory.
---

# MAC7 Architect

Use this skill when working on MAC7 architecture, planning, scaffolding, or implementation.

## First Reads

Read these project memory files before making architectural claims or starting broad work:

- `.agent/CONTEXT.md`
- `.agent/ARCHITECTURE.md`
- `.agent/DECISIONS.md`
- `.agent/ROADMAP.md`
- `.agent/AGENT_HANDOFF.md`
- `.agent/UI_UX_MOTION.md`
- `.agent/ARCHITECTURE_HARDENING.md`

For concise reference, read `references/mac-7-context.md`.

## Operating Rules

- Preserve the current MAC FastAPI platform as the campus server foundation unless the user explicitly asks for a rewrite.
- Add Rust/Tauri gateway and worker components incrementally.
- Treat MPU as a software scheduler over heterogeneous compute, not a physical hardware promise.
- Keep student IDE terminal, cluster jobs, agent tools, and admin maintenance shell as separate trust tiers.
- Prefer offline-first behavior; use online providers only through explicit policy and consent.
- Add capability gates, audit logs, budgets, loop guards, RAG source boundaries, and approvals for agentic actions.
- Make distribution installer-first: one-line install plus native packages and campus offline bundle.
- Treat UI/UX motion as architecture: tokens, themes, Lottie/Rive, reduced motion, and performance budgets.
- Enforce fastest/robust requirements: control/data plane split, bounded queues, backpressure, worker leases, idempotency, caches, and observability.

## Architecture Defaults

- Desktop: Tauri 2, Rust.
- Gateway/worker/CLI: Rust.
- UI/IDE: TypeScript, Vite, Monaco, xterm.js.
- Campus API: FastAPI, PostgreSQL, Redis, Qdrant, SearXNG.
- Local state: SQLite.
- Inference: vLLM, Ollama, llama.cpp, provider router.
- Worker isolation: Docker/podman on approved host clusters; optional local sandbox for trusted desktops.
- UI motion: CSS/View Transitions for core UI, Lottie for small status/onboarding moments, Rive/Canvas for MPU visuals.
- Performance: lazy-load Monaco/Lottie/Rive and non-current routes; stream token/log/terminal output.

## Before Coding

1. Identify which layer owns the behavior: desktop, gateway, campus API, worker, IDE, or docs.
2. Check `.agent/DECISIONS.md` for locked decisions.
3. Keep first implementation slices small and compatibility-friendly.
4. Validate with a narrow command or static check when possible.

## Avoid

- Installing every compiler/model in one default bundle.
- Giving normal users unrestricted host shell access.
- Building generic agent features before MAC7 campus workflows work.
- Adding online model routing without data classification and policy.
- Claiming CPU/GPU/TPU can always combine into one model execution.
- Animating hot IDE/editor/terminal paths in ways that reduce responsiveness.
