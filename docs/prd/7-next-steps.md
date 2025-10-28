# 7. Next Steps

## 7.1 UX Expert Prompt

"Design a minimal, calm fullscreen visual for Weather Aura that supports two renderers (Halo Gradient, low‑key Flow‑Field). Optimize legibility of hot/cold and windy/calm cues without overlays. Respect night luminance safety and avoid visual noise over long dwell times."

## 7.2 Architect Prompt

"Using this PRD, define a TypeScript monorepo architecture (`apps/renderer`, `apps/ingest`, `packages/core`) with a local‑first event bus, a Lab k‑means palette pipeline (k=6, ΔE2000 merge, role assignment), a guarded transition engine (cubic easing, min dwell, rate limits), PixiJS/WebGL2 renderer(s), Zod‑validated config, and a weather adapter interface behind a feature flag. Include metrics, dynamic quality scaling, and strict privacy posture (no EXIF)."


