# Skill: Python bugfix (screaming architecture)

Philosophy: `ponytail` skill.

## Systematic procedure — 5 steps

### 1. Reproduce
- Identify the minimal command that triggers the bug (`pytest tests/ -k <name>`, precise scenario).
- If the bug depends on an external service, first isolate the faulty feature via mapped tests (pure logic, mocked adapter) before concluding "infrastructure".
- If impossible to reproduce, ask for exact steps rather than guessing.

### 2. Locate the faulty feature

| Symptom | Probable feature |
|---|---|
| Violated invariant, invalid data accepted | Business feature models (`models.py`) |
| Wrong DTO, incorrect use-case logic | Business feature service (`service.py`) |
| Mishandled external error, wrong mapping | Infrastructure feature (`sqlite_fts/`, etc.) |
| MCP tool returns wrong shape, error not translated | MCP feature (`mcp_server/`) |
| Configuration, wiring, DI | Entry point (`main.py`, `server.py`) |

The fix is done **in the faulty feature**, never by compensating in a neighboring feature.

### 3. Write the regression test first
- Test in the appropriate `tests/` directory, name describing the bug (`test_rejects_empty_memory_content`).
- Verify it fails before the fix (red), otherwise it tests nothing.

### 4. Fix at the smallest scope
- Before editing: `grep -rn` all callers of the touched function; fix the root cause once in shared code, never a patch per symptom.
- Minimal change in the identified feature.
- Do not "improve" adjacent code during a bugfix.
- If the fix requires a refactor, split it: bugfix first, refactor after.
- Moved/merged code keeps its error handling and validation.

### 5. Verify the complete chain

```bash
pytest && mypy src/ && ruff check src/
```

## Forbidden anti-patterns

- Fixing the symptom in the MCP feature while the cause is in a business feature (e.g. catching an exception earlier to mask it).
- Adding a bare `except:` or `except Exception:` to "unblock".
- Pushing without a regression test for a business logic bug.
