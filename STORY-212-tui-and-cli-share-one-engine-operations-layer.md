# STORY-212 — TUI and CLI share one engine operations layer

🟢 `complete` · [[story|Stories]] · 2026-07-16 · agent · edited 2026-07-17

> **Related to** [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16) 🟡

## Value

As a lazyspec developer, document operations live in one engine layer: TUI and CLI call the same code, and wiring a new backend touches one place (CONVENTION principle 3).

## Acceptance Criteria

- AC1: no `crate::cli::` import remains anywhere under `src/tui/`. ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F2)
- AC2: create/link/delete/update/fix operation functions live in an `engine::ops` (or equivalent) module; CLI and TUI are thin callers.
- AC3: backend store construction goes through `build_registry`/a shared helper — the ClickUp token+store block exists exactly once. ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F7)
- AC4: behavior unchanged: existing CLI/TUI integration tests pass unmodified (mechanical hoist, no semantics change).

## Out of scope

Engine stderr warnings routing to TUI warnings panel ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F3) — needs [[STORY-163|STORY-163-route-fetch-warnings-to-the-tui-warnings-panel]]'s panel plumbing; separate story.

---

## Relations

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-300|ITERATION-300-hoist-doc-ops-into-engine-ops-layer-and-dedupe-store-wiring]] Hoist doc ops into engine ops layer and dedupe store wiring

**Related to**

- 🟡 [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16)

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_018["AUDIT-018 Codebase health: high-priority solvable issues (2026-07-16)"]
  ITERATION_300["ITERATION-300 Hoist doc ops into engine ops layer and dedupe store wiring"]
  STORY_212["STORY-212 TUI and CLI share one engine operations layer"]
  STORY_212 -->|related-to| AUDIT_018
  ITERATION_300 -->|implements| STORY_212
  style STORY_212 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-212-tui-and-cli-share-one-engine-operations-layer.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-212-tui-and-cli-share-one-engine-operations-layer.md) · mirror, do not edit here</sub>
