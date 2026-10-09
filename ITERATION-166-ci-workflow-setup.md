# ITERATION-166 — CI workflow setup

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-27 · agent · edited 2026-05-09

> **Implements** [[STORY-118|STORY-118-ci-workflow]] CI workflow 🟢

## Changes

### Task 1: Create CI workflow

ACs addressed: AC-1 through AC-8 (all)

Files:
- Create: `.github/workflows/ci.yml`

What to implement:

A GitHub Actions workflow with trigger on `pull_request` (branches: main) and `push` (branches: main). Three jobs, all on `ubuntu-latest`:

1. `check` -- installs Nix via DeterminateSystems/nix-installer-action, enables magic-nix-cache-action, runs `nix flake check`
2. `build` -- same Nix setup, runs `nix build`
3. `validate` -- same Nix setup, runs `nix develop --command cargo run -- validate`

## Test Plan

Push the branch and open a PR to verify the workflow triggers and runs.

## Notes

Single-task iteration. The workflow is a direct translation of the [[RFC-024|RFC-024-github-actions-ci-cd]] CI design.

---

## Relations

**Implements**

- 🟢 [[STORY-118|STORY-118-ci-workflow]] CI workflow

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_166["ITERATION-166 CI workflow setup"]
  STORY_118["STORY-118 CI workflow"]
  ITERATION_166 -->|implements| STORY_118
  style ITERATION_166 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-166-ci-workflow-setup.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-166-ci-workflow-setup.md) · mirror, do not edit here</sub>
