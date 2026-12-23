# Skill: Vanilla JS/TS feature implementation (screaming architecture, Vite)

Philosophy: `ponytail` skill.

## Project context

First read the project architecture (`ARCHITECTURE.md`, `CONTEXT.md` or `AGENTS.md`). This skill assumes a screaming architecture: top-level directories are features named after what they do, each self-contained.

Example:

```
src/
├── counter/         # Feature: counter
│   ├── model.ts
│   ├── view.ts
│   ├── controller.ts
│   └── styles.css
├── todo-list/       # Feature: todo list
└── api-client/      # Feature: API calls
```

## Procedure — 4 steps

Feature order: **business features → shared/infrastructure features → entry point**. One step = one potential commit; the repo stays green at each step.

1. **Business features** (`src/counter/`, `src/todo-list/`, etc.) — model, view, controller, styles
2. **Shared/Infrastructure** (`src/api-client/`, `src/shared/`, etc.) — typed clients, utilities
3. **Entry point** (`src/main.ts`, `index.html`) — wiring features together

Detailed checklists of each step: `feature-checklists.md`.

## Tests (mandatory)

- New logic → unit test co-located or in `tests/unit/`; new user-facing behavior → integration test in `tests/integration/`. See `testing.md`.

## Verification (mandatory before delivery)

Complete quality gate: `quality-gate.md` (commands, style, CI diagnostic).

## Forbidden anti-patterns

- Importing a feature into another feature in a circular way.
- Exposing internal feature state directly to the view (always go through the controller).
- Business logic in view files (rendering only).
- Generic layer directories (`components/`, `services/`, `utils/`) when screaming feature directories are the project convention.
- `any` type on business logic (TypeScript strict mode).
- New class/constructor that bypasses validation.
