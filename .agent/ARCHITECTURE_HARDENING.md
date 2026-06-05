# MAC7 Architecture Hardening Review

## Verdict

The current MAC7 architecture is directionally solid because it separates desktop, gateway, campus API, worker cluster, IDE, agent runtime, and MPU. To be robust and fastest in practice, it must explicitly separate control plane from data plane, add bounded queues and backpressure, make jobs resumable, and keep UI animation away from hot compute paths.

## Keep

- Tauri desktop instead of Electron for smaller install and lower idle memory.
- Rust gateway and worker for daemon, scheduler, sandbox, and installer-facing runtime.
- Existing FastAPI campus server for academic and AI platform features.
- TypeScript/Vite/Monaco/xterm.js for IDE.
- SQLite local state and PostgreSQL campus state.
- vLLM/Ollama/llama.cpp/provider router for model flexibility.
- Docker only on approved workers or power-user desktops.

## Upgrade Requirements

1. Split control plane and data plane
   - Control plane: auth, policy, scheduling, metadata, approvals, config, audit.
   - Data plane: token streams, file streams, terminal bytes, build logs, model payloads.
   - Never let a slow file/model stream block policy or heartbeat handling.

2. Add admission control
   - Every job enters through a bounded queue.
   - Reject or defer work before overload, not after memory pressure.
   - Use role-aware priority: admin emergency, active class, faculty, student, batch.

3. Use leases and idempotency
   - Worker jobs must have leases and heartbeat renewal.
   - Retried jobs use idempotency keys.
   - Completed artifacts are content-addressed where possible.

4. Add backpressure
   - Token streams, terminal streams, build logs, and worker telemetry must be bounded.
   - Slow clients should not cause unbounded memory growth.

5. Add model warm pools
   - Keep selected models warm by policy and schedule.
   - Use campus timetable to pre-warm likely models before lab/class hours.
   - Evict models based on VRAM pressure and predicted demand.

6. Cache aggressively but safely
   - Prompt cache for repeated system/context prefixes.
   - RAG chunk cache.
   - Embedding cache by content hash.
   - Compiler detection cache with invalidation.
   - Worker capability cache with heartbeat freshness.

7. Make the scheduler data-driven
   - Start with deterministic scoring.
   - Log actual latency, queue time, failures, token/sec, compile time, and memory usage.
   - Improve estimates from real telemetry.

8. Add observability from day one
   - OpenTelemetry traces across desktop, gateway, campus API, and worker.
   - Prometheus metrics for campus and worker.
   - Structured logs with request id, session id, job id, user role, data class.

9. Make offline sync explicit
   - Local outbox for queued actions.
   - Conflict resolution rules for academic data.
   - Read-only degraded mode for restricted stale data.

10. Keep animation isolated
   - UI animations run in the renderer.
   - Gateway and worker never depend on animation libraries.
   - Heavy visualizations are optional and paused when hidden.

## Fast Path Architecture

Fast interactive request:

```text
UI -> local gateway -> policy check -> route decision -> local/worker/model stream -> UI
```

Campus data request:

```text
UI -> local gateway cache -> campus API if needed -> local cache update -> UI
```

Worker job:

```text
UI/API -> gateway/campus scheduler -> job queue -> worker lease -> sandbox/runtime -> artifact -> audit -> stream/status
```

Agent action:

```text
planner -> policy -> tool budget -> approval if needed -> sandbox/tool -> audit -> checkpoint -> verifier -> response
```

## Failure Handling

- Gateway can run without campus server.
- Campus server can serve PWA even if workers are down.
- Workers can drain before shutdown.
- Model router falls back by policy, not by silent guessing.
- Agent sessions can resume from checkpoints.
- Offline desktop sync can retry without duplicate submissions.
- Admin can see why a request was denied, queued, or routed.

## Robustness Checklist

- Bounded queues everywhere.
- Timeouts everywhere.
- Cancellation everywhere.
- Idempotency for mutations and jobs.
- Worker leases.
- Circuit breakers for model/provider endpoints.
- Rate limits per user, role, IP, model, and cluster.
- Audit log for sensitive actions.
- Health checks with redacted public output.
- Doctor command for local and campus diagnostics.
- Snapshot/export path for disaster recovery.

## Speed Checklist

- First paint from local assets.
- Lazy-load non-current routes.
- Lazy-load Lottie/Rive.
- Monaco loaded only when IDE route opens, or preloaded after shell idle.
- Use streaming for chat, logs, terminal, and jobs.
- Keep model routing close to gateway.
- Use prompt and embedding caches.
- Use worker warm pools.
- Batch embeddings and low-priority inference.
- Use small local model for validation and routing when possible.

## Hard No

- No unbounded WebSocket buffers.
- No unlimited agent loops.
- No unrestricted student shell on host workers.
- No mandatory giant installer with every compiler/model.
- No online fallback for restricted data.
- No animation that competes with editor typing, terminal output, or inference.
