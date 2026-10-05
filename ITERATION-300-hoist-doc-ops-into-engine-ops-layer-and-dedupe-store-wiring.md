# ITERATION-300 — Hoist doc ops into engine ops layer and dedupe store wiring

🟢 `complete` · [[iteration|Iterations]] · 2026-07-16 · agent · edited 2026-07-17

> **Implements** [[STORY-212|STORY-212-tui-and-cli-share-one-engine-operations-layer]] TUI and CLI share one engine operations layer 🟢

## Objective

Hoist doc ops (create/link/delete/update/fix) from CLI into engine ops layer; TUI stops importing `crate::cli`; store wiring deduped through registry.

## Satisfies

[[STORY-212|STORY-212-tui-and-cli-share-one-engine-operations-layer]] AC1, AC2, AC3, AC4.

## Context

- Blocked by: lease removal (main.rs gates), mutation fixes + --json iterations (same files).
- Findings: [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F2, F7
- TUI import sites: `src/tui/state/app.rs:2450,2503,2528,2554,2613,2894,3173`, `src/tui/infra/event_loop.rs:902`
- Dup store wiring: `src/cli/create.rs:132,157,181,324`, `src/cli/update.rs:94-118`, `src/cli/delete.rs:33-50`, `src/cli/link.rs:660`, `src/tui/infra/event_loop.rs:186,596`; registry: `src/engine/store_dispatch.rs:2289` `build_registry`
- Convention: CONVENTION principle 3, 6; [[DICTUM-003|DICTUM-003-module-structure]] (module structure); web layer header `src/web/routes.rs:3` = target discipline

## Tasks

1. New `engine::ops` module; move op fns (no clap types in signatures — mechanical).
2. Rewire CLI + TUI callers; delete TUI `crate::cli::` imports.
3. Shared write-store helper (ClickUp token block ×1) in store_dispatch; route create.rs GitHub branches through registry.
4. `cargo test` — existing integration tests pass unmodified (AC4).

## Out of scope

Engine stderr/warnings routing ([[STORY-212|STORY-212-tui-and-cli-share-one-engine-operations-layer]] out-of-scope). Behavior changes. `cli::fix::run_human` human-formatting stays CLI-side; move only the op core.

## Verification

`grep -rn "crate::cli" src/tui/` → zero. ClickUp token-load block appears once in src/.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-295|ITERATION-295-remove-lease-engine-cli-commands-gates-and-coordination-config]] Remove lease engine, CLI commands, gates, and coordination config
- 🟢 [[ITERATION-299|ITERATION-299-add-json-to-delete-link-unlink-ignore-unignore]] Add --json to delete, link, unlink, ignore, unignore

**Implements**

- 🟢 [[STORY-212|STORY-212-tui-and-cli-share-one-engine-operations-layer]] TUI and CLI share one engine operations layer

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_295["ITERATION-295 Remove lease engine, CLI commands, gates, and coordination config"]
  ITERATION_299["ITERATION-299 Add --json to delete, link, unlink, ignore, unignore"]
  ITERATION_300["ITERATION-300 Hoist doc ops into engine ops layer and dedupe store wiring"]
  STORY_212["STORY-212 TUI and CLI share one engine operations layer"]
  ITERATION_300 -->|implements| STORY_212
  ITERATION_295 -->|blocks| ITERATION_300
  ITERATION_299 -->|blocks| ITERATION_300
  style ITERATION_300 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-300-hoist-doc-ops-into-engine-ops-layer-and-dedupe-store-wiring.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/iterations/ITERATION-300-hoist-doc-ops-into-engine-ops-layer-and-dedupe-store-wiring.md) · mirror, do not edit here</sub>
