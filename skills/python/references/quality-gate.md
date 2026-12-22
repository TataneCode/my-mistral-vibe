# Python quality gate

## Verification commands (in this order)

```bash
ruff format --check     # formatting — no diff should remain
ruff check src/         # lint: CI treats warnings as errors
mypy src/               # type checking: strict mode
pytest                  # all tests
python -c "import src"  # quick import check
```

Any delivery must pass `ruff format --check` + `ruff check` + `mypy` + `pytest` without error.

## General style rules

- Read `pyproject.toml` or `setup.cfg` for the Python version and tool configuration. Respect the declared version — no feature requiring a newer Python.
- **Error handling**: prefer custom exception classes for typed errors of business features. Bare `except:` is forbidden. Use `raise ... from ...` for error chaining. Never `raise Exception("message")` on business paths.
- **Type hints**: all public functions and methods must have type hints. Use `mypy --strict` or equivalent. Avoid `Any` except at trust boundaries.
- **Imports**: absolute imports within the project; relative imports only within the same feature package. Use each feature's `__init__.py` to define its public API.
- **Dependencies**: minimum necessary, narrowest possible pins.
- **Ponytail**: the shortest diff that works, once everything it must touch is known; comment only the `why` that the code does not show, in one line. Never cut validation, error handling, security or accessibility to pass the gate.

## CI failure — diagnostic

1. Read the first error message from the top (`ruff`, `mypy` or `pytest`), not cascading errors.
2. Reproduce locally with the exact CI command.
3. Fix the demonstrated cause, not a guessed symptom.
4. Re-verify the complete chain before pushing.

## Forbidden anti-patterns

- Delivering with lint or type errors (the project treats them as errors).
- Adding `# type: ignore` or `# noqa` to silence a check without understanding the problem.
- Modifying a test to "make pass" a refactor (a refactor does not change tests).
- Mixing unpassed `ruff format` and delivery in the same PR.
