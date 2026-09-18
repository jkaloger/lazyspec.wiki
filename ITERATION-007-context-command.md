# ITERATION-007 — Context Command

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-05 · agent · edited 2026-03-27

> **Implements** [[STORY-019|STORY-019-context-command]] Context Command 🟢

## Changes

- Added `src/cli/context.rs` with `resolve_chain`, `run_json`, `run_human`
- Added `Context` subcommand to CLI with `id` arg and `--json` flag
- Chain walking follows `implements` links upward from leaf to root via `Store::get()`
- JSON output wraps chain in `{ "chain": [...] }` using shared `doc_to_json` schema
- Human-readable output shows title, type, status, path with arrow connectors

## Test Plan

- `context_walks_full_chain` — AC1: Iteration -> Story -> RFC chain in correct order
- `context_standalone_document` — AC2: RFC with no implements returns single-element chain
- `context_json_output` — AC3: JSON with chain array using consistent schema
- `context_human_output` — AC4: human-readable with all titles and types
- `context_not_found` — AC5: error on nonexistent document

## Notes

All 5 Story ACs covered.

---

## Relations

**Implements**

- 🟢 [[STORY-019|STORY-019-context-command]] Context Command

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_007["ITERATION-007 Context Command"]
  STORY_019["STORY-019 Context Command"]
  ITERATION_007 -->|implements| STORY_019
  style ITERATION_007 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-007-context-command.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-007-context-command.md) · mirror, do not edit here</sub>
