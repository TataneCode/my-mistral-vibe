# Skill: Cargo dependency management

## Systematic procedure — 5 steps

### 1. Justify the dependency
- Answer before adding: what problem cannot be solved with std or existing crates?
- Verify if a crate already present covers the need.
- Never a dependency for a few lines implementable by hand (`ponytail`): it is the signal that the need does not exist.

### 2. Project constraints
- Read the MSRV in `Cargo.toml` (`rust-version`): verify that the crate (and its version) supports this toolchain.
- Note the project edition (2018 / 2021 / 2024).
- If the project has a pure domain layer: it stays at **zero external crate** (`thiserror` tolerated for errors). Never a new dependency used by the domain.

### 3. Declare with minimal features
- Explicitly list features (e.g. tokio limited to `rt-multi-thread, macros, sync, time` — not `full`).
- Minor-constrained version (`"0.30"`, not `"*"` or unnecessarily wide `^`).
- Dev-dependencies separate (`mockall`, `tokio-test`, etc.).

### 4. Lock and verify
```bash
cargo update -p <crate>       # or manual add + cargo build
cargo check                   # resolution + MSRV compilation
cargo clippy -- -D warnings
cargo test
```
- `Cargo.lock` is committed: include it in the commit.
- Verify that no feature of an existing crate was widened along the way (`cargo tree -e features` if in doubt).

### 5. Document in Cargo.toml
- Group by role with comments, as existing (`# TUI Framework`, `# Async Runtime`, `# Error Handling`...).

## Forbidden anti-patterns

- Adding a crate "just in case" or for a single trivial function implementable in a few lines.
- Widening features (`default-features = true` implicit + broad features) without necessity.
- Updating unrelated dependencies in the same commit.
- Introducing a dependency that forces the domain or raises the MSRV.
