# STORY-169 — Config-driven context traversal

🟢 `accepted` · [[story|Stories]] · 2026-06-26 · jkaloger · edited 2026-06-29

## Problem

Context resolution (RFC -> Story -> Iteration chain + related-to neighbourhood) driven by side effect of validation rules. `chain_relationships` derived from `link` field of `[[rules]]` ParentChild entries; `related-to` BFS hardcodes literal string. Relationship cannot join context chain without also writing a validation rule. Two orthogonal concerns coupled: validation (type hierarchy must hold) vs context (which edges form navigable chain).

## Want

Declare traversal behaviour at relationship declaration (`[[relationships]]`) via `traversal` field. Context config-driven, independent of validation rules.

## Acceptance

- `[[relationships]]` entry can opt into context via `traversal = "chain"` or `traversal = "related"`, no validation rule required.
- Chain relationship with no ParentChild rule still produces a context chain.
- ParentChild rule validates against any chain edge to parent-type doc (no named `link`).
- `related-to` neighbourhood behaviour preserved after migration; emitted relation carries real edge type.
- No traversal markers = empty chain, legal silent state, no warning.
- README + starters + init document the model and the breaking removal of rule `link`.

---

## Relations

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-227|ITERATION-227-config-driven-context-traversal]] Config-driven context traversal

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_227["ITERATION-227 Config-driven context traversal"]
  STORY_169["STORY-169 Config-driven context traversal"]
  ITERATION_227 -->|implements| STORY_169
  style STORY_169 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-169-config-driven-context-traversal.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-169-config-driven-context-traversal.md) · mirror, do not edit here</sub>
