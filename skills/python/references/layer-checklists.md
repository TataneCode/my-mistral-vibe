# Reference: Implementation checklists by layer

Detail of `feature-ddd.md` (steps 1 to 5). Loaded on demand, layer by layer. Complete normative rules live in the project's `rules/` files or equivalent — this file is only an operational memo.

## 1. Domain (`src/domain/<area>/`)

- Entity / value object in pure Python: **zero external dependency** (dataclasses, typing, abc only).
- Value objects: frozen dataclasses or Pydantic models with validation in `__post_init__` or field validators.
- Invariants in the type, not in upper layers.
- Errors: custom exception classes inheriting from a base `DomainError`.
- Unit tests in `tests/unit/domain/` or co-located `test_*.py`.

## 2. Application (`src/application/<area>/`)

- Abstract base class (port) if new capability: `abc.ABC` with `@abstractmethod`, return type hints, injectable via constructor.
- Stateless service: `class XxxService:` with dependencies injected via `__init__`.
- Dedicated DTO + mapper `domain ↔ DTO` in `mapper.py` (module-level functions). Never a domain entity exposed to the MCP boundary.
- Errors: extend application-level exception hierarchy.

## 3. Infrastructure (`src/infrastructure/<area>/`)

- Adapter implementing the application port, conversion of external types to domain entities via a dedicated mapper.
- External errors → infrastructure-level exception → application-level exception via `raise ... from ...`.
- SQLite, HTTP clients, MCP SDK types confined here.

## 4. MCP / Presentation (`src/mcp/<area>/` or `src/presentation/<area>/`)

- Thin handlers: MCP tool/resource definition → application service call → serialized response.
- No business logic in MCP handlers; errors caught and translated to MCP error responses.
- DTOs serialized with `dataclasses.asdict()` or Pydantic `.model_dump()`.

## 5. Wiring (`src/main.py`, `src/server.py`)

- Manual wiring, without a DI framework:
  `External Client → XxxAdapter() → XxxService(repo=adapter) → MCP handler → server`
- Expose modules in the corresponding `__init__.py`.
