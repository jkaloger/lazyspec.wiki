# BUG-017 — fix --config injects a generic lifecycle onto store-backed types

⚪ `reported` · [[bug|BUGs]] · 2026-09-02 · Jack Kaloger · edited 2026-09-03

## What happens

`fix --config` on this repository's `.lazyspec.toml` also appends the generic `draft ... superseded` lifecycle onto the `milestone` and `clickup` types, which declared none. Neither type is part of the edge migration.

## Why it matters

A declared lifecycle beats the store's canonical one ([[STORY-224|STORY-224-remote-backed-types-inherit-their-store-s-canonical-lifecycle]]), so a `milestone` carrying the generic lifecycle would reject its real statuses `open` and `closed`.

## How it was found

[[ITERATION-380|ITERATION-380-re-derive-the-surviving-hierarchy-findings-from-the-edge-table]] migrated the repo's own config and diffed the result. The two injected lifecycle blocks change no validation output on this repository -- `validate` is byte-identical with and without them -- so they were dropped from that commit by hand. The append itself is the defect.

## Where to look

`src/engine/ops/fix/config.rs` -- the append half of `collect_config_fixes`, which tops a config up with missing standard blocks. It should not be topping up a lifecycle for a type whose statuses come from a store backend.

---

<sub>Source: [docs/bugs/BUG-017-fix-config-injects-a-generic-lifecycle-onto-store-backed-types.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/bugs/BUG-017-fix-config-injects-a-generic-lifecycle-onto-store-backed-types.md) · mirror, do not edit here</sub>
