# Skill: Rust bugfix

Philosophy: `ponytail` skill.

## Systematic procedure — 5 steps

### 1. Reproduce
- Identify the minimal command that triggers the bug (`cargo test <name>`, precise scenario).
- If the bug depends on an external service, first isolate the faulty layer via mapped tests (pure logic, mocked service) before concluding "infrastructure".
- If impossible to reproduce, ask for exact steps rather than guessing.

### 2. Locate the faulty layer

| Symptom | Probable layer |
|---|---|
| Violated invariant, invalid data accepted | Domain / business types |
| Wrong DTO, incorrect service logic | Application / services |
| Mishandled external error, wrong mapping | Infrastructure / adapters |
| Rendering, selection, keys, screen state | Presentation / UI |
| Configuration, wiring, DI | Composition root (`main.rs`, `lib.rs`) |

The fix is done **in the faulty layer**, never by compensating in a neighboring layer.

### 3. Write the regression test first
- Co-located test in the layer's file, name describing the bug (`rejects_zero_port_mapping`).
- Verify it fails before the fix (red), otherwise it tests nothing.

### 4. Fix at the smallest scope
- Before editing: `grep` all callers of the touched function; fix the root cause once in shared code, never a patch per symptom.
- Minimal change in the identified layer.
- Do not "improve" adjacent code during a bugfix.
- If the fix requires a refactor, split it: bugfix first, refactor after.
- Moved/merged code keeps its error handling and validation.

### 5. Verify the complete chain

```bash
cargo fmt && cargo clippy -- -D warnings && cargo test
```

## Forbidden anti-patterns

- Fixing the symptom in the UI while the cause is underneath (e.g. catching an error earlier to mask it).
- Adding a convenience `unwrap()`/`expect()` to "unblock".
- Pushing without a regression test for a business logic bug.
