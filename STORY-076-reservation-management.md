# STORY-076 — Reservation management

🟢 `accepted` · [[story|Stories]] · 2026-03-20 · agent · edited 2026-03-27

> **Implements** [[RFC-030|RFC-030-git-based-document-number-reservation]] Git-Based Document Number Reservation 🟢

## Context

As projects grow, reservation refs accumulate in the `refs/reservations/*` namespace. Teams need visibility into what numbers have been reserved and by whom, and a way to clean up refs for documents that have already been created. Without management commands, the reservation namespace becomes cluttered and opaque.

This story covers the `lazyspec reservations list` and `lazyspec reservations prune` subcommands, giving users the ability to query, inspect, and clean up reservation refs from the remote.

## Acceptance Criteria

- **Given** reservation refs exist on the remote
  **When** the user runs `lazyspec reservations list`
  **Then** all reservation refs are displayed, showing the document type, number, and ref path

- **Given** reservation refs exist on the remote
  **When** the user runs `lazyspec reservations list --json`
  **Then** the output is structured JSON containing each reservation's type, number, and ref

- **Given** a reservation ref exists for a document that has been created locally (e.g. `refs/reservations/RFC/042` and `RFC-042-*.md` exists)
  **When** the user runs `lazyspec reservations prune`
  **Then** the matching reservation ref is deleted from the remote

- **Given** a reservation ref exists for a document that has not been created locally
  **When** the user runs `lazyspec reservations prune`
  **Then** the ref is flagged as an orphan in the output but is not deleted

- **Given** reservation refs exist, some with matching documents and some without
  **When** the user runs `lazyspec reservations prune --dry-run`
  **Then** the output shows which refs would be pruned and which are orphaned, without deleting anything

- **Given** reservation refs exist
  **When** the user runs `lazyspec reservations prune --json`
  **Then** the output is structured JSON listing pruned refs, orphaned refs, and any errors

## Scope

### In Scope

- `lazyspec reservations list` subcommand that queries the remote via `git ls-remote`
- `lazyspec reservations prune` subcommand that deletes refs whose documents exist locally
- `--dry-run` flag for prune that previews actions without modifying the remote
- Orphan detection: reservations with no matching local document are flagged but not deleted
- `--json` output support for both `list` and `prune`

### Out of Scope

- Core reservation mechanism (creating refs during `create`) -- covered by Story 1
- Config parsing for remote name and numbering settings -- covered by Story 2
- Format dispatch and validation rules -- covered by Story 2

---

## Relations

**Implements**

- 🟢 [[RFC-030|RFC-030-git-based-document-number-reservation]] Git-Based Document Number Reservation

**Related to**

- 🟢 [[AUDIT-005|AUDIT-005-rfc-028-implementation-completeness]] RFC-028 Implementation Completeness
- 🟡 [[SPEC-009|SPEC-009-document-creation]] Document Creation

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_005["AUDIT-005 RFC-028 Implementation Completeness"]
  RFC_030["RFC-030 Git-Based Document Number Reservation"]
  SPEC_009["SPEC-009 Document Creation"]
  STORY_076["STORY-076 Reservation management"]
  STORY_076 -->|implements| RFC_030
  AUDIT_005 -->|related-to| STORY_076
  SPEC_009 -->|related-to| STORY_076
  style STORY_076 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-076-reservation-management.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/stories/STORY-076-reservation-management.md) · mirror, do not edit here</sub>
