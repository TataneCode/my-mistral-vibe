---
name: rust
description: "Single entry point for any Rust work — DDD layered architecture (UI → application → domain ← infrastructure), feature implementation, bugfix, refactoring, tests, Cargo dependencies, PR review, quality gate. Use for any Rust task, whatever the role: the routing below loads the adapted reference. Detail: references/architecture-planning.md, feature-ddd.md, bugfix.md, refactoring.md, testing.md, dependency.md, code-review.md, quality-gate.md."
---

# Skill: Rust (entry point, routing by situation)

Philosophy: `ponytail` skill.

## Routing

- **Plan/design a feature** → `references/architecture-planning.md` (6 steps; deliverable: `plan-format.md`).
- **Implement a feature** → `references/feature-ddd.md` (layer order; detailed checklists: `layer-checklists.md`).
- **Fix a bug / red test** → `references/bugfix.md` (reproduce, locate the faulty layer, regression test first).
- **Refactor without changing behavior** → `references/refactoring.md` (baseline, atomic steps, public APIs).
- **Write tests** → `references/testing.md` (UT vs IT, conventions per layer).
- **Add / update a Cargo dependency** → `references/dependency.md` (justification, MSRV, minimal features).
- **Review a PR** → `references/code-review.md` (6 steps, layer-by-layer examination, verdict).
- **Quality gate / CI failure** → `references/quality-gate.md` (commands, style, diagnostic).

## Shared rules (all references obey them)

- Layered architecture, dependency flow strictly inward: `UI (presentation) → application → domain ← infrastructure`. Code goes in the most inner layer/module that concerns it. Adapt directory names to those of the project.
- Read the project architecture first (`README.md`, `AGENTS.md`, `CONTEXT.md`, `ARCHITECTURE.md`) and conform to it.
- The domain stays pure: **zero external crate** (`thiserror` tolerated for errors).
- Typed errors (`thiserror`) on the business side; never `unwrap()`/`expect()` outside tests on an error path; rename rather than adding `#[allow]`.
- Quality gate mandatory before any delivery: `references/quality-gate.md` (`cargo fmt`, `cargo clippy -- -D warnings`, `cargo test`).
- Any non-trivial logic (branch, loop, parser, money, security) leaves a small test.
- Never a dependency for a few lines, nor one that forces the domain or raises the MSRV.
