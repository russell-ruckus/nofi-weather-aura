# Weather Aura Fullstack Architecture Document

## Introduction
This document outlines the complete fullstack architecture for Weather Aura, including backend ingest/services, shared core libraries, and the frontend renderer. It is the single source of truth for AI-driven development, ensuring consistency across the stack and alignment with the PRD and UI/UX spec.

### Starter Template or Existing Project
N/A – Greenfield project. Monorepo to be scaffolded per PRD: `apps/renderer`, `apps/ingest`, `packages/core`.

### Change Log
| Date       | Version | Description                              | Author |
|------------|---------|------------------------------------------|--------|
| 2025-10-28 | 0.1     | Initial architecture scaffold from PRD    | Architect |

---

## High Level Architecture

### Technical Summary
Local-first TypeScript monorepo with Node-based ingest and a WebGL2 renderer (PixiJS). A local event bus connects ingest → state → renderer. Palette pipeline: downsample → Lab k-means (k=6) → ΔE2000 merge → role assignment. Transition engine enforces cubic easing, min dwell (≥20s), and rate limits with motion caps and night luminance clamp. Weather adapter is feature-flagged and pluggable with cache/retry. Config is Zod-validated JSON. Metrics include purity, frame budget, drops, latency.

### Platform and Infrastructure Choice
**Decision: Desktop (Electron)**
- Packaged desktop app using Electron (Node + Chromium).
- Ingest runs as a Node process with filesystem access via `chokidar`.
- Local-first; no cloud hosting required for MVP.
- Weather adapter remains feature-flagged and OFF.

### Repository Structure
**Structure:** Monorepo (per PRD)
**Tool:** npm workspaces or Turborepo
**Packages/Apps:** `apps/renderer`, `apps/ingest`, `packages/core` (shared types, palette, state, easing, constraints, config, weather interfaces)

### High Level Architecture Diagram
```mermaid
graph TD
    W[Watch Folder] --> D[Downsample]
    D --> K[Lab k=6]
    K --> M[ΔE2000 Merge]
    M --> R[Role Assignment]
    R --> KF[Keyframe {palette, weather?, ts}]
    KF --> Q[State Queue (coalesce, clamp, dedupe)]
    Q --> T[Transition Engine (cubic, dwell ≥20s, caps)]
    T --> V[Renderer (PixiJS/WebGL2)]
    V -.dev hotkey .-> O[Metrics Overlay]
    CFG[config.json (Zod)] -.reload .-> V
    WA[Weather Adapter (FF OFF)] -.optional.-> KF
```

### Architectural Patterns
- **Local-First Evented Architecture:** Ingest produces keyframes to a local bus; renderer consumes with back-pressure. _Rationale:_ Privacy, offline operation, decoupling.
- **Functional Core / Imperative Shell:** Pure functions for palette/transition logic; thin IO wrappers around file system/render loop. _Rationale:_ Testability and stability under long runs.
- **Repository/Adapter Pattern:** Weather provider behind interface with cache/retry. _Rationale:_ Pluggability and strict privacy defaults.
- **Constraint-Driven Rendering:** Shared constraints module caps motion and luminance. _Rationale:_ UX guarantees regardless of input volatility.

---

## Tech Stack

| Category | Technology | Version | Purpose | Rationale |
|---|---|---|---|---|
| Frontend Language | TypeScript | 5.x | Type safety for renderer | Shared types across mono |
| Frontend Framework | Custom + PixiJS (WebGL2) | 7.x | Fullscreen ambient rendering | Performance headroom |
| UI Library | None (overlay minimal) | - | Dev metrics overlay only | Keep ambient clean |
| State Management | Lightweight store (custom or Zustand) | latest pinned | Renderer + metrics state | Minimal surface |
| Backend Language | TypeScript (Node) | 20.x | Ingest + pipeline | Single-language stack |
| Backend Framework | Node script + modular services | - | File watcher, palette, queue | Simplicity, control |
| API Style | Local event bus | - | In-process communication | Low latency, offline |
| Database | None (MVP) | - | Ephemeral runtime state | Simplicity; no persistence needed |
| Cache | In-memory | - | Weather cache (FF) | Fast, simple |
| File Storage | Local FS | - | Watched folder ingest | Local-first |
| Auth | N/A (MVP) | - | No users | Not required |
| Frontend Testing | Vitest + Playwright (smoke) | pinned | Unit + smoke | Fast dev cycles |
| Backend Testing | Vitest | pinned | Unit/integration | TypeScript-friendly |
| E2E Testing | Playwright (smoke only) | pinned | Renderer start/fallback | Guard regressions |
| Build Tool | tsup/tsc + Vite | pinned | Build Node libs + renderer | Speed + TS |
| Bundler | Vite | pinned | Renderer bundling | Dev speed |
| IaC | N/A (desktop) | - | Local packaging | Not cloud-first |
| CI/CD | GitHub Actions (lint/test) | pinned | Basic checks | Quality gate |
| Monitoring | Local metrics overlay/logs | - | Purity, frame budget, drops, latency | Offline visibility |
| Logging | pino (dev) | pinned | Structured logs | Low overhead |
| CSS Framework | None (renderer), Tailwind for overlay optional | pinned | Overlay styling | Fast iteration |

---

## Data Models (Conceptual)

### Keyframe
**Purpose:** Snapshot of visual inputs to drive transitions.

**Key Attributes:**
- palette: Role-assigned colors (Lab + sRGB)
- weather?: Normalized units when FF ON
- timestamp: ISO string

### PaletteRole
**Purpose:** Role metadata for colors.

**Key Attributes:**
- role: anchor | accent | outlier
- chroma, lightness, weight

---

## Components

### Ingest Service
**Responsibility:** Watch folder, downsample, extract palette, role assign, emit keyframes.
**Interfaces:** File system watcher; Event bus publish.
**Dependencies:** `packages/core` (palette, color utils, ΔE2000, k-means).

### State & Transition Engine
**Responsibility:** Queue with coalescing, derivative clamps, dwell enforcement, cubic easing.
**Interfaces:** Subscribe to keyframes; expose current render state.
**Dependencies:** `packages/core` easing, constraints.

### Renderer (Halo, Flow-Field)
**Responsibility:** Render visuals with caps, night luminance clamp, dynamic quality scaler.
**Interfaces:** Consume render state; expose metrics.
**Dependencies:** PixiJS/WebGL2; `packages/core` constraints.

### Weather Adapter (Feature‑Flagged)
**Responsibility:** Optional provider with 10‑min cache + retry/backoff; normalized units.
**Interfaces:** `IWeatherProvider` getWeather(location) → normalized payload.

---

## Unified Project Structure
```
weather_aura/
├── apps/
│   ├── renderer/
│   │   ├── src/
│   │   │   ├── main.ts
│   │   │   ├── renderers/
│   │   │   │   ├── halo-gradient/
│   │   │   │   └── flow-field/
│   │   │   ├── overlay/
│   │   │   └── state/
│   │   └── vite.config.ts
│   └── ingest/
│       ├── src/
│       │   ├── watcher/
│       │   ├── palette/
│       │   └── bus/
│       └── tsconfig.json
├── packages/
│   └── core/
│       ├── src/
│       │   ├── color/
│       │   ├── palette/
│       │   ├── state/
│       │   ├── easing/
│       │   ├── constraints/
│       │   ├── config/
│       │   └── weather/
│       └── package.json
├── docs/
│   ├── prd.md
│   ├── front-end-spec.md
│   └── architecture.md
└── package.json
```

---

## Development Workflow

### Local Setup
```bash
# Prerequisites
node@20
pnpm@9 (or npm)

# Install
pnpm install

# Dev (desktop)
# Run renderer dev server and Electron shell (scripts to be added in repo)
# Example:
# pnpm dev:desktop

# Test
pnpm test
```

### Environment Configuration
```bash
# Frontend (.env.local)
VITE_METRICS_OVERLAY_HOTKEY=M

# Shared
WEATHER_FEATURE_FLAG=false
```

---

## Deployment Architecture
Desktop packaging with Electron; distribution via platform installers (dmg/exe/AppImage). CI runs lint/test on pushes; release pipeline builds signed installers.

### Desktop Mode
- Ingest: Native filesystem watcher (`chokidar`) monitors configured folder(s).
- Storage: Local filesystem for watched inputs; runtime state in memory.
- Privacy: No network requirement; strictly no EXIF location access.
- Limits: Guarded by dynamic quality scaler and motion caps.
- Fallback: If WebGL2 unavailable → display message and minimal CSS gradient.

---

## Security and Performance
- Input validation at API boundaries (config JSON via Zod); no EXIF access.
- CSP for web builds; secure file IO handling; no secrets required.
- Performance targets: 60 FPS; frame budget ≤ 85% p95; purity ≥ 0.8.

---

## Testing Strategy
- Unit tests: palette pipeline, easing, constraints.
- Integration: ingest → keyframe → state queue.
- Smoke: renderer start, WebGL2 fallback.

---

## Tech Stack — Pinned Versions

| Category | Technology | Version | Purpose |
|---|---|---|---|
| Runtime | Node.js | 20.17.0 | Stable LTS |
| Language | TypeScript | 5.6.3 | Type safety |
| Renderer | pixi.js | 8.1.7 | WebGL2 rendering |
| Bundler | Vite | 5.4.9 | Dev/build |
| Builder (Node libs) | tsup | 8.1.0 | Library builds |
| Validation | zod | 3.23.8 | Config schema |
| Watcher | chokidar | 3.6.0 | FS events |
| Store (overlay) | zustand | 4.5.4 | Minimal state |
| Logger | pino | 9.2.0 | Structured logs |
| Tests (unit) | vitest | 2.1.3 | Unit/integration |
| Tests (e2e) | @playwright/test | 1.48.2 | Smoke |

Note: Pin in `package.json` without carets.

---

## Component Diagram

```mermaid
graph TD
  subgraph apps/ingest
    FW[File Watcher]
    DS[Downsample]
    KM[Lab k=6]
    DE[ΔE2000 Merge]
    RA[Role Assign]
  end

  subgraph packages/core
    CU[Color Utils]
    EZ[Cubic Easing]
    CT[Constraints]
    CF[Config (Zod)]
    IF[IWeatherProvider]
  end

  subgraph apps/renderer
    ST[State Queue]
    TR[Transition Engine]
    HG[Halo Gradient]
    FF[Flow-Field]
    MO[Metrics Overlay]
  end

  FW-->DS-->KM-->DE-->RA-->ST
  ST-->TR-->HG
  ST-->TR-->FF
  MO-.reads.->ST
  CF-.reload.->ST
  IF-.optional.->ST
  CU-.used by.->KM
  EZ-.used by.->TR
  CT-.caps.->TR
```

---

## Core Workflows

### Ingest → Render Sequence

```mermaid
sequenceDiagram
  participant FS as File System
  participant ING as Ingest
  participant CORE as Core(State/Trans)
  participant REN as Renderer

  FS->>ING: file create/change
  ING->>ING: downsample → k=6 → ΔE2000 → roles
  ING->>CORE: publish Keyframe
  CORE->>CORE: coalesce, dedupe, clamp derivatives
  CORE->>REN: next state via cubic easing (≥20s dwell)
  REN-->>REN: render frame, apply motion/luminance caps
  REN->>MO: update metrics (purity, budget, drops, latency)
```

### Config Reload Sequence

```mermaid
sequenceDiagram
  participant DEV as Dev
  participant CFG as config.json
  participant CORE as Core(State/Trans)
  participant REN as Renderer

  DEV->>CFG: edit and save
  CFG->>CORE: reload + Zod validate
  alt valid
    CORE->>REN: apply updated params predictably
  else invalid
    CORE-->>DEV: surface validation error (console)
  end
```

---

## Database Schema
N/A (MVP). No persistence layer; runtime state only. Future: record fixtures for mapping tuning.

---

## Next Steps
- Confirm platform target (desktop vs web demo).
- Scaffold monorepo and core packages.
- Implement Epic 1: Foundation & Core Loop.


