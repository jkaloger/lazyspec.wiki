# BUG-002 — create seeds status draft for types whose lifecycle lacks it

⚪ `triaged` · [[bug|BUGs]] · 2026-07-17 · agent · edited 2026-07-17

## Summary

`lazyspec create` seeds `status: draft` regardless of the type's lifecycle. For a type whose lifecycle has no `draft` state (e.g. `bug`: reported → triaged → in-progress → fixed/wontfix), the new doc is born in an invalid state.

## Reproduction

1. Config a type with lifecycle states `[reported, triaged, ...]` (shipped `bug` type).
2. `lazyspec create bug \"x\" --json` → `\"status\": \"draft\"`.
3. `lazyspec update BUG-N --status reported` → `Error: invalid transition for type \"bug\": no edge from \"draft\" to \"triaged\" (allowed targets: (none))`.
4. `lazyspec fix BUG-N --dry-run --json` → no fixes offered.

## Expected

New docs start at the first state of the type's lifecycle (`states[0]`), and `fix` repairs a status that is not in the lifecycle.

## Actual

Doc stuck at `draft` with no legal transitions; only escape is hand-editing frontmatter.

## Fix direction

Create seeds `lifecycle.states[0]`; `fix` flags out-of-lifecycle statuses and offers `states[0]` (field fix). Observed live on [[BUG-001|BUG-001-opening-editor-from-the-tui-stalls-30s-on-linux]] in this repo.

---

## Relations

**Related to**

- ⚪ [[BUG-007|BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth]] GitHub-backed types with custom lifecycles still derive draft at birth
- 🟢 [[STORY-221|STORY-221-documents-are-created-in-a-valid-lifecycle-state]] Documents are created in a valid lifecycle state

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_002["BUG-002 create seeds status draft for types whose lifecycle lacks it"]
  BUG_007["BUG-007 GitHub-backed types with custom lifecycles still derive draft at birth"]
  STORY_221["STORY-221 Documents are created in a valid lifecycle state"]
  BUG_007 -->|related-to| BUG_002
  STORY_221 -->|related-to| BUG_002
  style BUG_002 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-002-create-seeds-status-draft-for-types-whose-lifecycle-lacks-it.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/bugs/BUG-002-create-seeds-status-draft-for-types-whose-lifecycle-lacks-it.md) · mirror, do not edit here</sub>
