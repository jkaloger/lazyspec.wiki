# STORY-260 — Edit edges in the TUI settings panel

🟢 `complete` · [[story|Stories]] · 2026-08-29 · Jack Kaloger · edited 2026-09-03

> **Implements** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢

As a DAG designer, I want to add and edit edges in the TUI settings panel, so that shaping the DAG does not require hand-editing TOML.

## Acceptance criteria

- Given the settings view, when the designer opens validation configuration, then declared edges are listed by `name` with their `from`, `via`, and target set visible.
- Given an edge row, when the designer drills in, then `from`, `to`, `via`, `traversal`, and `required` are all editable.
- Given the `to` field, when edited, then multiple target types can be added and removed individually, and `"*"` is offered as a choice alongside declared type names.
- Given an edit that would produce a load error (unknown type, unknown relationship, contradictory traversal, `required` on wildcard `from`), when the designer saves it, then the TUI refuses the save with the same message the loader would give — not a different wording — and lands the cursor on the edge field at fault.
- Given a committed edit, when the config is written, then unrelated sections, comments, and ordering are preserved.
- Given a new edge seeded from the panel, when created, then it lands with a valid default shape rather than an empty row that fails to load.

## Notes

`src/tui/state/app.rs` carries 16 `ValidationRule::ParentChild` sites and `src/tui/views/panels.rs` carries the shape-cycling logic that switches a rule between `parent-child` and `relation-existence`. With one edge shape, shape-cycling has nothing to cycle and comes out.

Sharing the loader's validation rather than reimplementing it is the point of the fourth criterion — two spellings of the same error is how they drift.

**Amended 2026-09-02 ([[ITERATION-389|ITERATION-389-reject-an-edge-edit-in-the-loader-s-own-words]]):** the fourth criterion said "when the designer commits it", which read as the field commit. The panel has two commits and only the save meets the loader: `Config::parse` is whole-config and all-or-nothing, so running it at field-commit time would refuse an edge edit over an unrelated hole elsewhere in the buffer, and would refuse legitimate two-field waypoints (widening `from` to `*` before clearing `required`). Narrowing it to the edited row would be the second spelling this criterion exists to prevent. The criterion now says "saves", names the unknown-relationship error it always covered, and asks for the cursor landing the iteration built.

**Amended 2026-09-02 ([[ITERATION-387|ITERATION-387-edit-an-edge-s-fields-from-the-settings-panel]]):** the second criterion listed `require_to_status`. [[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]] abandoned status-conditioned gating outright and the field was removed from `EdgeDef` in `40b91f3`, so there is nothing to make editable. The criterion now names the five fields an edge row actually carries beyond `name`.

---

## Relations

**Blocked by**

- 🟢 [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] Declare an edge whose target may be any of several types

**Implemented by** — 6/6 complete

- 🟢 [[ITERATION-386|ITERATION-386-list-declared-edges-in-the-tui-settings-panel]] List declared edges in the TUI settings panel
- 🟢 [[ITERATION-387|ITERATION-387-edit-an-edge-s-fields-from-the-settings-panel]] Edit an edge's fields from the settings panel
- 🟢 [[ITERATION-388|ITERATION-388-write-an-edited-edge-back-without-disturbing-the-file]] Write an edited edge back without disturbing the file
- 🟢 [[ITERATION-389|ITERATION-389-reject-an-edge-edit-in-the-loader-s-own-words]] Reject an edge edit in the loader's own words
- 🟢 [[ITERATION-390|ITERATION-390-seed-a-new-edge-with-a-shape-that-loads]] Seed a new edge with a shape that loads
- 🟢 [[ITERATION-391|ITERATION-391-choose-target-types-one-at-a-time-wildcard-included]] Choose target types one at a time, wildcard included

**Implements**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_386["ITERATION-386 List declared edges in the TUI settings panel"]
  ITERATION_387["ITERATION-387 Edit an edge's fields from the settings panel"]
  ITERATION_388["ITERATION-388 Write an edited edge back without disturbing the file"]
  ITERATION_389["ITERATION-389 Reject an edge edit in the loader's own words"]
  ITERATION_390["ITERATION-390 Seed a new edge with a shape that loads"]
  ITERATION_391["ITERATION-391 Choose target types one at a time, wildcard included"]
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_254["STORY-254 Declare an edge whose target may be any of several types"]
  STORY_260["STORY-260 Edit edges in the TUI settings panel"]
  STORY_260 -->|implements| RFC_067
  ITERATION_386 -->|implements| STORY_260
  ITERATION_387 -->|implements| STORY_260
  ITERATION_388 -->|implements| STORY_260
  ITERATION_389 -->|implements| STORY_260
  ITERATION_390 -->|implements| STORY_260
  ITERATION_391 -->|implements| STORY_260
  STORY_254 -->|blocks| STORY_260
  style STORY_260 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-260-edit-edges-in-the-tui-settings-panel.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/stories/STORY-260-edit-edges-in-the-tui-settings-panel.md) · mirror, do not edit here</sub>
