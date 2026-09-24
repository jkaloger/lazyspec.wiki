# ITERATION-232 — Plugin shell: add manifest and marketplace

🟢 `complete` · [[iteration|Iterations]] · 2026-06-29 · jkaloger · edited 2026-06-29

> **Implements** [[STORY-172|STORY-172-plugin-shell-manifest-and-same-repo-marketplace]] Plugin shell: manifest and same-repo marketplace 🟢

## Goal

Plugin shell. Root manifest + same-repo marketplace. Skills load from root `skills/` via `/plugin install`.

## Tasks

- Add `.claude-plugin/plugin.json` at repo root. `name: "lazyspec"` (required). +`description`, +`version`, +`author`. No `commands`/`agents`. Loader auto-discovers `skills/` + `hooks/` relative to root.
- Add `.claude-plugin/marketplace.json` at root. `name: "lazyspec"`, `owner: { "name": "jkaloger" }`, `plugins: [...]`. Single entry → `source: "./"`, `strict: true`. (CORRECTION vs RFC draft: docs verify `strict: true` (default) → `plugin.json` is authority, auto-discovery of `skills/`+`hooks/` works. `strict: false` makes the marketplace entry the *entire* definition and a co-located `plugin.json` declaring components = conflict → load fails. RFC had the boolean inverted.)
- Both files coexist under `.claude-plugin/`. Distinct roles.
- Smoke: `/plugin marketplace add jkaloger/lazyspec` → `/plugin install lazyspec@lazyspec`. Confirm 10 skill dirs discovered (`lazy scaffold co-write generate advance execute review systematic-debugging configure-type create-audit`). Loose `skills/README.md` + `skills/MIGRATION-*` ignored (no `SKILL.md`). Live `/plugin` smoke requires the changes pushed to `jkaloger/lazyspec` (marketplace add fetches the remote); a user runs it in Claude Code.

## Acceptance criteria

- `marketplace add` registers marketplace `lazyspec`.
- `install lazyspec@lazyspec` succeeds.
- 10 skills resolve post-install from root `skills/`.
- Root `plugin.json` honoured (proves `source:"./"` + `strict:true`).

## Out of scope

- `hooks/hooks.json` → [[STORY-173|STORY-173-convention-hook-via-hooks-json]].
- README → [[STORY-174|STORY-174-plugin-install-documentation]].
- Scratch e2e → [[STORY-175|STORY-175-end-to-end-plugin-validation]].

---

## Relations

**Implements**

- 🟢 [[STORY-172|STORY-172-plugin-shell-manifest-and-same-repo-marketplace]] Plugin shell: manifest and same-repo marketplace

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_232["ITERATION-232 Plugin shell: add manifest and marketplace"]
  STORY_172["STORY-172 Plugin shell: manifest and same-repo marketplace"]
  ITERATION_232 -->|implements| STORY_172
  style ITERATION_232 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-232-plugin-shell-add-manifest-and-marketplace.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-232-plugin-shell-add-manifest-and-marketplace.md) · mirror, do not edit here</sub>
