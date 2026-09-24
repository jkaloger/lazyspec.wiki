# STORY-213 — Config commands round-trip custom attribute definitions

🟢 `complete` · [[story|Stories]] · 2026-07-16 · agent · edited 2026-07-17

> **Related to** [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16) 🟡

## Value

As a user configuring a custom type with attributes, `lazyspec config` commands write valid TOML — no hand-editing, no repo-breaking configs (root cause of the 2026-07-16 outage, [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F1).

## Acceptance Criteria

- AC1: `update_type_table` (config_write) serializes `TypeDef.attributes` as `[[types.attributes]]` sub-tables (name, kind, required, values), and never emits a conflicting inline `attributes = []` alongside them.
- AC2: `config add-type` accepts attribute definitions (flag or stdin JSON — follow existing add-type input style).
- AC3: round-trip test: config with attribute-bearing type → `write_config_in_place` → reparse → identical `AttrDef`s.
- AC4: regression test: the duplicate-key shape from commit c83bb99 (inline `attributes = []` + `[[types.attributes]]`) is covered — `fix --config` or load gives an actionable error naming the type.
- AC5: the working-tree `.lazyspec.toml` fix (inline `attributes = []` removed from `bug` type) is committed.

---

## Relations

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-301|ITERATION-301-config-write-attribute-serialization-and-add-type-attribute-support]] Config-write attribute serialization and add-type attribute support

**Related to**

- 🟡 [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16)

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_018["AUDIT-018 Codebase health: high-priority solvable issues (2026-07-16)"]
  ITERATION_301["ITERATION-301 Config-write attribute serialization and add-type attribute support"]
  STORY_213["STORY-213 Config commands round-trip custom attribute definitions"]
  STORY_213 -->|related-to| AUDIT_018
  ITERATION_301 -->|implements| STORY_213
  style STORY_213 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-213-config-commands-round-trip-custom-attribute-definitions.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-213-config-commands-round-trip-custom-attribute-definitions.md) · mirror, do not edit here</sub>
