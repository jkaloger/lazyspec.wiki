# BUG-024 — State which repository a reviewed sha belongs to

⚪ `reported` · [[bug|BUGs]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Related to** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢
>
> **Related to** [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals 🟢

Found by the end-of-batch review on the [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] governs batch (`cafb665..eb13d8b`).

The batch fixed a concrete instance of this (`pin` stamped HEAD of the docs repo while validation diffed in the governs root, so rename repair was dead in the split-repo layout — corrected in `eb13d8b`). The underlying ambiguity is still unwritten: nothing states which repository a `reviewed` sha belongs to.

In the single-repo layout the two roots coincide and the question never arises. In the split layout [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Configuration supports, they differ, and every reader of `reviewed` has to know which one is meant. The bug that was just fixed came from two pieces of code answering that differently.

[[RFC-069|RFC-069-document-trust-and-staleness-signals]] is about to build staleness judgements on `reviewed`, so it should state the answer before it does. One line in the README on the user-facing meaning, one in [[RFC-069|RFC-069-document-trust-and-staleness-signals]] on what it compares against.

---

## Relations

**Related to**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup
- 🟢 [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_024["BUG-024 State which repository a reviewed sha belongs to"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  RFC_069["RFC-069 Document trust and staleness signals"]
  BUG_024 -->|related-to| RFC_068
  BUG_024 -->|related-to| RFC_069
  style BUG_024 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-024-state-which-repository-a-reviewed-sha-belongs-to.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/bugs/BUG-024-state-which-repository-a-reviewed-sha-belongs-to.md) · mirror, do not edit here</sub>
