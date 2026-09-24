# STORY-027 — Bulk Update

🟡 `draft` · [[story|Stories]] · 2026-03-05 · jkaloger · edited 2026-03-27
[[#cli|Tag-cli]] [[#update|Tag-update]]

> **Implements** [[RFC-008|RFC-008-project-health-awareness]] Project Health Awareness 🟢

## Context

After auditing project health, fixing status drift means running `lazyspec update` once per document. When 11 documents need the same status change, that's 11 invocations. The `update` command should accept multiple paths so agents and humans can fix drift in a single call.

## Acceptance Criteria

### AC1: Multiple paths accepted

**Given** two or more valid document paths
**When** `lazyspec update <path1> <path2> --status accepted` is run
**Then** all specified documents are updated with the given status

### AC2: Partial failure continues

**Given** a mix of valid and invalid document paths
**When** `lazyspec update <valid> <invalid> <valid> --status accepted` is run
**Then** valid documents are updated, invalid paths are reported as errors, and the command does not abort on the first failure

### AC3: Exit code reflects failures

**Given** a bulk update where some paths fail
**When** the command completes
**Then** exit code is non-zero if any path failed, zero if all succeeded

### AC4: JSON output

**Given** a bulk update
**When** `lazyspec update <paths> --status accepted --json` is run
**Then** output is a JSON object with `updated` (array of successfully updated paths) and `failed` (array of objects with path and error message)

### AC5: Single path backward compatibility

**Given** a single document path
**When** `lazyspec update <path> --status accepted` is run
**Then** behavior is identical to current single-path update

### AC6: All field flags work in bulk

**Given** multiple paths and the `--title` or `--status` flags
**When** `lazyspec update <path1> <path2> --status accepted --title "New Title"` is run
**Then** all specified fields are updated on all specified documents

## Scope

### In Scope

- `update` accepting `Vec<String>` paths instead of single `String`
- Continue-on-failure semantics
- JSON output with updated/failed arrays
- Backward compatibility with single-path usage

### Out of Scope

- Glob/wildcard path expansion (e.g. `docs/stories/*.md`)
- Dry-run mode
- Interactive confirmation for bulk changes

---

## Relations

**Implements**

- 🟢 [[RFC-008|RFC-008-project-health-awareness]] Project Health Awareness

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_008["RFC-008 Project Health Awareness"]
  STORY_027["STORY-027 Bulk Update"]
  STORY_027 -->|implements| RFC_008
  style STORY_027 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-027-bulk-update.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/stories/STORY-027-bulk-update.md) · mirror, do not edit here</sub>
