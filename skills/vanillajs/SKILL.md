---
name: vanillajs
description: "Single entry point for any Vanilla JS/TS work with Vite — screaming architecture (feature-based directories that reveal what the code does), feature implementation, bugfix, refactoring, tests (Vitest), dependencies (npm), PR review, quality gate (tsc, ESLint, Prettier, Vitest). Use for any Vanilla JS/TS task with Vite, whatever the role: the routing below loads the adapted reference. Detail: references/architecture-planning.md, feature-implementation.md, bugfix.md, refactoring.md, testing.md, dependency.md, code-review.md, quality-gate.md."
---

# Skill: Vanilla JS/TS with Vite (entry point, routing by situation)

Philosophy: `ponytail` skill.

## Routing

- **Plan/design a feature** → `references/architecture-planning.md` (6 steps; deliverable: `plan-format.md`).
- **Implement a feature** → `references/feature-implementation.md` (feature order; detailed checklists: `feature-checklists.md`).
- **Fix a bug / red test** → `references/bugfix.md` (reproduce, locate the faulty feature, regression test first).
- **Refactor without changing behavior** → `references/refactoring.md` (baseline, atomic steps, public APIs).
- **Write tests** → `references/testing.md` (unit vs integration, Vitest conventions).
- **Add / update a dependency** → `references/dependency.md` (npm, package.json, minimal pins).
- **Review a PR** → `references/code-review.md` (6 steps, feature-by-feature examination, verdict).
- **Quality gate / CI failure** → `references/quality-gate.md` (tsc, ESLint, Prettier, Vitest, style, diagnostic).

## Shared rules (all references obey them)

- **Screaming architecture**: top-level directories are named after features/use cases, not technical layers. A human understands the system by reading the directory tree. Each feature directory is self-contained: model, view, controller, styles live together.
- Example: `counter/`, `todo-list/`, `api-client/` — each name says what that part of the system does.
- Dependencies flow inward: feature controllers → feature models; shared utilities in a dedicated feature or `shared/` directory. No circular imports between features.
- Read the project architecture first (`README.md`, `AGENTS.md`, `CONTEXT.md`, `ARCHITECTURE.md`) and conform to it.
- TypeScript strict mode: all public functions and classes must have type annotations. Never `any` except at trust boundaries (DOM events, API responses).
- Quality gate mandatory before any delivery: `references/quality-gate.md` (`tsc --noEmit`, `eslint`, `prettier --check`, `vitest run`).
- Any non-trivial logic (branch, loop, parser, money, security) leaves a small test.
- Never a dependency for a few lines, nor one that forces the architecture.
- Use Vite for build and dev server; native ES modules in source.
