# Reference: Feature checklists

Detail of `feature-implementation.md` (steps 1 to 3). Loaded on demand, feature by feature. Complete normative rules live in the project's `rules/` files or equivalent — this file is only an operational memo.

## 1. Business feature (`src/<feature>/`)

Each business feature directory is self-contained:

- `model.ts` — state and business types: typed interfaces/classes, validation in constructors or factory functions. Pure logic, no DOM access.
- `controller.ts` — use-case logic: coordinates model and view, handles user interactions. Imports model, exposes typed methods to the view.
- `view.ts` — rendering: DOM manipulation only, no business logic. Receives state from controller, emits events upward.
- `styles.css` — feature-scoped styles (or CSS modules).
- `index.ts` — exposes the public API of the feature.
- Invariants in the model, not in the view. Unit tests in `tests/unit/` or co-located `*.test.ts`.

## 2. Shared/Infrastructure feature (`src/<adapter>/`)

- Typed client or utility: e.g. `api-client/` with typed fetch wrappers, error types.
- Conversion of external types to internal models via dedicated mapper functions.
- External errors → typed errors via `try/catch` with proper error chaining.
- DOM APIs, fetch, localStorage confined here or in the owning feature.

## 3. Entry point (`src/main.ts`, `index.html`)

- Manual wiring, without a DI framework:
  `feature controller → feature view → DOM mount → main.ts`
- Import and initialize each feature; expose nothing beyond the entry point.
- Vite config: `vite.config.ts` with TypeScript and any plugins.
