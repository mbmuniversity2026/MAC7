# MAC7

**MAC7** is MBM AI Cloud for the agentic era: an offline-first and online-capable AI workspace for professors, HODs, administrators, and students.

MAC7 is designed to bring a full AI brain, coding workspace, campus tools, and shared compute cluster to college campuses. It can run with local models, online API keys, local tools, MCP-compatible tools, and background worker daemons that let approved PCs contribute compute to the campus cluster.

Owner: **mbmuniversity2026**

## What MAC7 Builds

- **Offline brain**: run local models on available CPU/GPU hardware through local runtimes.
- **Online brain**: use user-provided API keys for online model providers when policy allows.
- **OpenAI-compatible API**: expose SDK-compatible chat, models, and embeddings endpoints.
- **MCP-compatible tools**: support local tools, campus tools, plugins, connectors, and controlled automation.
- **VS Code-like IDE**: browser/desktop editor, terminal, compilers, tasks, notebooks, and agent side panel.
- **Campus compute sharing**: approved students, labs, and faculty can connect PCs to a background worker cluster.
- **Agent teams**: requirements, architecture, coding, testing, proof, deployment, timetable, and cluster agents working with guardrails.
- **Academic workflows**: timetable, attendance, notices, assignments, exams, files, doubts, dashboards, and admin policies.
- **Native distribution**: Windows, Linux, macOS, PWA, host-worker Docker images, and offline campus bundles.

## Campus Compute Sharing

MAC7 lets approved PCs join the campus cluster through a worker daemon.

When a PC is connected, it can contribute:

- CPU cores
- GPU/accelerator capacity
- RAM and disk capacity
- local model runtime
- compiler/runtime jobs
- notebook execution
- embeddings and RAG indexing

When the owner shuts down or disconnects, MAC7 drains, cancels, retries, or reassigns jobs safely using worker leases and idempotency keys.

## Architecture

MAC7 is planned as:

- **Desktop**: Tauri 2 app for Windows, Linux, and macOS.
- **Gateway**: Rust local daemon for agents, IDE, tools, model routing, sync, and OpenAI-compatible API.
- **Campus services**: FastAPI services for users, academics, RAG, quotas, policies, and cluster control.
- **Worker daemon**: Rust worker process for host PCs and lab machines.
- **IDE UI**: TypeScript, Monaco editor, xterm.js, LSP bridge, command palette.
- **MPU runtime**: MBM Processing Unit, a software scheduler over CPU/GPU/TPU/NPU/local/worker/online compute.
- **Storage**: SQLite locally; PostgreSQL, Redis, and Qdrant for campus services.

Read:

- [Architecture Brief](docs/MAC-7.0-ARCHITECTURE.md)
- [MPU Spec](docs/MPU-SPEC.md)
- [Architecture Hardening](.agent/ARCHITECTURE_HARDENING.md)
- [UI/UX Motion System](.agent/UI_UX_MOTION.md)

## Safety

MAC7 separates trust tiers:

- local user IDE terminal
- agent tools
- sandboxed cluster jobs
- admin maintenance shell

Normal users never receive unrestricted host shell on worker PCs. Every sensitive action must go through policy, capability checks, budgets, audit, and approvals.

## License

MAC7 is licensed under the **MBM License**. See [LICENSE](LICENSE).

Copyright (c) 2026 **mbmuniversity2026**.
