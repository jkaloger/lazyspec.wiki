# ITERATION-139 — Derive document date from GitHub issue created_at

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-28 · jkaloger · edited 2026-03-29

> **Implements** `docs/stories/STORY-101-issue-body-format-and-parsing.md`  ⚪

## Context

`parse_issue()` in `src/engine/issue_cache.rs` sets `date: Utc::now().date_naive()`, meaning every document gets today's date on each fetch. The `GhIssue` struct has `updated_at` but no `created_at`. We want `created_at`.

## Changes

1. Add `created_at: String` field to `GhIssue` struct in `src/engine/gh.rs`, request `createdAt` in the GraphQL query in `issue_cache.rs`, parse `issue.created_at` (ISO 8601) into `NaiveDate` in `parse_issue()` and use it for `DocMeta.date`, falling back to `Utc::now().date_naive()` if parsing fails. Add a unit test for `parse_issue()` with a known `created_at` that asserts the correct date.

## Test Plan

- Unit test: `parse_issue()` with a known `created_at` produces the correct date
- Integration: run `cargo run -- fetch` and verify cached docs have the issue's creation date, not today's date

## Notes

ACs addressed: Document date reflects issue creation date, not fetch time

---

## Relations

**Implements**

- ⚪ `docs/stories/STORY-101-issue-body-format-and-parsing.md` 

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_139["ITERATION-139 Derive document date from GitHub issue created_at"]
  docs_stories_STORY_101_issue_body_format_and_parsing_md["docs/stories/STORY-101-issue-body-format-and-parsing.md "]
  ITERATION_139 -->|implements| docs_stories_STORY_101_issue_body_format_and_parsing_md
  style ITERATION_139 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-139-derive-document-date-from-github-issue-created-at.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-139-derive-document-date-from-github-issue-created-at.md) · mirror, do not edit here</sub>
