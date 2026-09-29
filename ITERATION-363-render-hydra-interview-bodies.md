# ITERATION-363 — Render hydra interview bodies

🟢 `accepted` · [[iteration|Iterations]] · 2026-08-17 · Jack Kaloger · edited 2026-08-17

> **Implements** [[STORY-252|STORY-252-read-hydra-interviews-as-documents]] Read hydra interviews as documents 🟢
>
> **Blocks** [[ITERATION-364|ITERATION-364-hydra-parity-across-watch-graph-web-and-write-guards]] Hydra parity across watch, graph, web and write guards 🟢

## Objective

`lazyspec show` on a hydra document displays the intent, the ASCII tree, and every decision with its rationale and rejected alternatives.

## Satisfies

[[STORY-252|STORY-252-read-hydra-interviews-as-documents]] AC2, AC4. Depends on [[ITERATION-362|ITERATION-362-hydra-store-backend-and-json-loader]].

## Context

- Story + ACs: [[STORY-252|STORY-252-read-hydra-interviews-as-documents]]
- Body layout, and why rationale/rejected are included: [[RFC-066|RFC-066-hydra-interviews-as-a-lazyspec-store]] §Body rendering
- Reference rendering to match: `hydra tree` output, and the tree shown in `.hydra/hydra-store.json`
- Touch: `src/engine/store/hydra.rs` (`render_body`, `render_ascii`)

## Tasks

1. Implement `render_ascii` over the parsed heads: spanning tree by parent, document order, answered/open/cauterised markers, and `blocked by <slugs>` annotations. Match `hydra tree`'s shape closely enough that a reader recognises it; exact glyph parity is not required.
2. Implement `render_body` to the layout in [[RFC-066|RFC-066-hydra-interviews-as-a-lazyspec-store]] §Body rendering.
3. Place cauterised heads under Decisions with their `cauterised_by`, never under Open questions.
4. Escape or fence any answer text that would break the surrounding markdown — answers are free prose and routinely contain backticks and fenced blocks.
5. Snapshot-style tests over a fixture tree covering: an answered head with rejected alternatives, a cauterised head, a blocked open head, and an empty tree.

## Out of scope

- Any change to id or status derivation ([[ITERATION-362|ITERATION-362-hydra-store-backend-and-json-loader]]).
- TUI or web specific rendering — both consume the same body.
- Caching the rendered body. [[RFC-066|RFC-066-hydra-interviews-as-a-lazyspec-store]] §Risks accepts per-load rendering until measured.

## Principles/conventions

`lazyspec convention`. Rendering belongs in the engine, not the TUI or CLI layer.

## Verification

`cargo run -- show HYDRA-HYDRA-STORE` renders 20 decisions and 1 cauterised head, and the markdown fences in the output are balanced.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-362|ITERATION-362-hydra-store-backend-and-json-loader]] Hydra store backend and JSON loader

**Blocks**

- 🟢 [[ITERATION-364|ITERATION-364-hydra-parity-across-watch-graph-web-and-write-guards]] Hydra parity across watch, graph, web and write guards

**Implements**

- 🟢 [[STORY-252|STORY-252-read-hydra-interviews-as-documents]] Read hydra interviews as documents

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_362["ITERATION-362 Hydra store backend and JSON loader"]
  ITERATION_363["ITERATION-363 Render hydra interview bodies"]
  ITERATION_364["ITERATION-364 Hydra parity across watch, graph, web and write guards"]
  STORY_252["STORY-252 Read hydra interviews as documents"]
  ITERATION_363 -->|implements| STORY_252
  ITERATION_363 -->|blocks| ITERATION_364
  ITERATION_362 -->|blocks| ITERATION_363
  style ITERATION_363 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-363-render-hydra-interview-bodies.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/iterations/ITERATION-363-render-hydra-interview-bodies.md) · mirror, do not edit here</sub>
