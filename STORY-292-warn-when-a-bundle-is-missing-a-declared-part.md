# STORY-292 — Warn when a bundle is missing a declared part

🟢 `complete` · [[story|Stories]] · 2026-09-28 · Jack Kaloger · edited 2026-09-29

> **Implements** [[RFC-074|RFC-074-nested-document-bundles-and-workflow-packs]] Nested document bundles and workflow packs 🔵

## Value

As a lazyspec user, I see when a document's folder lacks a part its template declares, so an incomplete change (no `design.md` yet) surfaces in `validate` and the TUI before review, not when someone opens it.

## Acceptance Criteria

- AC1: New validate rule `missing-part`. For each document whose type template is a directory, every file the directory declares other than `index.md` (parts and sidecars) that is absent from the document folder yields a warning `{path, part}`.
- AC2: `validate --id <id>` scopes the rule to that document. `validate --json` and `status --json` carry the finding with the same shape.
- AC3: A type with a flat-file template never produces `missing-part`. Extra parts never produce a finding. Severity is always warning; no per-part config.
- AC4: Older documents of a type whose template later became a directory get the warning. No migration, no ignore.
- AC5: TUI warnings panel lists `missing-part` findings alongside existing warnings.

## Out of scope

Per-part severity (wrap `validate --json` in CI for a hard error). Flagging a part whose `# Title` matches no template part (deferred in [[RFC-074|RFC-074-nested-document-bundles-and-workflow-packs]]).

---

## Relations

**Blocked by**

- 🟢 [[STORY-291|STORY-291-scaffold-read-and-write-a-bundled-document]] Scaffold, read and write a bundled document

**Implements**

- 🔵 [[RFC-074|RFC-074-nested-document-bundles-and-workflow-packs]] Nested document bundles and workflow packs

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_074["RFC-074 Nested document bundles and workflow packs"]
  STORY_291["STORY-291 Scaffold, read and write a bundled document"]
  STORY_292["STORY-292 Warn when a bundle is missing a declared part"]
  STORY_292 -->|implements| RFC_074
  STORY_291 -->|blocks| STORY_292
  style STORY_292 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-292-warn-when-a-bundle-is-missing-a-declared-part.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-292-warn-when-a-bundle-is-missing-a-declared-part.md) · mirror, do not edit here</sub>
