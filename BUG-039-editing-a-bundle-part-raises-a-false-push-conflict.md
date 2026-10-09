# BUG-039 — Editing a bundle part raises a false push conflict

⚪ `reported` · [[bug|BUGs]] · 2026-10-07 · Jack Kaloger · edited 2026-10-07

> **Related to** [[STORY-294|STORY-294-browse-a-bundle-s-parts-as-nested-rows-in-the-tui]] Browse a bundle's parts as nested rows in the TUI 🟢

## Summary

TUI `e` on a `§` part row, save, exit: Conflict overlay "document not found in store". Edit saved locally; the push threads fail.

## Reproduction

1. Bundle doc with parts (e.g. `DELTA-001/{index,design}.md`), filesystem store.
2. TUI, select `§ design`, `e`, save, quit editor.
3. Conflict overlay shows.

## Expected

No overlay. Part edits route through the bundle root's store/type.

## Actual

`event_loop.rs` spawns every backend push after any edit. Each looks up `store.get(relative)` with the part path. Parts are not in `store.docs`, only on the index's `parts`, so:

- `try_push_git_ref_edit` -> `Err("document not found in store")`.
- `try_push_clickup_edit` / `try_push_gh_edit` parse frontmatter before the type check -> `Err("no frontmatter found")`.

## Fix direction

Resolve `relative` via `store.bundle_root` before lookup; check the store backend before parsing. git-ref re-commits the whole doc by id, so part edits push. github-issues/clickup push one body; a part's body would clobber the remote, so part edits there no-op until body stitching exists.

Rejected: skip all pushes for parts in the event loop. Drops the git-ref re-commit.

---

## Relations

**Related to**

- 🟢 [[STORY-294|STORY-294-browse-a-bundle-s-parts-as-nested-rows-in-the-tui]] Browse a bundle's parts as nested rows in the TUI

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_039["BUG-039 Editing a bundle part raises a false push conflict"]
  STORY_294["STORY-294 Browse a bundle's parts as nested rows in the TUI"]
  BUG_039 -->|related-to| STORY_294
  style BUG_039 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-039-editing-a-bundle-part-raises-a-false-push-conflict.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/bugs/BUG-039-editing-a-bundle-part-raises-a-false-push-conflict.md) · mirror, do not edit here</sub>
