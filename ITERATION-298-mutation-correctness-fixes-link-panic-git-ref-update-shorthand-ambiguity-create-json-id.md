# ITERATION-298 — Mutation correctness fixes: link panic, git-ref update, shorthand ambiguity, create json id

🟢 `complete` · [[iteration|Iterations]] · 2026-07-16 · agent · edited 2026-07-16

> **Implements** [[STORY-210|STORY-210-mutating-commands-fail-cleanly-and-report-truthfully]] Mutating commands fail cleanly and report truthfully 🟢
>
> **Blocks** [[ITERATION-299|ITERATION-299-add-json-to-delete-link-unlink-ignore-unignore]] Add --json to delete, link, unlink, ignore, unignore 🟢

## Objective

Four mutation correctness fixes: link null-related panic, git-ref update key drop + quoting, shorthand ambiguity, create --json id.

## Satisfies

[[STORY-210|STORY-210-mutating-commands-fail-cleanly-and-report-truthfully]] AC1, AC2, AC3, AC4.

## Context

- Findings: [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] C2, C3, C6, F5
- Touch: `src/cli/link.rs:123` (cf. correct handling `unlink_inner:463`), `src/engine/git_ref_store.rs:184-187` (cf. `set_provenance:262-274` pattern), `src/engine/store.rs:196-222` (cf. `resolve_unqualified:239-262`), `src/cli/create.rs` (json output path)

## Tasks

1. link.rs: bare `related:` (YAML null) → coerce to empty sequence. Test.
2. git_ref_store update: serde_yaml frontmatter round-trip; missing key inserted, values quoted. Tests: new key, `Plan: phase 2` title.
3. resolve_shorthand PARENT/child: exact-id preference + ambiguity error. Test RFC-1 vs RFC-12.
4. create --json: resolve id from written path before serialize. Test asserts non-empty id.
5. `cargo test`.

## Out of scope

Other resolve paths (already guarded). Non-git-ref update paths.

## Verification

Each AC has failing-then-passing test. No `unwrap()` on `as_sequence_mut` remains in link.rs.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-299|ITERATION-299-add-json-to-delete-link-unlink-ignore-unignore]] Add --json to delete, link, unlink, ignore, unignore

**Implements**

- 🟢 [[STORY-210|STORY-210-mutating-commands-fail-cleanly-and-report-truthfully]] Mutating commands fail cleanly and report truthfully

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_298["ITERATION-298 Mutation correctness fixes: link panic, git-ref update, shorthand ambiguity, create json id"]
  ITERATION_299["ITERATION-299 Add --json to delete, link, unlink, ignore, unignore"]
  STORY_210["STORY-210 Mutating commands fail cleanly and report truthfully"]
  ITERATION_298 -->|implements| STORY_210
  ITERATION_298 -->|blocks| ITERATION_299
  style ITERATION_298 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-298-mutation-correctness-fixes-link-panic-git-ref-update-shorthand-ambiguity-create-json-id.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-298-mutation-correctness-fixes-link-panic-git-ref-update-shorthand-ambiguity-create-json-id.md) · mirror, do not edit here</sub>
