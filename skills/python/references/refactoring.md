# Skill: Python refactoring

Philosophy: `ponytail` skill.

## Systematic procedure — 6 steps

1. **Establish baseline**: `pytest && mypy src/ && ruff check src/` before any change. If not green, stop and report it.
2. **Map usages**: `grep -rn "<symbol>" src/` for any moved symbol. List all call sites before touching code.
3. **Small atomic steps**: one refactor = one commit. Typical order:
   - Extraction: create the new module → move the code → temporarily re-export if useful (`from .new_module import ...`) → update imports → remove temporary re-exports.
   - Inter-module move: the type goes in the most inner module/layer that concerns it.
   - Renaming: update all imports and call sites.
4. **Preserve public APIs**: verify the package's `__init__.py` — it is the public boundary; anything not re-exported can be renamed freely.
5. **Verify at each step**: quick `python -c "import ..."` after each move, complete suite (`pytest`, `mypy`, `ruff`) at the end.
6. **Document**: if the refactor is significant, add a dated note listing before/after files.

## Final verification

```bash
pytest
mypy src/
ruff check src/
```

No test should be modified to "make pass": if a test changes, it is a behavior change, not a refactor.

## Forbidden anti-patterns

- Mixing refactor and functional change in the same commit.
- Deleting or weakening a test to make it green.
- Creating catch-all "utils" modules; place types in their business module.
- Breaking a dependency flow rule during a move.
