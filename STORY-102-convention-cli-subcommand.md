# STORY-102 — Convention CLI Subcommand

🟢 `accepted` · [[story|Stories]] · 2026-03-27 · jkaloger · edited 2026-03-29

> **Implements** `docs/rfcs/RFC-034-convention-and-dictum-document-types.md`  ⚪

## Context

[[RFC-034|RFC-034-spec-certification-and-drift-detection]] introduces convention and dictum document types. Agents need a way to query convention and dictum content from the CLI, both for boot-time context loading and for selective retrieval during skill execution. This story covers the `lazyspec convention` subcommand that reads from the store and formats output for human and machine consumption.

## Acceptance Criteria

- Given a project with a convention document and dictum children,
  When the user runs `lazyspec convention`,
  Then the output contains the convention preamble followed by all dictum, separated by headings.

- Given a project with a convention document,
  When the user runs `lazyspec convention --preamble`,
  Then only the convention `index.md` content is returned (no dictum).

- Given dictum tagged with "testing" and "architecture",
  When the user runs `lazyspec convention --tags testing`,
  Then only dictum with the "testing" tag are included in output.

- Given dictum tagged with "testing" and "architecture",
  When the user runs `lazyspec convention --tags "testing,architecture"`,
  Then dictum matching either tag are included (OR logic).

- Given a project with a convention and dictum,
  When the user runs `lazyspec convention --json`,
  Then the output is structured JSON containing the preamble and matching dictum.

- Given `--preamble` and `--tags` are both provided,
  When the user runs `lazyspec convention --preamble --tags testing`,
  Then only the preamble is returned (`--preamble` takes precedence over `--tags`).

- Given no convention document exists in the project,
  When the user runs `lazyspec convention`,
  Then a clear error message is returned indicating no convention was found.

- Given a project with a convention but no dictum,
  When the user runs `lazyspec convention`,
  Then the convention preamble is returned with no dictum section.

## Scope

### In Scope

- New `lazyspec convention` CLI subcommand
- `--preamble` flag to return only the convention `index.md`
- `--tags` flag accepting comma-separated values with OR filtering logic
- `--json` flag for structured output
- Default behaviour: preamble followed by all dictum with heading separators
- Reading from the document store (no special file handling)

### Out of Scope

- Engine `singleton` and `parent_type` fields on `TypeDef` (Story 1)
- `lazyspec init` scaffolding for convention/dictum defaults (Story 3)
- Skill preflight integration and boot hook configuration (Story 4)
- Write operations (creating/editing convention or dictum via this subcommand)

---

## Relations

**Implemented by** — 0/3 complete

- 🟢 [[ITERATION-119|ITERATION-119-convention-cli-subcommand]] Convention CLI Subcommand
- 🟢 [[ITERATION-134|ITERATION-134-fix-github-issues-type-defaulting-to-spec]] fix github-issues type defaulting to spec
- 🟢 [[ITERATION-136|ITERATION-136-github-store-always-derives-id-from-prefix-and-issue-number]] GitHub store always derives ID from prefix and issue number

**Implements**

- ⚪ `docs/rfcs/RFC-034-convention-and-dictum-document-types.md` 

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_119["ITERATION-119 Convention CLI Subcommand"]
  ITERATION_134["ITERATION-134 fix github-issues type defaulting to spec"]
  ITERATION_136["ITERATION-136 GitHub store always derives ID from prefix and issue number"]
  STORY_102["STORY-102 Convention CLI Subcommand"]
  docs_rfcs_RFC_034_convention_and_dictum_document_types_md["docs/rfcs/RFC-034-convention-and-dictum-document-types.md "]
  STORY_102 -->|implements| docs_rfcs_RFC_034_convention_and_dictum_document_types_md
  ITERATION_119 -->|implements| STORY_102
  ITERATION_134 -->|implements| STORY_102
  ITERATION_136 -->|implements| STORY_102
  style STORY_102 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-102-convention-cli-subcommand.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-102-convention-cli-subcommand.md) · mirror, do not edit here</sub>
