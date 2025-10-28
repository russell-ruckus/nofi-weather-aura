# 4. Technical Assumptions

- Repository Structure: Monorepo (`apps/renderer`, `apps/ingest`, `packages/core`).
- Service Architecture: Local‑first app + Node.js services; event bus connects ingest→state→renderer; weather as adapter.
- Languages/Frameworks: TypeScript across Node and frontend; PixiJS (WebGL2) for rendering; chokidar for watching; Zod for config.
- Testing Requirements: Unit + integration on core modules (palette pipeline, state/transition), smoke tests for renderer startup.
- Additional Assumptions: Precomputed gradients and buffer reuse; dynamic quality scaler; normalized weather units and non‑linear mapping curves (post‑MVP feature‑flagged).
