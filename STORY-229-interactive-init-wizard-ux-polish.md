# STORY-229 — Interactive init wizard UX polish

🟢 `complete` · [[story|Stories]] · 2026-07-20 · jkaloger · edited 2026-07-20

> **Implements** [[RFC-062|RFC-062-interactive-config-wizard-project-bootstrap-and-type-authoring]] Interactive config wizard: project bootstrap and type authoring 🟢

> As a lazyspec user bootstrapping a project with the interactive `init` wizard, I want to pick options from a list instead of retyping them, start from a blank DAG by default (opting into the starter with a flag), and read colour-cued prompts, so that the wizard is faster, less error-prone, and easier to follow — without changing anything scripts and CI already rely on.

This story polishes the **already-shipped** interactive `init` wizard (delivered by [[STORY-225|STORY-225-add-a-document-type-interactively]] through [[STORY-228|STORY-228-interactive-bootstrap-full-dag-designer-from-scratch]]). It carries no new engine capability: it improves how the existing CLI-layer wizard *presents* choices, what it defaults to, and how it reads. It is deliberately sliced into three cohesive, independently observable UX improvements (which will become three iterations). All three keep [[RFC-062|RFC-062-interactive-config-wizard-project-bootstrap-and-type-authoring]]'s one-config-writing-path guarantee and the non-interactive/`--json` byte-for-byte contract.

## Scope

- **Pick-from-list prompts.** Extend the `Prompter` trait (`src/cli/wizard.rs`) so choosing an option is a real chooser rather than typing the option string verbatim, and add a `multi_select` capability for choosing several options at once. Replace the verbatim `select` callsites in the type/rule collectors (store, numbering, authorship, lifecycle states, severity in `collect_type_interactive` and parent-child rule collection).
- **Blank-by-default + `--template starter`.** Change the interactive wizard's "Start from" first screen (`src/cli/init.rs` `run_init_interactive`) to default to a **blank** DAG, rename the `scratch` option to `blank`, and add a `lazyspec init --template starter` flag to opt into the starter DAG. This resolves [[RFC-062|RFC-062-interactive-config-wizard-project-bootstrap-and-type-authoring]]'s open question (first-screen choice vs. separate command) in favour of a flag-selected template.
- **Wizard colours.** Wire the existing `src/cli/style.rs` helpers (`bold`, `dim`, section headers, success/error prefixes, `colors_enabled()`) into the wizard prompts and the `render_dag_summary` output.

### Out of scope

- The non-interactive `run()` path (`src/cli/init.rs`, which writes `starter_config()`): **unchanged**. Scripts and CI keep today's behaviour exactly.
- Any engine change; any new document type or rule semantics.
- TUI and web view: the wizard writes a standard `.lazyspec.toml` that all layers already read, so no parity work is required (CLI-only feature).

## Acceptance criteria

### Multi-select / pick-from-list prompts

- **Given** the wizard reaches a single-choice prompt (store, numbering, authorship, severity), **when** it renders on a TTY, **then** I choose from a presented list rather than typing the option text verbatim, and choosing an out-of-list value is not silently accepted.
- **Given** a prompt that legitimately accepts several values (e.g. lifecycle states), **when** I use the new `multi_select` capability, **then** I can select more than one option in a single prompt and all selections are captured.
- **Given** the test suite, **when** it drives the wizard through `ScriptedPrompter`, **then** every new/changed prompt (including `multi_select`) remains fully scriptable via queued answers with no real stdin (Convention principle 4: fakes only at the `Prompter` trait seam).

### Blank-by-default + `--template starter`

- **Given** I run `lazyspec init` on a TTY with no template flag, **when** the wizard shows its first screen, **then** the default is **blank** (the from-scratch designer) and the option is labelled `blank`, not `scratch`.
- **Given** I run `lazyspec init --template starter` on a TTY, **when** the wizard starts, **then** it seeds the starter DAG (today's `starter_config()` designer path).
- **Given** I run `init` non-interactively or with `--json` (or on a non-TTY), **when** it writes the config, **then** the output is **byte-for-byte identical to today** — the `run()` path still writes `starter_config()` and never consults `--template` for interactive branching (Convention principle 2).

### Wizard colours

- **Given** a colour-capable TTY, **when** the wizard renders prompts and the DAG summary (`render_dag_summary`), **then** labels/headers/success cues use the `src/cli/style.rs` helpers.
- **Given** a non-TTY or colours disabled (`colors_enabled()` false, e.g. piped, `NO_COLOR`, `--json`), **when** the same output is produced, **then** it degrades to plain text with no ANSI escape codes.

### Cross-cutting

- **Given** any of the three flows completes and scaffolds a project, **when** I run `lazyspec validate`, **then** the resulting config validates clean.
- **Given** the change set, **when** reviewed, **then** all prompting/colour/template-branching logic lives in the CLI layer (`src/cli/`) with the engine untouched (Convention principle 3), and there remains exactly one config-writing path shared by interactive and non-interactive `init` ([[RFC-062|RFC-062-interactive-config-wizard-project-bootstrap-and-type-authoring]]).

## Non-functional / constraints

- **Principle 2 (parity):** non-interactive + `--json` paths are byte-for-byte unchanged; every wizard flow remains scriptable via flags (`--template`, positional/flag answers) and via `ScriptedPrompter` in tests.
- **Principle 3 (layering):** prompting, colour, and template selection stay in `src/cli/`; the engine writers are reused, not modified.
- **Principle 4 (test seam):** the `Prompter` trait is the only place a fake is introduced; the real impl reads stdin, `ScriptedPrompter` drives tests, and it must stay scriptable through the new `multi_select` addition.
- **Project constraint:** CLI-only — no TUI/web parity work (the wizard emits a standard `.lazyspec.toml` all layers already read). README is the only documentation surface and must be updated for the blank-default first screen and the new `--template starter` flag.

---

## Relations

**Implemented by** — 5/5 complete

- 🟢 [[ITERATION-329|ITERATION-329-pick-from-list-prompts-and-multi-select-in-the-wizard-prompter]] Pick-from-list prompts and multi_select in the wizard Prompter
- 🟢 [[ITERATION-330|ITERATION-330-blank-by-default-init-wizard-with-template-starter]] Blank-by-default init wizard with --template starter
- 🟢 [[ITERATION-331|ITERATION-331-colourise-init-wizard-prompts-and-dag-summary]] Colourise init wizard prompts and DAG summary
- 🟢 [[ITERATION-337|ITERATION-337-dialoguer-backed-arrow-key-select-and-colourised-wizard-prompts]] Dialoguer-backed arrow-key select and colourised wizard prompts
- 🟢 [[ITERATION-338|ITERATION-338-collect-remote-store-defaults-in-type-authoring-wizard]] Collect remote-store defaults in type-authoring wizard

**Implements**

- 🟢 [[RFC-062|RFC-062-interactive-config-wizard-project-bootstrap-and-type-authoring]] Interactive config wizard: project bootstrap and type authoring

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_329["ITERATION-329 Pick-from-list prompts and multi_select in the wizard Prompter"]
  ITERATION_330["ITERATION-330 Blank-by-default init wizard with --template starter"]
  ITERATION_331["ITERATION-331 Colourise init wizard prompts and DAG summary"]
  ITERATION_337["ITERATION-337 Dialoguer-backed arrow-key select and colourised wizard prompts"]
  ITERATION_338["ITERATION-338 Collect remote-store defaults in type-authoring wizard"]
  RFC_062["RFC-062 Interactive config wizard: project bootstrap and type authoring"]
  STORY_229["STORY-229 Interactive init wizard UX polish"]
  STORY_229 -->|implements| RFC_062
  ITERATION_329 -->|implements| STORY_229
  ITERATION_330 -->|implements| STORY_229
  ITERATION_331 -->|implements| STORY_229
  ITERATION_337 -->|implements| STORY_229
  ITERATION_338 -->|implements| STORY_229
  style STORY_229 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-229-interactive-init-wizard-ux-polish.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-229-interactive-init-wizard-ux-polish.md) · mirror, do not edit here</sub>
