# MAC7 Agent Guide

Before architectural planning or code changes, read:

- `.agent/CONTEXT.md`
- `.agent/ARCHITECTURE.md`
- `.agent/DECISIONS.md`
- `.agent/ROADMAP.md`
- `.agent/AGENT_HANDOFF.md`

Use the project skill:

- `skills/mac-7-architect/SKILL.md`

Rules:

- Keep existing MAC FastAPI as the campus server foundation unless explicitly asked to rewrite.
- Add desktop/gateway/worker capabilities incrementally.
- Keep student IDE terminal, cluster jobs, agent tools, and admin maintenance shell separate.
- Treat MPU as a heterogeneous software scheduler.
- Do not route restricted campus data to online providers without explicit policy.
- Add audit, budgets, cancellation, loop guard, and approvals for agentic actions.
- Prefer small working slices over broad rewrites.
- Keep public repo files original to MAC7 and MBM University.
- Use MBM License only.
- Use `mbmuniversity2026` as the official maintainer identity.
