# BUG-037 — Staleness cache written into working tree without gitignore

⚪ `reported` · [[bug|BUGs]] · 2026-10-05 · Jack Kaloger · edited 2026-10-05

> **Related to** [[STORY-276|STORY-276-bound-the-cost-of-staleness-on-the-validation-path]] Bound the cost of staleness on the validation path 🟢

## Summary

`context` and `show` write `.lazyspec/cache/` into the working tree without gitignoring it. Users see untracked cache files in `git status`.

## Reproduction

1. Fresh repo, no `.lazyspec/.gitignore` entry for `cache/`.
2. `lazyspec context <id>` or `lazyspec show <id>`.
3. `git status` lists `.lazyspec/cache/`.

## Expected

`cache/` is listed in `.lazyspec/.gitignore` before the first cache write.

## Actual

`src/engine/staleness_cache.rs:68` writes `.lazyspec/cache/<CACHE_FILE>` and never calls `crate::engine::store::ensure_cache_gitignored` (`src/engine/store.rs:191`). `init`, `extends`, and `git-ref` already call it.

## Fix direction

Call `ensure_cache_gitignored` before the first write in `staleness_cache.rs`.

Rejected: writing the cache under `.git/`. Breaks in worktrees and in non-git roots.

## Related

Staleness cost work: [[STORY-276|STORY-276-bound-the-cost-of-staleness-on-the-validation-path]].

---

## Relations

**Related to**

- 🟢 [[STORY-276|STORY-276-bound-the-cost-of-staleness-on-the-validation-path]] Bound the cost of staleness on the validation path

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_037["BUG-037 Staleness cache written into working tree without gitignore"]
  STORY_276["STORY-276 Bound the cost of staleness on the validation path"]
  BUG_037 -->|related-to| STORY_276
  style BUG_037 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-037-staleness-cache-written-into-working-tree-without-gitignore.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/bugs/BUG-037-staleness-cache-written-into-working-tree-without-gitignore.md) · mirror, do not edit here</sub>
