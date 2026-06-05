# MAC7 Roadmap

## Phase 0: Foundation Memory and Repo Shape

- Create `.agent` memory pack.
- Create `skills/mac-7-architect`.
- Decide monorepo structure.
- Add architecture docs and decision register.
- Define MVP boundaries.

## Phase 1: Desktop Gateway MVP

- Scaffold Tauri desktop app.
- Scaffold Rust gateway daemon with CLI:
  - `mac7 start`
  - `mac7 status`
  - `mac7 doctor`
  - `mac7 worker join`
- Add local SQLite state.
- Proxy existing MAC FastAPI endpoints when campus server is configured.
- Add OpenAI-compatible local API facade.
- Add startup health animation fed by real gateway health events.
- Add reduced-motion and animation budget switches.

## Phase 2: IDE MVP

- Add TypeScript/Vite UI.
- Add Monaco editor, file explorer, workspace open/create.
- Add xterm.js terminal with local workspace restrictions.
- Add compiler detection:
  - Python, Node, Java, GCC/Clang, Rust, Go as first set.
- Add task runner and output streaming.
- Add simple agent side panel with current MAC chat API.
- Add command palette with sub-100 ms open target.
- Add Swiss/OLED/Cyber/Glass theme tokens.
- Add Lottie placeholders for startup, empty workspace, compiler running, and sync complete.

## Phase 3: Worker Cluster and MPU MVP

- Build Rust worker daemon.
- Implement capability discovery beyond current Python probe:
  - CPU, RAM, disk, NVIDIA, AMD, Apple, DirectML, Docker, toolchains.
- Implement signed enrollment and heartbeats.
- Implement job queue and scheduler:
  - inference job
  - embedding job
  - compile/test job
  - notebook job
- Keep current FastAPI cluster endpoints during transition.
- Add worker leases, idempotency keys, bounded queues, and backpressure.
- Add simple MPU mini-visualization using lightweight Canvas/Rive.

## Phase 4: Agent OS

- Define `.agent.toml` manifest format.
- Define skill bundle format.
- Add capability gates and signed manifests.
- Add planner/executor with checkpoints, budgets, loop guard, approvals.
- Add campus agents:
  - timetable planner
  - doubt resolver
  - attendance assistant
  - copy-check assistant
- Add coding agents:
  - coder
  - reviewer
  - debugger
  - test engineer

## Phase 5: Academic Workflows

- Extend academic domain:
  - courses, subjects, rooms, labs, constraints, timetable versions.
- Build timetable generator with hard/soft constraints.
- Add professor assignment workflow.
- Add student timetable and notification views.
- Add audit and admin approval UI.

## Phase 6: Distribution

- Windows:
  - PowerShell one-liner
  - MSI/EXE
  - winget manifest
- Linux:
  - shell one-liner
  - DEB/RPM/AppImage
  - apt repo metadata
- macOS:
  - DMG/PKG
  - Apple Silicon signing/notarization plan
  - Homebrew cask
- Campus offline bundle:
  - app packages
  - worker package
  - models
  - docs
  - update mirror

## First Build Slice

The first code milestone should be small:

1. Scaffold `apps/desktop` Tauri app.
2. Scaffold `crates/mac-gateway` Rust daemon with `/health`.
3. Add `mac7 doctor` to detect OS, CPU, RAM, Docker, compilers, GPUs.
4. Add basic UI shell with chat + IDE placeholder.
5. Add bridge config pointing to existing MAC FastAPI server.
6. Add workbench UI shell with motion tokens and reduced-motion support.
7. Add gateway startup animation using a lightweight placeholder Lottie or CSS fallback.

This proves desktop + daemon + existing MAC compatibility before the full MPU/agent system.
