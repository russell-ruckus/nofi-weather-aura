# 2. Requirements

## 2.1 Functional Requirements (FR)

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

## 2.2 Non‑Functional Requirements (NFR)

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
