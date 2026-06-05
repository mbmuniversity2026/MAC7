# MAC7 Agent Handoff

You are continuing MAC7, an original MBM University AI workspace for professors, HODs, administrators, and students.

Read first:

- `.agent/CONTEXT.md`
- `.agent/ARCHITECTURE.md`
- `.agent/ARCHITECTURE_HARDENING.md`
- `.agent/UI_UX_MOTION.md`
- `.agent/DECISIONS.md`
- `.agent/ROADMAP.md`
- `skills/mac-7-architect/SKILL.md`

Current conclusion:

- Keep the campus services layer for academic workflows.
- Add Rust/Tauri desktop gateway and worker layer.
- Build IDE using TypeScript, Monaco, xterm.js, and LSP bridge.
- Treat MPU as a software scheduler over CPU/GPU/TPU/NPU/worker compute.
- Support offline brain and online brain.
- Support OpenAI-compatible API, MCP-compatible tools, local tools, plugins, and connectors.
- Build campus compute sharing so students and labs can connect/disconnect PCs safely.
- Use capability policy, audit, guardrails, budgets, loop guards, worker leases, backpressure, and approval gates from day one.
- Add UI/UX motion as a real system: tokens, themes, Lottie/Rive only where useful, reduced motion, strict performance budgets.

Next recommended task:

Scaffold the MAC7 monorepo:

```text
apps/desktop
apps/web
crates/mac-gateway
crates/mac-worker
services/mac-api
packages/ui
packages/sdk
docs
skills
.agent
```

Do not expose unrestricted host terminal to normal users. Keep admin maintenance shell separate from student IDE terminal and cluster jobs.
