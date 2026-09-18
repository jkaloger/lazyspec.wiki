# STORY-257 — Walk the document DAG from the edge table

🟢 `complete` · [[story|Stories]] · 2026-08-29 · Jack Kaloger · edited 2026-09-03

> **Implements** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢
>
> **Blocks** [[STORY-262|STORY-262-derive-agent-type-boundaries-from-the-edge-table]] Derive agent type boundaries from the edge table 🟢

As a document author, I want `context` to follow only the edges declared to walk, so that a relationship used for one purpose stops implying hierarchy everywhere else.

Today `traversal` is a global property of a relationship name (`src/engine/config.rs:418`). This project marks `targets` as `chain`, which is genuine hierarchy for iteration→milestone and accidental hierarchy for every other pair. Moving traversal onto the edge makes precision available per pair.

The largest slice in [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]]. If it proves too big once the index shape is known, split it by surface — engine and CLI first, then TUI graph and web view.

## Acceptance criteria

- Given an edge `from = "iteration"`, `to = ["milestone"]`, `via = "targets"`, `traversal = "chain"` and no other `targets` edge, when `context` runs on a story that a document targets, then that document does not appear in the story's chain.
- Given the same config, when `context` runs on an iteration targeting a milestone, then the milestone appears in the chain.
- Given two matching rows assigning different traversal roles to one triple, when the config loads, then load fails naming both rows.
- Given a wildcard `related-to` edge with `traversal = "related"`, when `context` runs, then the related neighbourhood matches today's output for the same documents.
- Given any config migrated by `fix --config`, when `context` runs before and after migration, then the output is identical. Migration is behaviour-preserving.
- Given the same document, when viewed via `context --json`, the TUI graph view, and the web view, then all three render the same chain and neighbourhood.

## Notes

`Store.chain_relationships: Vec<String>` (`src/engine/store.rs:41`) cannot survive as a flat name list — the walk needs the from-type and to-type at each hop, not just the relationship name. Whether the reverse index is built eagerly in `Store` or computed per call is an implementation decision for the iteration.

`prompt.rs:177 child_types_for` currently scans rules for `parent == doc_type` and needs the same reverse index.

Cascades to `context.rs`, `graph.rs`, `cli/context.rs`, the TUI graph view, and the web view. Surface parity is an acceptance criterion, not a follow-up.

---

## Relations

**Blocked by**

- 🟢 [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] Declare an edge whose target may be any of several types

**Blocks**

- 🟢 [[STORY-262|STORY-262-derive-agent-type-boundaries-from-the-edge-table]] Derive agent type boundaries from the edge table

**Implemented by** — 4/4 complete

- 🟢 [[ITERATION-372|ITERATION-372-per-edge-traversal-role-rejected-when-two-rows-disagree]] Per-edge traversal role, rejected when two rows disagree
- 🟢 [[ITERATION-373|ITERATION-373-walk-the-chain-from-the-edge-table]] Walk the chain from the edge table
- 🟢 [[ITERATION-374|ITERATION-374-walk-the-related-neighbourhood-from-the-edge-table]] Walk the related neighbourhood from the edge table
- 🟢 [[ITERATION-375|ITERATION-375-prove-the-three-surfaces-walk-the-same-dag]] Prove the three surfaces walk the same DAG

**Implements**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_372["ITERATION-372 Per-edge traversal role, rejected when two rows disagree"]
  ITERATION_373["ITERATION-373 Walk the chain from the edge table"]
  ITERATION_374["ITERATION-374 Walk the related neighbourhood from the edge table"]
  ITERATION_375["ITERATION-375 Prove the three surfaces walk the same DAG"]
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_254["STORY-254 Declare an edge whose target may be any of several types"]
  STORY_257["STORY-257 Walk the document DAG from the edge table"]
  STORY_262["STORY-262 Derive agent type boundaries from the edge table"]
  STORY_257 -->|implements| RFC_067
  STORY_257 -->|blocks| STORY_262
  ITERATION_372 -->|implements| STORY_257
  ITERATION_373 -->|implements| STORY_257
  ITERATION_374 -->|implements| STORY_257
  ITERATION_375 -->|implements| STORY_257
  STORY_254 -->|blocks| STORY_257
  style STORY_257 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-257-walk-the-document-dag-from-the-edge-table.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-257-walk-the-document-dag-from-the-edge-table.md) · mirror, do not edit here</sub>
