# STORY-299 — Fall back to git user.name for the template author

🟡 `draft` · [[story|Stories]] · 2026-10-05 · Jack Kaloger · edited 2026-10-05

> **Implements** [[RFC-007|RFC-007-agent-native-cli]] Agent-Native CLI 🟢

## Value

As an author, I want `create` to stamp my git identity into `{author}` without passing `--author`, so documents stop landing with `author: unknown`.

## Acceptance Criteria

- AC1: `create` resolves the author as `--author`, then `git config user.name`, then `unknown`. An empty `user.name` counts as unset.
- AC2: The git lookup goes through the existing git seam (`GitRefOps`, `src/engine/git_ref.rs:86`), not a raw `Command` in the CLI layer. A mock returning a name makes the CLI test deterministic.
- AC3: The TUI create form uses the same resolution when its author field is blank.
- AC4: `create --help` documents the fallback order. The `unknown` default shown in help goes away.

## Scope

### In Scope

- Replace `#[arg(long, default_value = "unknown")]` (`src/cli.rs:117`) with an optional arg resolved after parsing.
- TUI blank-author fallback (`src/tui/state/app.rs:3043`).
- Fold the two existing raw lookups onto the seam: `git_user_name` (`src/cli/init.rs:361`) and `git_author` (`src/engine/ops/fix/fields.rs:174`). Sharing the seam is the point; this is not a new feature surface.

### Out of Scope

- Persisting an author in config. Config has no author field (`src/cli/init.rs:357`).
- `GIT_AUTHOR_NAME` or other identity sources.

---

## Relations

**Implements**

- 🟢 [[RFC-007|RFC-007-agent-native-cli]] Agent-Native CLI

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_007["RFC-007 Agent-Native CLI"]
  STORY_299["STORY-299 Fall back to git user.name for the template author"]
  STORY_299 -->|implements| RFC_007
  style STORY_299 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-299-fall-back-to-git-user-name-for-the-template-author.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-299-fall-back-to-git-user-name-for-the-template-author.md) · mirror, do not edit here</sub>
