# ITERATION-140 — TUI link edits propagate to GitHub Issues frontmatter

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-28 · jkaloger · edited 2026-03-29

> **Implements** [[STORY-098|STORY-098-github-issues-tui-integration]] GitHub Issues TUI integration 🟢

## Context

`cli::link::link()` writes frontmatter to the local cache file but never pushes changes back to GitHub. Status updates work because they go through `cli::update::run_with_config()` → `gh_store.update()`. Link edits bypass this entirely.

## Changes

1. In `cli::link::link()` and `cli::link::unlink()`: after writing the cache file, detect if the document is GitHub-backed (check if path is under `.lazyspec/cache/`). If GitHub-backed, read the updated cache file and push the full body (with updated frontmatter) to GitHub via `gh_store.update()` with a "body" field. Follow the pattern from `cli::update.rs` which already does this for status changes. Extend `store_dispatch.rs` `GithubIssuesStore::update()` if needed. Add a unit test that verifies `link()` on a GitHub-backed document triggers a push to GitHub.
2. In `tui/state/app.rs` `confirm_link()`: ensure the GitHub push path is triggered after `link()` completes, matching how status updates already call through to the GitHub store. Verify with existing TUI test patterns.

## Test Plan

- Unit test: `link()` on a GitHub-backed document triggers a push to GitHub (mock the API call)
- Manual: add a relationship in the TUI to a GH-issues doc, verify the GitHub issue body updates with the new `related:` entry
- Manual: remove a relationship, verify it's removed from the GitHub issue body

## Notes

ACs addressed: TUI link/unlink edits sync to GitHub Issues, matching how status updates already work

Files:
- Modified: `src/cli/link.rs`, `src/tui/state/app.rs`, possibly `src/engine/store_dispatch.rs`
- Comparison: `src/cli/update.rs` (working pattern for GitHub push)

---

## Relations

**Implements**

- 🟢 [[STORY-098|STORY-098-github-issues-tui-integration]] GitHub Issues TUI integration

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_140["ITERATION-140 TUI link edits propagate to GitHub Issues frontmatter"]
  STORY_098["STORY-098 GitHub Issues TUI integration"]
  ITERATION_140 -->|implements| STORY_098
  style ITERATION_140 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-140-tui-link-edits-propagate-to-github-issues-frontmatter.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/iterations/ITERATION-140-tui-link-edits-propagate-to-github-issues-frontmatter.md) · mirror, do not edit here</sub>
