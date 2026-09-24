# RFC-004 — TUI Document Deletion

🟢 `accepted` · [[rfc|RFCs]] · 2026-03-05 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]] [[#deletion|Tag-deletion]] [[#modal|Tag-modal]]

> **Related to** [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool 🟢
>
> **Related to** [[RFC-003|RFC-003-tui-document-creation]] TUI Document Creation 🟢

## Summary

Add document deletion to the TUI via a confirmation dialog. Users press `d` on a selected document to open a modal that shows the document title and any documents referencing it. Enter confirms, Esc cancels.

Currently the TUI is read-only for destructive operations. Deletion requires dropping to the CLI (`lazyspec delete <path>`), breaking the browsing flow. [[STORY-003|STORY-003-tui-dashboard]] explicitly scoped this out; this RFC brings it in.

## Design Intent

Deletion is destructive and irreversible (outside of git). The dialog serves two purposes: prevent accidental deletion and surface the impact of removing a document that other documents reference. The user always makes the final call.

The implementation follows the modal overlay pattern from [[RFC-003|RFC-003-tui-document-creation]]. A `DeleteConfirm` struct captures the pending deletion state, checked in the event loop the same way `create_form.active` and `search_mode` are checked today. The actual file removal delegates to `cli::delete::run()`, and the file watcher handles store refresh.

### Dialog Layout

```
┌─ Delete? ─────────────────────────────────────┐
│                                                │
│  Delete "My Document"?                         │
│                                                │
│  Referenced by:                                │
│    • STORY-002 (implements)                    │
│    • ITERATION-001 (related-to)                │
│                                                │
│           [Enter: delete]  [Esc: cancel]       │
└────────────────────────────────────────────────┘
```

When no documents reference the target, the "Referenced by" section is omitted.

### Interaction

- `d` from normal mode (with a document selected in the DocList panel) opens the dialog
- `Enter` confirms and deletes the file
- `Esc` cancels and returns to normal mode
- No other keys are handled while the dialog is open

### State Model

```
@draft DeleteConfirm {
    active: bool,
    doc_path: PathBuf,       // path of the document to delete
    doc_title: String,       // title for display
    references: Vec<(String, PathBuf)>,  // (relation_type, referencing_doc_path)
}
```

`src/tui/app.rs#App` gains a `delete_confirm: DeleteConfirm` field. The event loop checks `app.delete_confirm.active` as a mode, slotting in alongside `create_form.active`, `search_mode`, and `fullscreen_doc`.

### Deletion Flow

1. User presses `d` with a document selected
2. `App::open_delete_confirm()` populates `DeleteConfirm` with the selected document's path, title, and referencing documents (via `store.related_to()`)
3. Dialog renders over the main layout
4. On `Enter`: call `cli::delete::run(root, &doc_path)` to remove the file
5. The file watcher detects the removal and reloads the store
6. Adjust `selected_doc` index to stay in bounds (clamp to `len - 1`, or 0 if the list is now empty)
7. Close the dialog

On `Esc`, close the dialog with no side effects.

### Edge Cases

- If the document list is empty (no document selected), `d` does nothing
- After deleting the last document of a type, `selected_doc` resets to 0
- The dialog is only reachable from the DocList panel, not the Types panel

### Config Dependency

Same as [[RFC-003|RFC-003-tui-document-creation]]. The `root` path is available via `app.store.root()` and is passed through on confirmation. No additional config needed.

## Stories

1. **Delete confirmation dialog** -- `DeleteConfirm` state, modal rendering, `d` keybinding, reference lookup, `Enter`/`Esc` handling, delegation to `cli::delete::run()`, and selection adjustment after deletion.

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[STORY-008|STORY-008-delete-confirmation-dialog]] Delete Confirmation Dialog

**Related to**

- 🟢 [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool
- 🟢 [[RFC-003|RFC-003-tui-document-creation]] TUI Document Creation

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_001["RFC-001 Core Document Management Tool"]
  RFC_003["RFC-003 TUI Document Creation"]
  RFC_004["RFC-004 TUI Document Deletion"]
  STORY_008["STORY-008 Delete Confirmation Dialog"]
  RFC_004 -->|related-to| RFC_001
  RFC_004 -->|related-to| RFC_003
  STORY_008 -->|implements| RFC_004
  style RFC_004 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-004-tui-document-deletion.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/rfcs/RFC-004-tui-document-deletion.md) · mirror, do not edit here</sub>
