# ITERATION-418 — Stamp reviewed with HEAD when pinning

🟢 `complete` · [[iteration|Iterations]] · 2026-09-07 · Jack Kaloger · edited 2026-09-08

> **Implements** [[STORY-270|STORY-270-stamp-a-document-as-reviewed-against-current-code]] Stamp a document as reviewed against current code 🟢

## Objective

`pin <id>` writes `reviewed: <HEAD sha>` alongside its existing `@ref` blob-hash pinning, in one run.

## Satisfies

[[STORY-270|STORY-270-stamp-a-document-as-reviewed-against-current-code]] AC1, AC2, AC3, AC4, AC5. Closes the story.

## Context

- Story + ACs: [[STORY-270|STORY-270-stamp-a-document-as-reviewed-against-current-code]]
- One verb, no `review` alias; `head` on `GitRefOps` rather than a second trait: [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Decisions 6, §Interfaces
- Touch:
  - `src/engine/git_ref.rs:11` `GitRefOps` -- add `head`. `read_commit_timestamp` (trait `:48`, real impl `:308`, fake `:353` and `:448`) is the precedent for a read-only query on this trait. Follow it down to the fake's queued-result shape.
  - `src/cli/pin.rs:40` `pin_document` returns a rewritten body. `reviewed` is frontmatter, not body -- write it through the same frontmatter writer `update` and `src/engine/provenance.rs:33` use. Do not string-edit the front matter.
  - `PinResult` (`src/cli/pin.rs:26`) gains the sha, so `--json` (AC4) reads a field rather than re-deriving it.
- AC5: read `HEAD` before writing anything. A failure leaves the document byte-identical.
- AC2 is plain overwrite. There is no history to keep on `reviewed`.

## Tasks

1. Add `head` to `GitRefOps`, its real implementation, and a fake returning a fixed sha, mirroring `read_commit_timestamp`.
2. Test-first: `pin` on a document with no `reviewed` writes the fake's sha; on one with a stale value, replaces it (AC1, AC2).
3. Test-first: a document with `@ref` directives gets blob hashes and `reviewed` in the same run (AC3).
4. Test-first: `head` erroring makes the command report it and leaves the file unchanged (AC5).
5. Implement; carry the sha on `PinResult` and into `--json` (AC4).
6. README: the `pin` description.

## Out of scope

- Judging `reviewed` -- [[RFC-069|RFC-069-document-trust-and-staleness-signals]].
- Using it for rename detection -- [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]].
- A `review <id>` alias. [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Decisions 6 rejects it.

## Principles/conventions

`cargo run --quiet -- convention`. [[DICTUM-002|DICTUM-002-trait-usage]]: the trait exists for the testability seam, and the fake lives in the consumer's `#[cfg(test)]`.

## Verification

`cargo run --quiet -- pin RFC-068 --json | jq -r .reviewed` equals `git rev-parse HEAD`, and the file's `@ref` hashes are unchanged from a prior `pin`. Revert the document afterwards.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-407|ITERATION-407-parse-governs-and-reviewed-frontmatter-and-the-governs-config-section]] Parse governs and reviewed frontmatter and the governs config section

**Implements**

- 🟢 [[STORY-270|STORY-270-stamp-a-document-as-reviewed-against-current-code]] Stamp a document as reviewed against current code

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_407["ITERATION-407 Parse governs and reviewed frontmatter and the governs config section"]
  ITERATION_418["ITERATION-418 Stamp reviewed with HEAD when pinning"]
  STORY_270["STORY-270 Stamp a document as reviewed against current code"]
  ITERATION_418 -->|implements| STORY_270
  ITERATION_407 -->|blocks| ITERATION_418
  style ITERATION_418 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-418-stamp-reviewed-with-head-when-pinning.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/iterations/ITERATION-418-stamp-reviewed-with-head-when-pinning.md) · mirror, do not edit here</sub>
