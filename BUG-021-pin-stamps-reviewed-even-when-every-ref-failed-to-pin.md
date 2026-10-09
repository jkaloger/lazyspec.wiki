# BUG-021 — pin stamps reviewed even when every ref failed to pin

⚪ `reported` · [[bug|BUGs]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Related to** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢
>
> **Related to** [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals 🟢

Found by the end-of-batch review on the [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] governs batch (`cafb665..eb13d8b`).

`pin` writes the `reviewed` sha even when every `@ref` in the document failed to pin. Verified live: 0 pinned / 2 errors, sha written, exit 0.

The document then claims it was checked against that commit while its own pins are broken — the stamp asserts more than the run actually established.

No acceptance criterion in [[STORY-270|STORY-270-stamp-a-document-as-reviewed-against-current-code]] or [[ITERATION-418|ITERATION-418-stamp-reviewed-with-head-when-pinning]] governs this case, so the current behaviour is not a violation of anything written down. It needs a decision.

Options: don't stamp when nothing pinned; stamp but exit non-zero; or keep it and document that `reviewed` records "when the document was last checked", not "the pins are good". [[RFC-069|RFC-069-document-trust-and-staleness-signals]] is about to build staleness judgements on this field, so it should be settled before that lands.

---

## Relations

**Related to**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup
- 🟢 [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_021["BUG-021 pin stamps reviewed even when every ref failed to pin"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  RFC_069["RFC-069 Document trust and staleness signals"]
  BUG_021 -->|related-to| RFC_068
  BUG_021 -->|related-to| RFC_069
  style BUG_021 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-021-pin-stamps-reviewed-even-when-every-ref-failed-to-pin.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/bugs/BUG-021-pin-stamps-reviewed-even-when-every-ref-failed-to-pin.md) · mirror, do not edit here</sub>
