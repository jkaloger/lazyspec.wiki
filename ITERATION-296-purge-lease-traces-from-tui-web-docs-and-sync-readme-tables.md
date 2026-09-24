# ITERATION-296 — Purge lease traces from TUI-web-docs and sync README tables

🟢 `complete` · [[iteration|Iterations]] · 2026-07-16 · agent · edited 2026-07-16

> **Implements** [[STORY-208|STORY-208-remove-the-lease-subsystem]] Remove the lease subsystem 🟢

## Objective

Purge lease traces from TUI/web/docs; sync README command + keybind tables to shipped surface.

## Satisfies

[[STORY-208|STORY-208-remove-the-lease-subsystem]] AC5, AC6.

## Context

- Blocked by: lease engine/CLI removal iteration (must land first).
- TUI: `src/tui/state/app.rs` (`FieldPath::CoordinationLeaseDuration`), `src/tui/views/panels.rs` (config-panel row + edit path)
- Web: `src/web/server.rs` (any lease/coordination surfacing)
- Docs: `README.md` (lease/coordination refs incl. hook snippets :372-392; command table :262-289; keybind table :156-171), `CHANGELOG.md`
- Drift detail: [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F8 (missing commands: fetch, config, convention, skills, completions, `fix --renumber/--type`; missing keys: s p a x g G Space Tab per `src/tui/views/keybinds.rs:350-410`)

## Tasks

1. Remove TUI coordination field + panel row + edit path.
2. Remove web lease surfacing (if any remains post engine removal).
3. README: strip lease/claim/heartbeat/coordination; add missing command rows; sync keybind table from keybinds.rs registry.
4. CHANGELOG: breaking-change note + orphaned-refs prune one-liner ([[RFC-061|RFC-061-remove-residual-orchestration-leases-claiming-heartbeat]] Migration).
5. `cargo build && cargo test`.

## Out of scope

Any engine/CLI code (prior iteration). New README sections beyond table sync.

## Verification

`grep -i "lease\|coordination" README.md src/tui src/web` → zero hits. Keybind table rows == `bind!` entries in keybinds.rs.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-295|ITERATION-295-remove-lease-engine-cli-commands-gates-and-coordination-config]] Remove lease engine, CLI commands, gates, and coordination config

**Implements**

- 🟢 [[STORY-208|STORY-208-remove-the-lease-subsystem]] Remove the lease subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_295["ITERATION-295 Remove lease engine, CLI commands, gates, and coordination config"]
  ITERATION_296["ITERATION-296 Purge lease traces from TUI-web-docs and sync README tables"]
  STORY_208["STORY-208 Remove the lease subsystem"]
  ITERATION_296 -->|implements| STORY_208
  ITERATION_295 -->|blocks| ITERATION_296
  style ITERATION_296 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-296-purge-lease-traces-from-tui-web-docs-and-sync-readme-tables.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-296-purge-lease-traces-from-tui-web-docs-and-sync-readme-tables.md) · mirror, do not edit here</sub>
