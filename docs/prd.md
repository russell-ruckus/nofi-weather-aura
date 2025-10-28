# Weather Aura Product Requirements Document (PRD)

## 1. Goals and Background Context

### 1.1 Goals

- Deliver a zero‑maintenance, fullscreen ambient display that transitions to each photo’s "aura" smoothly and calmly.
- Produce clean, high‑quality palettes via Lab k‑means with quality gates and role assignment.
- Communicate hot/cold and windy/calm cues legibly over long dwell times without becoming busy.
- Guarantee night‑safe luminance, capped motion, and stable transitions with min dwell and easing.
- Run local‑first, offline‑OK, with strict privacy (no EXIF location usage).
- Establish a modular stack enabling post‑MVP weather awareness and LED/TouchDesigner expansion.
- Meet MVP success targets for purity, performance, and soak stability.

### 1.2 Background Context

Static ambient visuals often feel disconnected from place/time and degrade into either overly busy motion or flat, muddy color. Weather Aura addresses this by continuously ingesting new photos from a watched folder, extracting a clean palette (Lab space, ΔE2000 merging, role assignment), and rendering a living visual that feels contextually "right" to the moment. A guarded transition engine (cubic easing, rate limits, min dwell) and strict palette quality gates maintain calmness and readability during long dwell times. The system is local‑first with a clear privacy posture (no EXIF location). Post‑MVP, a pluggable weather layer modulates visuals with normalized mappings and caching.

### 1.3 Change Log

| Date       | Version | Description                              | Author    |
|------------|---------|------------------------------------------|-----------|
| 2025-10-28 | 0.1     | Initial draft generated from project brief | PM Agent |

## 2. Requirements

### 2.1 Functional Requirements (FR)

1. FR1: Watch a configured folder for new images and changes using a resilient file watcher.
2. FR2: Downsample images for efficient palette analysis without harming perceptual accuracy.
3. FR3: Extract dominant colors via Lab k‑means clustering (k = 6 by default).
4. FR4: Merge near‑duplicate colors using CIEDE2000 thresholds to reduce muddy palettes.
5. FR5: Assign palette roles (anchor, accents, outlier) with weight caps and min‑chroma gates.
6. FR6: Create a keyframe per ingest containing {palette, optional weather, timestamp}.
7. FR7: Transition renderer state with cubic in/out easing, rate limits, and a minimum 20s dwell; target transition duration 30–60s.
8. FR8: Provide two renderers (MVP): Halo Gradient and low‑key Flow‑Field particles.
9. FR9: Map context to visuals: temp→warm bias/brightness; wind→velocity/curl; humidity→saturation clamp/blur; clouds→noise opacity; precip→streaks/float; time→vignette/luminance floor.
10. FR10: Enforce guardrails: night luminance clamp, overall motion caps, dedupe near‑duplicate keyframes.
11. FR11: Implement a state queue with burst coalescing, derivative clamps, and back‑pressure.
12. FR12: Expose a typed config surface (JSON validated with Zod) for palette size, transition seconds, dwell, motion caps, mapping ranges, and location mode.
13. FR13: Support supplied‑only location: filename/folder conventions or sidecar JSON; fallback to configured home; never read EXIF.
14. FR14: Instrument runtime metrics for palette purity, frame budget, drops, latency; emit for local inspection.
15. FR15: Weather adapter interface (post‑MVP): pluggable provider with 10‑min cache + retry, behind a feature flag.

### 2.2 Non‑Functional Requirements (NFR)

1. NFR1: Performance: maintain 60 FPS; frame budget ≤ 85% p95 during a 2‑hour soak.
2. NFR2: Stability: 0 dropped frames during a 2‑hour soak on target hardware.
3. NFR3: Latency: ingest→render pipeline p95 ≤ 2 seconds.
4. NFR4: Palette Quality: median purity ≥ 0.8 across typical inputs.
5. NFR5: Crash‑free rate ≥ 99.5% per rolling 24 hours.
6. NFR6: Privacy: strictly avoid EXIF location access; honor supplied‑only location policy.
7. NFR7: Local‑first and offline‑OK operation; no hard dependency on network connectivity for MVP.
8. NFR8: Smooth motion: derivative clamp and motion caps to avoid abrupt changes.
9. NFR9: Night‑safe luminance with a configurable luminance floor and vignette behavior.
10. NFR10: Config changes apply predictably with validation errors surfaced clearly.
11. NFR11: Renderer chosen techniques must use WebGL2 via PixiJS for headroom; fall back gracefully if unavailable.
12. NFR12: Codebase in TypeScript with clear module boundaries for ingest, palette, state, weather, and renderers.

## 3. User Interface Design Goals (High‑Level)

Note: Minimal surface area (ambient app). Primary "UI" is the fullscreen canvas.

- Overall UX Vision: Calm, legible ambience that reads hot/cold and windy/calm at a glance, never busy.
- Key Interaction Paradigms: Non‑interactive runtime; configuration via JSON; optional hotkey to toggle metrics overlay.
- Core Screens/Views: Fullscreen Renderer; Settings/Config (file‑based in MVP); Metrics Overlay (developer‑oriented).
- Accessibility: Not applicable for passive display; emphasize night luminance safety.
- Branding: Minimalist; no persistent overlays in ambient mode.
- Target Devices/Platforms: Desktop/Web (WebGL2) on target hardware; consider kiosk/fullscreen modes.

## 4. Technical Assumptions

- Repository Structure: Monorepo (`apps/renderer`, `apps/ingest`, `packages/core`).
- Service Architecture: Local‑first app + Node.js services; event bus connects ingest→state→renderer; weather as adapter.
- Languages/Frameworks: TypeScript across Node and frontend; PixiJS (WebGL2) for rendering; chokidar for watching; Zod for config.
- Testing Requirements: Unit + integration on core modules (palette pipeline, state/transition), smoke tests for renderer startup.
- Additional Assumptions: Precomputed gradients and buffer reuse; dynamic quality scaler; normalized weather units and non‑linear mapping curves (post‑MVP feature‑flagged).

## 5. Epic List

- Epic 1: Foundation & Core Loop — Project setup, file watcher, palette pipeline, Halo Gradient renderer, basic metrics.
- Epic 2: Transition Engine & Guardrails — Cubic easing, dwell/rate limits, dedupe, night luminance clamp, motion caps.
- Epic 3: Flow‑Field Renderer & Visual Mappings — Low‑key particles, mapping curves for temp/wind/humidity/clouds/precip/time.
- Epic 4: Dynamic Quality & Telemetry — Adaptive quality scaler, expanded metrics (purity, frame budget, drops, latency) with overlay.
- Epic 5: Weather Adapter (Feature Flag) — Pluggable provider with cache/retry; integrate mappings; disabled by default for MVP.

## Epic 1: Foundation & Core Loop

Goal: Deliver the first deployable increment: file watcher, palette pipeline, Halo Gradient renderer, and basic metrics to demonstrate the ambient loop.

Stories (draft):
- 1.1 Project skeleton and monorepo scaffolding
- 1.2 File watcher ingest with debounce/coalescing
- 1.3 Downsample + Lab k=6 + ΔE2000 merge + role assignment
- 1.4 Halo Gradient renderer with cubic easing and minimum dwell
- 1.5 Config surface (JSON + Zod) with sane defaults
- 1.6 Metrics: purity, frame budget, drops, latency (overlay toggle)
- 1.7 Smoke test and 2-hour soak script

## Epic 2: Transition Engine & Guardrails

Goal: Ensure visual calmness and readability over long dwell times through disciplined transitions and safety rails.

Stories (draft):
- 2.1 Implement cubic easing library with parameterization and tests
- 2.2 Minimum dwell enforcement (≥20s) and transition duration controls (30–60s)
- 2.3 Rate limiting and burst coalescing in state queue
- 2.4 Derivative clamp to prevent abrupt visual changes
- 2.5 Night luminance clamp and configurable luminance floor/vignette behavior
- 2.6 Keyframe deduplication for near‑identical palettes
- 2.7 Motion caps across renderers with shared constraints module

## Epic 3: Flow‑Field Renderer & Visual Mappings

Goal: Introduce a low‑key particle renderer and establish visual mappings that communicate ambient cues without clutter.

Stories (draft):
- 3.1 Flow‑field particle renderer scaffold with buffer reuse
- 3.2 Mapping curves: temperature→warm bias/brightness; wind→velocity/curl
- 3.3 Mapping curves: humidity→saturation clamp/blur; clouds→noise opacity
- 3.4 Mapping cues: precipitation→streaks/float behavior; time→vignette/luminance floor
- 3.5 Global motion caps integration and parameter tuning for calmness
- 3.6 Developer toggle to compare Halo vs Flow‑Field for tuning sessions

## Epic 4: Dynamic Quality & Telemetry

Goal: Maintain smooth performance under varying load and provide visibility into purity and frame budget without polluting ambience.

Stories (draft):
- 4.1 Implement adaptive quality scaler (particle count/resolution/step size)
- 4.2 Telemetry collection: purity, frame budget, drops, latency with p95 tracking
- 4.3 Metrics overlay (dev‑only) with hotkey toggle; hidden by default
- 4.4 Backpressure signals from renderer to state queue to prevent overload
- 4.5 Persistence of tuning presets for test scenarios
- 4.6 Soak test harness updates to record metrics and export snapshot

## Epic 5: Weather Adapter (Feature Flag)

Goal: Provide a pluggable weather integration path while keeping MVP ambient‑only and privacy‑strict by default.

Stories (draft):
- 5.1 Define weather provider interface and normalized units schema
- 5.2 Implement provider adapter with 10‑minute cache, retry/backoff, and cache jitter
- 5.3 Feature flag gating for weather usage; default OFF
- 5.4 Integrate weather mappings into renderer when enabled; ensure graceful fallback when disabled/unavailable
- 5.5 Non‑linear mapping curves tuning with recorded fixtures
- 5.6 Error handling and metrics for provider latency, age, failures

## 6. Checklist Results Report

### Executive Summary

- **Project type**: Greenfield with UI/UX
- **Overall readiness**: 86%
- **Decision**: CONDITIONAL (resolve platform mismatch before dev start)
- **Critical blocking issues**: 1
- **Sections skipped**: All [[BROWNFIELD ONLY]] items

### Category Statuses

| Category                                | Status          | Critical Issues |
| --------------------------------------- | --------------- | --------------- |
| 1. Project Setup & Initialization       | On Track        | 0               |
| 2. Infrastructure & Deployment          | Needs Attention | 1               |
| 3. External Dependencies & Integrations | On Track        | 0               |
| 4. UI/UX Considerations                 | On Track        | 0               |
| 5. User/Agent Responsibility            | On Track        | 0               |
| 6. Feature Sequencing & Dependencies    | On Track        | 0               |
| 7. Risk Management (Brownfield)         | Skipped         | -               |
| 8. MVP Scope Alignment                  | On Track        | 0               |
| 9. Documentation & Handoff              | On Track        | 0               |
| 10. Post-MVP Considerations             | On Track        | 0               |

### Project-Specific Analysis (Greenfield)

- **Setup completeness**: Clear monorepo structure and local setup commands provided in `architecture.md` (Node 20, pnpm, Vite). Epic 1 includes scaffolding tasks. Minor: repo bootstrap details (workspace root `package.json`, base `tsconfig`) not explicitly documented.
- **Dependency sequencing**: Epics are correctly ordered (Foundation → Transitions → Flow-Field → Telemetry → Weather FF). Shared constraints and easing precede renderer usage.
- **MVP scope appropriateness**: Strong. Weather adapter feature-flagged OFF; focus on ingest → palette → transitions → two renderers + metrics.
- **Development timeline feasibility**: Feasible for MVP; risk hinges on ingest platform decision (see below).

### Critical Deficiencies

1. **Platform mismatch (BLOCKER)**: PRD assumes local Node file watcher (`chokidar`, FS ingest). `architecture.md` sets Web Demo (Vercel) with in-browser ingest via Web Worker (no FS watch). Decision required:
   - Option A: Commit to desktop/electron for MVP → keep FS watcher; update `architecture.md` accordingly.
   - Option B: Commit to web demo for MVP → update PRD FR1/FR2 to "client-side ingest via drag/drop or file input" and remove FS watcher dependency from MVP.

### Risk Assessment

- **R1: Platform decision churn** (High). Mitigation: Make decision now; update PRD+Architecture in sync. Impact: +0.5–1 day.
- **R2: WebGL2 availability variance** (Medium). Mitigation: Fallback path already defined; verify on target hardware. Impact: negligible.
- **R3: Palette purity gating/tuning** (Medium). Mitigation: Add fixture set + purity metric thresholds; include soak script (Epic 1.7). Impact: +0.5 day tuning.
- **R4: Frame budget at 60 FPS over 2h** (Medium). Mitigation: Enable dynamic quality scaler early (Epic 4.1); reuse buffers. Impact: included.
- **R5: Privacy posture (no EXIF)** (Low). Mitigation: Validate libraries do not auto-read EXIF; add test. Impact: negligible.

### MVP Completeness

- **Core features coverage**: Complete across ingest, palette, transitions, renderers, metrics.
- **Missing essentials**: None, conditional on platform choice.
- **Scope creep**: Controlled; weather FF is deferred; LED/TouchDesigner noted post-MVP.
- **True MVP vs over-engineering**: Balanced; metrics and guardrails are justified by soak stability goals.

### Implementation Readiness

- **Developer clarity score**: 8/10
- **Ambiguous requirements**: 3 (ingest platform, config hot-reload scope on web vs desktop, acceptance thresholds for purity/latency reporting)
- **Missing technical details**: 2 (workspace bootstrap specifics; CI YAML example)

### Recommendations

- **Must-fix before development**
  - Decide MVP platform (desktop FS watcher vs web demo ingest). Update PRD FR1/FR2/FR11 and `architecture.md` to match.
  - Document workspace bootstrap: root `package.json` workspaces, base `tsconfig`, Turborepo/pnpm selection.
- **Should-fix for quality**
  - Add CI example (GitHub Actions) for lint/test; pin versions already listed.
  - Define `config.json` Zod schema keys and defaults explicitly in `packages/core/config`.
  - Add small fixture set for palette purity tests and thresholds.
- **Consider for improvement**
  - Kiosk/desktop packaging note (Electron/Tauri) as near-term alternative path.
  - Expand metrics overlay with palette swatches for dev tuning.
- **Post-MVP deferrals**
  - Weather provider ON path and non-linear mapping curve tuning.
  - LED/TouchDesigner integration.

### Final Verdict

- **Decision**: CONDITIONAL — proceed after resolving the platform mismatch and minor doc additions above.

### Notes on Skipped Sections

- All [[BROWNFIELD ONLY]] checklist items were skipped (project is Greenfield).


## 7. Next Steps

### 7.1 UX Expert Prompt

"Design a minimal, calm fullscreen visual for Weather Aura that supports two renderers (Halo Gradient, low‑key Flow‑Field). Optimize legibility of hot/cold and windy/calm cues without overlays. Respect night luminance safety and avoid visual noise over long dwell times."

### 7.2 Architect Prompt

"Using this PRD, define a TypeScript monorepo architecture (`apps/renderer`, `apps/ingest`, `packages/core`) with a local‑first event bus, a Lab k‑means palette pipeline (k=6, ΔE2000 merge, role assignment), a guarded transition engine (cubic easing, min dwell, rate limits), PixiJS/WebGL2 renderer(s), Zod‑validated config, and a weather adapter interface behind a feature flag. Include metrics, dynamic quality scaling, and strict privacy posture (no EXIF)."


