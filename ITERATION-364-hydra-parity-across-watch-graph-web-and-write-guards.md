# ITERATION-364 — Hydra parity across watch, graph, web and write guards

🟢 `accepted` · [[iteration|Iterations]] · 2026-08-17 · Jack Kaloger · edited 2026-08-17

> **Implements** [[STORY-252|STORY-252-read-hydra-interviews-as-documents]] Read hydra interviews as documents 🟢
>
> **Blocks** [[ITERATION-365|ITERATION-365-link-documents-to-hydra-interviews]] Link documents to hydra interviews 🟢

## Objective

Hydra documents behave correctly in the live TUI, the graph and the web view, and every write command refuses them.

## Satisfies

[[STORY-252|STORY-252-read-hydra-interviews-as-documents]] AC6, AC7, AC11. Depends on [[ITERATION-362|ITERATION-362-hydra-store-backend-and-json-loader]] and [[ITERATION-363|ITERATION-363-render-hydra-interview-bodies]].

## Context

- Story + ACs: [[STORY-252|STORY-252-read-hydra-interviews-as-documents]]
- Why ids break at the two path-derived sites, and the read-only rationale: [[RFC-066|RFC-066-hydra-interviews-as-a-lazyspec-store]] §Identity, §Non-goals
- Touch: `src/engine/graph.rs:446`, `src/web/render.rs:316`, `src/engine/watch.rs`, `src/engine/store_dispatch.rs` (write paths), `src/engine/ops/link.rs`

## Tasks

1. Change `src/engine/graph.rs:446` and `src/web/render.rs:316` to resolve a document's id via the store rather than re-deriving it from the path stem. Audit the other `extract_id_from_name` call sites listed by `grep -rn extract_id_from_name src/` and fix any that a `.hydra/<lowercase-slug>.json` path would also break.
2. Extend the file watch to the configured hydra dir so a `hydra cut` during a live TUI session reloads the document.
3. Reject `create`, `update`, `delete`, `link`, `unlink`, `tag` and status moves targeting a hydra document, with an error naming the `hydra` command to use instead. Put the check at the store-dispatch seam so it cannot be bypassed per-command.
4. Add the hydra store section to the README: config snippet, read-only boundary, id scheme, and the fact that the `hydra` binary is not required.
5. Tests: id resolution for a lowercase-stemmed path; each write command refusing a hydra target and leaving the file byte-identical.

## Out of scope

- [[STORY-253|STORY-253-trace-a-document-back-to-the-interview-that-produced-it]] (linking and validation behaviour).
- Any lazyspec-side write path into `.hydra`, now or later — [[RFC-066|RFC-066-hydra-interviews-as-a-lazyspec-store]] §Non-goals.

## Principles/conventions

`lazyspec convention` — CLI and TUI must not depend on each other; the read-only guard belongs at the engine seam both go through.

## Verification

With the TUI open on `HYDRA-HYDRA-STORE`, running `hydra reopen store-shape` in another terminal flips the document to `in-progress` without a restart, and `cargo run -- update HYDRA-HYDRA-STORE --status draft` fails without touching `.hydra`.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-363|ITERATION-363-render-hydra-interview-bodies]] Render hydra interview bodies

**Blocks**

- 🟢 [[ITERATION-365|ITERATION-365-link-documents-to-hydra-interviews]] Link documents to hydra interviews

**Implements**

- 🟢 [[STORY-252|STORY-252-read-hydra-interviews-as-documents]] Read hydra interviews as documents

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_363["ITERATION-363 Render hydra interview bodies"]
  ITERATION_364["ITERATION-364 Hydra parity across watch, graph, web and write guards"]
  ITERATION_365["ITERATION-365 Link documents to hydra interviews"]
  STORY_252["STORY-252 Read hydra interviews as documents"]
  ITERATION_364 -->|implements| STORY_252
  ITERATION_364 -->|blocks| ITERATION_365
  ITERATION_363 -->|blocks| ITERATION_364
  style ITERATION_364 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-364-hydra-parity-across-watch-graph-web-and-write-guards.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-364-hydra-parity-across-watch-graph-web-and-write-guards.md) · mirror, do not edit here</sub>
