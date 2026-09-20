# STORY-168 — Milestone related-issues surfaced in frontmatter

🟢 `accepted` · [[story|Stories]] · 2026-06-26 · unknown · edited 2026-06-29

> **Implements** [[RFC-050|RFC-050-deeper-github-native-integration]] Deeper GitHub-native integration 🟢

## Context

The `github-milestones` store binds milestone documents read-only. The native relation `targets` (github_native: `milestone`, inverse `targeted-by`) is read in one direction: an issue document records which milestone it `targets`. The milestone document itself does not surface the inverse — the set of issues that target it — in its `related` frontmatter.

## Goal

When a milestone is resolved, populate its `related` frontmatter with one `targeted-by` entry per issue that targets it, so the milestone shows its member issues as related in `show`, `status --json`, and the TUI graph's `related` column.

## Acceptance criteria

- A milestone document's `related` list contains a `targeted-by` entry for every open and closed issue assigned to that milestone on GitHub.
- The entries reference issues by lazyspec shorthand ID (e.g. TICKET-n / STORY-n), not raw issue numbers or cache paths.
- The inverse is consistent with existing forward `targets` reads: if issue X `targets` milestone M, then M lists X as `targeted-by`.
- `lazyspec validate --json` reports no dangling-relation findings for the backfilled entries.
- Read-only: no writes to GitHub milestones; the `related` view is derived at resolve time.

## Non-goals

- Project board `has-member` inverse (separate work).
- Writing or reconciling native relations back to GitHub.

---

## Relations

**Implemented by** — 2/2 complete

- ⚫ [[ITERATION-223|ITERATION-223-surface-milestone-targeted-by-issues-in-related-frontmatter]] ~~Surface milestone targeted-by issues in related frontmatter~~
- 🟢 [[ITERATION-225|ITERATION-225-surface-milestone-as-forward-targets-relation-on-issue-drop-derived-targeted-by]] Surface milestone as forward targets relation on issue; drop derived targeted-by

**Implements**

- 🟢 [[RFC-050|RFC-050-deeper-github-native-integration]] Deeper GitHub-native integration

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_223["ITERATION-223 Surface milestone targeted-by issues in related frontmatter"]
  ITERATION_225["ITERATION-225 Surface milestone as forward targets relation on issue; drop derived targeted-by"]
  RFC_050["RFC-050 Deeper GitHub-native integration"]
  STORY_168["STORY-168 Milestone related-issues surfaced in frontmatter"]
  STORY_168 -->|implements| RFC_050
  ITERATION_223 -->|implements| STORY_168
  ITERATION_225 -->|implements| STORY_168
  style STORY_168 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-168-milestone-related-issues-surfaced-in-frontmatter.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-168-milestone-related-issues-surfaced-in-frontmatter.md) · mirror, do not edit here</sub>
