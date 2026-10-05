# ITERATION-383 — Scaffold a new project with an edge table

🟢 `complete` · [[iteration|Iterations]] · 2026-09-01 · Jack Kaloger · edited 2026-09-03

> **Implements** [[STORY-259|STORY-259-retire-the-rules-table]] Retire the rules table 🟢
>
> **Blocks** [[ITERATION-384|ITERATION-384-refuse-a-config-that-declares-the-rules-table]] Refuse a config that declares the rules table 🟢
>
> **Blocks** [[ITERATION-396|ITERATION-396-scaffold-a-starter-edge-table-that-reproduces-today-s-traversal]] Scaffold a starter edge table that reproduces today's traversal 🟢
>
> **Blocks** [[ITERATION-397|ITERATION-397-author-edges-in-the-from-scratch-wizard-and-document-the-surface]] Author edges in the from-scratch wizard, and document the surface 🟢

## Objective

`init` writes `[[edges]]` and no `[[rules]]`: `starter_config()` carries the three starter constraints as edge rows, the from-scratch wizard stops offering a parent-child rule loop, and the DAG summary reports edges.

## Satisfies

[[STORY-259|STORY-259-retire-the-rules-table]] AC4. Also clears the `ValidationRule` sites in `src/cli/init.rs` -- part of AC3, closed in [[ITERATION-385|ITERATION-385-delete-validationrule]]. AC1, AC2 land in [[ITERATION-384|ITERATION-384-refuse-a-config-that-declares-the-rules-table]]; AC5 in [[ITERATION-385|ITERATION-385-delete-validationrule]].

## Context

- Story + ACs: [[STORY-259|STORY-259-retire-the-rules-table]]
- That `init`'s config is the single sanctioned home for defaults, and the engine load path carries none: [[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]] §Decision; `src/cli/init.rs:21` already says so
- The edge shapes the three starter constraints translate to: [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]] AC2, AC3; the reference rows in `README.md` §"Edges"
- Touch:
  - `src/cli/init.rs:22-41` -- `starter_config()`, currently `rules: default_rules(), edges: Vec::new()`
  - `src/cli/init.rs:194-206` -- the blank base, whose doc comment reasons at length about rules starting empty ("NO rules ... so the from-scratch DAG never inherits a rule"). The reasoning transfers to edges verbatim; the comment does not
  - `src/cli/init.rs:243-251` -- the wizard's `while prompter.confirm("Add a parent-child rule", ...)` loop and `collect_parent_child_rule` (`src/cli/config.rs:550-604`)
  - `src/cli/init.rs:263-310` -- `render_dag_summary`. It already prints `edge:` lines for *lifecycle* edges (`:283-289`); a second, unrelated meaning of "edge" now appears in the same summary, so the DAG-edge section needs a heading that distinguishes them
  - `src/cli/init.rs` tests: `:690-700` (blank base parity), `:815-835` and `:838-870` (the two scripted rule tests), `:975-995` (the scaffolded-project-validates-clean assertion, which walks `loaded.rules`), and every scripted answer list that answers the rule prompt
  - `tests/integration/cli_init_test.rs` -- two `[[rules]]` assertions on the written config
  - `README.md:438` (the wizard description promises "prompting for each type, its lifecycle, and parent-child rules") and `:440` (names `[[rules]]` as one of the three sources of truth)
- **The decision this slice has to make.** [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]] translates a `parent-child` rule to `via = "*"` deliberately, to avoid tightening an existing project's config and turning valid documents into findings ([[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]] AC2). A fresh `init` has no existing documents, so that reasoning does not apply, and `via = "*"` would scaffold exactly the imprecision the edge table exists to escape ([[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]] §Notes). Scaffold `via = "implements"` for the two chain constraints, and take the consequence: `init`'s output is no longer the migration's output, so any test asserting the two are identical must be re-pointed at behaviour rather than bytes.
- `adrs-need-relations` translates to `to = "*"`, `via = "*"`, `required = "error"` -- the shape [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] §Design names for `relation-existence`. There is no more precise spelling available; the wildcard here is the intended one.

## Tasks

1. Test-first, integration: `init --non-interactive` writes a `.lazyspec.toml` with three `[[edges]]` and no `rules` key, and the scaffolded project passes strict load and validates clean (extend the existing `:975-995` assertion rather than adding a fixture).
2. Add a `starter_edges()` beside `starter_relationships()` / `starter_types()` in `src/engine/config.rs`, and point `starter_config()` at it. Whether `default_rules()` stays for `fix --config`'s append path is [[ITERATION-384|ITERATION-384-refuse-a-config-that-declares-the-rules-table]]'s problem, not this slice's -- do not delete it here.
3. Remove the wizard's parent-child rule loop and `collect_parent_child_rule`. The `blank` template already scaffolds no rules, so nothing is lost there; for `starter`, the loop only ever *added* rows on top of the starter set.
4. Rewrite `render_dag_summary`'s rules section as an edges section: `from`, `to`, `via`, `required`, and `traversal` if set. Rename the lifecycle-edge lines or the DAG-edge heading so the two senses of "edge" are distinguishable in one screen of output.
5. Re-base every scripted answer list in `init.rs`'s test module: the removed prompt shifts each positional list, and the shift is silent -- a wrong-length script feeds a `"y"` into the wrong question and still passes. Assert on the resulting config, not just on `is_ok()`.
6. README: the wizard no longer prompts for parent-child rules; `[[edges]]` replaces `[[rules]]` in the sentence naming the sources of truth at `:440`.

## Out of scope

- An interactive edge-authoring loop in the wizard, and `config add-edge` -> [[STORY-261|STORY-261-edit-edges-from-the-config-cli-and-init]]. This slice removes a prompt and does not replace it: between here and [[STORY-261|STORY-261-edit-edges-from-the-config-cli-and-init]] the wizard designs types and lifecycles but not the DAG. That is a real regression in the wizard's coverage and [[STORY-259|STORY-259-retire-the-rules-table]]'s ACs do not acknowledge it -- it is recorded here so the gap is chosen rather than discovered.
- Refusing `[[rules]]` at load, and `fix --config`'s append of `default_rules()` -> [[ITERATION-384|ITERATION-384-refuse-a-config-that-declares-the-rules-table]].
- `ValidationRule`, `Config.rules` and `default_rules()` themselves -> [[ITERATION-385|ITERATION-385-delete-validationrule]].
- Editing edges in the TUI settings panel -> [[STORY-260|STORY-260-edit-edges-in-the-tui-settings-panel]].

## Principles / conventions

`lazyspec convention` and the dictums it lists. Dictum 2: the scaffolded config is what agents read back through `config --json`, so the edge rows must be the spelling a human would have written. The project instruction that a CLI change updates the README applies to the wizard's prompt set.

## Verification

`lazyspec init` in an empty directory, then `lazyspec validate` in it: clean, with `[[edges]]` naming `stories-need-rfcs`, `iterations-need-stories` and `adrs-need-relations`, and no `rules` key anywhere in the written file.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-384|ITERATION-384-refuse-a-config-that-declares-the-rules-table]] Refuse a config that declares the rules table
- 🟢 [[ITERATION-396|ITERATION-396-scaffold-a-starter-edge-table-that-reproduces-today-s-traversal]] Scaffold a starter edge table that reproduces today's traversal
- 🟢 [[ITERATION-397|ITERATION-397-author-edges-in-the-from-scratch-wizard-and-document-the-surface]] Author edges in the from-scratch wizard, and document the surface

**Implements**

- 🟢 [[STORY-259|STORY-259-retire-the-rules-table]] Retire the rules table

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_383["ITERATION-383 Scaffold a new project with an edge table"]
  ITERATION_384["ITERATION-384 Refuse a config that declares the rules table"]
  ITERATION_396["ITERATION-396 Scaffold a starter edge table that reproduces today's traversal"]
  ITERATION_397["ITERATION-397 Author edges in the from-scratch wizard, and document the surface"]
  STORY_259["STORY-259 Retire the rules table"]
  ITERATION_383 -->|implements| STORY_259
  ITERATION_383 -->|blocks| ITERATION_384
  ITERATION_383 -->|blocks| ITERATION_396
  ITERATION_383 -->|blocks| ITERATION_397
  style ITERATION_383 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-383-scaffold-a-new-project-with-an-edge-table.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/iterations/ITERATION-383-scaffold-a-new-project-with-an-edge-table.md) · mirror, do not edit here</sub>
