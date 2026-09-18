# ITERATION-234 — Plugin install README section

🟢 `complete` · [[iteration|Iterations]] · 2026-06-29 · jkaloger · edited 2026-06-29

> **Implements** [[STORY-174|STORY-174-plugin-install-documentation]] Plugin install documentation 🟢

## Goal

README plugin install path. Alongside `skills install`.

## Tasks

- Add README section "Install as a Claude Code plugin".
- Document 2-cmd flow: `/plugin marketplace add jkaloger/lazyspec` → `/plugin install lazyspec@lazyspec`.
- State prereq: `lazyspec` binary on PATH. Hook inert (silent noop) without it.
- State coexistence: plugin = additional channel. `skills install` stays for AGENTS.md target + custom `[skills] entry` rename.

## Acceptance criteria

- README has plugin section w/ both `/plugin` cmds.
- Binary-on-PATH prereq stated.
- Relationship to `skills install` (additional, not replacement) documented.

## Out of scope

- CLI behavior change. README only.

## Depends

[[STORY-172|STORY-172-plugin-shell-manifest-and-same-repo-marketplace]], [[STORY-173|STORY-173-convention-hook-via-hooks-json]] (artifacts must exist to document).

---

## Relations

**Implements**

- 🟢 [[STORY-174|STORY-174-plugin-install-documentation]] Plugin install documentation

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_234["ITERATION-234 Plugin install README section"]
  STORY_174["STORY-174 Plugin install documentation"]
  ITERATION_234 -->|implements| STORY_174
  style ITERATION_234 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-234-plugin-install-readme-section.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-234-plugin-install-readme-section.md) · mirror, do not edit here</sub>
