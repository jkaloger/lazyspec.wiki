# STORY-301 — Show inverse relations on a document

🟡 `draft` · [[story|Stories]] · 2026-10-05 · Jack Kaloger · edited 2026-10-05

> **Implements** [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships 🟢

## Value

As a reader of a document, I want `show` to list relations pointing at it, so I can see what folds into, supersedes or implements this document without searching from the other end.

## Acceptance Criteria

- AC1: `show <id>` text prints a section of inbound relations, each as the declared inverse keyword and the source (`implemented-by: STORY-297`). Symmetric relations print once.
- AC2: `show --json` adds an `inverse_related` array of `{type, target}`, always present, empty when none. `type` is the inverse keyword; a relation with no declared inverse uses the canonical name.
- AC3: The TUI Relations tab lists inbound relations under the same keywords.
- AC4: Inverse keywords come from `[[relationships]]` config, never hard-coded.

## Scope

### In Scope

- `Store::reverse_links_for` (`src/engine/store.rs:854`) as the data source; `Config::inverse_of` (`src/engine/config.rs:2437`) for the keyword.
- `doc_to_json` (`src/engine/doc_json.rs:35`) emits only the forward `related` today, so inbound edges are invisible to `show` and `show --json`.

### Out of Scope

- Web view: removed by [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]]. AGENTS.md still mentions it.
- Editing inbound relations from `show`.
- Changing `context` traversal.

## Notes

The TUI Relations tab (`relation_sections`, `src/tui/state/app.rs:2905`) is built from `resolve_chain` plus declared `related`, so it shows inbound edges only where traversal follows them. Inbound edges otherwise appear only in the delete-confirm dialog (`referenced_by`, `src/tui/state/app.rs:3230`).

---

## Relations

**Implements**

- 🟢 [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_042["RFC-042 Unopinionated document types and relationships"]
  STORY_301["STORY-301 Show inverse relations on a document"]
  STORY_301 -->|implements| RFC_042
  style STORY_301 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-301-show-inverse-relations-on-a-document.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-301-show-inverse-relations-on-a-document.md) · mirror, do not edit here</sub>
