# Epic 2: Transition Engine & Guardrails

Goal: Ensure visual calmness and readability over long dwell times through disciplined transitions and safety rails.

Stories (draft):
- 2.1 Implement cubic easing library with parameterization and tests
- 2.2 Minimum dwell enforcement (≥20s) and transition duration controls (30–60s)
- 2.3 Rate limiting and burst coalescing in state queue
- 2.4 Derivative clamp to prevent abrupt visual changes
- 2.5 Night luminance clamp and configurable luminance floor/vignette behavior
- 2.6 Keyframe deduplication for near‑identical palettes
- 2.7 Motion caps across renderers with shared constraints module
