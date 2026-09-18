# RFC-044 — Fast linked-document creation

⚫ `superseded` · [[rfc|RFCs]] · 2026-06-18 · jkaloger · edited 2026-07-20

> **Related to** [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships 🟢
>
> **Related to** [[RFC-043|RFC-043-fuzzy-search-across-cli-and-tui]] Fuzzy search across CLI and TUI 🟢

## Problem

Creating a doc linked to another is multi-step: `create`, recall/look up target id, `link`. TUI has no single motion to relate a new doc to an existing one. Relating a story to an RFC is slow and breaks flow.

## Intent

One motion to spawn a document and link it. TUI telescope-style picker: choose type, choose relationship, fuzzy-find target, create + link atomically. CLI gets a `--link` flag so the same is one command.

## Sketch

Depends on:
- Relationship types as config (declared `[[relationships]]`) — picker lists only valid relationships for the chosen source/target pair.
- Fuzzy matcher — picker target search.

CLI:

```
@draft lazyspec create story "Title" --link implements RFC-042
```

Creates the story, links `implements`→[[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] in one call. Target accepts partial id/title via fuzzy resolution.

TUI:
- Keybind opens picker overlay. Pick relationship type (from config). Fuzzy-find target doc. New doc created + linked on confirm.
- Reuse external-editor suspend pattern (`src/tui/views/keys.rs`) where relevant.

## Stories

- CLI `create --link <rel> <target>` (atomic create+link, fuzzy target resolution).
- TUI telescope picker overlay (relationship + fuzzy target).
- Validate chosen relationship against `[[relationships]]` rules at create time.

## Open questions

- Picker order: type → relationship → target, or target-first?
- Reuse TUI search overlay component vs new picker?
- Link an existing doc (not just freshly created) through the same picker?

---

## Relations

**Related to**

- 🟢 [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships
- 🟢 [[RFC-043|RFC-043-fuzzy-search-across-cli-and-tui]] Fuzzy search across CLI and TUI

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_042["RFC-042 Unopinionated document types and relationships"]
  RFC_043["RFC-043 Fuzzy search across CLI and TUI"]
  RFC_044["RFC-044 Fast linked-document creation"]
  RFC_044 -->|related-to| RFC_042
  RFC_044 -->|related-to| RFC_043
  style RFC_044 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-044-fast-linked-document-creation.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/rfcs/RFC-044-fast-linked-document-creation.md) · mirror, do not edit here</sub>
