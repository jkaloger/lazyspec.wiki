# ITERATION-372 — Per-edge traversal role, rejected when two rows disagree

🟢 `complete` · [[iteration|Iterations]] · 2026-08-31 · jack · edited 2026-09-03

> **Implements** [[STORY-257|STORY-257-walk-the-document-dag-from-the-edge-table]] Walk the document DAG from the edge table 🟢
>
> **Blocks** [[ITERATION-373|ITERATION-373-walk-the-chain-from-the-edge-table]] Walk the chain from the edge table 🟢
>
> **Blocks** [[ITERATION-376|ITERATION-376-translate-rules-and-relationship-traversal-into-edge-rows]] Translate rules and relationship traversal into edge rows 🟢
>
> **Blocks** [[ITERATION-387|ITERATION-387-edit-an-edge-s-fields-from-the-settings-panel]] Edit an edge's fields from the settings panel 🟢
>
> **Blocks** [[ITERATION-389|ITERATION-389-reject-an-edge-edit-in-the-loader-s-own-words]] Reject an edge edit in the loader's own words 🟢
>
> **Blocks** [[ITERATION-392|ITERATION-392-add-an-edge-from-the-config-cli]] Add an edge from the config CLI 🟢
>
> **Blocks** [[ITERATION-393|ITERATION-393-edit-an-edge-s-fields-from-the-config-cli]] Edit an edge's fields from the config CLI 🟢
>
> **Blocks** [[ITERATION-396|ITERATION-396-scaffold-a-starter-edge-table-that-reproduces-today-s-traversal]] Scaffold a starter edge table that reproduces today's traversal 🟢
>
> **Blocks** [[ITERATION-395|ITERATION-395-refuse-an-invalid-edge-mutation-before-it-reaches-disk]] Refuse an invalid edge mutation before it reaches disk 🟢

## Objective

An `[[edges]]` row carries `traversal = "chain" | "related"`, and config load fails -- naming both rows -- when two rows that can match the same concrete edge assign it different traversal roles. Nothing walks differently yet.

## Satisfies

[[STORY-257|STORY-257-walk-the-document-dag-from-the-edge-table]] AC3. AC1, AC2, AC4, AC5, AC6 deferred -- see Out of scope.

## Context

- Story + ACs: [[STORY-257|STORY-257-walk-the-document-dag-from-the-edge-table]]
- Why traversal belongs on the triple rather than the relationship name: [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] §Problem.3, [[ADR-030|ADR-030-document-dag-as-a-single-edge-table]] §Decision
- "Traversal composes; two rows assigning different roles to the same triple is a load error, not a precedence puzzle": [[ADR-031|ADR-031-wildcard-edge-endpoints-with-specific-over-wildcard-resolution]] §Decision
- The overlap predicate and specificity scoring this check reuses landed in [[ITERATION-370|ITERATION-370-reject-requiredness-a-wildcard-edge-cannot-mean]], which names this slice as their second consumer
- Touch:
  - `src/engine/config.rs` -- `EdgeDef` gains `traversal`; the strict-load edge loop in `Config::parse` gains the contradiction check; the JSON-schema assertion and the `to_toml` round-trip
  - `README.md` §`[[edges]]` -- the closing paragraph currently asserts per-edge `traversal` is "not supported yet"
- `Traversal` already exists and is already serialised on `RelationshipDef`. This slice adds the field to `EdgeDef` and removes nothing. No consumer reads the new field until the next slice, so `context`, `validate`, the TUI and the web view are unchanged here by construction, not by care.

## Tasks

1. Test-first: `traversal = "chain"`, `"related"`, and an absent key on an `[[edges]]` row parse to `Some(Chain)`, `Some(Related)`, `None`, and round-trip through `to_toml` with absence omitted -- the same `skip_serializing_if` spelling `RelationshipDef` already uses.
2. Add `traversal: Option<Traversal>` to `EdgeDef`, reusing the existing enum. A parallel enum for the same two roles would turn [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]]'s migration from a move into a translation.
3. Test-first: two overlapping rows carrying different `Some(Traversal)` values fail load with a message naming both `name`s. Cover equal **and** unequal specificity -- unlike requiredness, traversal does not resolve by specificity, so a concrete row disagreeing with a wildcard row is an error too, not a most-specific-wins case.
4. Test-first: two overlapping rows where one declares a role and the other declares none load fine and each keeps its own value. An absent `traversal` means "joins no walk", which is not a disagreement -- the same conclusion [[ADR-031|ADR-031-wildcard-edge-endpoints-with-specific-over-wildcard-resolution]] reaches for an absent `required`: a row silent on a key states nothing about it and so conflicts with nothing.
5. Wire the check into `Config::parse` beside [[ITERATION-370|ITERATION-370-reject-requiredness-a-wildcard-edge-cannot-mean]]'s requiredness checks, reusing its overlap predicate rather than writing a second one.
6. Extend the JSON-schema assertion to cover `EdgeDef.traversal` and confirm `config --json` carries it.
7. README §`[[edges]]`: document `traversal` as the sixth key, state that roles compose across matching rows while a disagreement is a load error, and drop the "per-edge `traversal` is not supported yet" clause. Leave §`[[relationships]]`'s `traversal` paragraph alone -- it is still the only thing driving the walk until the next slice.

## Out of scope

- Anything that reads the field: the chain walk (AC1, AC2), the related walk (AC4), surface parity (AC6). `Store` still derives `chain_relationships`/`related_relationships` from `RelationshipDef.traversal` exactly as today.
- Removing `traversal` from `RelationshipDef` -> [[STORY-259|STORY-259-retire-the-rules-table]], with the rest of the dual-declaration window.
- `fix --config` emitting `traversal` rows (AC5) -> [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]].

## Principles / conventions

`lazyspec convention` and the dictums it lists. Dictum 6: reuse `Traversal` and [[ITERATION-370|ITERATION-370-reject-requiredness-a-wildcard-edge-cannot-mean]]'s overlap predicate rather than introducing parallels. Dictum 2: the new key must survive `config --json` and the emitted schema.

## Verification

`cargo run -- config --json | jq .edges` still returns `[]` on this repo, and `cargo run -- context STORY-257 --json` is byte-identical before and after the slice.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-373|ITERATION-373-walk-the-chain-from-the-edge-table]] Walk the chain from the edge table
- 🟢 [[ITERATION-376|ITERATION-376-translate-rules-and-relationship-traversal-into-edge-rows]] Translate rules and relationship traversal into edge rows
- 🟢 [[ITERATION-387|ITERATION-387-edit-an-edge-s-fields-from-the-settings-panel]] Edit an edge's fields from the settings panel
- 🟢 [[ITERATION-389|ITERATION-389-reject-an-edge-edit-in-the-loader-s-own-words]] Reject an edge edit in the loader's own words
- 🟢 [[ITERATION-392|ITERATION-392-add-an-edge-from-the-config-cli]] Add an edge from the config CLI
- 🟢 [[ITERATION-393|ITERATION-393-edit-an-edge-s-fields-from-the-config-cli]] Edit an edge's fields from the config CLI
- 🟢 [[ITERATION-395|ITERATION-395-refuse-an-invalid-edge-mutation-before-it-reaches-disk]] Refuse an invalid edge mutation before it reaches disk
- 🟢 [[ITERATION-396|ITERATION-396-scaffold-a-starter-edge-table-that-reproduces-today-s-traversal]] Scaffold a starter edge table that reproduces today's traversal

**Implements**

- 🟢 [[STORY-257|STORY-257-walk-the-document-dag-from-the-edge-table]] Walk the document DAG from the edge table

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_372["ITERATION-372 Per-edge traversal role, rejected when two rows disagree"]
  ITERATION_373["ITERATION-373 Walk the chain from the edge table"]
  ITERATION_376["ITERATION-376 Translate rules and relationship traversal into edge rows"]
  ITERATION_387["ITERATION-387 Edit an edge's fields from the settings panel"]
  ITERATION_389["ITERATION-389 Reject an edge edit in the loader's own words"]
  ITERATION_392["ITERATION-392 Add an edge from the config CLI"]
  ITERATION_393["ITERATION-393 Edit an edge's fields from the config CLI"]
  ITERATION_395["ITERATION-395 Refuse an invalid edge mutation before it reaches disk"]
  ITERATION_396["ITERATION-396 Scaffold a starter edge table that reproduces today's traversal"]
  STORY_257["STORY-257 Walk the document DAG from the edge table"]
  ITERATION_372 -->|implements| STORY_257
  ITERATION_372 -->|blocks| ITERATION_373
  ITERATION_372 -->|blocks| ITERATION_376
  ITERATION_372 -->|blocks| ITERATION_387
  ITERATION_372 -->|blocks| ITERATION_389
  ITERATION_372 -->|blocks| ITERATION_392
  ITERATION_372 -->|blocks| ITERATION_393
  ITERATION_372 -->|blocks| ITERATION_396
  ITERATION_372 -->|blocks| ITERATION_395
  style ITERATION_372 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-372-per-edge-traversal-role-rejected-when-two-rows-disagree.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/iterations/ITERATION-372-per-edge-traversal-role-rejected-when-two-rows-disagree.md) · mirror, do not edit here</sub>
