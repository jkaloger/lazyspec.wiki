# ITERATION-432 — Compare parent-type containment on resolved paths

🟢 `complete` · [[iteration|Iterations]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Implements** [[STORY-283|STORY-283-resolve-every-type-s-doc-root-to-one-path-shape]] Resolve every type's doc root to one path shape 🟢

## Objective

`validate`'s parent-type containment rule compares resolved paths, so an external-`dir` parent raises no false violation.

## Satisfies

[[STORY-283|STORY-283-resolve-every-type-s-doc-root-to-one-path-shape]] AC8.

## Context

- Story + ACs: [[STORY-283|STORY-283-resolve-every-type-s-doc-root-to-one-path-shape]]. [[RFC-072|RFC-072-external-git-repo-support]] Goals, last bullet: no rule assumes a doc path is project-relative.
- **The rule:** `src/engine/validation.rs:1367` `doc.path.starts_with(&parent_type_def.dir)` -- a doc path against a raw config string. After [[ITERATION-431|ITERATION-431-one-path-shape-from-list-and-show-warn-on-a-missing-external-dir]] an external child's path is absolute and an external parent's `dir` is `../x` or absolute; the string compare fails both ways.
- **Like-for-like:** `store.root.join(&doc.path)` against `doc_root(&store.root, parent_type_def)` ([[ITERATION-430|ITERATION-430-one-resolved-doc-root-per-type-on-config-json]]). `&store.root` is already in scope in this function (`validation.rs:1332`). Join discards root on an absolute doc path; both sides are normalised by construction.
- **`expected_dir` stays the raw `dir`.** `ParentTypeViolation { expected_dir: String }` (`validation.rs:81`, display `:362`); `tests/integration/cli_validate_test.rs:455` asserts `"docs/convention"`. The message is for the human who edits the config spelling.
- The `singleton` gate at `:1350` and the `ParentTypeNotSingleton` arm are untouched.

## Tasks

1. Test-first, `cli_validate_test.rs` beside `parent_type_outside_dir_error` (`:421`): (a) parent singleton with an absolute `dir` in a second `TempDir`, child `parent_type` on it, child doc inside -> zero `ParentTypeViolation`; (b) same with `dir = "../shared"` sibling spelling -> zero; (c) child doc under the project root while the parent is external -> one violation, `expected_dir` equals the raw `dir`.
2. Replace the compare at `:1367` with the resolved pair. `expected_dir` unchanged.
3. `parent_type_inside_dir_no_error` (`:392`) and `parent_type_outside_dir_error` (`:421`) stay green untouched.

## Out of scope

- `create --parent` same-store guard (`src/engine/ops/create.rs:254`) -- [[RFC-072|RFC-072-external-git-repo-support]] git store stories.
- Changing `expected_dir`'s type or adding `resolved_dir` to the violation JSON.
- Any other validation rule reading `doc.path`; none of the others compares against `dir`.

## Principles/conventions

`cargo run -q -- convention`. Principle 3: engine rule, no CLI/TUI change. Principle 6: reuse `doc_root`, no helper for one comparison. [[DICTUM-004|DICTUM-004-testing]]: `TempDir` per test.

## Verification

On this repo, `cargo run -q -- validate --json | jq '[.errors[] | select(.rule=="parent-type-violation")] | length'` is `0` before and after.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-431|ITERATION-431-one-path-shape-from-list-and-show-warn-on-a-missing-external-dir]] One path shape from list and show, warn on a missing external dir

**Implements**

- 🟢 [[STORY-283|STORY-283-resolve-every-type-s-doc-root-to-one-path-shape]] Resolve every type's doc root to one path shape

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_431["ITERATION-431 One path shape from list and show, warn on a missing external dir"]
  ITERATION_432["ITERATION-432 Compare parent-type containment on resolved paths"]
  STORY_283["STORY-283 Resolve every type's doc root to one path shape"]
  ITERATION_432 -->|implements| STORY_283
  ITERATION_431 -->|blocks| ITERATION_432
  style ITERATION_432 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-432-compare-parent-type-containment-on-resolved-paths.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/iterations/ITERATION-432-compare-parent-type-containment-on-resolved-paths.md) · mirror, do not edit here</sub>
