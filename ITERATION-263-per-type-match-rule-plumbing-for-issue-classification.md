# ITERATION-263 — Per-type match-rule plumbing for issue classification

🟢 `complete` · [[iteration|Iterations]] · 2026-07-03 · jkaloger · edited 2026-07-03

> **Implements** [[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]] Per-type match-rule plumbing for issue classification 🟢

## Objective

`extract_type_and_tags` answers "does issue satisfy type T's rule" per-type, independent of others -- no first-hit short circuit. Thread each type's full match rule (not bare name) through the fetch/read chain.

## Context

- Story: [[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]] (blocked by [[STORY-191|STORY-191-github-issue-type-tag-classification-config-schema]], landed as [[ITERATION-262|ITERATION-262-github-issue-type-tag-classification-config-schema]] -- `github_issue_tag`/`github_issue_type` now on `TypeDef`)
- Prior: [[ITERATION-261|ITERATION-261-custom-github-label-field-per-document-type]] ([[STORY-190|STORY-190-custom-github-label-per-document-type]]) already threads a narrower per-type label through the same chain. Per [[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]] body "Relation to [[STORY-190|STORY-190-custom-github-label-per-document-type]]": reconcile into ONE `TypeMatchRule`-shaped pass -- extend/replace 261's plumbing, don't build a second one. `TypeMatchRule.label` is exactly what 261's plumbing resolves; if 261's `github_label()` resolver exists, reuse it for `label`'s default.
- Design (struct shape, match semantics, exact call sites/line numbers, all signature changes): [[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]] body verbatim -- don't re-derive.
- Touch: src/engine/issue_body.rs (`TypeMatchRule` new, `IssueContext`:13-22, `deserialize`:83-119, `extract_type_and_tags`:169-190, `default_known_types()`:255 test fixture), src/engine/issue_cache.rs (`IssueContext.issue_type` source, `parse_issue`:553-568, `refresh_stale`:131-142/200-208, `fetch_all`:302-311/351-359, `insert_issue_type`:641-646 -- native type already read here, source `issue.issue_type`, test fixtures building `known_types`), src/engine/store_dispatch.rs (three `IssueContext` builders: `merge_relation_to_remote`:268-282, `update`:955-969, `set_provenance`:1092-1106), src/cli/setup.rs:47-52, src/cli/fetch.rs:117-122.

## Satisfies

[[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]] AC1-AC6 (all -- single `TypeMatchRule` plumbing pass; independent-check semantics and the multi-match no-short-circuit guarantee are two facets of the same call-chain change, not separable slices).

## Tasks

1. Define `TypeMatchRule { name: String, label: String, tag: Option<String>, issue_type: Option<String> }` in issue_body.rs, plus a constructor from `&TypeDef` (reuse `github_label()` from [[ITERATION-261|ITERATION-261-custom-github-label-field-per-document-type]] if present; else `gh::type_label(&name)`).
2. Add `issue_type: Option<String>` to `IssueContext`, sourced from `GhIssue.issue_type` at the point `parse_issue` builds context.
3. Rewrite `extract_type_and_tags`: `known_types: &[TypeMatchRule]` + `issue_native_type: Option<&str>` param. Per-type independent check: neither tag/issue_type set -> label exact-match (case-insensitive); only tag -> tag match, skip label; only issue_type -> native-type match, skip label; both -> AND. No break on first match -- every candidate checked.
4. Update `deserialize`, `parse_issue`, both `IssueContext` builders in issue_cache.rs (`refresh_stale`, `fetch_all`), the three in store_dispatch.rs, and the two `all_type_names` builders (cli/setup.rs, cli/fetch.rs) to build/pass `Vec<TypeMatchRule>` instead of `Vec<String>`/`&[&str]`.
5. Populate `issue_type` on the three store_dispatch.rs `IssueContext` literals from `remote_issue.issue_type`.
6. Update existing `known_types` test fixtures (issue_body.rs `default_known_types()`, issue_cache.rs `vec!["story".to_string()]`-style literals) to `TypeMatchRule` construction.
7. New unit test directly on `extract_type_and_tags`: two types both matching one issue -> both checks run, neither short-circuits (per AC5).

## Out of scope

- Discovery/GraphQL query construction -- [[STORY-193|STORY-193-issue-type-graphql-discovery-for-github-issues-fetch]].
- Writing >1 cache doc on multi-match -- [[STORY-194|STORY-194-dual-materialization-for-overlapping-type-matches]].
- `create` pushing `github_issue_type` -- [[STORY-195|STORY-195-push-native-issue-type-on-lazyspec-created-github-issues]].
- README -- [[STORY-196|STORY-196-document-github-issue-tag-and-github-issue-type-in-readme]].

## Principles/conventions

Engine-only change (CONVENTION.md L3) -- no CLI/TUI surface change. Reuses [[ITERATION-261|ITERATION-261-custom-github-label-field-per-document-type]]'s plumbing shape rather than duplicating it, per story's explicit "one pass, not two" instruction.

## Verification

- Unconfigured type (no tag/issue_type): issue with matching label classifies exactly as before -- regression-free.
- Tag-only type: issue with that label but no `lazyspec:{name}` label at all still matches.
- Issue-type-only type: issue with matching native type but no label at all still matches.
- Both set: issue satisfying only one of the two does NOT match (AND, not OR).
- Two types both matching one issue: unit test on `extract_type_and_tags` shows both checks execute (no short-circuit).
- All listed call sites compile against `Vec<TypeMatchRule>`; existing fetch/update/set_provenance/merge_relation_to_remote tests for unconfigured types pass unchanged.

---

## Relations

**Implements**

- 🟢 [[STORY-192|STORY-192-per-type-match-rule-plumbing-for-issue-classification]] Per-type match-rule plumbing for issue classification

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_263["ITERATION-263 Per-type match-rule plumbing for issue classification"]
  STORY_192["STORY-192 Per-type match-rule plumbing for issue classification"]
  ITERATION_263 -->|implements| STORY_192
  style ITERATION_263 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-263-per-type-match-rule-plumbing-for-issue-classification.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/iterations/ITERATION-263-per-type-match-rule-plumbing-for-issue-classification.md) · mirror, do not edit here</sub>
