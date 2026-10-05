# STORY-119 — Nix flake

🟢 `accepted` · [[story|Stories]] · 2026-03-27 · jkaloger · edited 2026-05-09

> **Implements** [[RFC-024|RFC-024-github-actions-ci-cd]] GitHub Actions CI/CD 🟢

## Context

[[RFC-024|RFC-024-github-actions-ci-cd]] establishes a Nix flake as the single source of truth for building, developing, and testing lazyspec. This story covers the flake itself: packages, dev shell, checks, and direnv integration. The CI workflow that consumes this flake is a separate story.

## Acceptance Criteria

- Given a clean checkout of the repo,
  when a developer runs `nix build`,
  then `packages.default` builds lazyspec via `rustPlatform.buildRustPackage` using the pinned Rust stable toolchain from rust-overlay, and tree-sitter C/C++ dependencies compile without error.

- Given a clean checkout of the repo,
  when a developer runs `nix develop`,
  then `devShells.default` provides cargo, clippy, rustfmt, and rust-analyzer on `$PATH`.

- Given a clean checkout of the repo with direnv installed,
  when a developer enters the repo directory,
  then `.envrc` (`use flake`) activates the dev shell automatically.

- Given a clean checkout of the repo,
  when a developer runs `nix flake check`,
  then checks execute clippy with `-D warnings`, `cargo test`, and `cargo fmt --check`, and all three must pass for the check to succeed.

- Given a change to `Cargo.lock`,
  when `cargoHash` in `flake.nix` is not updated to match,
  then `nix build` fails with a hash mismatch, prompting the developer to update it.

## Scope

### In Scope

- `flake.nix` at repo root using `nixpkgs-unstable` and `oxalica/rust-overlay`
- `packages.default` via `rustPlatform.buildRustPackage` with pinned Rust stable toolchain
- `devShells.default` with cargo, clippy, rustfmt, rust-analyzer
- Flake `checks` for clippy (`-D warnings`), `cargo test`, `cargo fmt --check`
- `nativeBuildInputs` for tree-sitter C/C++ compilation (`stdenv.cc`)
- `.envrc` with `use flake` for direnv integration
- Pinned Rust stable toolchain via `rust-overlay`

### Out of Scope

- GitHub Actions CI workflow (covered by the "CI workflow" story)
- Release workflow and cross-compilation
- Any `.github/` configuration files

---

## Relations

**Implements**

- 🟢 [[RFC-024|RFC-024-github-actions-ci-cd]] GitHub Actions CI/CD

**Related to**

- 🟢 [[ITERATION-405|ITERATION-405-cachix-binary-cache-for-the-nix-flake]] Cachix binary cache for the Nix flake

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_405["ITERATION-405 Cachix binary cache for the Nix flake"]
  RFC_024["RFC-024 GitHub Actions CI/CD"]
  STORY_119["STORY-119 Nix flake"]
  STORY_119 -->|implements| RFC_024
  ITERATION_405 -->|related-to| STORY_119
  style STORY_119 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-119-nix-flake.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-119-nix-flake.md) · mirror, do not edit here</sub>
