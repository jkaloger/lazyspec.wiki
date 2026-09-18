# BUG-023 — Batch cleanup: RefList naming, unwrap in fix, bare-query glob match

⚪ `reported` · [[bug|BUGs]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Related to** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢

Small items found by the end-of-batch review on the [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] governs batch (`cafb665..eb13d8b`), none of them blocking. Grouped because each is a few lines.

1. **`RefList` now types two different things.** `src/engine/git_ref.rs:382` is reused for rename pairs, though elsewhere it means `(ref, sha)`. Rename it for what it is, or inline the pair type at each use.

2. **`unwrap()` outside tests**, against [[DICTUM-001|DICTUM-001-idiomatic-rust]]. `src/cli/fix.rs:156` in `governs_json`. It matches the existing pattern in `run_config` and `run`, so fix all three or leave all three — a lone correction just makes the file inconsistent.

3. **A bare relative query is matched against every glob.** When `governs_root == root`, any query strips cleanly to a relative path, so every keystroke runs the glob matchers against the raw query string. Harmless at present, but a document pinning `**` or `*.md` would match every search. Consider requiring the query to look like a path before treating it as one.

---

## Relations

**Related to**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_023["BUG-023 Batch cleanup: RefList naming, unwrap in fix, bare-query glob match"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  BUG_023 -->|related-to| RFC_068
  style BUG_023 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-023-batch-cleanup-reflist-naming-unwrap-in-fix-bare-query-glob-match.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/bugs/BUG-023-batch-cleanup-reflist-naming-unwrap-in-fix-bare-query-glob-match.md) · mirror, do not edit here</sub>
