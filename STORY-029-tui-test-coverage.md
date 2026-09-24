# STORY-029 — TUI Test Coverage

🟢 `accepted` · [[story|Stories]] · 2026-03-05 · agent · edited 2026-03-27
[[#testing|Tag-testing]] [[#tui|Tag-tui]] [[#quality|Tag-quality]]

> **Implements** [[RFC-009|RFC-009-codebase-quality-baseline]] Codebase Quality Baseline 🟢

## Context

19 of 36 public `App` methods have no test coverage. After [[ITERATION-014|ITERATION-014-cli-and-tui-cleanup]] extracts key handlers into `App` methods, the full key dispatch path becomes testable without a terminal backend.

## Acceptance Criteria

- **Given** `App` has search methods (`enter_search`, `exit_search`, `update_search`, `select_search_result`)
  **When** the test suite runs
  **Then** each method has at least one test covering its primary behavior

- **Given** `App` has scroll methods (`scroll_down`, `scroll_up`, `enter_fullscreen`, `exit_fullscreen`)
  **When** the test suite runs
  **Then** each method has at least one test covering boundary behavior

- **Given** `App` has relation methods (`move_relation_down`, `move_relation_up`, `navigate_to_relation`, `toggle_preview_tab`)
  **When** the test suite runs
  **Then** each method has at least one test covering its primary behavior

- **Given** `App` has a `handle_key` method (added by [[ITERATION-014|ITERATION-014-cli-and-tui-cleanup]])
  **When** the test suite runs
  **Then** integration tests verify key dispatch for each mode (normal, search, fullscreen, create form, delete confirm)

## Scope

### In Scope

- [[ITERATION-017|ITERATION-017-tui-test-coverage]]: TUI Test Coverage

### Out of Scope

- UI rendering tests (would require terminal backend mocking)
- Engine or CLI test coverage gaps

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-017|ITERATION-017-tui-test-coverage]] TUI Test Coverage

**Implements**

- 🟢 [[RFC-009|RFC-009-codebase-quality-baseline]] Codebase Quality Baseline

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_017["ITERATION-017 TUI Test Coverage"]
  RFC_009["RFC-009 Codebase Quality Baseline"]
  STORY_029["STORY-029 TUI Test Coverage"]
  STORY_029 -->|implements| RFC_009
  ITERATION_017 -->|implements| STORY_029
  style STORY_029 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-029-tui-test-coverage.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-029-tui-test-coverage.md) · mirror, do not edit here</sub>
