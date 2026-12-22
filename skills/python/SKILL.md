---
name: python
description: "Single entry point for any Python work — screaming architecture (feature-based directories that reveal what the code does) combined with domain purity, feature implementation, bugfix, refactoring, tests (pytest), dependencies (venv, requirements.txt), PR review, quality gate. Use for any Python task, whatever the role: the routing below loads the adapted reference. Detail: references/architecture-planning.md, feature-implementation.md, bugfix.md, refactoring.md, testing.md, dependency.md, code-review.md, quality-gate.md."
---

# Skill: Python (entry point, routing by situation)

Philosophy: `ponytail` skill.

## Routing

- **Plan/design a feature** → `references/architecture-planning.md` (6 steps; deliverable: `plan-format.md`).
- **Implement a feature** → `references/feature-implementation.md` (feature order; detailed checklists: `feature-checklists.md`).
- **Fix a bug / red test** → `references/bugfix.md` (reproduce, locate the faulty feature, regression test first).
- **Refactor without changing behavior** → `references/refactoring.md` (baseline, atomic steps, public APIs).
- **Write tests** → `references/testing.md` (unit vs integration, pytest conventions).
- **Add / update a dependency** → `references/dependency.md` (venv, requirements.txt, minimal pins).
- **Review a PR** → `references/code-review.md` (6 steps, feature-by-feature examination, verdict).
- **Quality gate / CI failure** → `references/quality-gate.md` (pytest, mypy, ruff, style, diagnostic).

## Shared rules (all references obey them)

- **Screaming architecture**: top-level directories are named after features/use cases, not technical layers. A human understands the system by reading the directory tree. Each feature directory is self-contained: models, service, repository port, errors live together.
- Example for an MCP memory server: `memories/`, `search/`, `sqlite_fts/`, `mcp_server/` — each name says what that part of the system does.
- Dependencies flow inward: `mcp_server/` → feature services → infrastructure adapters. Business features stay pure (zero external dependency in their models).
- Read the project architecture first (`README.md`, `AGENTS.md`, `CONTEXT.md`, `ARCHITECTURE.md`) and conform to it.
- Typed errors: custom exception classes in each feature's `errors.py`; never bare `except:` or `raise Exception(...)` on business paths.
- Quality gate mandatory before any delivery: `references/quality-gate.md` (`pytest`, `mypy`, `ruff`).
- Any non-trivial logic (branch, loop, parser, money, security) leaves a small test.
- Never a dependency for a few lines, nor one that forces business features.
- Use `venv` for isolation; pin versions in `requirements.txt`.
