# STORY-083 — Engine Module Splits

🟢 `accepted` · [[story|Stories]] · 2026-03-23 · unknown · edited 2026-03-27

> **Implements** [[RFC-032|RFC-032-code-quality-remediation-audit-007-findings]] Code Quality Remediation: AUDIT-007 Findings 🟢

## Context

[[RFC-032|RFC-032-code-quality-remediation-audit-007-findings]] streams 5e and 5f. store.rs (604 lines) and refs.rs (425 lines) each combine multiple concerns. This story splits them into focused submodules. Should follow Stories 1-4 so the splits target the already-refactored code.

## Acceptance Criteria

### AC1: Split store.rs (Stream 5e)

- Given store.rs containing Store struct, query API, loading, and link traversal
  When the module is split
  Then store/ contains loader.rs (load, load_type_directory, parse_document_entry) and links.rs (forward_links, reverse_links, related_to, referenced_by)

- Given the split store/ module structure
  When store.rs serves as the module root
  Then it contains the Store struct and query API (list, get, resolve_shorthand), re-exporting submodule items as needed

### AC2: Split refs.rs (Stream 5f)

- Given refs.rs containing RefExpander, expansion logic, code fence detection, and resolution helpers
  When the module is split
  Then refs/ contains code_fence.rs (find_fenced_code_ranges) and resolve.rs (resolve_ref, resolve_head_short_sha, language_from_extension)

- Given the split refs/ module structure
  When refs.rs serves as the module root
  Then it contains RefExpander and expand/expand_cancellable

### AC3: Behavioural Equivalence

- Given all existing engine tests
  When the splits are complete
  Then all tests pass without modification to assertions (only import paths change)

## Scope

### In Scope

- Split store.rs into store/ with loader.rs and links.rs
- Split refs.rs into refs/ with code_fence.rs and resolve.rs
- Update import paths across the codebase

### Out of Scope

- TUI module splits (Story 3)
- CLI module splits (Story 4)
- SOLID refactors (Story 6)
- New engine functionality

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-103|ITERATION-103-engine-module-splits]] Engine Module Splits

**Implements**

- 🟢 [[RFC-032|RFC-032-code-quality-remediation-audit-007-findings]] Code Quality Remediation: AUDIT-007 Findings

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_103["ITERATION-103 Engine Module Splits"]
  RFC_032["RFC-032 Code Quality Remediation: AUDIT-007 Findings"]
  STORY_083["STORY-083 Engine Module Splits"]
  STORY_083 -->|implements| RFC_032
  ITERATION_103 -->|implements| STORY_083
  style STORY_083 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-083-engine-module-splits.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-083-engine-module-splits.md) · mirror, do not edit here</sub>
