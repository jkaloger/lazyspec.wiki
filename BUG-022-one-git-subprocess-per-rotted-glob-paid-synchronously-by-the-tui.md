# BUG-022 — One git subprocess per rotted glob, paid synchronously by the TUI

⚪ `reported` · [[bug|BUGs]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Related to** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢

Found by the end-of-batch review on the [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] governs batch (`cafb665..eb13d8b`).

`GovernsNoMatchRule::rename_candidates` (`src/engine/validation.rs:1093`) shells out to `git diff` once per rotted glob. Three dead globs on one document run the identical range three times.

The TUI pays this synchronously at `src/tui/state/app.rs:921`, so a document with several rotted pins stalls the interface for as many subprocess round trips.

Not blocking at this repo's pin count, and the per-glob shape is what made [[ITERATION-419|ITERATION-419-carry-rename-candidates-and-a-suggested-glob-on-the-zero-match-finding]] simple. Worth batching the range into one `git diff` and matching pairs against each glob in memory, or moving the call off the render path, if pin counts grow.

---

## Relations

**Related to**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_022["BUG-022 One git subprocess per rotted glob, paid synchronously by the TUI"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  BUG_022 -->|related-to| RFC_068
  style BUG_022 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-022-one-git-subprocess-per-rotted-glob-paid-synchronously-by-the-tui.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/bugs/BUG-022-one-git-subprocess-per-rotted-glob-paid-synchronously-by-the-tui.md) · mirror, do not edit here</sub>
