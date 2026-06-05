# MAC7 Quick Context

MAC7 is MBM AI Cloud evolved into a desktop/web IDE, agent OS, academic workflow system, and heterogeneous campus compute platform.

Target:

- Tauri desktop app.
- Rust local gateway daemon.
- TypeScript IDE with Monaco and xterm.js.
- FastAPI campus services.
- Rust worker daemon for host cluster PCs.
- MPU scheduler over CPU/GPU/TPU/NPU/local/worker/online compute.
- Offline brain using local models.
- Online brain using user-provided API keys.
- OpenAI-compatible API.
- MCP-compatible tools, local tools, plugins, and connectors.
- Native installers for Windows, Linux, macOS plus offline campus bundle.
- UI/UX motion system with Swiss, Glass, Brutal, Neo, Cyber, Clay, OLED, and Bio theme packs.
- Lottie for lightweight onboarding/status animations; Rive/Canvas for MPU and worker visualizations.
- Control/data plane split, bounded queues, worker leases, idempotency, backpressure, caching, and observability for robust speed.

Primary campus workflows:

- Departments, branches, sections, semesters, academic years.
- Faculty, HOD, admin, and student roles.
- Timetable generation and conflict checking.
- Room, lab, teacher, and workload allocation.
- Lab groups and multi-slot lab blocks.
- Attendance by student, subject, date, course, department, semester, and group.
- Notices, assignments, exams, grading, doubts, files, and dashboards.

Primary risk controls:

- Capability gates.
- Signed manifests.
- Sandboxed user code.
- Separate admin terminal.
- Audit trail.
- Loop guard.
- Token/time/memory budgets.
- RAG citations and source boundaries.
