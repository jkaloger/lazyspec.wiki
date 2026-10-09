# STORY-294 — Browse a bundle's parts as nested rows in the TUI

🟢 `complete` · [[story|Stories]] · 2026-09-28 · Jack Kaloger · edited 2026-09-29

> **Implements** [[RFC-074|RFC-074-nested-document-bundles-and-workflow-packs]] Nested document bundles and workflow packs 🔵

## Value

As a lazyspec user browsing a bundle in the TUI, I see its parts as rows under it and can preview or open one part, so I navigate a change's `design.md` without scrolling the concatenated preview.

## Acceptance Criteria

- AC1: A document with parts (or missing declared parts) is expandable in the doc list, like a parent with children. Expanded, it shows child docs first, then one depth-1 row per part in `show --parts` order.
- AC2: Part rows render as `§ <name>`, dimmed, with no id or status cells.
- AC3: Selecting the parent row keeps the concatenated preview. Selecting a part row previews that part's body only.
- AC4: `e` on a part row opens the part file in the editor.
- AC5: A part the directory template declares but the folder lacks shows as a ghost row `§ <name> (missing)`. Its preview says the part is missing; `e` on it is a no-op.
- AC6: No config toggle. Sidecars are not listed as rows.

## Out of scope

Web view (removed, [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]]). CLI already lists parts in `show`. Creating a missing part from the TUI.

---

## Relations

**Implements**

- 🔵 [[RFC-074|RFC-074-nested-document-bundles-and-workflow-packs]] Nested document bundles and workflow packs

**Related to**

- ⚪ [[BUG-039|BUG-039-editing-a-bundle-part-raises-a-false-push-conflict]] Editing a bundle part raises a false push conflict

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_039["BUG-039 Editing a bundle part raises a false push conflict"]
  RFC_074["RFC-074 Nested document bundles and workflow packs"]
  STORY_294["STORY-294 Browse a bundle's parts as nested rows in the TUI"]
  STORY_294 -->|implements| RFC_074
  BUG_039 -->|related-to| STORY_294
  style STORY_294 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-294-browse-a-bundle-s-parts-as-nested-rows-in-the-tui.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-294-browse-a-bundle-s-parts-as-nested-rows-in-the-tui.md) · mirror, do not edit here</sub>
