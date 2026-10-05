# STORY-297 — Ship hooks in a workflow pack

🟢 `complete` · [[story|Stories]] · 2026-09-28 · Jack Kaloger · edited 2026-09-29

> **Implements** [[RFC-075|RFC-075-user-defined-hooks-external-commands-on-lazyspec-events]] User-defined hooks: external commands on lazyspec events 🔵

## Value

As a pack author, I ship hook scripts with my pack, so adopting the pack brings its checks and automation, not just its templates.

## Acceptance Criteria

- AC1: `init --template` copies the pack's `.lazyspec/hooks/` along with `.lazyspec.toml` and its templates. `--json` lists the copied files.
- AC2: Adopted hooks start untrusted ([[STORY-295|STORY-295-check-document-bodies-with-validate-hooks]]). `init` prints the `hook trust` command to run.
- AC3: The README documents `[[hooks]]`, both events, the stdin/stdout protocol, trust, and `.lazyspec/hooks/` in a pack.

---

## Relations

**Implements**

- 🔵 [[RFC-075|RFC-075-user-defined-hooks-external-commands-on-lazyspec-events]] User-defined hooks: external commands on lazyspec events

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_075["RFC-075 User-defined hooks: external commands on lazyspec events"]
  STORY_297["STORY-297 Ship hooks in a workflow pack"]
  STORY_297 -->|implements| RFC_075
  style STORY_297 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-297-ship-hooks-in-a-workflow-pack.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-297-ship-hooks-in-a-workflow-pack.md) · mirror, do not edit here</sub>
