# BUG-026 — Shorthand ID resolution too strict on case and padding

⚪ `reported` · [[bug|BUGs]] · 2026-09-08 · unknown · edited 2026-09-08

> **Related to** [[STORY-065|STORY-065-id-resolution-for-mixed-formats]] ID resolution for mixed formats 🟢

## Summary

Shorthand ID lookup only takes exact case and exact zero-padded width. `RFC-072` works. `rfc-072`, `rfc072`, `rfc72`, `rfc-72`, `RFC-72` all fail with "document not found", even though only one doc could ever match.

## Reproduction

1. `cargo run -- show RFC-072 --json` -> doc prints fine.
2. `cargo run -- show rfc-072 --json` -> `Error: document not found: rfc-072`.
3. `cargo run -- show RFC-72 --json` -> `Error: document not found: RFC-72` (right case, no padding).
4. `cargo run -- show rfc72 --json` -> `Error: document not found: rfc72` (no case, no hyphen, no padding).

## Expected

Any reasonable spelling of an unambiguous ID resolves: case-insensitive prefix, hyphen optional, numeric segment padding optional.

## Actual

`resolve_unqualified` and the parent-match arm of `resolve_shorthand` (src/engine/store.rs:284-371) do a raw `str::starts_with(id)` against `canonical_name(&d.path)`, the literal filename. No normalization runs on the input before the compare, so case and padding must match the file on disk exactly.

## Fix direction

Normalize both sides before matching in `resolve_unqualified` / `resolve_shorthand`: fold case, and pad the numeric tail up to the configured `[naming]` width (`{n:03}`) when the input's numeric segment is shorter. Sqids IDs ([[STORY-065|STORY-065-id-resolution-for-mixed-formats]]) are already lowercase alphanumeric and un-padded, so padding only applies when the segment is all-digits.

---

## Relations

**Related to**

- 🟢 [[STORY-065|STORY-065-id-resolution-for-mixed-formats]] ID resolution for mixed formats

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_026["BUG-026 Shorthand ID resolution too strict on case and padding"]
  STORY_065["STORY-065 ID resolution for mixed formats"]
  BUG_026 -->|related-to| STORY_065
  style BUG_026 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-026-shorthand-id-resolution-too-strict-on-case-and-padding.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/bugs/BUG-026-shorthand-id-resolution-too-strict-on-case-and-padding.md) · mirror, do not edit here</sub>
