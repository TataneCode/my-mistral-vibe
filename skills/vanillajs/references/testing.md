# Skill: Vanilla JS/TS tests (Vitest, screaming architecture, Vite)

Philosophy: `ponytail` skill.

## Choose: unit or integration

| Situation | Where |
|---|---|
| Pure logic (invariant, mapper, mocked service) | **Unit** — co-located `*.test.ts` or `tests/unit/` |
| User-facing behavior (DOM interaction, event flow) | **Integration** — `tests/integration/` with jsdom/happy-dom |
| Business logic bugfix | **Unit** regression first (red), then fix |
| New user-visible behavior | **Integration** + entry in coverage matrix if one exists |

## Unit — conventions by feature

### Business feature (model / pure logic)
- Test invariants: valid construction, rejection of invalid inputs.
- No DOM mock needed: the model is pure TypeScript.
- Use `expect(...).toThrow()` for error cases.

### Business feature (controller)
- Use `vi.fn()` or `vi.mock()` for view and model dependencies.
- Explicit expectations: `mock.method.assertCalledWith(...)` → `expect(mockFn).toHaveBeenCalledWith(...)`.
- Cases: success, error propagated, correct mapping.
- Async: `await` with `vi.waitFor()` or direct promises.

### Infrastructure feature (adapters)
- No test against a real external service (network) in the standard suite.
- Test mappers (external type → internal model) with hand-built fixtures.
- Mock `fetch` with `vi.stubGlobal('fetch', ...)`.

### View
- Test rendering with jsdom or happy-dom environment.
- Test event emission: simulate DOM events, assert controller callbacks.

## Integration — `tests/integration/`

- Build the real application via a setup helper (real features, mocked external clients).
- Driving: simulate user interactions (clicks, input) via DOM events.
- Use jsdom or happy-dom as test environment (configured in `vitest.config.ts`).
- Any new user-facing feature → scenario added to the coverage matrix if the project keeps one.

## Common conventions

Lazy (`ponytail`): any risky logic (branch, loop, parser, money, security) leaves a small test; trivial changes do not require one — no coverage tests on code without logic.

- One test per behavior, descriptive name: `test_rejects_empty_todo`, not `test_1`.
- Arrange / Act / Assert, one logical assertion per test.
- Bugfix: reproduction test first (red), then fix.
- Use `vi.fn()` for mocks; `vi.mock()` for module mocking.

## Verification

```bash
npx vitest run                          # all tests
npx vitest run tests/unit/              # unit only
npx vitest run tests/integration/       # integration only
npx vitest run -t <name>                # one targeted test
npx vitest run --coverage               # coverage
```

## Forbidden anti-patterns

- Mocking what we do not own (whole external modules) — map by hand in fixtures.
- Tests depending on a real browser or network in the standard suite.
- `it.skip()` or `describe.skip()` without written justification.
- Modifying a test to "make pass" a refactor.
