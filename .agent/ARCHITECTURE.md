# MAC7 Target Architecture

## Architectural Thesis

Build MAC7 as a local-first desktop/web agent platform with a Rust/Tauri gateway daemon, a web IDE surface, a Python AI services layer, and a heterogeneous cluster scheduler called MPU.

Use the existing MAC FastAPI platform as the campus server foundation. Add a new desktop/daemon layer and gradually move security-critical runtime orchestration into Rust while keeping Python for ML, RAG, notebooks, and existing campus APIs.

## Recommended Stack

- Desktop shell: Tauri 2, Rust, system tray, auto-update, native permissions.
- Web app/IDE: TypeScript, Vite, Monaco Editor, xterm.js, LSP bridge, service worker.
- Gateway daemon: Rust, REST/WS/SSE, OpenAI-compatible API, CLI, local state DB.
- Campus backend: FastAPI, PostgreSQL, Redis, Qdrant, SearXNG, Alembic.
- AI runtimes: vLLM, Ollama, llama.cpp, ONNX Runtime, TensorRT/DirectML/Metal/Core ML where useful.
- Worker runtime: Rust worker daemon plus optional Docker/podman containers on approved host cluster PCs.
- Local storage: SQLite for desktop/gateway state; PostgreSQL for campus server state.
- Vector stores: Qdrant on server; local SQLite/FAISS/HNSW option for desktop.
- Packaging: Tauri bundler, WiX/MSI or NSIS/EXE, DEB/RPM/AppImage, DMG/PKG, Docker images for host workers.
- UI motion: CSS/View Transitions for core UI, Lottie for small onboarding/status moments, Rive or Canvas for interactive MPU state diagrams.
- Observability: OpenTelemetry traces, Prometheus metrics, structured logs with request id/session id/job id.

## Paradigm Choices

- Multi-paradigm architecture.
- Rust: systems, daemon, worker scheduler, sandbox, CLI, installers, audit, capability enforcement.
- TypeScript: frontend, IDE, desktop UI, typed client SDK.
- Python: ML/RAG services, FastAPI campus API, notebooks, model integrations, migration path from current repo.
- OOP for domain models: users, courses, timetable, workers, sessions, agents, tools.
- Functional style for planners/schedulers: pure scoring, routing, policy evaluation, RAG ranking.
- Event-driven for agents, jobs, terminal streams, build output, worker heartbeats, and cluster telemetry.

## Top-Level Components

1. MAC Desktop App
   - Tauri shell around the IDE/chat UI.
   - Starts/stops local gateway daemon.
   - Shows model/worker health, notifications, installer status, and sync state.
   - Works offline against local SQLite and local models when available.

2. MAC Gateway Daemon
   - Local control plane for sessions, tools, models, files, agents, IDE terminal, and sync.
   - Provides REST/WS/SSE plus OpenAI-compatible `/v1/chat/completions`.
   - Owns local capabilities, audit trail, sandbox policy, and provider routing.
   - Can connect to campus server or run standalone.

3. MAC Campus Server
   - Existing FastAPI app evolved into the institution control plane.
   - Owns roles, departments, timetable, attendance, submissions, quotas, RAG corpora, admin policies.
   - Coordinates approved workers and data sync.

4. MAC Worker Daemon
   - Runs on approved host cluster PCs.
   - Detects CPU, RAM, disk, GPU, TPU/NPU where possible.
   - Reports capabilities and heartbeats.
   - Executes inference, embeddings, compiler jobs, notebooks, and batch tasks under policy.
   - Uses Docker/podman only for isolated cluster workloads where available.

5. MAC IDE
   - Monaco editor, file explorer, terminal, problems panel, search, source control panel, notebooks.
   - Language server bridge for Python, C/C++, Java, JavaScript/TypeScript, Go, Rust, PHP, Ruby, C#, SQL, HTML/CSS.
   - Toolchain manager detects/install compilers through OS package managers and campus mirrors.
   - Build/test runner streams logs via WS and stores artifacts.

6. MAC Agent Runtime
   - Planner, executor, memory, tools, skills, workflows, approval gates.
   - Campus agents: timetable planner, assignment helper, attendance assistant, copy-check reviewer, doubt resolver, admin analyst.
   - Coding agents: coder, reviewer, debugger, test engineer, devops, documentation.
   - Long-running agents have budgets, checkpoints, loop guard, cancellation, and audit chain.

7. MPU Runtime
   - Heterogeneous compute scheduler that maps workloads to CPU/GPU/TPU/NPU/remote workers.
   - Uses a capability graph, not naive device pooling.
   - Optimizes latency, throughput, cost, privacy, availability, and data locality.

8. MAC Design and Motion System
   - Shared tokens for color, typography, layout, state, and motion.
   - Optional themes: Swiss, Glass, Brutal, Neo, Cyber, Clay, OLED, Bio.
   - Animation is state-driven and performance-budgeted.
   - Lottie/Rive assets are lazy-loaded and disabled or simplified in reduced-motion mode.

## Control Plane and Data Plane

MAC7 must split control-plane operations from data-plane streams.

- Control plane: auth, policy, model routing, worker scheduling, approvals, config, audit, quotas, metadata.
- Data plane: chat token streams, terminal bytes, build logs, notebook output, file upload/download, model payloads.
- A slow stream must never block heartbeats, approvals, auth, or scheduling.
- Every stream must have bounded buffers, cancellation, timeout, and backpressure.
- Every mutation and worker job must have an idempotency key.
- Every worker job must use a lease so abandoned work can be retried or marked failed.

## Performance Architecture

Fastest practical MAC requires these defaults:

- First paint from local static assets and local SQLite config.
- Local gateway responds before campus sync completes.
- Monaco, Lottie, Rive, model dashboards, and admin-heavy routes lazy-load after shell readiness.
- Chat, terminal, compiler logs, notebooks, and agent steps stream over WS/SSE.
- Prompt prefix cache, RAG chunk cache, embedding cache, and compiler detection cache.
- Model warm pools and scheduled pre-warming before lab/class hours.
- Worker queue admission control with role-aware priority.
- Circuit breakers for provider/model endpoints.
- Structured telemetry for queue time, token/sec, compile time, memory, failures, and route decisions.

## MPU: MBM Processing Unit

MPU is a software-defined processing unit made from all available compute. It does not require new hardware at first.

### MPU Layers

1. Capability discovery
   - CPU cores, RAM, disk, OS, Python/Node/Rust/Java toolchains.
   - NVIDIA CUDA, AMD ROCm, Apple Metal/Core ML, Intel oneAPI, DirectML, TPU/NPU when exposed.
   - Network latency, reliability, thermal state, current load.

2. Workload classification
   - Token generation, prompt prefill, embeddings, reranking, STT/TTS, OCR, code compile, test execution, notebook kernel, web search, file indexing.

3. Scheduling
   - Route simple tasks to local CPU if privacy/latency wins.
   - Route model inference to GPU/accelerator workers when model and memory fit.
   - Route embeddings and batch jobs to lower-priority idle workers.
   - Split DAG jobs across devices: retrieval on CPU/Qdrant, embeddings on GPU/NPU, token generation on vLLM/Ollama, validation on smaller local model.

4. Sequential generation support
   - LPU-like token generation is modeled as a latency-sensitive stream.
   - Do not promise arbitrary multi-device fusion for a single decoder unless the backend supports tensor/pipeline parallelism.
   - Use speculative decoding, prompt caching, batching, and model routing before complex distributed inference.

5. Policy and safety
   - Every scheduled job has user, role, data class, allowed devices, max tokens, max seconds, max memory, network permission, audit id.
   - Student code runs in restricted execution sandboxes.
   - Admin host shells are separate and heavily gated.

## Security Architecture

Security must be built into the runtime:

- Signed agent manifests and skill bundles.
- Capability-based tool access.
- Per-role policy: student, faculty, admin, worker operator.
- Audit log for every agent action, shell command, file write, network call, model request, and approval.
- Loop guard using repeated tool-call hashes, budget counters, and planner/executor state.
- Prompt injection detection plus RAG source boundary markers.
- SSRF and local network protection for web tools.
- Secret vault with OS keychain where available.
- Path traversal protection and workspace root enforcement.
- Bounded queues, timeouts, cancellation, idempotency, and worker leases.
- Sandboxing tiers:
  - Tier 0: read-only analysis.
  - Tier 1: user workspace file edits.
  - Tier 2: local terminal in user workspace.
  - Tier 3: containerized cluster job.
  - Tier 4: admin host maintenance shell.

## RAG and Anti-Hallucination

Use RAG as evidence, not decoration.

- Store source chunks with document id, page, section, owner, permissions, and freshness.
- Every answer can expose citations and confidence.
- For campus tasks, retrieve policy/timetable/course records from authoritative DB first.
- Use response verification: answer must map claims to sources or mark them as uncertain.
- Use loop guard and budget guard before every tool cycle.
- Use "ask for clarification" when required data is missing instead of fabricating records.

## UI/UX and Animation Architecture

The UI must be rich but never slow. See `.agent/UI_UX_MOTION.md` for the full system.

- First screen is the working app, not a marketing page.
- Use a VS Code-like workbench: activity bar, editor/workspace, agent panel, terminal drawer, status bar.
- Use command palette as the fastest path to every action.
- Use Lottie for startup, onboarding, empty states, model loading, sync complete, worker joined, and timetable generated.
- Use Rive or Canvas for interactive MPU/worker state visualization.
- Use CSS/View Transitions for route, panel, and micro-interactions.
- Keep editor, terminal, and logs visually stable.
- Respect `prefers-reduced-motion`.
- Maintain animation budgets: command palette under 100 ms, route transitions under 180 ms, terminal echo under 30 ms, token display under 80 ms after gateway receives token.

## Academic Workflow Domain

Core entities:

- University, department, branch, course, semester, section.
- User, role, faculty profile, student profile, admin profile.
- Room, lab, time slot, academic calendar.
- Timetable, class session, faculty assignment, substitute assignment.
- Attendance record, assignment, submission, grade, feedback.
- Doubt thread, file share, notebook, plagiarism report.

Timetable agent flow:

1. Admin provides constraints: branches, sections, faculty, rooms, labs, hours, holidays, workload rules.
2. Agent generates candidate timetable with hard/soft constraints.
3. Admin reviews conflicts and approvals.
4. Faculty receive assigned schedule.
5. Students receive section timetable.
6. Changes create versioned diffs and notifications.

## Distribution Architecture

Ship multiple install paths:

- Windows: one-line PowerShell installer, MSI, EXE/NSIS, winget.
- Linux: one-line shell installer, DEB, RPM, AppImage, apt repo, tarball.
- macOS: DMG and PKG for Apple Silicon and Intel if supported, Homebrew cask.
- Campus offline bundle: signed zip/ISO with app, worker, models, package mirror metadata, docs.
- Host worker Docker: Docker Compose and container images only for approved worker PCs/servers.
- PWA: browser install for lightweight campus access.

Installer must support:

- `mac7 install`
- `mac7 doctor`
- `mac7 start`
- `mac7 gateway status`
- `mac7 worker join`
- `mac7 update --channel stable|dev`
- offline update from campus mirror.

## API Shape

- Local gateway: `127.0.0.1:<port>`
- Campus server: LAN URL with TLS.
- OpenAI-compatible: `/v1/chat/completions`, `/v1/models`, `/v1/embeddings`.
- Agent API: sessions, steps, tools, approvals, artifacts.
- IDE API: workspace files, terminals, LSP, tasks, compiler jobs.
- Cluster API: enrollment, heartbeat, capability graph, job dispatch, telemetry.
- Academic API: timetable, sections, faculty assignments, attendance, notifications.

## Data Stores

- Desktop/gateway SQLite:
  - local sessions, memories, approvals, audit, workspace index, provider config, sync queue.
- Campus PostgreSQL:
  - users, roles, academics, timetable, attendance, cluster registry, quotas, agent sessions.
- Redis:
  - queues, rate limits, ephemeral locks.
- Qdrant:
  - campus RAG vectors and permissions.
- Object storage/local files:
  - submissions, shared files, generated artifacts, offline model cache.

## Implementation Principle

Do not rebuild all of MAC at once. Build a compatibility bridge:

1. Keep existing FastAPI backend for campus features.
2. Add Rust gateway/worker as a new layer.
3. Add IDE UI in TypeScript and connect to existing APIs.
4. Gradually replace risky Python shell/tool execution with Rust capability runtime and sandboxed jobs.
