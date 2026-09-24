# ITERATION-367 — Enforce edges in validate

🟢 `complete` · [[iteration|Iterations]] · 2026-08-31 · Jack Kaloger · edited 2026-09-03

> **Implements** [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] Declare an edge whose target may be any of several types 🟢

## Objective

`validate` enforces `[[edges]]`: a document of the edge's `from` type needs a `via` relation to a document of one of the edge's `to` types, and nothing else satisfies it.

## Satisfies

[[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] AC1, AC2, AC3, AC7. AC4, AC5, AC6 landed in the preceding iteration.

## Context

- Story + ACs: [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]]
- The defect this closes — any `traversal = "chain"` relationship currently satisfies any `parent-child` rule: [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] §Problem.1
- `required` over a target set means "any one member", not one per member: [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] §Design
- Conventions: `lazyspec convention`
- Touch:
  - `src/engine/validation.rs` — `ParentLinkRule` (L501-587) is the shape to follow; new `ValidationIssue` variant (L10-40) and its `Display` arm (L135-165)
  - `README.md` — config reference
- `ValidationIssue` reaches the TUI and web view only through `Display`; no consumer matches its variants, so a new variant needs no TUI/web change. Confirm that still holds before assuming it.

## Tasks

1. Test-first in `src/engine/validation.rs`: a fixture config declaring `from = "iteration"`, `to = ["spike", "story", "bug"]`, `via = "implements"`, `required = "error"`, with docs covering satisfied / absent / wrong-relationship.
2. Add a `ValidationIssue` variant for an unsatisfied edge, carrying the edge `name` and the **whole** permitted target-type list. Its `Display` arm names every permitted type — "an iteration needs a story" is the wrong message when spikes and bugs are equally valid.
3. Implement the checker: for each non-ignored doc whose type is the edge's `from`, require some relation whose `rel_type == via` **and** whose resolved target's type is in `to`. `required: None` skips the doc entirely.
4. Test AC3 explicitly: `iteration --targets--> STORY-x` must not satisfy an `implements` edge. This is the regression [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] §Problem.1 names; it is the point of the slice.
5. Test AC7: a config carrying both `[[rules]]` and `[[edges]]` reports findings from both, neither suppressing the other.
6. Document `[[edges]]` in the README config reference.

## Out of scope

- `require_to_status` and `create` gating → [[STORY-255|STORY-255-gate-document-creation-on-the-target-s-status]].
- `"*"` endpoints → [[STORY-256|STORY-256-wildcard-edge-endpoints-for-a-short-starter-config]]. Traversal and `context` → [[STORY-257|STORY-257-walk-the-document-dag-from-the-edge-table]].
- `fix --config` migration → [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]]. Removing `[[rules]]` or its checkers → [[STORY-259|STORY-259-retire-the-rules-table]]. Editors → [[STORY-260|STORY-260-edit-edges-in-the-tui-settings-panel]], [[STORY-261|STORY-261-edit-edges-from-the-config-cli-and-init]].

## Principles / conventions

`lazyspec convention` and the dictums it lists. Dictum 3: the checker is engine-side; the CLI only formats.

## Verification

`cargo run -- validate --json` on this repo is unchanged from before the slice, since this repo declares no edges.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-366|ITERATION-366-parse-and-expose-the-edge-table]] Parse and expose the edge table

**Implements**

- 🟢 [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] Declare an edge whose target may be any of several types

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_366["ITERATION-366 Parse and expose the edge table"]
  ITERATION_367["ITERATION-367 Enforce edges in validate"]
  STORY_254["STORY-254 Declare an edge whose target may be any of several types"]
  ITERATION_367 -->|implements| STORY_254
  ITERATION_366 -->|blocks| ITERATION_367
  style ITERATION_367 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-367-enforce-edges-in-validate.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-367-enforce-edges-in-validate.md) · mirror, do not edit here</sub>
