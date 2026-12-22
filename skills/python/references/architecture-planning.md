# Skill: Python design and planning (screaming architecture)

Philosophy: `ponytail` skill.

## Project context

First read the project's `README.md`, `AGENTS.md` or `CONTEXT.md` to understand its architecture (features, dependency flows, stack). Adapt the procedure to that architecture.

## Procedure — 6 steps

### 1. Frame the request
Reformulate as "<verb> <scope> for <benefit>"; list non-negotiable constraints (architecture, Python version, no new dependency without justification, type checking with mypy).

### 2. Audit existing code
Locate the concerned feature directories; identify impacted symbols (`grep -rn`) in those features; verify precedents — a problem already solved elsewhere is a pattern to reuse, not to reinvent.

### 3. Propose options (2-3 max)
Short description, per-feature impacts, estimated cost, risks. Recommend one option with justification — never hollow options.

### 4. Decide architecture points (screaming architecture)
- Placement: code goes in the feature directory that owns the use case. Directory names describe what the code does, not what layer it belongs to.
- New entity → in the owning feature's `models.py` (dataclass or Pydantic model) + dedicated typed errors in `errors.py`.
- New data source → abstract base class (port) in the feature's `repository.py`, implementation in the infrastructure feature directory (e.g. `sqlite_fts/`).
- New MCP tool/resource → in the `mcp_server/` feature directory, thin wrapper around feature services.
- Each decision noted with its rationale.

### 5. Produce the implementation plan
Format, step order and verification commands: see `plan-format.md`.

### 6. Final plan validation
Checklist (no code, coherence, anticipated tests): see `plan-format.md`.

## Forbidden anti-patterns

- Plan mixed with detailed implementation (the plan describes the what/why, not the line-by-line how).
- Architecture decision without rationale.
- Step too broad ("refactor the whole API") or that leaves the repo broken along the way.
- Ignoring existing project patterns in favor of a generic approach.
- Generic layer directories (`domain/`, `application/`, `infrastructure/`) when screaming feature directories are the project convention.
- New code where the need does not exist or where the codebase, stdlib or an installed dependency already answers (`ponytail` ladder).
