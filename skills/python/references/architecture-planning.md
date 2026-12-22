# Skill: Python design and planning

Philosophy: `ponytail` skill.

## Project context

First read the project's `README.md`, `AGENTS.md` or `CONTEXT.md` to understand its architecture (layers, dependency flows, stack). Adapt the procedure to that architecture.

## Procedure — 6 steps

### 1. Frame the request
Reformulate as "<verb> <scope> for <benefit>"; list non-negotiable constraints (architecture, Python version, no new dependency without justification, type checking with mypy).

### 2. Audit existing code
Locate the concerned modules; identify impacted symbols (`grep -rn`) in the concerned layers; verify precedents — a problem already solved elsewhere is a pattern to reuse, not to reinvent.

### 3. Propose options (2-3 max)
Short description, per-layer impacts, estimated cost, risks. Recommend one option with justification — never hollow options.

### 4. Decide architecture points
- Placement: code goes in the most inner layer/module that concerns it.
- New entity → dataclass or Pydantic model + dedicated typed errors.
- New data source → abstract base class (port) on the application side, implementation on the infrastructure side.
- New MCP tool/resource → dedicated handler in the `mcp/` layer, thin wrapper around application use cases.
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
- New code where the need does not exist or where the codebase, stdlib or an installed dependency already answers (`ponytail` ladder).
