# STORY-258 — Migrate an existing config to the edge table

🟢 `complete` · [[story|Stories]] · 2026-08-29 · Jack Kaloger · edited 2026-09-03

> **Implements** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢
>
> **Blocks** [[STORY-259|STORY-259-retire-the-rules-table]] Retire the rules table 🟢

As a maintainer of a project on an older config, I want `fix --config` to translate my rules and relationship traversal into edges, so that upgrading changes nothing about what validates.

[[ADR-012|ADR-012-config-migration-via-fix-config-with-lenient-read]] set the precedent: a lenient read that bypasses strict load, with the strict-load error naming the remedy. This migration cannot inherit the append-only contract at `src/engine/ops/fix/config.rs:34-41`, because the source blocks must be removed or the config declares its DAG twice.

## Acceptance criteria

- Given a config with `[[rules]]` and relationship `traversal` keys, when `fix --config` runs, then `[[edges]]` is written and the source `[[rules]]` blocks and `traversal` keys are removed.
- Given a `parent-child` rule, when translated, then one edge is emitted per chain-marked relationship, each carrying `from = child`, `to = [parent]`, `via = ` that relationship's name, `traversal = "chain"`, and `required = severity`. Naming the relationship rather than writing `via = "*"` is the preservation: `validation.rs:583` satisfies the rule only through a chain-marked relationship, so the wildcard would widen it — and a `via = "*"` row carrying `traversal = "chain"` overlaps the row translated from a `related` relationship and fails to load ([[ADR-032|ADR-032-edge-migration-by-translating-rewrite-in-fix-config]]).
- Given a `relation-existence` rule, when translated, then the edge carries `from = type`, `to = "*"`, `via = "*"`, `required = severity`.
- Given a relationship carrying `traversal`, when translated, then a wildcard row is emitted with `from = "*"`, `to = "*"`, `via = name`, and that traversal role.
- Given any repository, when `validate` runs before and after migration, then the finding set is identical.
- Given a config already carrying `[[edges]]` and no `[[rules]]`, when `fix --config` runs, then the file is untouched.
- Given a `[[rules]]` block with an attached comment, when the migration plan is shown, then it states that comments on translated blocks do not survive — before anything is applied.
- Given sections the migration does not understand, when it runs, then they are preserved.

## Notes

The wildcard rows this emits — the `relation-existence` translations and the relationship traversal markers — are exactly the imprecision the edge table lets authors escape. Migration lands a working config, not a good one; narrowing is a later human edit.

`ops/fix/config.rs`'s append-only doc comment is no longer accurate for the module and must be amended in the same change — a stale rule is either changed or the code is (convention §Governance).

---

## Relations

**Blocked by**

- 🟢 [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] Declare an edge whose target may be any of several types
- 🟢 [[STORY-256|STORY-256-wildcard-edge-endpoints-for-a-short-starter-config]] Wildcard edge endpoints for a short starter config

**Blocks**

- 🟢 [[STORY-259|STORY-259-retire-the-rules-table]] Retire the rules table

**Implemented by** — 6/6 complete

- 🟢 [[ITERATION-376|ITERATION-376-translate-rules-and-relationship-traversal-into-edge-rows]] Translate rules and relationship traversal into edge rows
- 🟢 [[ITERATION-377|ITERATION-377-rewrite-the-config-in-place-deleting-the-source-declarations]] Rewrite the config in place, deleting the source declarations
- 🟢 [[ITERATION-378|ITERATION-378-state-what-the-migration-destroys-before-it-applies]] State what the migration destroys before it applies
- 🟢 [[ITERATION-379|ITERATION-379-prove-the-migration-preserves-the-finding-set]] Prove the migration preserves the finding set
- 🟢 [[ITERATION-403|ITERATION-403-let-an-edge-name-a-set-of-relationships-in-via]] Let an edge name a set of relationships in via
- 🟢 [[ITERATION-404|ITERATION-404-translate-a-parent-child-rule-to-one-edge-naming-every-chain-relationship]] Translate a parent-child rule to one edge naming every chain relationship

**Implements**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_376["ITERATION-376 Translate rules and relationship traversal into edge rows"]
  ITERATION_377["ITERATION-377 Rewrite the config in place, deleting the source declarations"]
  ITERATION_378["ITERATION-378 State what the migration destroys before it applies"]
  ITERATION_379["ITERATION-379 Prove the migration preserves the finding set"]
  ITERATION_403["ITERATION-403 Let an edge name a set of relationships in via"]
  ITERATION_404["ITERATION-404 Translate a parent-child rule to one edge naming every chain relationship"]
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_254["STORY-254 Declare an edge whose target may be any of several types"]
  STORY_256["STORY-256 Wildcard edge endpoints for a short starter config"]
  STORY_258["STORY-258 Migrate an existing config to the edge table"]
  STORY_259["STORY-259 Retire the rules table"]
  STORY_258 -->|implements| RFC_067
  STORY_258 -->|blocks| STORY_259
  ITERATION_376 -->|implements| STORY_258
  ITERATION_377 -->|implements| STORY_258
  ITERATION_378 -->|implements| STORY_258
  ITERATION_379 -->|implements| STORY_258
  ITERATION_403 -->|implements| STORY_258
  ITERATION_404 -->|implements| STORY_258
  STORY_254 -->|blocks| STORY_258
  STORY_256 -->|blocks| STORY_258
  style STORY_258 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-258-migrate-an-existing-config-to-the-edge-table.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-258-migrate-an-existing-config-to-the-edge-table.md) · mirror, do not edit here</sub>
