# Weather Aura UI/UX Specification

## Introduction

This document defines the user experience goals, information architecture, user flows, and visual design specifications for Weather Aura's user interface. It serves as the foundation for visual design and frontend development, ensuring a cohesive and user‑centered experience.

### Overall UX Goals & Principles

#### Target User Personas
- **Ambient Display Owner:** Home/studio users who want a calm, always‑on visual that feels contextually right without interaction.
- **Developer/Tuner (internal):** Uses metrics overlay and controls to validate purity, performance, and stability during tuning sessions.

#### Usability Goals
- **Zero‑maintenance:** Runs unattended for long dwell times without intervention.
- **Calm legibility:** Communicate hot/cold and windy/calm at a glance; never busy.
- **Night‑safe:** Enforce luminance floor and vignette for dark environments.
- **Predictable changes:** Minimum 20s dwell, 30–60s transitions, cubic easing.
- **Local‑first privacy:** No EXIF location access; supplied‑only location signals.

#### Design Principles
1. **Calm by default:** Subtle motion, capped derivatives, night‑safe luminance.
2. **Legibility over spectacle:** Clear thermal/wind cues without overlays.
3. **Stability first:** Minimum dwell, controlled transitions, dedupe near‑duplicate states.
4. **Ambient‑only surface:** Fullscreen canvas is the UI; overlays are dev‑only and temporary.
5. **Deterministic configuration:** File‑based JSON with validation and clear defaults.

### Change Log

| Date       | Version | Description               | Author |
|------------|---------|---------------------------|--------|
| 2025‑10‑28 | 0.1     | Initial specification     | UX     |

## Information Architecture (IA)

### Site Map / Screen Inventory

```mermaid
graph TD
    A[App Start] --> B[Fullscreen Renderer (PixiJS/WebGL2)]
    B --> C{Renderer}
    C --> C1[Halo Gradient]
    C --> C2[Flow‑Field Particles]
    B -. dev hotkey .-> D[Metrics Overlay]
    B -. file watch .-> E[Ingest Pipeline]
    E --> F[Keyframe {palette, weather?, ts}]
    F --> B
    B -. config reload .-> G[Config JSON (Zod‑validated)]
```

### Navigation Structure

- **Primary Navigation:** None (ambient mode). Fullscreen canvas.
- **Secondary Navigation:** None. Dev‑only hotkeys for overlay and renderer swap.
- **Breadcrumb Strategy:** Not applicable.

## User Flows

### Ingest → Keyframe → Transition → Render
**User Goal:** Maintain calm, contextually correct ambience as new photos arrive.

**Entry Points:** File watcher detects new/changed image.

**Success Criteria:** Transition completes smoothly (30–60s), purity maintained, no dropped frames, motion caps respected.

```mermaid
graph TD
    W[Watch Folder] --> D[Downsample]
    D --> K[Lab k=6]
    K --> M[ΔE2000 Merge]
    M --> R[Role Assignment]
    R --> KF[Create Keyframe]
    KF --> Q[State Queue (coalesce, clamp)]
    Q --> T[Transition Engine (cubic, dwell ≥20s)]
    T --> V[Renderer Update]
```

**Edge Cases & Error Handling:**
- Invalid image → skip with metric increment; no visual glitch.
- Near‑duplicate palette → dedupe; extend dwell.
- Burst of files → coalesce; apply back‑pressure.

**Notes:** Weather mappings are feature‑flagged (OFF by default). When ON, normalized units modulate parameters.

### Toggle Metrics Overlay (Dev‑only)
**User Goal:** Inspect purity, frame budget, drops, latency without polluting ambience.

**Entry Points:** Hotkey (e.g., `M`).

**Success Criteria:** Overlay appears within 150 ms; text legible AA+; no FPS dip.

```mermaid
graph TD
    U[Hotkey Press] --> O[Overlay Visible]
    O --> R1[Read Metrics]
    U -->|Toggle| OX[Overlay Hidden]
```

**Edge Cases & Error Handling:**
- Overlay timeout (optional) to auto‑hide after inactivity in demos.
- If WebGL not available → graceful fallback message.

### Edit Config and Apply
**User Goal:** Change dwell, motion caps, renderer choice, mapping ranges.

**Entry Points:** Edit `config.json`; app detects change.

**Success Criteria:** Validation passes, predictable application, clear error if invalid.

```mermaid
graph TD
    E[Edit config.json] --> Z[Zod Validate]
    Z -->|pass| RL[Hot Reload Apply]
    Z -->|fail| ERR[Surface Error to Dev Console]
```

### Renderer Switch (Dev‑only)
**User Goal:** Compare Halo vs Flow‑Field during tuning.

**Entry Points:** Hotkey (e.g., `R`) or config flag.

**Success Criteria:** Switch respects motion caps; no disruptive jump; state preserved.

## Wireframes & Mockups

**Primary Design Files:** TBD (Figma link)

### Key Screen Layouts

#### Fullscreen Renderer
**Purpose:** Primary ambient output.

**Key Elements:**
- WebGL2 canvas filling viewport
- Night‑safe vignette/luminance floor
- Hidden cursor; OS chrome suppressed in kiosk

**Interaction Notes:** Non‑interactive runtime.

**Design File Reference:** TBD

#### Metrics Overlay (Dev‑only)
**Purpose:** Inspect runtime metrics without polluting ambience.

**Key Elements:**
- Top‑left unobtrusive panel; semi‑transparent dark backdrop
- Sections: Purity, Frame Budget, FPS/Drops, Latency; optional Palette swatches
- Small monospace text; high contrast; update at 1–2 Hz

**Interaction Notes:** Toggle via hotkey; fade in/out 150 ms; no pointer capture.

**Design File Reference:** TBD

## Component Library / Design System

**Design System Approach:** Minimal, renderer‑first. Only a handful of overlay/developer components; no broad app shell.

### Core Components

#### FullscreenCanvasRoot
**Purpose:** Initialize PixiJS/WebGL2, manage resize, DPR scaling.

**Variants:** None.

**States:** WebGL2 available | fallback.

**Usage Guidelines:** Must preserve 60 FPS; avoid layout thrash; reuse buffers.

#### HaloGradientRenderer
**Purpose:** Render multi‑stop gradient influenced by palette roles; smooth transitions.

**Variants:** Quality levels via dynamic scaler.

**States:** Transitioning | Dwell.

**Usage Guidelines:** Precompute gradients; avoid banding; color space in Lab->sRGB with care.

#### FlowFieldRenderer
**Purpose:** Low‑key particle flow with velocity/curl influenced by wind mapping.

**Variants:** Particle count/resolution.

**States:** Transitioning | Dwell.

**Usage Guidelines:** Cap motion; respect global constraints; reuse buffers.

#### MetricsOverlay
**Purpose:** Display developer metrics unobtrusively.

**Variants:** Compact | Detailed.

**States:** Shown | Hidden.

**Usage Guidelines:** Do not drop below target FPS; AA contrast; throttle updates.

#### HotkeyHandler
**Purpose:** Toggle overlay; switch renderer; dev toggles.

**Variants:** None.

**States:** Idle | Handling.

**Usage Guidelines:** Centralize key bindings; avoid conflicts.

## Branding & Style Guide

**Brand Guidelines:** Minimalist ambient brand (no persistent UI in runtime).

### Color Palette (UI elements only; visuals derive from photo palette)

| Color Type | Hex Code | Usage |
|---|---|---|
| Primary | #0F172A | Overlay background (90% opacity) |
| Secondary | #94A3B8 | Secondary text/dividers |
| Accent | #22D3EE | Dev highlights/active metric |
| Success | #22C55E | Positive states |
| Warning | #F59E0B | Cautions |
| Error | #EF4444 | Validation/errors |
| Neutral | #E2E8F0,#CBD5E1,#334155 | Text/borders/backgrounds |

### Typography

- **Primary:** Inter, ui‑sans‑serif, system‑ui
- **Secondary:** System UI
- **Monospace:** ui‑monospace, SFMono‑Regular, Menlo, Consolas

#### Type Scale (overlay)

| Element | Size | Weight | Line Height |
|---|---|---|---|
| H1 | 20px | 700 | 1.3 |
| H2 | 16px | 600 | 1.3 |
| Body | 13px | 400 | 1.4 |
| Small | 11px | 400 | 1.4 |

### Iconography

**Icon Library:** None required; optional minimal icons (e.g., Heroicons) for dev overlay.

**Usage Guidelines:** Keep subtle; prioritize text clarity.

### Spacing & Layout

**Grid System:** Freeform full‑bleed canvas; overlay uses 8‑px spacing scale.

**Spacing Scale:** 4/8/12/16/24 px increments for overlay.

## Accessibility Requirements

**Standard:** WCAG 2.2 AA for any textual overlay.

**Key Requirements**

**Visual:**
- Contrast ratios ≥ 4.5:1 for text
- Visible focus states in overlay
- Scalable text (OS zoom); no text in ambient runtime

**Interaction:**
- Keyboard navigation for overlay (when focused)
- Screen reader labels for overlay sections
- Touch targets ≥ 40×40 px if touch is present

**Content:**
- Clear headings; concise labels
- No persistent content in ambient mode

**Testing Strategy:** Axe DevTools on overlay; manual keyboard pass; color contrast checks.

## Responsiveness Strategy

### Breakpoints

| Breakpoint | Min Width | Max Width | Target Devices |
|---|---|---|---|
| Mobile | 320px | 767px | Phones (dev overlay only) |
| Tablet | 768px | 1023px | Tablets (dev overlay only) |
| Desktop | 1024px | 1919px | Laptops/Desktops |
| Wide | 1920px | - | TVs/Kiosks |

### Adaptation Patterns

**Layout Changes:** Canvas scales to fill viewport; overlay stacks vertically on small screens, grid on desktop.

**Navigation Changes:** None; hotkeys consistent.

**Content Priority:** Always prioritize ambient visuals; overlay is temporary and compact.

**Interaction Changes:** Touch overlay controls are larger on small devices.

## Animation & Micro‑interactions

**Motion Principles:**
- Use cubic in/out easing; no elastic/bounce.
- Minimum dwell ≥ 20s; transitions 30–60s, capped derivatives.
- Global motion caps shared across renderers.

**Key Animations:**
- **Palette Transition:** Interpolate colors/weights (30–60s, cubic).
- **Overlay Toggle:** Fade in/out (150 ms, ease‑out), no parallax.
- **Flow‑Field Tuning:** Subtle changes to velocity/curl within caps.

## Performance Considerations

**Performance Goals**
- **Page Load:** Initialize canvas and show first frame ≤ 2 s p95.
- **Interaction Response:** Overlay toggle ≤ 150 ms.
- **Animation FPS:** 60 FPS with frame budget ≤ 85% p95 during 2‑hour soak.

**Design Strategies**
- Precompute gradients; reuse GPU buffers; dynamic quality scaler.
- Throttle overlay updates (1–2 Hz) to avoid main‑thread pressure.
- Back‑pressure from renderer to state queue to prevent overload.
- Graceful WebGL2 fallback messaging.

## Next Steps

### Immediate Actions
1. Review spec with stakeholders.
2. Wireframe overlay states in Figma and link here.
3. Define hotkey map and finalize motion tokens.
4. Handoff to architecture for component/API contracts.

### Design Handoff Checklist
- [ ] All user flows documented
- [ ] Component inventory complete
- [ ] Accessibility requirements defined
- [ ] Responsive strategy clear
- [ ] Brand guidelines incorporated
- [ ] Performance goals established

## Checklist Results

TBD after running the UI/UX checklist against this spec.


