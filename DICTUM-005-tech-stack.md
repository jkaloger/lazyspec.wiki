# DICTUM-005 — Dependency Policy

🟢 `accepted` · [[dictum|Dicta]] · 2026-03-29 · jack · edited 2026-03-29
[[#tech-stack|Tag-tech-stack]] [[#engine|Tag-engine]] [[#cli|Tag-cli]] [[#tui|Tag-tui]]

- When adding a dependency, prefer crates already in use. Don't introduce a new crate for something an existing dependency already handles
- Feature flags (`agent`, `metrics`) gate optional functionality. Use compile-time gating (`#[cfg(feature = "...")]`), not runtime checks
- `Cargo.toml` is the authoritative dependency inventory. This dictum governs policy for changing it, not a restated bill of materials

---

<sub>Source: [docs/convention/DICTUM-005-tech-stack.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/convention/DICTUM-005-tech-stack.md) · mirror, do not edit here</sub>
