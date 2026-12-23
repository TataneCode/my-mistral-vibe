# Skill: Vanilla JS/TS refactoring (screaming architecture, Vite)

Philosophy: `ponytail` skill.

## Systematic procedure — 6 steps

1. **Establish baseline**: `npm run typecheck && npm run lint && npx vitest run` before any change. If not green, stop and report it.
2. **Map usages**: `grep -rn "<symbol>" src/` for any moved symbol. List all call sites before touching code.
3. **Small atomic steps**: one refactor = one commit. Typical order:
   - Extraction: create the new feature directory or module → move the code → temporarily re-export if useful (`export { ... } from ...`) → update imports → remove temporary re-exports.
   - Inter-feature move: the type goes in the feature directory that owns the use case.
   - Renaming: update all imports and call sites; directory renames included.
4. **Preserve public APIs**: verify each feature's `index.ts` — it is the public boundary; anything not re-exported can be renamed freely.
5. **Verify at each step**: quick `npm run typecheck` after each move, complete suite (`typecheck`, `lint`, `vitest`) at the end.
6. **Document**: if the refactor is significant, add a dated note listing before/after files and directories.

## Final verification

```bash
npm run typecheck
npm run lint
npx vitest run
npm run build
```

No test should be modified to "make pass": if a test changes, it is a behavior change, not a refactor.

## Forbidden anti-patterns

- Mixing refactor and functional change in the same commit.
- Deleting or weakening a test to make it green.
- Creating catch-all "utils" modules; place types in their owning feature directory.
- Breaking the inward dependency flow or creating circular imports during a move.
