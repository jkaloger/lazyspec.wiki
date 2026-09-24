# STORY-271 — Repair a pin after a module rename

🟢 `complete` · [[story|Stories]] · 2026-09-07 · Jack Kaloger · edited 2026-09-08

> **Implements** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢

As a document author whose module was renamed, I want the zero-match finding to name where the files went and `fix --governs` to rewrite the glob, so that repairing a stale pin is one command and a reviewable diff.

## Acceptance criteria

- Given a document with `reviewed` set and a glob that now matches nothing, when I run `validate --json`, then the finding's `renamed` lists `{from, to}` pairs from `git diff -M --name-status --relative <reviewed>..HEAD`, run in `[governs] root`, filtered to paths the old glob matched.
- Given those renames, when the finding is built, then `suggested_glob` is the longest common directory prefix of the `to` paths with `/**` appended.
- Given a document without `reviewed`, when its glob matches nothing, then `renamed` is empty and `suggested_glob` is null.
- Given renamed files spread across two directories, when the suggestion is built, then it is their common ancestor plus `/**`, and the finding still reports every pair so the author can narrow it by hand.
- Given findings with a `suggested_glob`, when I run `fix --governs`, then each such glob is rewritten in place and `reviewed` is left unchanged.
- Given `fix --governs --json`, when it runs, then the output lists each document and the old and new glob.
- Given a repaired document, when I run `validate` again, then no `governs-no-match` finding remains for that glob.

## Notes

Depends on the zero-match finding and on `reviewed` being stamped by `pin`. Renames come through `GitRefOps::renames`. The suggestion is a heuristic that over-widens on a module split; accepted in [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Risks because `reviewed` stays put and [[RFC-069|RFC-069-document-trust-and-staleness-signals]] will still flag drift.

**Amended 2026-09-08 (batch cleanup):** AC1 originally named the command without `--relative` and without saying which root it runs in. Both matter and both were wrong-by-omission: git reports paths from the repository root while `governs` globs are matched relative to `[governs] root`, so under a docs-repo split the pairs and the glob would speak different terms and the filter would drop every one. `pin` stamping `HEAD` of the docs root rather than `[governs] root` was the same mistake on the other side; corrected there too, so AC1 is now reachable under the split [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Configuration supports.

---

## Relations

**Blocked by**

- 🟢 [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]] Catch a pin that matches no file
- 🟢 [[STORY-270|STORY-270-stamp-a-document-as-reviewed-against-current-code]] Stamp a document as reviewed against current code

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-419|ITERATION-419-carry-rename-candidates-and-a-suggested-glob-on-the-zero-match-finding]] Carry rename candidates and a suggested glob on the zero-match finding
- 🟢 [[ITERATION-420|ITERATION-420-rewrite-stale-globs-with-fix-governs]] Rewrite stale globs with fix --governs

**Implements**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_419["ITERATION-419 Carry rename candidates and a suggested glob on the zero-match finding"]
  ITERATION_420["ITERATION-420 Rewrite stale globs with fix --governs"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  STORY_267["STORY-267 Catch a pin that matches no file"]
  STORY_270["STORY-270 Stamp a document as reviewed against current code"]
  STORY_271["STORY-271 Repair a pin after a module rename"]
  STORY_271 -->|implements| RFC_068
  ITERATION_419 -->|implements| STORY_271
  ITERATION_420 -->|implements| STORY_271
  STORY_267 -->|blocks| STORY_271
  STORY_270 -->|blocks| STORY_271
  style STORY_271 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-271-repair-a-pin-after-a-module-rename.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-271-repair-a-pin-after-a-module-rename.md) · mirror, do not edit here</sub>
