# ITERATION-262 — GitHub issue-type/tag classification config schema

🟢 `complete` · [[iteration|Iterations]] · 2026-07-03 · jkaloger · edited 2026-07-03

> **Implements** [[STORY-191|STORY-191-github-issue-type-tag-classification-config-schema]] GitHub issue-type/tag classification config schema 🟢

## Objective

Add `github_issue_tag`/`github_issue_type` fields to `TypeDef` -- schema only, no consumer.

## Context

- Story: [[STORY-191|STORY-191-github-issue-type-tag-classification-config-schema]]
- Touch: src/engine/config.rs:239-266 (`TypeDef`)
- No resolver, no read/write logic -- [[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]] is first consumer.

## Satisfies

[[STORY-191|STORY-191-github-issue-type-tag-classification-config-schema]] AC1-AC5 (all -- schema-only story, single field addition, not separable).

## Tasks

1. `TypeDef`: add `github_issue_tag: Option<String>` and `github_issue_type: Option<String>`, both `#[serde(default)]`, matching existing `parent_type`/`intent` pattern in the same struct.
2. Confirm `config --json` surfaces both fields as `null` when absent, configured values when set (should fall out of `#[derive(Serialize)]` on `TypeDef` -- verify, don't assume).
3. Confirm `validate` emits no finding for either field on a non-`github-issues`-store type (no new rule to add -- absence of a check is correct per story's Validation section).

## Out of scope

- Classification/matching logic -- [[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]].
- Discovery query changes -- [[STORY-193|STORY-193-issue-type-graphql-discovery-for-github-issues-fetch]].
- Dual materialization -- [[STORY-194|STORY-194-dual-materialization-for-overlapping-type-matches]].
- Write-side `create` push -- [[STORY-195|STORY-195-push-native-issue-type-on-lazyspec-created-github-issues]].
- README documentation -- [[STORY-196|STORY-196-document-github-issue-tag-and-github-issue-type-in-readme]].
- Reconciling with [[STORY-190|STORY-190-custom-github-label-per-document-type]]'s `github_label`/`label_override` -- open [[RFC-055|RFC-055-github-issue-type-as-a-classification-signal-for-the-github-issues-store]] decision.

## Principles/conventions

Config schema addition only (CONVENTION.md L3 engine layer, no I/O) -- no CLI/TUI surface change.

## Verification

- `[[types]]` entry with both fields set parses on any `store` value, `config --json` echoes both.
- `[[types]]` entry with neither field: `config --json` shows both as `null`, existing config parsing byte-for-byte unchanged.
- `validate --json` on a fixture with `github_issue_tag` set on a `store = "filesystem"` type: zero findings mentioning either field.

---

## Relations

**Implements**

- 🟢 [[STORY-191|STORY-191-github-issue-type-tag-classification-config-schema]] GitHub issue-type/tag classification config schema

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_262["ITERATION-262 GitHub issue-type/tag classification config schema"]
  STORY_191["STORY-191 GitHub issue-type/tag classification config schema"]
  ITERATION_262 -->|implements| STORY_191
  style ITERATION_262 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-262-github-issue-type-tag-classification-config-schema.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/iterations/ITERATION-262-github-issue-type-tag-classification-config-schema.md) · mirror, do not edit here</sub>
