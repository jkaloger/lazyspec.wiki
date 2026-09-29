# ITERATION-288 — Normalize ClickUp status names to lowercase at ingest

🟢 `complete` · [[iteration|Iterations]] · 2026-07-09 · unknown · edited 2026-07-10

> **Implements** [[STORY-201|STORY-201-task-status-colours-derived-from-clickup]] Task status colours derived from ClickUp 🟢

## Objective

Lowercase ClickUp status names at ingest → lifecycle states, colour-map keys match task-payload casing → "Closed" colour resolves.

## Satisfies

[[STORY-201|STORY-201-task-status-colours-derived-from-clickup]] (status colour resolution, closed-status gap).

## Context

- Story: [[STORY-201|STORY-201-task-status-colours-derived-from-clickup]]. Prior work: [[ITERATION-283|ITERATION-283-clickup-status-colour-capture-cache-resolver]] (resolver), [[ITERATION-277|ITERATION-277-populate-type-lifecycle-from-bound-list-status-set]] (lifecycle from List statuses).
- Bug: ClickUp `list_statuses` return display casing ("Closed"); task payload `status.status` lowercase ("closed"). `derive_lifecycle` + `derive_status_colors` store verbatim → `StatusColors::get` (case-sensitive) miss → TUI fallback miss → white not green.
- Touch: `src/engine/clickup_cache.rs` (`derive_lifecycle`, `derive_status_colors`).
- Convention: docs/convention (engine layer, no I/O assumptions).

## Tasks

1. Test-first: mixed-case `ClickupStatus` input ("Closed") → `derive_lifecycle` states lowercase, `derive_status_colors` keys lowercase.
2. Lowercase `s.status` in both fns.
3. `cargo test`. Manual: sync → `.lazyspec.toml` lifecycle + `.lazyspec/status-colors.json` all-lowercase, closed task green in TUI.

## Out of scope

- Case-insensitive `StatusColors::get` (normalization at ingest suffice).
- TUI fallback palette change (`colors.rs` match arms).
- Migration of stale config/json — self-heal next sync.

## Verification

Closed ClickUp task render green (#008844) in TUI list after sync.

---

## Relations

**Implements**

- 🟢 [[STORY-201|STORY-201-task-status-colours-derived-from-clickup]] Task status colours derived from ClickUp

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_288["ITERATION-288 Normalize ClickUp status names to lowercase at ingest"]
  STORY_201["STORY-201 Task status colours derived from ClickUp"]
  ITERATION_288 -->|implements| STORY_201
  style ITERATION_288 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-288-normalize-clickup-status-names-to-lowercase-at-ingest.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/iterations/ITERATION-288-normalize-clickup-status-names-to-lowercase-at-ingest.md) · mirror, do not edit here</sub>
