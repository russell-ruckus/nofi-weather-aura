# Epic 5: Weather Adapter (Feature Flag)

Goal: Provide a pluggable weather integration path while keeping MVP ambient‑only and privacy‑strict by default.

Stories (draft):
- 5.1 Define weather provider interface and normalized units schema
- 5.2 Implement provider adapter with 10‑minute cache, retry/backoff, and cache jitter
- 5.3 Feature flag gating for weather usage; default OFF
- 5.4 Integrate weather mappings into renderer when enabled; ensure graceful fallback when disabled/unavailable
- 5.5 Non‑linear mapping curves tuning with recorded fixtures
- 5.6 Error handling and metrics for provider latency, age, failures
