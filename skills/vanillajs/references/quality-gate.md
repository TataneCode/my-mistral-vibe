# Vanilla JS/TS quality gate (Vite + TypeScript)

## Verification commands (in this order)

```bash
npm run typecheck    # tsc --noEmit: type checking, strict mode
npm run lint         # eslint: linting, CI treats warnings as errors
npm run format:check # prettier --check: formatting
npx vitest run       # all tests
npm run build        # vite build: production build
```

Any delivery must pass `typecheck` + `lint` + `format:check` + `vitest run` + `build` without error.

## General style rules

- Read `package.json`, `tsconfig.json`, `vite.config.ts` and `.eslintrc` / `eslint.config.js` for the tool configuration. Respect the declared versions.
- **Error handling**: prefer custom error classes for typed errors of business features. Bare `catch {}` is discouraged. Never swallow errors silently on business paths.
- **TypeScript**: strict mode enabled. All public functions and classes must have type annotations. Avoid `any` except at trust boundaries (DOM events, API responses — validate there).
- **Imports**: absolute imports within the project via path aliases if configured; relative imports only within the same feature. Use each feature's `index.ts` to define its public API.
- **Dependencies**: minimum necessary, narrowest possible version ranges.
- **Ponytail**: the shortest diff that works, once everything it must touch is known; comment only the `why` that the code does not show, in one line. Never cut validation, error handling, security or accessibility to pass the gate.

## CI failure — diagnostic

1. Read the first error message from the top (`tsc`, `eslint` or `vitest`), not cascading errors.
2. Reproduce locally with the exact CI command.
3. Fix the demonstrated cause, not a guessed symptom.
4. Re-verify the complete chain before pushing.

## Forbidden anti-patterns

- Delivering with type or lint errors (the project treats them as errors).
- Adding `// @ts-ignore` or `// eslint-disable` to silence a check without understanding the problem.
- Modifying a test to "make pass" a refactor (a refactor does not change tests).
- Mixing unpassed `prettier --write` and delivery in the same PR.
