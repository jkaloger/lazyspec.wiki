# ADR-007 — Inverse relationship keywords are write-time aliases

🟢 `accepted` · [[adr|ADRs]] · 2026-06-12 · jkaloger · edited 2026-06-17

> **Related to** [[ADR-003|ADR-003-typed-relationships]] Typed Relationships Over Directory Nesting 🟢
>
> **Related to** [[STORY-121|STORY-121-inverse-relationship-aliases-for-link-and-unlink]] Inverse relationship aliases for link and unlink 🟢

## Context

[[ADR-003|ADR-003-typed-relationships]] established four typed relationships (`implements`, `supersedes`, `blocks`, `related-to`) stored in the source document's `related` array, with the reverse direction computed by the link graph rather than persisted.

Expressing a relationship still requires the author to target the correct document with the correct canonical relation. To record "A is blocked by B" the author must know to write `blocks: A` on B. We want inverse keywords (`blocked-by`, `implemented-by`, `superseded-by`) so the relationship reads naturally from either end.

Two ways to honour an inverse keyword:

1. **Materialise both directions.** `link A blocked-by B` stores `blocked-by: A` on B in addition to (or instead of) the canonical entry. This introduces stored inverse relations.
2. **Write-time alias.** `link A blocked-by B` resolves to the canonical `blocks: A` written on B. The keyword is a CLI convenience that flips the direction and the relation name; nothing inverse is stored.

## Decision

Inverse keywords are write-time aliases. The `link` and `unlink` commands translate an inverse keyword to its canonical relation and write it on the target document with the direction flipped. Storage holds only the four canonical relations from [[ADR-003|ADR-003-typed-relationships]].

`related-to` is symmetric and is its own inverse, so it has no distinct inverse keyword.

This amends [[ADR-003|ADR-003-typed-relationships]] by adding inverse vocabulary to the command surface while leaving the stored schema and the "reverse is computed, never persisted" invariant unchanged.

## Consequences

- The stored frontmatter schema does not change. Parsing, validation, and the link graph are untouched; the reverse direction is still computed.
- There is no second entry to keep in sync on `unlink`, and no risk of the two directions disagreeing.
- Translation is domain knowledge, so the keyword-to-canonical mapping lives in the engine on the relation type, reusable by any consumer (CLI today, TUI later).
- Inverse keywords never appear in stored documents, so a reader of raw frontmatter only ever sees canonical relations. The naturalness is at the command line, not in the file.
- A consumer that wants to offer inverse keywords (e.g. the TUI relationship form) must opt in by using the shared mapping; it does not come for free from the stored data.

---

## Relations

**Related to**

- 🟢 [[ADR-003|ADR-003-typed-relationships]] Typed Relationships Over Directory Nesting
- 🟢 [[STORY-121|STORY-121-inverse-relationship-aliases-for-link-and-unlink]] Inverse relationship aliases for link and unlink

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_003["ADR-003 Typed Relationships Over Directory Nesting"]
  ADR_007["ADR-007 Inverse relationship keywords are write-time aliases"]
  STORY_121["STORY-121 Inverse relationship aliases for link and unlink"]
  ADR_007 -->|related-to| ADR_003
  ADR_007 -->|related-to| STORY_121
  style ADR_007 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-007-inverse-relationship-keywords-are-write-time-aliases.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/adrs/ADR-007-inverse-relationship-keywords-are-write-time-aliases.md) · mirror, do not edit here</sub>
