# STORY-068 — Universal ID Resolution

🟢 `accepted` · [[story|Stories]] · 2026-03-20 · jkaloger · edited 2026-03-27

> **Implements** [[RFC-028|RFC-028-document-reference-ergonomics]] Document Reference Ergonomics 🟢

## Context

Referencing documents in lazyspec currently requires full relative paths for commands like `link`, `unlink`, `delete`, `update`, `ignore`, and `unignore`. Meanwhile, `show` and `context` already accept shorthand IDs (e.g. `RFC-001`) via `resolve_shorthand_or_path`. This inconsistency adds friction. The resolution helper should be shared across all path-accepting commands.

## Acceptance Criteria

### Shared resolution helper

- **Given** the `resolve_shorthand_or_path` function exists in `show.rs`
  **When** the codebase is refactored
  **Then** the function is moved to a shared module accessible by all CLI commands, with no duplication

### `link` command shorthand resolution

- **Given** a user runs `lazyspec link STORY-068 implements RFC-028`
  **When** both shorthand IDs resolve to exactly one document each
  **Then** the link is created with canonical paths stored in frontmatter (not shorthand IDs)

- **Given** a user runs `lazyspec link docs/stories/STORY-068-universal-id-resolution.md implements docs/rfcs/RFC-028-document-reference-ergonomics.md`
  **When** full paths are provided
  **Then** the link is created as before (backwards compatible)

### `unlink` command shorthand resolution

- **Given** a user runs `lazyspec unlink STORY-068 implements RFC-028`
  **When** both shorthand IDs resolve to exactly one document each
  **Then** the relationship is removed using the resolved canonical paths

### `delete`, `update`, `ignore`, `unignore` shorthand resolution

- **Given** a user runs any of `delete`, `update`, `ignore`, or `unignore` with a shorthand ID (e.g. `STORY-068`)
  **When** the shorthand resolves to exactly one document
  **Then** the command operates on the resolved document, identical to passing the full path

### Error handling: ambiguous ID

- **Given** a shorthand ID prefix matches multiple documents (e.g. `STORY-0` matches `STORY-001` and `STORY-002`)
  **When** any command attempts resolution
  **Then** the command fails with an error listing the ambiguous matches

### Error handling: not-found ID

- **Given** a shorthand ID matches no documents (e.g. `RFC-999`)
  **When** any command attempts resolution
  **Then** the command fails with a clear "not found" error message

### Backwards compatibility

- **Given** a user passes a full relative path to any affected command
  **When** the path exists on disk
  **Then** the command behaves identically to before this change

## Scope

### In Scope

- Move `resolve_shorthand_or_path` from `show.rs` to a shared location
- Update `link` and `unlink` to accept shorthand IDs for both FROM and TO arguments, resolving to canonical paths at write time
- Update `delete`, `update`, `ignore`, `unignore` to accept shorthand IDs for their path argument
- Error messages for ambiguous and not-found shorthand IDs

### Out of Scope

- Shell completions (covered by Story 2)
- TUI changes (covered by Story 3)
- Changes to the underlying `Store::resolve_shorthand` implementation
- New shorthand formats or aliases

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-079|ITERATION-079-universal-id-resolution]] Universal ID Resolution

**Implements**

- 🟢 [[RFC-028|RFC-028-document-reference-ergonomics]] Document Reference Ergonomics

**Related to**

- 🟡 [[SPEC-002|SPEC-002-document-store]] Document Store
- 🟡 [[SPEC-008|SPEC-008-cli-framework-and-output]] CLI Framework and Output

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_079["ITERATION-079 Universal ID Resolution"]
  RFC_028["RFC-028 Document Reference Ergonomics"]
  SPEC_002["SPEC-002 Document Store"]
  SPEC_008["SPEC-008 CLI Framework and Output"]
  STORY_068["STORY-068 Universal ID Resolution"]
  STORY_068 -->|implements| RFC_028
  ITERATION_079 -->|implements| STORY_068
  SPEC_002 -->|related-to| STORY_068
  SPEC_008 -->|related-to| STORY_068
  style STORY_068 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-068-universal-id-resolution.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-068-universal-id-resolution.md) · mirror, do not edit here</sub>
