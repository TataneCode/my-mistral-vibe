---
name: python
description: "Single entry point for any Python work — domain-centric architecture (domain → application → infrastructure → mcp/presentation), feature implementation, bugfix, refactoring, tests (pytest), dependencies (venv, requirements.txt), PR review, quality gate. Use for any Python task, whatever the role: the routing below loads the adapted reference. Detail: references/architecture-planning.md, feature-ddd.md, bugfix.md, refactoring.md, testing.md, dependency.md, code-review.md, quality-gate.md."
---

# Skill: Python (entry point, routing by situation)

Philosophy: `ponytail` skill.

## Routing

- **Plan/design a feature** → `references/architecture-planning.md` (6 steps; deliverable: `plan-format.md`).
- **Implement a feature** → `references/feature-ddd.md` (layer order; detailed checklists: `layer-checklists.md`).
- **Fix a bug / red test** → `references/bugfix.md` (reproduce, locate the faulty layer, regression test first).
- **Refactor without changing behavior** → `references/refactoring.md` (baseline, atomic steps, public APIs).
- **Write tests** → `references/testing.md` (unit vs integration, pytest conventions).
- **Add / update a dependency** → `references/dependency.md` (venv, requirements.txt, minimal pins).
- **Review a PR** → `references/code-review.md` (6 steps, layer-by-layer examination, verdict).
- **Quality gate / CI failure** → `references/quality-gate.md` (pytest, mypy, ruff, style, diagnostic).

## Shared rules (all references obey them)

- Domain-centric layered architecture, dependency flow strictly inward: `domain ← application ← infrastructure → mcp/presentation`. Code goes in the most inner layer that concerns it. Adapt directory names to those of the project.
- Read the project architecture first (`README.md`, `AGENTS.md`, `CONTEXT.md`, `ARCHITECTURE.md`) and conform to it.
- The domain stays pure: **zero external dependency** in `domain/` (no SQLAlchemy, no FastAPI, no MCP imports).
- Typed errors: custom exception classes in `domain/errors.py`; never bare `except:` or `raise Exception(...)` on business paths.
- Quality gate mandatory before any delivery: `references/quality-gate.md` (`pytest`, `mypy`, `ruff`).
- Any non-trivial logic (branch, loop, parser, money, security) leaves a small test.
- Never a dependency for a few lines, nor one that forces the domain.
- Use `venv` for isolation; pin versions in `requirements.txt`.
