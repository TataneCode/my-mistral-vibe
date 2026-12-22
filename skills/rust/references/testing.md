# Skill: Rust tests

Philosophy: `ponytail` skill.

## Choose: UT or IT

| Situation | Where |
|---|---|
| Pure logic (invariant, mapper, mocked service, presenter, pure view) | **UT** — `#[cfg(test)]` in the file |
| User-facing behavior (screen × key × state, CLI × input × output) | **IT** — scenario in `tests/` |
| Business logic bugfix | **UT** of regression first (red), then fix |
| New user-visible behavior | **IT** + entry in coverage matrix if one exists |

## UT — conventions per layer

### Domain / pure logic
- Test invariants: valid construction, rejection of invalid inputs (`new() → Err(...)`).
- No mock: the domain is pure.

### Services / application
- `#[cfg_attr(test, mockall::automock)]` on the port/repository trait if not already.
- Explicit expectations: `mock.expect_xxx().with(eq(...)).returning(|_| Ok(...))`.
- Cases: success, propagated error, correct mapping.
- Async: `#[tokio::test]`.

### Infrastructure / external adapters
- No test against a real external service (daemon, network) in the standard suite.
- Test mappers (external type → domain) with hand-built fixtures.

### Presentation / UI
- Test pure rendering functions (references → widgets/struct), testable without terminal.
- Test selection, scroll, filtering logic without heavy mock.

## IT — `tests/`

- Build the real application via a `build_app()` helper (real adapters, lazy external client — **no daemon required** for rendering and actions).
- Driving: call the app's public methods (actions, key handling).
- Rendering: test backend of the UI framework used (e.g. `ratatui::backend::TestBackend`), assertions on flattened buffer.
- Any new user-facing feature → scenario added to the coverage matrix if the project keeps one.

## Common conventions

Lazy (`ponytail`): any risky logic (branch, loop, parser, money, security) leaves a small test; trivial changes do not require one — no coverage tests on code without logic.

- One test per behavior, descriptive name: `rejects_empty_container_id`, not `test_1`.
- Arrange / Act / Assert, one logical assertion per test.
- Bugfix: reproduction test first (red), then fix.

## Verification

```bash
cargo test                 # all (UT + IT)
cargo test --lib           # UT only
cargo test --test <suite>  # one IT suite only
cargo test <name>          # one targeted test
cargo llvm-cov             # coverage (goal: at least 70% on business logic)
```

## Forbidden anti-patterns

- Mocking what we do not own (whole external types) — map by hand in fixtures.
- Tests depending on an external environment (daemon, network) in the standard suite.
- `#[ignore]` without written justification.
- Modifying a test to "make pass" a refactor.
