# Skill: Python tests (pytest, screaming architecture)

Philosophy: `ponytail` skill.

## Choose: unit or integration

| Situation | Where |
|---|---|
| Pure logic (invariant, mapper, mocked service) | **Unit** — `tests/unit/` or co-located `test_*.py` |
| User-facing behavior (MCP tool × input × output, API × request × response) | **Integration** — `tests/integration/` |
| Business logic bugfix | **Unit** regression first (red), then fix |
| New user-visible behavior | **Integration** + entry in coverage matrix if one exists |

## Unit — conventions by feature

### Business feature (models / pure logic)
- Test invariants: valid construction, rejection of invalid inputs (`__post_init__` raises, factory returns error).
- No mock: business feature models are pure.
- Use `pytest.raises()` for error cases.

### Business feature (services)
- Use `unittest.mock.Mock` or `unittest.mock.AsyncMock` for repository port interfaces.
- Explicit expectations: `mock.method.assert_called_once_with(...)`.
- Cases: success, error propagated, correct mapping.
- Async: `pytest.mark.asyncio` or `anyio` backend.

### Infrastructure feature (adapters)
- No test against a real external service (database, network) in the standard suite.
- Test mappers (external type → domain model) with hand-built fixtures.
- Use `tmp_path` fixture for SQLite/file-based tests.

### MCP / Presentation feature
- Test tool handlers with mocked feature services.
- Assert correct MCP response shape (JSON-RPC, error codes).

## Integration — `tests/integration/`

- Build the real application via a `build_app()` fixture (real adapters, lazy external client — **no external service required** for most tests).
- Driving: call the public methods (MCP tools, API endpoints).
- Use `tmp_path` for SQLite databases; in-memory SQLite (`:memory:`) for speed.
- Any new user-facing feature → scenario added to the coverage matrix if the project keeps one.

## Common conventions

Lazy (`ponytail`): any risky logic (branch, loop, parser, money, security) leaves a small test; trivial changes do not require one — no coverage tests on code without logic.

- One test per behavior, descriptive name: `test_rejects_empty_memory_content`, not `test_1`.
- Arrange / Act / Assert, one logical assertion per test.
- Bugfix: reproduction test first (red), then fix.
- Use `pytest.fixture` for shared setup; `pytest.mark.parametrize` for multiple input cases.

## Verification

```bash
pytest                          # all (unit + integration)
pytest tests/unit/              # unit only
pytest tests/integration/       # integration only
pytest -k <name>                # one targeted test
pytest --cov=src --cov-report=term-missing  # coverage
```

## Forbidden anti-patterns

- Mocking what we do not own (whole external types) — map by hand in fixtures.
- Tests depending on an external environment (database server, network) in the standard suite.
- `@pytest.mark.skip` without written justification.
- Modifying a test to "make pass" a refactor.
