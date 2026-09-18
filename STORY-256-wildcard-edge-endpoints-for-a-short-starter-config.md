# STORY-256 — Wildcard edge endpoints for a short starter config

🟢 `complete` · [[story|Stories]] · 2026-08-29 · Jack Kaloger · edited 2026-09-03

> **Implements** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢
>
> **Blocks** [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]] Migrate an existing config to the edge table 🟢

As a DAG designer, I want `"*"` accepted on an edge's endpoints, so that a relationship meaningful between any two types does not need one row per pair.

Per-edge traversal removes the blanket that a relationship-level `traversal` flag provides today. Without wildcards, `related-to` alone would need N-squared rows and `init` would emit an unreadable starter config.

## Acceptance criteria

- Given an edge `from = "*"`, `to = "*"`, `via = "related-to"`, when any two documents link `related-to`, then that edge matches.
- Given a wildcard row and a concrete row that both match one link, when `validate` runs, then requiredness and gating come from the concrete row — specificity is ordered by count of concrete positions among `from`/`to`/`via`.
- Given two matching rows of equal specificity that each state `required` and state different severities, when the config loads, then load fails naming both rows by `name`. An explicit error is preferred over an unpredictable precedence rule ([[ADR-031|ADR-031-wildcard-edge-endpoints-with-specific-over-wildcard-resolution]]). A row that omits `required` states no requiredness and so ties with nothing.
- Given `required` set on a row whose `from` is `"*"`, when the config loads, then load fails — it would demand the edge from every declared type.
- Given an edge with `via` absent entirely, when the config loads, then load fails asking for an explicit `via`, including `via = "*"`. Absence must not silently mean "any relationship".
- Given `via = "*"`, `to = "*"`, `required = "error"`, when a document of `from`'s type carries no relation at all, then `validate` reports the error — this is the shape `relation-existence` translates to.

## Notes

Depends on [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]]'s loader. Error messages must name both conflicting rows, which is why `name` stays mandatory on every edge rather than optional.

Overlap and contradiction detection is a load-time cost paid once, not a per-walk cost.

---

## Relations

**Blocked by**

- 🟢 [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] Declare an edge whose target may be any of several types

**Blocks**

- 🟢 [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]] Migrate an existing config to the edge table

**Implemented by** — 4/4 complete

- 🟢 [[ITERATION-368|ITERATION-368-wildcard-endpoints-on-the-edge-table]] Wildcard endpoints on the edge table
- 🟢 [[ITERATION-369|ITERATION-369-match-wildcard-edges-in-validate]] Match wildcard edges in validate
- 🟢 [[ITERATION-370|ITERATION-370-reject-requiredness-a-wildcard-edge-cannot-mean]] Reject requiredness a wildcard edge cannot mean
- 🟢 [[ITERATION-371|ITERATION-371-resolve-requiredness-by-row-specificity]] Resolve requiredness by row specificity

**Implements**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_368["ITERATION-368 Wildcard endpoints on the edge table"]
  ITERATION_369["ITERATION-369 Match wildcard edges in validate"]
  ITERATION_370["ITERATION-370 Reject requiredness a wildcard edge cannot mean"]
  ITERATION_371["ITERATION-371 Resolve requiredness by row specificity"]
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_254["STORY-254 Declare an edge whose target may be any of several types"]
  STORY_256["STORY-256 Wildcard edge endpoints for a short starter config"]
  STORY_258["STORY-258 Migrate an existing config to the edge table"]
  STORY_256 -->|implements| RFC_067
  STORY_256 -->|blocks| STORY_258
  ITERATION_368 -->|implements| STORY_256
  ITERATION_369 -->|implements| STORY_256
  ITERATION_370 -->|implements| STORY_256
  ITERATION_371 -->|implements| STORY_256
  STORY_254 -->|blocks| STORY_256
  style STORY_256 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-256-wildcard-edge-endpoints-for-a-short-starter-config.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-256-wildcard-edge-endpoints-for-a-short-starter-config.md) · mirror, do not edit here</sub>
