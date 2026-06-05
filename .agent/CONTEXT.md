# MAC7 Context

## Mission

MAC7 is an original MBM University project: an offline-first and online-capable AI workspace for professors, HODs, administrators, and students.

It combines:

- AI chatbot and agent workspace.
- VS Code-like web/desktop IDE.
- Offline brain using local models.
- Online brain using user-provided API keys.
- OpenAI API SDK-compatible endpoints.
- MCP-compatible tools, local tools, plugins, and connectors.
- Campus PC compute-sharing cluster.
- Academic workflows for timetable, attendance, notices, exams, files, assignments, and support.

## Core Idea

Students and faculty should not be blocked by weak hardware.

Any approved campus user can connect a PC to the MAC7 cluster through a background worker daemon. That PC can contribute CPU, GPU, memory, storage, compiler/runtime capacity, or local model capacity while it is online. If the owner shuts down or disconnects, the cluster drains or reassigns work safely.

This makes campus compute social and practical:

- A student with a strong GPU can let friends use idle capacity.
- A lab can pool many ordinary PCs into a useful cluster.
- Faculty can run agent workflows and academic automation on campus machines.
- The system can operate offline on LAN without sending data outside campus.

## Operating Modes

1. Personal desktop mode
   - User installs MAC7 on Windows, Linux, or macOS.
   - Gets chat, IDE, terminal, local tools, local models when available, and online provider fallback when allowed.

2. Campus LAN mode
   - A central MAC7 server provides users, roles, academic data, RAG, model routing, storage, dashboards, and policies.
   - Works offline inside the campus network.

3. Worker cluster mode
   - Approved PCs run the worker daemon.
   - Workers contribute inference, embeddings, compilers, notebooks, tests, file processing, and agent jobs.

4. Hybrid online mode
   - Users can add API keys for online models/providers.
   - Data classification and policy decide whether a request may leave local/campus systems.

## Existing Planning Baseline

The current architecture pack defines:

- Tauri desktop shell.
- Rust gateway daemon.
- Rust worker daemon.
- TypeScript IDE with Monaco and xterm.js.
- FastAPI campus services.
- PostgreSQL, Redis, Qdrant, SQLite.
- vLLM, Ollama, llama.cpp, and provider routing.
- MPU scheduler for heterogeneous compute.
- Agent teams with capability gates, budgets, audit, loop guards, and approvals.
- Native installers and campus offline bundle.

## Academic Demands

MAC7 must support real college operations:

- Admin/HOD management of departments, branches, semesters, sections, rooms, labs, slots, academic years.
- Faculty assignment to subjects and sections.
- Conflict-aware timetable generation.
- Room/lab/teacher workload conflict checks.
- Lab groups and multi-slot lab blocks.
- Class cancellations and substitute handling.
- Notices and targeted announcements.
- Attendance by student, subject, date, course, department, semester, and group.
- Import/export of academic data and attendance reports.
- Student dashboards for timetable, attendance, notices, assignments, doubts, and AI help.
- Faculty dashboards for schedule, attendance, submissions, grading, and AI assistance.
- Admin dashboards for cluster health, academic progress, policies, users, and audit.

## Agent Team

MAC7 should support teams of agents that can work in loops with guardrails:

- Requirements agent.
- Architecture agent.
- Coding agent.
- Test generation agent.
- Testing agent.
- Proof/verification agent.
- Deployment agent.
- Contracting/policy agent.
- Academic workflow agent.
- Timetable agent.
- Cluster operator agent.

Each agent must have a manifest, capabilities, budgets, tool permissions, memory scope, and audit trail.

## Non-Negotiables

- Offline-first must be real.
- Online model/API use must be opt-in and policy-controlled.
- Restricted campus data must not leave campus unless explicitly allowed.
- Student IDE terminal, agent tools, cluster jobs, and admin shell are separate trust tiers.
- Normal users never receive unrestricted host shell on worker PCs.
- Workers can join and leave without breaking cluster correctness.
- Every long-running agent needs budget, loop guard, cancellation, checkpoint, and audit.
- MPU is a software scheduler over heterogeneous compute.
