# STORY-174 — Plugin install documentation

🟢 `complete` · [[story|Stories]] · 2026-06-29 · jkaloger · edited 2026-06-29

> **Implements** [[RFC-051|RFC-051-package-skills-and-convention-hook-as-a-claude-code-plugin]] Package skills and convention hook as a Claude Code plugin 🟢

## Story

As a new lazyspec user, I want a documented plugin install path in the README, so that I can choose the plugin channel without reverse-engineering the manifest.

Depends on S1 and S2 (the artifacts the docs describe must exist).

## Scope

- Add an "Install as a Claude Code plugin" section to the README, alongside the existing `lazyspec skills install` documentation.
- Document the two-command flow: `/plugin marketplace add jkaloger/lazyspec` then `/plugin install lazyspec@lazyspec`.
- State the prerequisite: the `lazyspec` binary must be on PATH; the convention hook is inert (silent noop) without it.
- Note coexistence: the plugin is an additional channel; `skills install` remains for AGENTS.md output and custom `[skills] entry` renaming.

## Out of scope

- Any CLI behavior change. README only.

## Acceptance criteria

- README has a plugin install section with the two `/plugin` commands.
- The binary-on-PATH prerequisite is stated.
- The relationship to `skills install` (additional channel, not replacement) is documented.
- CLAUDE.md guidance ("update the readme when the CLI interface changes") is satisfied even though no CLI signature changes — the install surface does.

---

## Relations

**Blocked by**

- 🟢 [[STORY-172|STORY-172-plugin-shell-manifest-and-same-repo-marketplace]] Plugin shell: manifest and same-repo marketplace
- 🟢 [[STORY-173|STORY-173-convention-hook-via-hooks-json]] Convention hook via hooks.json

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-234|ITERATION-234-plugin-install-readme-section]] Plugin install README section

**Implements**

- 🟢 [[RFC-051|RFC-051-package-skills-and-convention-hook-as-a-claude-code-plugin]] Package skills and convention hook as a Claude Code plugin

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_234["ITERATION-234 Plugin install README section"]
  RFC_051["RFC-051 Package skills and convention hook as a Claude Code plugin"]
  STORY_172["STORY-172 Plugin shell: manifest and same-repo marketplace"]
  STORY_173["STORY-173 Convention hook via hooks.json"]
  STORY_174["STORY-174 Plugin install documentation"]
  STORY_174 -->|implements| RFC_051
  ITERATION_234 -->|implements| STORY_174
  STORY_172 -->|blocks| STORY_174
  STORY_173 -->|blocks| STORY_174
  style STORY_174 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-174-plugin-install-documentation.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-174-plugin-install-documentation.md) · mirror, do not edit here</sub>
