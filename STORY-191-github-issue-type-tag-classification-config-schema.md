# STORY-191 — GitHub issue-type/tag classification config schema

🟢 `complete` · [[story|Stories]] · 2026-07-02 · jkaloger · edited 2026-07-03

> **Implements** [[RFC-055|RFC-055-github-issue-type-as-a-classification-signal-for-the-github-issues-store]] GitHub issue-type as a classification signal for the github-issues store 🟢
>
> **Blocks** [[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]] Per-type match-rule plumbing for issue classification 🟢

## Problem

[[RFC-055|RFC-055-github-issue-type-as-a-classification-signal-for-the-github-issues-store]] makes native GitHub Issue Type a classification signal for `github-issues`-store types, and folds [[STORY-190|STORY-190-custom-github-label-per-document-type]]'s proposed `github_label` field into a renamed `github_issue_tag`. Neither field exists on `TypeDef` yet (src/engine/config.rs:239-266): today a `[[types]]` entry has no way to declare a native issue-type match or a tag-based match independent of the `lazyspec:{type}` prefix scheme.

## Goal

Add the two config fields [[RFC-055|RFC-055-github-issue-type-as-a-classification-signal-for-the-github-issues-store]]'s Design section specifies, parseable and round-tripping through `config --json`, with no behavior change — no classification, discovery, or write-side logic consumes them yet. That is stories 2-5 (below); this story is the schema foundation they all build on.

## Design

Add to `TypeDef` (src/engine/config.rs:239-266):

```rust
pub struct TypeDef {
    // ...existing fields...
    #[serde(default)]
    pub github_issue_tag: Option<String>,
    #[serde(default)]
    pub github_issue_type: Option<String>,
}
```

Both default to `None` when absent from TOML, matching the `#[serde(default)]` pattern already used for `parent_type` and `intent` (also `Option<String>`) in the same struct, and per [[STORY-190|STORY-190-custom-github-label-per-document-type]]'s identical treatment of `github_label`.

### Validation — inert on non-`github-issues` types

Per [[STORY-190|STORY-190-custom-github-label-per-document-type]]'s precedent (docs/stories/STORY-190-custom-github-label-per-document-type.md, "Validation" section) for its `github_label` field: a `github_issue_tag` or `github_issue_type` set on a type whose `store` is not `github-issues` is unused by any store and should be silently ignored by `validate`, not flagged as an error or warning. Same reasoning applies here — this is a config directive with no data-integrity implication, consistent with how `agents` is unused for non-iteration types today. No new validation rule is added; the absence of a check is the intended behavior.

No resolver method (cf. [[STORY-190|STORY-190-custom-github-label-per-document-type]]'s `github_label()`) is needed yet — nothing reads these fields in this story. [[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]] (per-type match-rule plumbing) is where a consuming type first reads `github_issue_tag`/`github_issue_type` off `TypeDef`.

## Non-goals

- Classification/matching logic (read side) — [[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]] and [[STORY-193|STORY-193-issue-type-graphql-discovery-for-github-issues-fetch]].
- Dual materialization when a type's rule matches more than one type — [[STORY-194|STORY-194-dual-materialization-for-overlapping-type-matches]].
- Write-side behavior (`create` pushing native issue type, tagging with `github_issue_tag`) — [[STORY-195|STORY-195-push-native-issue-type-on-lazyspec-created-github-issues]].
- README documentation of the new fields — [[STORY-196|STORY-196-document-github-issue-tag-and-github-issue-type-in-readme]].
- Reconciling `github_issue_tag` with [[STORY-190|STORY-190-custom-github-label-per-document-type]]'s `github_label` field ([[RFC-055|RFC-055-github-issue-type-as-a-classification-signal-for-the-github-issues-store]] flags this as an open Decision, not resolved by this story).

## Acceptance criteria

- A `[[types]]` entry with `github_issue_tag = "some-tag"` and/or `github_issue_type = "Feature"` parses without error, on any `store` backend.
- `config --json` output for that type includes `github_issue_tag` and `github_issue_type` with the configured values.
- Omitting both fields keeps existing config parsing behavior unchanged (regression-free default; both surface as `null` in `config --json`).
- `validate` does not report any finding — error or warning — for either field set on a non-`github-issues`-store type.
- Setting either field has no effect on fetch, create, update, or delete behavior (no consumer exists yet).

---

## Relations

**Blocks**

- 🟢 [[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]] Per-type match-rule plumbing for issue classification

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-262|ITERATION-262-github-issue-type-tag-classification-config-schema]] GitHub issue-type/tag classification config schema

**Implements**

- 🟢 [[RFC-055|RFC-055-github-issue-type-as-a-classification-signal-for-the-github-issues-store]] GitHub issue-type as a classification signal for the github-issues store

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_262["ITERATION-262 GitHub issue-type/tag classification config schema"]
  RFC_055["RFC-055 GitHub issue-type as a classification signal for the github-issues store"]
  STORY_191["STORY-191 GitHub issue-type/tag classification config schema"]
  STORY_192["STORY-192 Per-type match-rule plumbing for issue classification"]
  STORY_191 -->|implements| RFC_055
  STORY_191 -->|blocks| STORY_192
  ITERATION_262 -->|implements| STORY_191
  style STORY_191 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-191-github-issue-type-tag-classification-config-schema.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-191-github-issue-type-tag-classification-config-schema.md) · mirror, do not edit here</sub>
