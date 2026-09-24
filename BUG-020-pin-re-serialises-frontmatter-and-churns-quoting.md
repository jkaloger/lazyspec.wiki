# BUG-020 — pin re-serialises frontmatter and churns quoting

⚪ `reported` · [[bug|BUGs]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Related to** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢

Found by the end-of-batch review on the [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] governs batch (`cafb665..eb13d8b`).

[[ITERATION-418|ITERATION-418-stamp-reviewed-with-head-when-pinning]] made `pin` write `reviewed` through `document::rewrite_frontmatter`, which re-serialises the entire frontmatter mapping through `serde_yaml`. Verified live: `title: "Thing"` becomes `title: Thing`, and `  - src/old/**` becomes `- src/old/**`.

`pin` is a verb users run routinely, so it will churn quoting and indentation across every document it touches — noise in diffs that has nothing to do with the pin.

This is the cost of the instruction [[ITERATION-418|ITERATION-418-stamp-reviewed-with-head-when-pinning]] gave, not a slip in carrying it out: the same normalisation already applies to `tag`, `link` and TUI edits, and this repo's own documents are already canonical, so nothing is visibly broken today. It needs a decision rather than an automatic fix.

Options: accept it as repo-wide behaviour and say so in the README; or give `reviewed` a targeted line-level write that leaves the rest of the frontmatter bytes alone.

---

## Relations

**Related to**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_020["BUG-020 pin re-serialises frontmatter and churns quoting"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  BUG_020 -->|related-to| RFC_068
  style BUG_020 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-020-pin-re-serialises-frontmatter-and-churns-quoting.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/bugs/BUG-020-pin-re-serialises-frontmatter-and-churns-quoting.md) · mirror, do not edit here</sub>
