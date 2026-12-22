# Skill: Python feature implementation (domain-centric layers)

Philosophy: `ponytail` skill.

## Project context

First read the project architecture (`ARCHITECTURE.md`, `CONTEXT.md` or `AGENTS.md`). This skill assumes a domain-centric layered architecture with strictly inward dependency flow:

```
domain ← application ← infrastructure → mcp/presentation
```

Adapt directory names to those of the project.

## Procedure — 5 steps

Layer order: **domain → application → infrastructure → mcp/presentation → wiring**. One step = one potential commit; the repo stays green at each step.

1. **Domain** (`src/domain/` or equivalent)
2. **Application** (`src/application/` or equivalent)
3. **Infrastructure** (`src/infrastructure/` or equivalent)
4. **MCP / Presentation** (`src/mcp/` or `src/presentation/` or equivalent)
5. **Wiring** (`src/main.py`, `src/server.py`, or entry point)

Detailed checklists of each step: `layer-checklists.md`.

## Tests (mandatory)

- New logic → unit test co-located or in `tests/unit/`; new user-facing behavior → integration test in `tests/integration/`. See `testing.md`.

## Verification (mandatory before delivery)

Complete quality gate: `quality-gate.md` (commands, style, CI diagnostic).

## Forbidden anti-patterns

- Importing an external dependency into the domain layer.
- Using an infrastructure type (SQLAlchemy model, MCP type) outside its layer.
- Exposing a domain entity directly to the MCP boundary (always a DTO/serialized form).
- Business logic in adapters or MCP handlers.
- New constructor that bypasses validation (`__init__` without validation on a validated value object).
