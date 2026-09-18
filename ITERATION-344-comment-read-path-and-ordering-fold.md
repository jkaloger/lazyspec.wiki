# ITERATION-344 — Comment read path and ordering fold

🟡 `draft` · [[iteration|Iterations]] · 2026-07-21 · jack · edited 2026-07-22

> **Implements** [[STORY-232|STORY-232-post-a-comment-on-a-document-and-read-it-back]] ~~Post a comment on a document and read it back~~ ⚫

## Objective

List a document's comments, ULID-ordered, in both `--json` and a pretty terminal view.

## Satisfies

[[STORY-232|STORY-232-post-a-comment-on-a-document-and-read-it-back]] AC3 (`--json`, distinct entries, ULID order) and AC4 (pretty print: author + relative time). Depends on ITER-A (write path + envelope).

## Context

- Story + ACs: [[STORY-232|STORY-232-post-a-comment-on-a-document-and-read-it-back]].
- Output-parity rule + envelope: [[RFC-060|RFC-060-comment-layer-documents-as-a-blackboard-for-agent-orchestration]] §Interfaces ("Output modes"), §Design (envelope).
- Conventions: `docs/convention/DICTUM-006-cli-patterns.md` (`--json` + pretty from same data), `docs/convention/DICTUM-004-testing.md` (TDD).
- Touch:
  - `src/engine/comment.rs` — read all comments for a doc + ordering fold (sort by ULID). No threading/resolution fold here.
  - `src/cli/comment.rs` — `comments` handler: `--json` (envelope + attribute map per entry) and default pretty (author + relative time per entry).
  - `src/cli.rs` — add `comments <doc>` to the `Commands` enum.

## Tasks

1. Test-first: engine test — two appended comments read back as distinct entries in ULID order; CLI test — `--json` shape (envelope + attrs) and pretty output both derive from the same folded list.
2. Implement the read + ordering fold (sort-by-ULID) in `src/engine/comment.rs`.
3. Wire `comments <doc>` CLI with `--json` and pretty (relative-time formatting consistent with existing CLI output; see `src/cli/status.rs` / `src/cli/show.rs`).

## Out of scope

- Threading tree (`in_reply_to` fold) → [[STORY-233|STORY-233-reply-to-a-comment-and-see-the-thread-nest]]; resolution fold → [[STORY-236|STORY-236-resolve-a-comment-thread]].
- `--since` cursor → [[STORY-239|STORY-239-catch-up-on-comments-since-a-revision]].
- TUI pane / web tree → [[STORY-242|STORY-242-tui-comment-thread-pane]] / [[STORY-243|STORY-243-web-view-comment-thread]].

## Principles/conventions

Pointers only: [[DICTUM-006|DICTUM-006-cli-patterns]] (both views render the same folded data — convention principle 2), [[DICTUM-004|DICTUM-004-testing]] (TDD).

## Verification

After two `comment add`s to a doc, `lazyspec comments <doc> --json` returns both entries ULID-ordered with envelope + attribute map; `lazyspec comments <doc>` prints each with author + relative timestamp.

---

## Relations

**Implements**

- ⚫ [[STORY-232|STORY-232-post-a-comment-on-a-document-and-read-it-back]] ~~Post a comment on a document and read it back~~

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_344["ITERATION-344 Comment read path and ordering fold"]
  STORY_232["STORY-232 Post a comment on a document and read it back"]
  ITERATION_344 -->|implements| STORY_232
  style ITERATION_344 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-344-comment-read-path-and-ordering-fold.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-344-comment-read-path-and-ordering-fold.md) · mirror, do not edit here</sub>
