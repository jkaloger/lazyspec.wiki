# STORY-238 — Fetch materializes git-ref comments to markdown

⚫ `rejected` · [[story|Stories]] · 2026-07-21 · jack · edited 2026-07-22

> **Implements** [[RFC-060|RFC-060-comment-layer-documents-as-a-blackboard-for-agent-orchestration]] ~~Comment layer: attributed append-only annotations on documents~~ ⚫

## Story

As a reviewer, I want `lazyspec fetch` to materialize git-ref comments into committed markdown, so that ephemeral live chatter becomes a durable, `cat`-able, PR-reviewable artifact I can share.

Extends the existing `fetch` command (which already pulls git-ref / remote documents into local markdown) one layer down to comments — no bespoke `comment materialize` verb (convention principle 5: reuse the norm).

## Scope

- `lazyspec fetch` folds ref-backed comment streams into committed maildir markdown files under each document's `comments/` directory, alongside the documents it already fetches.
- `--type <doc-type>` filter is honoured for comments as it is for documents.
- Materialized comments are ordinary markdown (the filesystem-store shape), so all existing readers work.

Out of scope: `--since` cursor (next story); native GitHub/ClickUp comment fetch (their own stories).

## Acceptance Criteria

- **Given** a document with git-ref comments, **when** I run `lazyspec fetch`, **then** each ref-backed comment is written as a ULID-named markdown file under the doc's `comments/` directory, `cat`-able and PR-reviewable.
- **Given** a materialized thread, **when** I run `comments <doc>`, **then** the folded result matches the ref-backed fold (materialization is loss-free for envelope + attributes).
- **Given** `fetch --type rfc`, **then** only rfc documents' comments are materialized.
- **Given** a comment already materialized, **when** I run `fetch` again, **then** it is not duplicated (idempotent by ULID filename).

## Notes

This is the bridge from the live lane (git-ref) to the durable/shared lane (committed markdown). Which store is live vs durable is configuration, not hard-coded policy. Cross-GitHub sharing goes through this materialized markdown, not raw refs.

---

## Relations

**Implements**

- ⚫ [[RFC-060|RFC-060-comment-layer-documents-as-a-blackboard-for-agent-orchestration]] ~~Comment layer: attributed append-only annotations on documents~~

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_060["RFC-060 Comment layer: attributed append-only annotations on documents"]
  STORY_238["STORY-238 Fetch materializes git-ref comments to markdown"]
  STORY_238 -->|implements| RFC_060
  style STORY_238 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-238-fetch-materializes-git-ref-comments-to-markdown.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-238-fetch-materializes-git-ref-comments-to-markdown.md) · mirror, do not edit here</sub>
