# MAC7 UI/UX and Motion System

## Product Feel

MAC7 should feel like a serious engineering IDE with a living AI operating layer:

- Dense and usable like VS Code.
- Fast and local like a native desktop app.
- Polished like a modern AI product.
- Academic enough for MBM workflows.
- Playful only in small, controlled moments.

Do not make the first screen a marketing landing page. The first screen is the actual workspace: IDE, chat/agent panel, command palette, status, and recent projects.

## Visual Style Packs

Use style packs inspired by the provided UI/UX guide image, but keep them as optional themes rather than separate products.

1. Swiss
   - Clean grid, high contrast, precise spacing.
   - Best default for admin, faculty, and production use.

2. Glass
   - Soft translucency, subtle depth, careful blur.
   - Use only where readability stays strong.

3. Brutal
   - Sharp borders, bold blocks, strong color accents.
   - Good for coding dashboards and hackathon mode.

4. Neo
   - Quiet neutral UI, minimal chrome, restrained elevation.
   - Good fallback for long study sessions.

5. Cyber
   - Dark surface, neon accents, terminal energy.
   - Use for agent/cluster/MPU visualizations, not every page.

6. Clay
   - Rounded, soft, friendly surfaces.
   - Good for onboarding and student learning tools.

7. OLED
   - True dark, low glow, high contrast.
   - Best for coding at night and lab PCs.

8. Bio
   - Green accents, organic data visualization.
   - Good for campus health, resource, and sustainability views.

## Design System

Create tokens before screens:

- Color tokens: surface, text, border, accent, danger, warning, success, info.
- Motion tokens: duration, easing, distance, delay, stagger.
- Layout tokens: sidebar width, panel width, toolbar height, editor gutter, terminal height.
- Typography tokens: code, UI, heading, label, caption.
- State tokens: idle, loading, streaming, thinking, queued, running, failed, complete, offline, online.

Use compact, data-dense layouts. Avoid card-inside-card structures. Cards are for repeated items, modals, and framed tools only.

## Motion Principles

Motion exists to explain state, not decorate everything.

- Use transform and opacity for most animation.
- Avoid animating width, height, top, left, box-shadow, filter blur, or large layout changes.
- Route transitions must finish within 180 ms.
- Button and control feedback should finish within 80-120 ms.
- Agent thinking/status transitions can run longer but must not block input.
- Long Lottie/Rive animations must be lazy-loaded and paused when offscreen.
- Respect `prefers-reduced-motion`.
- Never animate editor text, terminal output, or code diagnostics in a way that hurts readability.

## Animation Technology

Recommended stack:

- CSS transitions/keyframes for micro-interactions.
- View Transitions API where supported for route and panel changes.
- Motion One or a small animation utility for imperative UI transitions.
- Lottie for onboarding, empty states, install/doctor flows, and milestone celebrations.
- Rive for interactive state machines: worker health, MPU routing, model status, agent lifecycle.
- Canvas/WebGL only for cluster graphs or rich visualizations that justify it.

Avoid heavy animation frameworks in hot IDE paths.

## Signature Animations

1. Startup
   - Native splash appears immediately.
   - Gateway health dots stream in: local DB, gateway, model router, campus sync, workers.
   - First workspace renders before non-critical animations load.

2. Command palette
   - Opens with 80 ms scale/opacity transition.
   - Search results stream in with very small stagger.
   - No bounce, no large movement.

3. Agent lifecycle
   - Planning: thin animated path through steps.
   - Tool call: compact inline activity card.
   - Waiting for approval: stable amber state with clear action buttons.
   - Complete: quiet success shimmer on artifact, not full-screen celebration.

4. MPU visualization
   - Show jobs moving across CPU, GPU, local model, worker, online provider.
   - Use Rive or Canvas for topology.
   - Keep live graph optional; default to table + small status indicators for performance.

5. IDE
   - Panel open/close uses transform.
   - Terminal connects with a small status pulse.
   - Build/test output streams instantly; animation must never delay logs.

6. Academic workflows
   - Timetable conflicts animate as clear highlights.
   - Faculty assignment changes show version diff.
   - Student timetable updates use calm notification motion.

## Lottie Asset Plan

Create small, loop-safe JSON animations:

- `gateway-starting.json`
- `offline-ready.json`
- `worker-joined.json`
- `model-loading.json`
- `agent-thinking.json`
- `rag-indexing.json`
- `compiler-running.json`
- `timetable-generated.json`
- `sync-complete.json`
- `empty-workspace.json`

Rules:

- Keep each Lottie under 150 KB when possible.
- Prefer vector shapes over image-heavy animations.
- Lazy-load by route.
- Freeze animation after completion.
- Provide static SVG/PNG fallback.

## Performance Budgets

The UI must feel fastest on ordinary lab PCs.

- App shell first paint: under 1.2 s after daemon is ready.
- Workspace interactive: under 2.0 s on campus lab machines.
- Route transition: under 180 ms.
- Command palette open: under 100 ms.
- Terminal keystroke echo: under 30 ms local target.
- Chat token display latency: under 80 ms after gateway receives token.
- Animation CPU cost: under 3 percent while idle.
- No animation may run continuously on hidden tabs/panels.

## Accessibility

- Full keyboard navigation.
- Command palette for every major action.
- High contrast theme.
- Reduced motion mode.
- Screen-reader labels for agent state, worker state, and job state.
- Avoid color-only status indicators.

## First UI Build Slice

Build these first:

1. App shell with activity bar, workspace area, chat/agent panel, terminal drawer, status bar.
2. Theme tokens for Swiss, OLED, Cyber, and Glass.
3. Motion tokens and reduced-motion support.
4. Command palette.
5. Gateway startup status animation.
6. Worker/MPU status mini-visualization.
7. Timetable planner shell with conflict highlights.
