# Skill: Vanilla JS/TS dependency management (npm + package.json)

## Systematic procedure — 5 steps

### 1. Justify the dependency
- Answer before adding: what problem cannot be solved with platform APIs or existing packages?
- Verify if a package already present covers the need.
- Never a dependency for a few lines implementable by hand (`ponytail`): it is the signal that the need does not exist.

### 2. Project constraints
- Read the Node.js version in `package.json` (`engines`) or CI config: verify that the package (and its version) supports this Node version.
- If the project has pure business features: their `model.ts` stays at **zero runtime dependency**. Never a new dependency imported by business feature models.
- Dev dependencies (Vite, Vitest, ESLint, TypeScript) in `devDependencies`.

### 3. Declare with minimal pins
- Pin to compatible versions: `"package": "^x.y.z"` for minor updates, exact `"x.y.z"` for critical deps.
- Avoid `"latest"` and unpinned versions.
- Use `npm install --save-dev` for dev tools, `npm install` for runtime deps.

### 4. Install and verify
```bash
npm install <package>
npm run typecheck
npm run lint
npx vitest run
npm run build
```
- `package.json` and `package-lock.json` are committed: include both in the commit.
- Verify that no existing package version was bumped along the way (`git diff package-lock.json`).

### 5. Document in package.json
- Keep dependencies sorted alphabetically within each section (`dependencies`, `devDependencies`).
- Use meaningful version ranges; commit `package-lock.json` for reproducible installs.

## Forbidden anti-patterns

- Adding a package "just in case" or for a single trivial function implementable in a few lines.
- Unpinned or `latest` dependencies in production.
- Updating unrelated packages in the same commit.
- Introducing a runtime dependency into business feature models.
