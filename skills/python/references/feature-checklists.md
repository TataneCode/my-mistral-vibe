# Reference: Feature checklists

Detail of `feature-implementation.md` (steps 1 to 4). Loaded on demand, feature by feature. Complete normative rules live in the project's `rules/` files or equivalent — this file is only an operational memo.

## 1. Business feature (`src/<feature>/`)

Each business feature directory is self-contained and pure:

- `models.py` — entities and value objects in pure Python: **zero external dependency** (dataclasses, typing, abc only). Frozen dataclasses or Pydantic models with validation in `__post_init__` or field validators.
- `service.py` — stateless use-case service: `class XxxService:` with dependencies (repository ports) injected via `__init__`.
- `repository.py` — abstract base class (port) if new capability: `abc.ABC` with `@abstractmethod`, return type hints.
- `errors.py` — custom exception classes inheriting from a base feature error.
- `__init__.py` — exposes the public API of the feature.
- Invariants in the models, not in callers. Unit tests in `tests/unit/` or co-located `test_*.py`.

## 2. Infrastructure feature (`src/<adapter>/`)

- Adapter implementing the business feature's repository port, conversion of external types to domain models via a dedicated `mappers.py`.
- `schema.py` — database schema / table creation if applicable.
- External errors → infrastructure-level exception → business feature error via `raise ... from ...`.
- SQLite, HTTP clients, MCP SDK types confined here.

## 3. MCP / Presentation feature (`src/mcp_server/` or equivalent)

- Thin handlers: MCP tool/resource definition → feature service call → serialized response.
- No business logic in MCP handlers; errors caught and translated to MCP error responses.
- DTOs serialized with `dataclasses.asdict()` or Pydantic `.model_dump()`.
- `tools.py` — MCP tool definitions; `resources.py` — MCP resources; `server.py` — server setup.

## 4. Wiring (`src/main.py`, `src/server.py`)

- Manual wiring, without a DI framework:
  `External Client → XxxAdapter() → XxxService(repo=adapter) → MCP handler → server`
- Expose modules in the corresponding `__init__.py`.
