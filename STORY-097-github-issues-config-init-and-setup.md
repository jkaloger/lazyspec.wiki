# STORY-097 — GitHub Issues config init and setup

🟢 `accepted` · [[story|Stories]] · 2026-03-27 · jkaloger · edited 2026-03-29

> **Implements** [[RFC-037|RFC-037-github-issues-document-store]] GitHub Issues Document Store 🟢

## Context

The GitHub Issues document store requires initial configuration and setup. Users must configure the repo location and cache behavior in `.lazyspec.toml`, then initialize labels in their repo and set up authentication and initial data fetch for new clones.

## Acceptance Criteria

### AC: Config section parsing

- **Given** a `.lazyspec.toml` with a `[github]` config section
  **When** lazyspec loads the configuration
  **Then** the repo and cache_ttl fields are parsed and available

### AC: Repo inference from git remote

- **Given** a `.lazyspec.toml` without a repo field in `[github]`
  **When** lazyspec needs the repo address
  **Then** it infers the repo from `git remote get-url origin`

### AC: Init creates labels

- **Given** `lazyspec init` is run with a github-issues document type
  **When** the command executes
  **Then** it creates `lazyspec:{type}` labels on the repo via `gh label create`

### AC: Init updates gitignore

- **Given** `lazyspec init` is run with a github-issues document type
  **When** the command completes
  **Then** it adds `.lazyspec/cache/` and `.lazyspec/issue-map.json` to `.gitignore`

### AC: Setup validates auth and fetches

- **Given** `lazyspec setup` is run on a fresh clone
  **When** the command executes
  **Then** it validates `gh auth status` and runs an initial fetch

### AC: Validate warns on missing gh or auth

- **Given** `lazyspec validate` is run
  **When** `gh` is not installed or not authenticated
  **Then** it emits a warning about the missing or unauthenticated state

## Scope

### In Scope

- `[github]` config section with repo and cache_ttl fields
- Repo inference from git remote origin
- Label creation during init via gh CLI
- Gitignore entries for cache and issue map
- Auth validation and initial fetch in setup
- Validation warnings for missing gh or auth

### Out of Scope

- Native HTTP authentication modes
- GitHub App installation tokens

---

## Relations

**Implemented by** — 0/2 complete

- 🟢 [[ITERATION-118|ITERATION-118-story-097-github-issues-config-init-and-setup]] STORY-097 GitHub Issues config init and setup
- 🟢 [[ITERATION-125|ITERATION-125-fix-gh-cli-flag-compatibility-audit-010]] Fix gh CLI flag compatibility (AUDIT-010)

**Implements**

- 🟢 [[RFC-037|RFC-037-github-issues-document-store]] GitHub Issues Document Store

**Related to**

- 🟢 [[AUDIT-010|AUDIT-010-gh-cli-flag-compatibility-audit]] GH CLI flag compatibility audit

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_010["AUDIT-010 GH CLI flag compatibility audit"]
  ITERATION_118["ITERATION-118 STORY-097 GitHub Issues config init and setup"]
  ITERATION_125["ITERATION-125 Fix gh CLI flag compatibility (AUDIT-010)"]
  RFC_037["RFC-037 GitHub Issues Document Store"]
  STORY_097["STORY-097 GitHub Issues config init and setup"]
  STORY_097 -->|implements| RFC_037
  AUDIT_010 -->|related-to| STORY_097
  ITERATION_118 -->|implements| STORY_097
  ITERATION_125 -->|implements| STORY_097
  style STORY_097 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-097-github-issues-config-init-and-setup.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-097-github-issues-config-init-and-setup.md) · mirror, do not edit here</sub>
