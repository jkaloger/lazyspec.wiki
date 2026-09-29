# ITERATION-003 — Document Creation on Submit

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-05 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]] [[#creation|Tag-creation]] [[#engine|Tag-engine]]

> **Implements** [[STORY-007|STORY-007-document-creation-on-submit]] Document Creation on Submit 🟢

## Changes

- Add `submit_create_form(root, config)` method on `App` that validates, creates file, applies tags/relations, reloads store, and navigates to new doc
- Add `parse_relations()` helper that resolves shorthand (e.g. `RFC-001`) via `store.resolve_shorthand()` and parses optional type prefix (`implements:`, `supersedes:`, `blocks:`, `related-to:`)
- Add `update_tags()` free function that writes proper YAML sequences into frontmatter (avoids string-vs-sequence issue with `cli::update::run`)
- Wire `Enter` in create form mode in `tui/mod.rs` event loop to call `submit_create_form`
- Validation: empty title sets error and keeps form open; unresolvable relation shorthand sets error and keeps form open

## Test Plan

- `test_submit_creates_document` (AC1)
- `test_submit_creates_correct_type` (AC1)
- `test_submit_applies_tags` (AC2)
- `test_submit_applies_relations` (AC3)
- `test_submit_relation_defaults_to_related_to` (AC4)
- `test_submit_empty_title_shows_error` (AC5)
- `test_submit_invalid_relation_shows_error` (AC6)
- `test_submit_navigates_to_new_doc` (AC7)

## Notes

AC8 (file watcher pickup) requires no new code. The existing `notify` watcher in `tui/mod.rs` already watches all document directories and calls `store.reload_file()` on changes. The `submit_create_form` method also calls `store.reload_file()` directly for immediate feedback, so the user sees the doc without waiting for the watcher.

`cli::update::run` writes all values as YAML strings, which breaks tag arrays. The `update_tags` free function manipulates the YAML value tree directly to produce a proper sequence.

---

## Relations

**Implements**

- 🟢 [[STORY-007|STORY-007-document-creation-on-submit]] Document Creation on Submit

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_003["ITERATION-003 Document Creation on Submit"]
  STORY_007["STORY-007 Document Creation on Submit"]
  ITERATION_003 -->|implements| STORY_007
  style ITERATION_003 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-003-document-creation-on-submit.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/iterations/ITERATION-003-document-creation-on-submit.md) · mirror, do not edit here</sub>
