# ITERATION-301 — Config-write attribute serialization and add-type attribute support

🟢 `complete` · [[iteration|Iterations]] · 2026-07-16 · agent · edited 2026-07-17

> **Implements** [[STORY-213|STORY-213-config-commands-round-trip-custom-attribute-definitions]] Config commands round-trip custom attribute definitions 🟢

## Objective

config-write serializes attribute defs; add-type accepts them; duplicate-key config shape caught; broken `.lazyspec.toml` fix committed.

## Satisfies

[[STORY-213|STORY-213-config-commands-round-trip-custom-attribute-definitions]] AC1–AC5.

## Context

- Finding: [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F1 (root cause + outage)
- Touch: `src/engine/config_write.rs:72` (`update_type_table` — writes every TypeDef field except `attributes`), `src/cli/config.rs` (add-type), `.lazyspec.toml` (fixed in working tree — inline `attributes = []` removed from bug type; commit it)
- Schema: `AttrDef`/`AttrKind` in `src/engine/config.rs:216-240`; deserialization tests `config.rs:2069-2160` show expected TOML shape
- Convention: [[DICTUM-004|DICTUM-004-testing]]

## Tasks

1. `update_type_table`: write `attributes` as array-of-tables (toml_edit); skip when empty; remove any conflicting inline `attributes` key.
2. Round-trip test: attr-bearing TypeDef → write → reparse → equal ([[STORY-213|STORY-213-config-commands-round-trip-custom-attribute-definitions]] AC3).
3. add-type: attribute input (match existing add-type arg style; JSON arg acceptable).
4. Regression test: c83bb99 shape (inline `attributes = []` + `[[types.attributes]]`) → actionable error naming type via load/`fix --config` ([[STORY-213|STORY-213-config-commands-round-trip-custom-attribute-definitions]] AC4).
5. Commit working-tree `.lazyspec.toml` fix w/ this iteration's changes.
6. `cargo test`.

## Out of scope

Attribute semantics/validation (done — [[ITERATION-205|ITERATION-205-implement-custom-frontmatter-attribute-schema-and-validation]]). TUI attribute editing.

## Verification

`lazyspec config add-type` w/ attrs → `lazyspec validate` clean; hand-broken config → error names `bug` type, no stack trace.

---

## Relations

**Implements**

- 🟢 [[STORY-213|STORY-213-config-commands-round-trip-custom-attribute-definitions]] Config commands round-trip custom attribute definitions

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_301["ITERATION-301 Config-write attribute serialization and add-type attribute support"]
  STORY_213["STORY-213 Config commands round-trip custom attribute definitions"]
  ITERATION_301 -->|implements| STORY_213
  style ITERATION_301 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-301-config-write-attribute-serialization-and-add-type-attribute-support.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/iterations/ITERATION-301-config-write-attribute-serialization-and-add-type-attribute-support.md) · mirror, do not edit here</sub>
