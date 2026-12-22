# Skill: Python feature implementation (screaming architecture)

Philosophy: `ponytail` skill.

## Project context

First read the project architecture (`ARCHITECTURE.md`, `CONTEXT.md` or `AGENTS.md`). This skill assumes a screaming architecture: top-level directories are features named after what they do, each self-contained.

Example for an MCP memory server:

```
src/
├── memories/        # Feature: store and retrieve memories
├── search/          # Feature: full-text search
├── sqlite_fts/      # Infrastructure: SQLite FTS5 persistence
└── mcp_server/      # Boundary: MCP protocol
```

## Procedure — 5 steps

Feature order: **business features → infrastructure adapters → MCP/presentation boundary → wiring**. One step = one potential commit; the repo stays green at each step.

1. **Business features** (`src/memories/`, `src/search/`, etc.) — models, service, repository port, errors
2. **Infrastructure** (`src/sqlite_fts/`, etc.) — adapters implementing feature ports, mappers, schema
3. **MCP / Presentation** (`src/mcp_server/`, etc.) — tool handlers, resources, thin wrappers
4. **Wiring** (`src/main.py`, `src/server.py`, or entry point)

Detailed checklists of each step: `feature-checklists.md`.

## Tests (mandatory)

- New logic → unit test co-located or in `tests/unit/`; new user-facing behavior → integration test in `tests/integration/`. See `testing.md`.

## Verification (mandatory before delivery)

Complete quality gate: `quality-gate.md` (commands, style, CI diagnostic).

## Forbidden anti-patterns

- Importing an external dependency into a business feature's models.
- Using an infrastructure type (SQLAlchemy model, MCP SDK type) inside a business feature.
- Exposing a domain model directly to the MCP boundary (always a DTO/serialized form).
- Business logic in adapters or MCP handlers.
- Generic layer directories (`domain/`, `application/`, `infrastructure/`) when screaming feature directories are the project convention.
- New constructor that bypasses validation (`__init__` without validation on a validated value object).
