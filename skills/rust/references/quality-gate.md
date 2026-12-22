# Rust quality gate

## Verification commands (in this order)

```bash
cargo fmt                  # formats — no diff should remain
cargo clippy -- -D warnings  # strict lint: CI treats warnings as errors
cargo test                 # all tests
cargo check                # quick compilation (verify project MSRV)
cargo build --release      # only if delivery concerns the binary
```

Any delivery must pass `fmt` + `clippy -D warnings` + `test` without error.

## General style rules

- Read `Cargo.toml` for the edition and MSRV (`rust-version`). Respect the declared toolchain — no nightly feature or crates requiring a more recent toolchain.
- **Error handling**: prefer `thiserror` for typed errors of business layers. `anyhow` reserved for the edge of `main.rs` or truly cross-cutting cases. Never `String` in expected errors.
- **Async**: all I/O via `tokio` (or the project's executor); async traits with `#[async_trait]` (or `async fn` in trait if edition 2024/MSRV sufficient); minimal tokio features — do not enable `full` by default.
- **Memory security**: avoid superfluous `clone()`, prefer references; `Arc` only at the DI injection point.
- **Names**: follow Rust conventions (snake_case functions, PascalCase types); rename rather than adding `#[allow(clippy::...)]`.
- **Dependencies**: minimum necessary, narrowest possible features.
- **Ponytail**: the shortest diff that works, once everything it must touch is known; comment only the `why` that the code does not show, in one line. Never cut validation, error handling, security or accessibility to pass the gate.

## CI failure — diagnostic

1. Read the first error message from the top (`cargo clippy` or `cargo test`), not cascading errors.
2. Reproduce locally with the exact CI command.
3. Fix the demonstrated cause, not a guessed symptom.
4. Re-verify the complete chain before pushing.

## Forbidden anti-patterns

- Delivering with clippy warnings (the project treats them as errors).
- Adding `#[allow(clippy::...)]` to silence a lint without understanding the problem.
- Modifying a test to "make pass" a refactor (a refactor does not change tests).
- Mixing unpassed `cargo fmt` and delivery in the same PR.
