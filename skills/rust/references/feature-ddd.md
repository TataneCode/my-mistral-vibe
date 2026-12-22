# Skill: Rust feature implementation (by layers)

Philosophy: `ponytail` skill.

## Project context

First read the project architecture (`ARCHITECTURE.md`, `CONTEXT.md` or `AGENTS.md`). This skill assumes a layered architecture with strictly inward dependency flow:

```
UI (presentation) → application → domain ← infrastructure
```

Adapt directory names to those of the project.

## Procedure — 5 steps

Layer order: **domain → application → infrastructure → presentation → wiring**. One step = one potential commit; the repo stays green at each step.

1. **Domain** (`src/domain/` or equivalent)
2. **Application** (`src/application/` or equivalent)
3. **Infrastructure** (`src/infrastructure/` or equivalent)
4. **Presentation** (`src/presentation/` or equivalent)
5. **Wiring** (`src/main.rs`, `src/lib.rs`)

Detailed checklists of each step: `layer-checklists.md`.

## Tests (mandatory)

- New logic → co-located UT; new user-facing behavior → IT scenario. See `testing.md`.

## Verification (mandatory before delivery)

Complete quality gate: `quality-gate.md` (commands, style, CI diagnostic).

## Forbidden anti-patterns

- Importing an external crate into the domain (if it must stay pure).
- Using an external adapter type outside infrastructure.
- Exposing a domain entity to the UI (always a DTO).
- Business logic in adapters or UI actions.
- New constructor that bypasses validation (`pub fn new` infallible on a validated value object).
