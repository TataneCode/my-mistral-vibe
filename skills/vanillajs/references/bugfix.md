# Skill: Vanilla JS/TS bugfix (screaming architecture, Vite)

Philosophy: `ponytail` skill.

## Systematic procedure — 5 steps

### 1. Reproduce
- Identify the minimal command that triggers the bug (`vitest run -t <name>`, precise browser scenario).
- If the bug depends on the DOM or browser API, first isolate the faulty feature via unit tests (pure logic, mocked DOM) before concluding "view".
- If impossible to reproduce, ask for exact steps rather than guessing.

### 2. Locate the faulty feature

| Symptom | Probable feature |
|---|---|
| Violated invariant, invalid state | Feature model (`model.ts`) |
| Wrong data flow, incorrect use-case logic | Feature controller (`controller.ts`) |
| Wrong rendering, DOM manipulation issue | Feature view (`view.ts`) |
| API error, network issue | Infrastructure feature (`api-client/`, etc.) |
| Wiring, initialization | Entry point (`main.ts`) |

The fix is done **in the faulty feature**, never by compensating in a neighboring feature.

### 3. Write the regression test first
- Test in the appropriate `tests/` directory or co-located, name describing the bug (`test_rejects_empty_todo`).
- Verify it fails before the fix (red), otherwise it tests nothing.

### 4. Fix at the smallest scope
- Before editing: `grep -rn` all callers of the touched function; fix the root cause once in shared code, never a patch per symptom.
- Minimal change in the identified feature.
- Do not "improve" adjacent code during a bugfix.
- If the fix requires a refactor, split it: bugfix first, refactor after.
- Moved/merged code keeps its error handling and validation.

### 5. Verify the complete chain

```bash
npm run typecheck && npm run lint && npx vitest run
```

## Forbidden anti-patterns

- Fixing the symptom in the view while the cause is in the model (e.g. catching an error earlier to mask it).
- Adding a bare `catch {}` or `catch (e) {}` to "unblock".
- Pushing without a regression test for a business logic bug.
