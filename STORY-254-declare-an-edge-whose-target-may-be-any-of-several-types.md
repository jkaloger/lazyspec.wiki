# STORY-254 — Declare an edge whose target may be any of several types

🟢 `complete` · [[story|Stories]] · 2026-08-29 · Jack Kaloger · edited 2026-09-03

> **Implements** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢
>
> **Blocks** [[STORY-256|STORY-256-wildcard-edge-endpoints-for-a-short-starter-config]] Wildcard edge endpoints for a short starter config 🟢
>
> **Blocks** [[STORY-257|STORY-257-walk-the-document-dag-from-the-edge-table]] Walk the document DAG from the edge table 🟢
>
> **Blocks** [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]] Migrate an existing config to the edge table 🟢
>
> **Blocks** [[STORY-260|STORY-260-edit-edges-in-the-tui-settings-panel]] Edit edges in the TUI settings panel 🟢
>
> **Blocks** [[STORY-261|STORY-261-edit-edges-from-the-config-cli-and-init]] Edit edges from the config CLI and init 🟢

As a DAG designer, I want a single config row to declare that an iteration implements a spike, a story, *or* a bug, so that the constraint I actually mean becomes expressible.

This is the walking skeleton for [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]]: the thinnest path that parses an `[[edges]]` row and enforces it end-to-end. `[[rules]]` keeps working alongside, so nothing breaks while the rest of the table is built out. [[STORY-259|STORY-259-retire-the-rules-table]] closes that window.

## Scope

In: `EdgeDef` with `from`, `to`, `via`, `required`; strict-load validation of type and relationship names; the validation checker; `config --json` exposure.

Out: `traversal` ([[STORY-257|STORY-257-walk-the-document-dag-from-the-edge-table]]), wildcards ([[STORY-256|STORY-256-wildcard-edge-endpoints-for-a-short-starter-config]]), migration ([[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]]), editors ([[STORY-260|STORY-260-edit-edges-in-the-tui-settings-panel]], [[STORY-261|STORY-261-edit-edges-from-the-config-cli-and-init]]).

## Acceptance criteria

- Given an edge with `from = "iteration"`, `to = ["spike", "story", "bug"]`, `via = "implements"`, `required = "error"`, when an iteration links `implements` to a document of any one of those three types, then `validate` reports no finding for that edge.
- Given the same edge, when an iteration carries no `implements` link to any of the three, then `validate` reports one error naming the edge by `name` and listing all three permitted target types.
- Given the same edge, when an iteration links `targets` (not `implements`) to a story, then `validate` still reports the error — a relationship other than `via` does not satisfy the edge. This is the defect described in [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] §Problem.1.
- Given `to = ["story"]`, when written as the scalar `to = "story"`, then it loads identically to the single-element list.
- Given an edge naming a type or relationship absent from config, when the config loads, then load fails with an error naming the unknown identifier and the offending edge.
- Given any config, when `lazyspec config --json` runs, then declared edges appear in the output with every field.
- Given a config carrying both `[[rules]]` and `[[edges]]`, when `validate` runs, then both are enforced and neither suppresses the other.

## Notes

The finding must name the whole target set, not just the first member: "an iteration needs a story" is the wrong message when spikes and bugs are equally valid.

Per dictum 2, `--json` is not optional. Per dictum 3, `EdgeDef` and its checker live in the engine; the CLI only formats.

---

## Relations

**Blocks**

- 🟢 [[STORY-256|STORY-256-wildcard-edge-endpoints-for-a-short-starter-config]] Wildcard edge endpoints for a short starter config
- 🟢 [[STORY-257|STORY-257-walk-the-document-dag-from-the-edge-table]] Walk the document DAG from the edge table
- 🟢 [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]] Migrate an existing config to the edge table
- 🟢 [[STORY-260|STORY-260-edit-edges-in-the-tui-settings-panel]] Edit edges in the TUI settings panel
- 🟢 [[STORY-261|STORY-261-edit-edges-from-the-config-cli-and-init]] Edit edges from the config CLI and init

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-366|ITERATION-366-parse-and-expose-the-edge-table]] Parse and expose the edge table
- 🟢 [[ITERATION-367|ITERATION-367-enforce-edges-in-validate]] Enforce edges in validate

**Implements**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_366["ITERATION-366 Parse and expose the edge table"]
  ITERATION_367["ITERATION-367 Enforce edges in validate"]
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_254["STORY-254 Declare an edge whose target may be any of several types"]
  STORY_256["STORY-256 Wildcard edge endpoints for a short starter config"]
  STORY_257["STORY-257 Walk the document DAG from the edge table"]
  STORY_258["STORY-258 Migrate an existing config to the edge table"]
  STORY_260["STORY-260 Edit edges in the TUI settings panel"]
  STORY_261["STORY-261 Edit edges from the config CLI and init"]
  STORY_254 -->|implements| RFC_067
  STORY_254 -->|blocks| STORY_256
  STORY_254 -->|blocks| STORY_257
  STORY_254 -->|blocks| STORY_258
  STORY_254 -->|blocks| STORY_260
  STORY_254 -->|blocks| STORY_261
  ITERATION_366 -->|implements| STORY_254
  ITERATION_367 -->|implements| STORY_254
  style STORY_254 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types.md) · mirror, do not edit here</sub>
