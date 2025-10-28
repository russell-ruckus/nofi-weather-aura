# 1. Goals and Background Context

## 1.1 Goals

- Deliver a zero‑maintenance, fullscreen ambient display that transitions to each photo’s "aura" smoothly and calmly.
- Produce clean, high‑quality palettes via Lab k‑means with quality gates and role assignment.
- Communicate hot/cold and windy/calm cues legibly over long dwell times without becoming busy.
- Guarantee night‑safe luminance, capped motion, and stable transitions with min dwell and easing.
- Run local‑first, offline‑OK, with strict privacy (no EXIF location usage).
- Establish a modular stack enabling post‑MVP weather awareness and LED/TouchDesigner expansion.
- Meet MVP success targets for purity, performance, and soak stability.

## 1.2 Background Context

Static ambient visuals often feel disconnected from place/time and degrade into either overly busy motion or flat, muddy color. Weather Aura addresses this by continuously ingesting new photos from a watched folder, extracting a clean palette (Lab space, ΔE2000 merging, role assignment), and rendering a living visual that feels contextually "right" to the moment. A guarded transition engine (cubic easing, rate limits, min dwell) and strict palette quality gates maintain calmness and readability during long dwell times. The system is local‑first with a clear privacy posture (no EXIF location). Post‑MVP, a pluggable weather layer modulates visuals with normalized mappings and caching.

## 1.3 Change Log

| Date       | Version | Description                              | Author    |
|------------|---------|------------------------------------------|-----------|
| 2025-10-28 | 0.1     | Initial draft generated from project brief | PM Agent |
