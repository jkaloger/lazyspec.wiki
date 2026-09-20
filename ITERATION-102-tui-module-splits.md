# ITERATION-102 — TUI Module Splits

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-23 · unknown · edited 2026-03-27

> **Implements** [[STORY-081|STORY-081-tui-nesting-naming-and-module-splits]] TUI Nesting, Naming, and Module Splits 🟢

Covers [[RFC-032|RFC-032-code-quality-remediation-audit-007-findings]] streams 5a, 5b, and 5c. Splits the three largest TUI source files into focused sub-modules. All public items are re-exported so call sites outside each module require no changes. Should follow [[ITERATION-101|ITERATION-101-cli-fix-module-restructure]] so splits are applied against already-renamed functions.

## Changes

### 5a: Split ui.rs into ui/

- [ ] Create `src/tui/ui/` directory with `colors.rs`, `layout.rs`, `panels.rs`, and `overlays.rs`
- [ ] Move `status_color`, `tag_color` to `colors.rs`
- [ ] Move `wrapped_line_count`, `calculate_image_height` to `layout.rs`
- [ ] Move `draw_doc_list`, `render_document_preview`, `render_relationship_sections` to `panels.rs`
- [ ] Move `draw_help`, `draw_create_form`, `draw_delete_confirm`, `draw_status_picker`, `draw_link_editor`, `draw_agent_dialog`, `draw_search`, `draw_warnings` to `overlays.rs`
- [ ] Retain `draw()` and the layout dispatch logic in `ui.rs` as the module root
- [ ] Re-export all public items from `ui.rs` so external imports are unchanged

### 5b: Split app.rs into app/

- [ ] Create `src/tui/app/` directory with `forms.rs`, `cache.rs`, `keys.rs`, and `graph.rs`
- [ ] Move `CreateForm`, `DeleteConfirm`, `StatusPicker`, `LinkEditor`, `AgentDialog` structs and their methods to `forms.rs`
- [ ] Move body expansion, diagram rendering, and filtered docs cache logic to `cache.rs`
- [ ] Move `handle_key` and the key dispatch match tree to `keys.rs`
- [ ] Move `rebuild_graph` and `traverse_dependency_chain` to `graph.rs`
- [ ] Retain the `App` struct definition and core state fields in `app.rs`
- [ ] Re-export all public items from `app.rs` so external imports are unchanged

### 5c: Split gfm.rs into gfm/

- [ ] Create `src/tui/gfm/` directory with `parse.rs` and `render.rs`
- [ ] Move `extract_gfm_segments` and all extractor structs (from [[ITERATION-101|ITERATION-101-cli-fix-module-restructure]]) to `parse.rs`
- [ ] Move segment-to-`Line` conversion and styling logic to `render.rs`
- [ ] Retain the `GfmSegment` enum and re-exports in `gfm.rs` as the module root

## Test Plan

- [ ] `cargo build` passes with no warnings after each file split
- [ ] `cargo test` passes after all three splits are complete
- [ ] Confirm no `use` paths outside `ui/`, `app/`, or `gfm/` need updating (imports resolve via module roots)
- [ ] Manually smoke-test the TUI: open document list, preview, fullscreen, filter panel, link editor, and help overlay

## Notes

These splits are purely structural. Each split should be its own commit so that any import resolution errors are isolated to the relevant module. Apply 5c after [[ITERATION-101|ITERATION-101-cli-fix-module-restructure]] is merged so the extractor structs already exist in `gfm.rs` before moving them to `gfm/parse.rs`.

---

## Relations

**Implements**

- 🟢 [[STORY-081|STORY-081-tui-nesting-naming-and-module-splits]] TUI Nesting, Naming, and Module Splits

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_102["ITERATION-102 TUI Module Splits"]
  STORY_081["STORY-081 TUI Nesting, Naming, and Module Splits"]
  ITERATION_102 -->|implements| STORY_081
  style ITERATION_102 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-102-tui-module-splits.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-102-tui-module-splits.md) · mirror, do not edit here</sub>
