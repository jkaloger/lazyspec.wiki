# ITERATION-002 — Create Form UI

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-05 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]] [[#modal|Tag-modal]] [[#input|Tag-input]]

> **Implements** [[STORY-006|STORY-006-create-form-ui-and-input-handling]] Create Form UI and Input Handling 🟢

## Changes

- Add `CreateForm` struct to `tui/app.rs` with form state (active, focused field, field values)
- Add `FormField` enum: Title, Author, Tags, Related
- Add form methods on `App`: open/close form, type chars, backspace, tab/shift-tab navigation
- Add `draw_create_form` to `tui/ui.rs` rendering a centered modal overlay
- Wire `n` keybinding in `tui/mod.rs` event loop to open create form
- Wire Esc, Tab, BackTab, Backspace, and char input in create form mode

## Test Plan

- `test_create_form_opens_with_current_type` (AC1)
- `test_create_form_initial_state` (AC2)
- `test_create_form_text_input` (AC3)
- `test_create_form_backspace` (AC4)
- `test_create_form_tab_navigation` (AC5)
- `test_create_form_shift_tab_navigation` (AC5)
- `test_create_form_cancel` (AC6)

## Notes

AC7 (visual consistency) and AC8 (help text) are rendering concerns tested by visual inspection rather than unit tests. The draw function follows existing overlay patterns.

---

## Relations

**Implements**

- 🟢 [[STORY-006|STORY-006-create-form-ui-and-input-handling]] Create Form UI and Input Handling

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_002["ITERATION-002 Create Form UI"]
  STORY_006["STORY-006 Create Form UI and Input Handling"]
  ITERATION_002 -->|implements| STORY_006
  style ITERATION_002 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-002-create-form-ui.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-002-create-form-ui.md) · mirror, do not edit here</sub>
