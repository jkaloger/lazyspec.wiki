# ITERATION-410 — Print governs and reviewed in show

🟢 `complete` · [[iteration|Iterations]] · 2026-09-07 · Jack Kaloger · edited 2026-09-07

> **Implements** [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] Find the documents that govern a file 🟢

## Objective

`show <id>` and `show <id> --json` print a document's pins.

## Satisfies

[[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] AC5. Closes the story.

## Context

- Story + ACs: [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]]
- [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Design "Lookup" last line is the whole requirement.
- Fields land in [[ITERATION-407|ITERATION-407-parse-governs-and-reviewed-frontmatter-and-the-governs-config-section]].
- Touch: `src/cli/show.rs:93` `run`, `:187` `run_json`.
- Human output follows how `tags` and `provenance` render -- the row is absent when the field is empty, not an empty row.
- JSON keeps the shape agents already get from `provenance` (always present, empty list when unset) and `assignee` (`null` when unset).

## Tasks

1. Test-first: `show --json` on a pinned document carries `governs` and `reviewed`; on an unpinned one, `[]` and `null`.
2. Test-first: human `show` prints both when set and neither row when unset.
3. Implement.
4. README: the `show` output description, if it enumerates fields.

## Out of scope

- TUI and web detail rendering -- [[STORY-269|STORY-269-look-up-governing-documents-from-the-tui-and-web]] AC1, AC2.
- `why`, validation.

## Principles/conventions

`cargo run --quiet -- convention`. [[DICTUM-006|DICTUM-006-cli-patterns]] on consistent JSON shapes.

## Verification

`cargo run --quiet -- show RFC-068 --json | jq '.governs, .reviewed'` gives `[]` and `null`; the same after pinning gives the authored values.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-407|ITERATION-407-parse-governs-and-reviewed-frontmatter-and-the-governs-config-section]] Parse governs and reviewed frontmatter and the governs config section

**Implements**

- 🟢 [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] Find the documents that govern a file

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_407["ITERATION-407 Parse governs and reviewed frontmatter and the governs config section"]
  ITERATION_410["ITERATION-410 Print governs and reviewed in show"]
  STORY_265["STORY-265 Find the documents that govern a file"]
  ITERATION_410 -->|implements| STORY_265
  ITERATION_407 -->|blocks| ITERATION_410
  style ITERATION_410 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-410-print-governs-and-reviewed-in-show.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/iterations/ITERATION-410-print-governs-and-reviewed-in-show.md) · mirror, do not edit here</sub>
