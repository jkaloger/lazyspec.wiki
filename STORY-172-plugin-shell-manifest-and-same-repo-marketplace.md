# STORY-172 — Plugin shell: manifest and same-repo marketplace

🟢 `complete` · [[story|Stories]] · 2026-06-29 · jkaloger · edited 2026-06-29

> **Implements** [[RFC-051|RFC-051-package-skills-and-convention-hook-as-a-claude-code-plugin]] Package skills and convention hook as a Claude Code plugin 🟢
>
> **Blocks** [[STORY-173|STORY-173-convention-hook-via-hooks-json]] Convention hook via hooks.json 🟢
>
> **Blocks** [[STORY-174|STORY-174-plugin-install-documentation]] Plugin install documentation 🟢
>
> **Blocks** [[STORY-175|STORY-175-end-to-end-plugin-validation]] End-to-end plugin validation 🟢

## Story

As a lazyspec user on Claude Code, I want to install the integration through a plugin marketplace, so that the skills load from one `/plugin install` instead of `lazyspec skills install` plus hand-edited settings.

This story delivers the plugin *shell*: the manifest and the same-repo marketplace that make the plugin discoverable and installable. The convention hook (S2), docs (S3), and end-to-end validation (S4) build on top.

## Scope

- `.claude-plugin/plugin.json` at repo root. Required `name: "lazyspec"`; also set `description`, `version`, `author`. Manifest at root so the loader auto-discovers components relative to root: existing `skills/` and (later) `hooks/hooks.json`. No `commands/` or `agents/` declared.
- `.claude-plugin/marketplace.json` at repo root. Marketplace named `lazyspec`. Required `name`, `owner` (`{ "name": "jkaloger" }`), `plugins` array. Single entry: `source: "./"`, `strict: true` (default; required so the root `plugin.json` is the authority and auto-discovery of `skills/`+`hooks/` works alongside the marketplace entry).
- Both files coexist under `.claude-plugin/`, each its own role.

## Out of scope

- `hooks/hooks.json` (S2).
- README docs (S3).
- Scratch-project install proof (S4).

## Acceptance criteria

- `/plugin marketplace add jkaloger/lazyspec` registers the marketplace.
- `/plugin install lazyspec@lazyspec` installs the plugin.
- After install, all ten skill directories under root `skills/` (`lazy`, `scaffold`, `co-write`, `generate`, `advance`, `execute`, `review`, `systematic-debugging`, `configure-type`, `create-audit`) are discovered; loose `skills/README.md` and `skills/MIGRATION-*.md` (no `SKILL.md`) are ignored.
- The root `plugin.json` is honoured (authority for components) — confirms `strict: true` (default) + `source: "./"`.

## Notes

`source: "./"` (root-as-plugin) is the less-trodden config. The spec-idiomatic alternative (plugin in a `plugins/` subdir with relative source) is rejected: a subdir plugin cannot reuse root `skills/` without a copy. NOTE: the RFC draft specified `strict: false` for this entry; verification against the Claude Code marketplace docs showed that inverted — `strict: false` makes the marketplace entry the entire definition and conflicts with a co-located `plugin.json`. The correct value is `strict: true` (the default), under which `plugin.json` is the component authority. Artifact and RFC updated accordingly.

---

## Relations

**Blocks**

- 🟢 [[STORY-173|STORY-173-convention-hook-via-hooks-json]] Convention hook via hooks.json
- 🟢 [[STORY-174|STORY-174-plugin-install-documentation]] Plugin install documentation
- 🟢 [[STORY-175|STORY-175-end-to-end-plugin-validation]] End-to-end plugin validation

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-232|ITERATION-232-plugin-shell-add-manifest-and-marketplace]] Plugin shell: add manifest and marketplace

**Implements**

- 🟢 [[RFC-051|RFC-051-package-skills-and-convention-hook-as-a-claude-code-plugin]] Package skills and convention hook as a Claude Code plugin

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_232["ITERATION-232 Plugin shell: add manifest and marketplace"]
  RFC_051["RFC-051 Package skills and convention hook as a Claude Code plugin"]
  STORY_172["STORY-172 Plugin shell: manifest and same-repo marketplace"]
  STORY_173["STORY-173 Convention hook via hooks.json"]
  STORY_174["STORY-174 Plugin install documentation"]
  STORY_175["STORY-175 End-to-end plugin validation"]
  STORY_172 -->|implements| RFC_051
  STORY_172 -->|blocks| STORY_173
  STORY_172 -->|blocks| STORY_174
  STORY_172 -->|blocks| STORY_175
  ITERATION_232 -->|implements| STORY_172
  style STORY_172 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-172-plugin-shell-manifest-and-same-repo-marketplace.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-172-plugin-shell-manifest-and-same-repo-marketplace.md) · mirror, do not edit here</sub>
