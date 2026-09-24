# BUG-018 — Loader accepts a parent_type naming no declared type

⚪ `reported` · [[bug|BUGs]] · 2026-09-02 · Jack Kaloger · edited 2026-09-03

## Symptom

`config add-type note notes docs/notes NOTE --parent-type nonsense` writes the config and it loads clean. `create note` then succeeds with no parent, and `validate` reports every document valid. The parent gate is silently inert.

## Cause

`Config::parse` never reads `parent_type` against the declared type names. Every other cross-reference on a type or edge row is refused at load; this one is not. [[ITERATION-395|ITERATION-395-refuse-an-invalid-edge-mutation-before-it-reaches-disk]]'s read-back guard cannot refuse what the loader accepts, so the CLI, the TUI settings save and `fix --config` all write it.

## Fix

Add a `parent_type` check to `parse_inner` beside the edge-position checks, refusing a name no `[[types]]` row declares, with a message naming the type and the missing parent. The CLI guard and the TUI save then surface it for free. Invert `an_unknown_parent_type_is_written_because_the_loader_has_no_check_for_it` in `src/cli/config.rs` into the refusal it was written to stand in for.

## Found

[[STORY-261|STORY-261-edit-edges-from-the-config-cli-and-init]] review pass, 2026-09-02.

---

<sub>Source: [docs/bugs/BUG-018-loader-accepts-a-parent-type-naming-no-declared-type.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/bugs/BUG-018-loader-accepts-a-parent-type-naming-no-declared-type.md) · mirror, do not edit here</sub>
