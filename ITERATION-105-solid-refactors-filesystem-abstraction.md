# ITERATION-105 — SOLID Refactors - Filesystem Abstraction

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-23 · unknown · edited 2026-03-27

> **Implements** [[STORY-084|STORY-084-solid-refactors]] SOLID Refactors 🟢

## Context

Implements stream 6d from [[STORY-084|STORY-084-solid-refactors]]. The filesystem abstraction has the widest blast radius of the six streams: it touches most function signatures in both the engine and CLI layers. This iteration should run after the module splits (stream 5) are complete so the diff targets the new, smaller file structure rather than the original monolithic files.

## Changes

### 6d: FileSystem Trait

- [ ] Define `FileSystem` trait in a new `engine/fs.rs` module:
  - `read_to_string(&self, path: &Path) -> Result<String>`
  - `write(&self, path: &Path, contents: &str) -> Result<()>`
  - `rename(&self, from: &Path, to: &Path) -> Result<()>`
  - `read_dir(&self, path: &Path) -> Result<Vec<DirEntry>>`
- [ ] Implement `RealFileSystem` as the production implementation, delegating directly to `std::fs`
- [ ] Export `FileSystem` and `RealFileSystem` from the `engine` crate root
- [ ] Thread `&dyn FileSystem` (or a generic `F: FileSystem`) through `Store::load` and `Store::load_type_directory` signatures
- [ ] Thread the trait through all `cli/fix` entry points that call `std::fs` directly (`fields.rs`, `renumber.rs`, `conflicts.rs`)
- [ ] Replace all direct `std::fs::read_to_string`, `std::fs::write`, `std::fs::rename`, `std::fs::read_dir` call sites with the trait method calls
- [ ] Update `main.rs` and CLI entry points to construct `RealFileSystem` and pass it down
- [ ] Implement `MockFileSystem` in `#[cfg(test)]` scope with an in-memory map of `Path -> String`
- [ ] Write one demonstration test using `MockFileSystem` to load a minimal store without touching the real filesystem

## Test Plan

- [ ] Run `cargo test` before and after; no regressions
- [ ] The demonstration `MockFileSystem` test: construct two in-memory documents, call `Store::load` with the mock, assert the store contains both documents by ID
- [ ] Run `cargo run -- show STORY-084 --json` against the real docs directory to confirm `RealFileSystem` behaves identically to the previous `std::fs` calls
- [ ] Run `cargo run -- fix --dry-run` to confirm fix paths compile and produce the same output

## Notes

Threading a trait through signatures is mechanical but touches many files. Work top-down: start with `Store::load`, confirm it compiles, then propagate to callers. Use `cargo check` after each layer to catch missed sites.

The `MockFileSystem` can be minimal for this iteration: only the methods exercised by `Store::load` need to be implemented. Stub the rest with `unimplemented!()` behind a `cfg(test)` gate.

The `read_dir` return type (`Vec<DirEntry>`) may require a newtype wrapper since `std::fs::DirEntry` is not constructible in tests. Consider returning `Vec<PathBuf>` from the trait instead, which is trivially constructible and sufficient for the traversal logic.

---

## Relations

**Implements**

- 🟢 [[STORY-084|STORY-084-solid-refactors]] SOLID Refactors

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_105["ITERATION-105 SOLID Refactors - Filesystem Abstraction"]
  STORY_084["STORY-084 SOLID Refactors"]
  ITERATION_105 -->|implements| STORY_084
  style ITERATION_105 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-105-solid-refactors-filesystem-abstraction.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/iterations/ITERATION-105-solid-refactors-filesystem-abstraction.md) · mirror, do not edit here</sub>
