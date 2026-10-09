# ITERATION-346 — GitHub-native blocks read-back on fetch

🟢 `complete` · [[iteration|Iterations]] · 2026-07-22 · jkaloger · edited 2026-07-22

> **Implements** [[STORY-244|STORY-244-github-native-blocks-blocked-by-via-issue-dependencies]] GitHub-native blocks/blocked-by via issue dependencies 🔵

## Objective

`fetch` reads GitHub-native issue dependencies back into the graph as `blocks`/`blocked-by`.

## Satisfies

[[STORY-244|STORY-244-github-native-blocks-blocked-by-via-issue-dependencies]] AC3, AC6 (read side).

## Context

- Story + ACs + design: [[STORY-244]] §Design (read path)
- Touch:
  - `src/engine/gh.rs` — dependency-list read op on the REST seam (extends what the write iteration landed)
  - `src/engine/sync.rs` — on issue fetch, read native deps and inject relations, mirroring milestone read-back (sync.rs:558) and membership read-back (sync.rs:737)

## Tasks

1. `gh.rs`: dependency-list read op (an issue's native `blocked_by` set) if not already added by the write iteration.
2. `sync.rs`: on issue fetch, read native deps; inject `A blocked-by B` / `B blocks A` per the relation's declared inverse. Mirror milestone injection resolution/ordering.
3. Test-first: fake returns a native dependency; assert `show --json` / `status --json` surface `blocks`/`blocked-by` with the correct inverse direction (no output-shape change).

## Out of scope

- Write path (link/unlink native edge) — prior iteration.
- Cross-repo native deps.

## Principles/conventions

- Same as the write iteration: engine owns read-back; principle 4 fake at trait seam; `type-driven-design`, `testing`.

## Verification

- Native dependency set out-of-band on GitHub → `fetch` → `show --json` shows `blocks`/`blocked-by` in correct direction (AC3), exercised via the fake (AC6).

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-345|ITERATION-345-github-native-blocks-write-path-via-issue-dependencies]] GitHub-native blocks write path via issue dependencies

**Implements**

- 🔵 [[STORY-244|STORY-244-github-native-blocks-blocked-by-via-issue-dependencies]] GitHub-native blocks/blocked-by via issue dependencies

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_345["ITERATION-345 GitHub-native blocks write path via issue dependencies"]
  ITERATION_346["ITERATION-346 GitHub-native blocks read-back on fetch"]
  STORY_244["STORY-244 GitHub-native blocks/blocked-by via issue dependencies"]
  ITERATION_346 -->|implements| STORY_244
  ITERATION_345 -->|blocks| ITERATION_346
  style ITERATION_346 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-346-github-native-blocks-read-back-on-fetch.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-346-github-native-blocks-read-back-on-fetch.md) · mirror, do not edit here</sub>
