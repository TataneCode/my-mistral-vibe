# Skill: Rust refactoring

Philosophy: `ponytail` skill.

## Systematic procedure — 6 steps

1. **Establish baseline**: `cargo test && cargo clippy -- -D warnings` before any change. If not green, stop and report it.
2. **Map usages**: `grep -rn "<symbol>" src/` for any moved symbol. List all call sites before touching code.
3. **Small atomic steps**: one refactor = one commit. Typical order:
   - Extraction: create the new module → move the code → temporarily re-export if useful (`pub use`) → update `mod.rs` → remove temporary re-exports.
   - Inter-module move: the type goes in the most inner module/layer that concerns it.
   - Renaming: `cargo clippy` guides toward unnecessary `#[allow]` to remove.
4. **Preserve public APIs**: verify `src/lib.rs` — it is the public boundary; anything not re-exported can be renamed freely.
5. **Verify at each step**: quick `cargo check` after each move, complete suite (`fmt`, `clippy -D warnings`, `test`) at the end.
6. **Document**: if the refactor is significant, add a dated note listing before/after files.

## Final verification

```bash
cargo fmt
cargo clippy -- -D warnings
cargo test
```

No test should be modified to "make pass": if a test changes, it is a behavior change, not a refactor.

## Forbidden anti-patterns

- Mixing refactor and functional change in the same commit.
- Deleting or weakening a test to make it green.
- Creating catch-all "utils" files; place types in their business module.
- Breaking a dependency flow rule during a move.
