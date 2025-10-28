# Epic 4: Dynamic Quality & Telemetry

Goal: Maintain smooth performance under varying load and provide visibility into purity and frame budget without polluting ambience.

Stories (draft):
- 4.1 Implement adaptive quality scaler (particle count/resolution/step size)
- 4.2 Telemetry collection: purity, frame budget, drops, latency with p95 tracking
- 4.3 Metrics overlay (dev‑only) with hotkey toggle; hidden by default
- 4.4 Backpressure signals from renderer to state queue to prevent overload
- 4.5 Persistence of tuning presets for test scenarios
- 4.6 Soak test harness updates to record metrics and export snapshot
