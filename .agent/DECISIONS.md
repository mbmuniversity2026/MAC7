# MAC7 Decision Register

## Locked Decisions

1. App model: local-first desktop app plus campus server plus worker cluster.
2. Desktop shell: Tauri 2, not Electron, unless a future prototype proves Tauri blocks core IDE features.
3. UI: TypeScript web UI with Monaco editor and xterm.js.
4. Existing backend: keep and evolve current FastAPI MAC backend for campus features.
5. New daemon/worker: Rust for gateway, CLI, scheduler, sandbox policy, installer-facing runtime.
6. Data split: SQLite for local gateway; PostgreSQL for campus server.
7. Compilers: managed by a toolchain manager; no single mega-image with every compiler for normal users.
8. Docker: optional for local power users, required/recommended only for approved host cluster workers.
9. MPU: heterogeneous software scheduler/runtime over available devices, not a physical hardware promise.
10. Security: capability manifests, audit, loop guard, budgets, and approval gates are mandatory for agents.
11. Distribution: one-line install plus native packages for Windows, Linux, macOS, plus offline campus bundle.
12. UI motion: state-driven animations are part of the architecture, but all Lottie/Rive assets must be lazy-loaded and performance-budgeted.
13. Control/data split: auth, policy, scheduling, approvals, and audit must not share blocking paths with token/file/terminal/build streams.
14. Robustness: queues, streams, worker jobs, and agent loops require bounded buffers, timeouts, cancellation, and audit.

## Open Decisions

1. Frontend migration:
   - Option A: keep vanilla JS and embed Monaco incrementally.
   - Option B: introduce TypeScript/Vite for MAC7 UI.
   - Recommendation: Option B for IDE complexity.

2. Rust gateway repo shape:
   - Option A: separate `mac-gateway` workspace.
   - Option B: monorepo with `apps/desktop`, `crates/gateway`, `services/api`.
   - Recommendation: monorepo for MAC7, with clear service boundaries.

3. Local model defaults:
   - Need choose small CPU model, GPU model, embedding model, code model.
   - Recommendation: provide profiles, not one universal default.

4. Sandboxing backend:
   - WASM/WASI for tool plugins.
   - Containers for cluster code jobs.
   - OS process sandbox for local trusted workspace tasks.
   - Need prototype for Windows sandbox behavior.

5. License:
   - Use MBM License.
   - Keep license text in `LICENSE`.
   - Do not use any external license label unless MBM explicitly changes the project license.

6. Name:
   - MAC means MBM AI Cloud; avoid confusion with Apple Mac.
   - Installer/package names should use `mac7` or `mbm-mac` where platform stores may confuse `mac`.

7. Animation asset pipeline:
   - Option A: Lottie JSON hand-authored/exported from design tools.
   - Option B: Rive state machines for complex interactive status.
   - Recommendation: use both, but Lottie only for short non-critical moments and Rive/Canvas for MPU state.

8. Event backbone:
   - Option A: Redis Streams for campus queue/event layer.
   - Option B: NATS for larger distributed cluster messaging.
   - Recommendation: start with Redis Streams because Redis already exists; add NATS only when worker scale or cross-service event pressure demands it.

## Architecture Risks

- Trying to install every compiler and model up front will create huge installers and brittle updates.
- Letting students run unrestricted terminal commands on host clusters is a critical security risk.
- Combining all accelerators into one model run is often not technically possible without backend-specific parallelism.
- Adding channels/agents before policy and audit will create unsafe automation.
- Keeping frontend vanilla JS may slow IDE-level features and type safety.
- Moving everything to Rust at once would stall delivery; bridge first.
- Rich animation can hurt lab PC performance if not lazy-loaded and paused.
- Without explicit backpressure, WebSocket/SSE streams can become memory leaks under slow clients.
- Without job leases/idempotency, worker retries can duplicate compilation, submissions, or model jobs.
