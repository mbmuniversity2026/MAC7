# MAC7 Architecture Brief

MAC7 should be built as five cooperating systems:

1. Desktop app: Tauri 2 shell for Windows, Linux, and macOS.
2. Gateway daemon: Rust local control plane for agents, IDE, tools, models, and sync.
3. Campus server: academic, identity, policy, RAG, quota, and cluster control services.
4. Worker cluster: approved campus PCs running a worker daemon and optional Docker workloads.
5. MPU runtime: heterogeneous scheduler that routes tasks to CPU, GPU, TPU/NPU, local models, online providers, and campus workers.

Add one cross-cutting system:

6. UI/UX motion system: design tokens, themes, Lottie/Rive assets, reduced-motion support, and strict animation performance budgets.

## Why This Shape

MAC7 should combine MBM's actual needs: offline campus AI, online brain support, IDE, compilers, MCP-compatible tools, timetable/academic workflows, and host cluster compute. It should feel like a practical agentic operating layer for the college, not a generic chatbot.

## User-Facing Surfaces

- Chat and agent workspace.
- VS Code-like web IDE.
- Terminal and compiler task runner.
- Notebook/MBM Book.
- Admin panel.
- Timetable planner.
- Faculty dashboard.
- Student dashboard.
- Worker/cluster dashboard.
- MCP/local tools and connector marketplace.
- Settings, doctor, model/provider setup.

## UI/UX Direction

Use a workbench-first interface, not a landing page. The main layout should include activity bar, editor/workspace, AI chat/agent panel, terminal drawer, and status bar. Add theme packs inspired by Swiss, Glass, Brutal, Neo, Cyber, Clay, OLED, and Bio styles.

Use motion carefully:

- CSS/View Transitions for panels and route changes.
- Lottie for startup, onboarding, empty states, model loading, worker joined, RAG indexing, compiler running, timetable generated, and sync complete.
- Rive or Canvas for interactive MPU and cluster state.
- Reduced-motion mode is mandatory.
- Animations must never delay editor typing, terminal output, build logs, or token streaming.

## Fast and Robust Requirements

- Split control plane from data plane.
- Add bounded queues, backpressure, cancellation, timeouts, idempotency, and worker leases.
- Use model warm pools, prompt cache, RAG cache, embedding cache, and compiler detection cache.
- Stream chat, logs, terminal, notebook output, and agent steps.
- Add OpenTelemetry, Prometheus metrics, structured logs, and a doctor command.
- Lazy-load Monaco, Lottie, Rive, admin dashboards, and non-current routes.
- Let workers join and leave safely without losing accepted jobs or duplicating work.

## Safety Model

There are four different execution surfaces:

1. Local user IDE terminal: workspace-scoped, user-owned.
2. Local agent tools: capability-gated and audited.
3. Cluster jobs: sandboxed on approved worker PCs.
4. Admin maintenance terminal: admin-only, separate from user tools.

Never collapse these into one terminal permission.

## MVP

The first MVP should not attempt "all languages, all models, all devices." It should prove the platform:

- Desktop starts gateway.
- Gateway can talk to the campus server.
- IDE can edit files and run one or two language toolchains.
- Agent can use guarded tools with audit.
- Worker can register, heartbeat, and accept one safe job type.
- MPU can choose between local CPU, local GPU if present, and one campus worker.
- Workbench shell has theme tokens, command palette, reduced-motion support, and one real gateway status animation.
