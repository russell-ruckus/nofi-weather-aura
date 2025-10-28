# Project Brief: Weather Aura

## Executive Summary

- Weather Aura is an ambient, fullscreen visual that watches a folder for new photos, extracts their dominant colours, and transitions the display to the photo’s “aura,” optionally modulated by live weather for a supplied location.
- It solves static, disconnected ambient displays by generating living visuals that feel contextually “right” to the place/time, while staying calm and readable over long dwell times.
- Target users: People seeking a connection to a place, experiential/install teams.
- Key value: zero-maintenance ambience that feels “alive but not busy,” reliably communicates hot/cold and windy/calm, and runs smoothly with strong guardrails on brightness and motion.

## Problem Statement

- Static ambient visuals feel disconnected from context; they don’t adapt to the feeling of place/time. This leads to generic outputs and overly informational displays you can't feel.
- Raw color extraction often yields muddy, low-chroma palettes dominated by neutrals, degrading perceived quality. Without guardrails, visuals become either too busy or too flat.

## Proposed Solution

- Core loop: watch folder → downsample → Lab k-means (k=6) → merge within ΔE2000 → create keyframe {palette, optional weather, timestamp} → eased transition with rate limits and min dwell.
- Location: supplied-only via filename/folder convention or sidecar JSON; fallback to configured home; never use EXIF.
- Weather: pluggable provider with 10‑min cache + retry; enriches keyframes when location/time available.
- Renderers (v0.1-v0.2):
  - Halo Gradient: multi-stop radial/linear gradient; slow luminance “breath.”
  - Flow-Field Particles: low-key drift sampling palette; wind maps to velocity/angle.
- Visual mappings (defaults): temp→warm bias/brightness; wind→velocity/curl; humidity→saturation clamp/blur; clouds→noise opacity; precip→streaks/float; time→vignette/luminance floor.
- Guardrails: night luminance clamp; motion caps; min 20s dwell; transition 30–60s; palette quality gates (min chroma, anchor/accents, keep one outlier); dedupe near-duplicates.
- Config surface: paletteSize, transitionSec, minDwellSec, motion {maxVelocity,curl}, mapping ranges, location mode/fallback/sidecar pattern.
- Architecture: Ingest (Node/chokidar), Palette (Lab k-means), Weather service, State queue with coalescing + cubic easing, Renderer (Fullscreen Canvas/WebGL via PixiJS or p5.js). Start thin; extend to LED/TouchDesigner later.

### Applied Refinements (from critique)

- Palette: min-chroma threshold; CIEDE2000 merge; role assignment with weight caps.
- Location/Time: strict sidecar schema and filename validation; provenance tracking.
- Weather: normalized units; cache jitter; exponential backoff; non-linear mapping curves.
- Rendering/Perf: prefer PixiJS/WebGL2; precomputed gradients; buffer reuse; dynamic quality scaling.
- State: coalesce bursts; cubic in/out; derivative clamp; metrics for purity, budget, drops, latency.

## Target Users

- Primary: People seeking a connection to a place - want zero-maintenance ambience reflecting a live connection to a place; smooth motion; night-safe luminance
- Secondary: Experiential/Digital Signage Teams — rate-limited keyframes; weather-aware cues; remote config; performance headroom.

## Goals & Success Metrics

- Business Objectives
  - Increase perceived ambience quality; secure 3 paid installs by v0.3.
  - Deliver smooth, low-noise visuals distinct from static wallpapers.
  - Build modular stack enabling LED/audio expansions without rewrite.
- User Success Metrics
  - 95% of images yield clean palettes (purity score ≥0.8 median).
  - 0 dropped frames in 2‑hour soak on target hardware.
  - Blind A/B: hot/cold and windy/calm ≥80% accuracy.
  - “Alive but not busy” ≥4/5 after 2 hours in dim room.
- KPIs
  - Palette Purity ≥0.8 median; Frame budget ≤85% p95; Weather age ≤10 min median; Ingest→render p95 ≤2 s; Crash-free ≥99.5%/24 h.

## MVP Scope
- Core: watch ingest; palette pipeline (Lab k=6, ΔE2000 merge, role assignment); Halo Gradient + low-key Flow‑Field; cubicInOut; min dwell; dynamic quality scaler; config surface.
- Privacy: supplied-only location policy enforced; v0.1 ambient-only (no weather).
- Out of Scope: weather integration; HEIC; EXIF location; advanced overlays; LED/TouchDesigner; audio; multi-location; schedules; remote control; ops UI.
- Success: purity ≥0.8; 0 dropped frames; “alive not busy” ≥4/5; p95 ingest→render ≤2 s.

## Post‑MVP Vision
- v0.2–v0.3: weather-aware mappings; supplied-only location resolution; LED wall mapping.
- 1–2y: multi-location montage; scheduleable scenes; granular audio bed; presence-aware dimming; pro ops; plugin ecosystem.

## Technical Considerations
- Platforms: local web app + native watcher.
- Tech: PixiJS (WebGL2) + TypeScript front-end; Node.js TypeScript ingest/palette/weather; local-first; JSON/Zod config; optional SQLite later.
- Architecture: `apps/renderer`, `apps/ingest`, `packages/core`; event bus; provider adapters; schema validation; privacy: no EXIF location.

## Constraints & Assumptions

- Constraints: solo dev; small stack; local-first; 60 FPS; offline OK; no EXIF location.
- Assumptions: users supply location via filename/sidecar; target hardware handles WebGL2; weather keys available later; long-dwell prefer calm visuals.

## Risks & Open Questions

- Risks: palette mud; GPU contention; ambiguous locations; weather outages; burst ingest; privacy of paths.
- Open: min hardware spec; schema details; acceptable scaling variance; provider choice; ops view needs.
- Research: purity scoring; sun-altitude luminance vs schedules; curl-noise parameters across sizes.

## Appendices

- A. Research Summary — pending palette/weather/renderer profiling results.
- B. Stakeholder Input — pending curator and studio feedback.
- C. References — CIEDE2000; PixiJS/WebGL2; Chokidar; Zod; NOAA/Met Office/Open‑Meteo.

## Next Steps

1. Define sidecar schema and filename conventions; implement validator.
2. Build palette pipeline (downsample, min-chroma, Lab k-means, ΔE2000 merge, roles).
3. Implement renderer (PixiJS): Halo Gradient + Flow‑Field; easing, min dwell, motion caps.
4. Integrate ingest watcher; enqueue keyframes; transition logic; coalesce/debounce.
5. Add dynamic quality scaler; metrics (purity, frame budget, drops, latency).
6. Package config with Zod schema and defaults.
7. Soak test 2 h; tune performance and guardrails.
8. Prepare v0.2 weather adapter and cache behind feature flag.