# ITERATION-365 — Link documents to hydra interviews

🟢 `accepted` · [[iteration|Iterations]] · 2026-08-17 · Jack Kaloger · edited 2026-08-17

> **Implements** [[STORY-253|STORY-253-trace-a-document-back-to-the-interview-that-produced-it]] Trace a document back to the interview that produced it 🟢

## Objective

An RFC can link to the hydra interview that produced it, the link shows on the interview, and validate treats read-only documents correctly.

## Satisfies

[[STORY-253|STORY-253-trace-a-document-back-to-the-interview-that-produced-it]] AC1, AC2, AC3, AC4, AC5, AC6. Depends on [[ITERATION-364|ITERATION-364-hydra-parity-across-watch-graph-web-and-write-guards]].

## Context

- Story + ACs: [[STORY-253|STORY-253-trace-a-document-back-to-the-interview-that-produced-it]]
- Why inbound-only, and the validation-exemption rationale: [[RFC-066|RFC-066-hydra-interviews-as-a-lazyspec-store]] §Links and validation
- Touch: `src/engine/store.rs` (`build_links`, reverse-link resolution by id), `src/engine/context.rs`, `src/engine/validation.rs`

## Tasks

1. Confirm reverse links resolve to hydra documents by id through the existing `build_links`. If resolution goes via path rather than id, fix it there rather than special-casing hydra.
2. Exempt hydra documents from authoring rules (`parent-child`, `relation-existence`) in `validation.rs`. Key the exemption off the store being read-only, not off the type name, so a future read-only store inherits it.
3. Leave dangling-link validation firing on the referencing document.
4. Add the linking note to the README section added in [[ITERATION-364|ITERATION-364-hydra-parity-across-watch-graph-web-and-write-guards]].
5. Tests: inbound relation appears on the hydra document in `show --json` and in `context --json`; a link to a nonexistent `HYDRA-*` id reports against the linking document only; no authoring-rule finding names a hydra document.
6. Link [[RFC-066|RFC-066-hydra-interviews-as-a-lazyspec-store]] to `HYDRA-HYDRA-STORE` in this repo, dogfooding the result.

## Out of scope

- Outbound relations from a hydra document, and any sidecar mapping file — [[RFC-066|RFC-066-hydra-interviews-as-a-lazyspec-store]] §Links and validation.
- Auto-linking by naming convention.

## Principles/conventions

`lazyspec convention`. The exemption is a property of the store, not a hardcoded type name.

## Verification

`cargo run -- context RFC-066 --json` includes `HYDRA-HYDRA-STORE`, and `cargo run -- validate --json` reports no finding naming it.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-364|ITERATION-364-hydra-parity-across-watch-graph-web-and-write-guards]] Hydra parity across watch, graph, web and write guards

**Implements**

- 🟢 [[STORY-253|STORY-253-trace-a-document-back-to-the-interview-that-produced-it]] Trace a document back to the interview that produced it

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_364["ITERATION-364 Hydra parity across watch, graph, web and write guards"]
  ITERATION_365["ITERATION-365 Link documents to hydra interviews"]
  STORY_253["STORY-253 Trace a document back to the interview that produced it"]
  ITERATION_365 -->|implements| STORY_253
  ITERATION_364 -->|blocks| ITERATION_365
  style ITERATION_365 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-365-link-documents-to-hydra-interviews.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-365-link-documents-to-hydra-interviews.md) · mirror, do not edit here</sub>
