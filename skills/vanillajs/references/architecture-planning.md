# Skill: Vanilla JS/TS design and planning (screaming architecture, Vite)

Philosophy: `ponytail` skill.

## Project context

First read the project's `README.md`, `AGENTS.md` or `CONTEXT.md` to understand its architecture (features, dependency flows, stack). Adapt the procedure to that architecture.

## Procedure — 6 steps

### 1. Frame the request
Reformulate as "<verb> <scope> for <benefit>"; list non-negotiable constraints (architecture, TypeScript strict mode, no new dependency without justification, Vite build).

### 2. Audit existing code
Locate the concerned feature directories; identify impacted symbols (`grep -rn`) in those features; verify precedents — a problem already solved elsewhere is a pattern to reuse, not to reinvent.

### 3. Propose options (2-3 max)
Short description, per-feature impacts, estimated cost, risks. Recommend one option with justification — never hollow options.

### 4. Decide architecture points (screaming architecture)
- Placement: code goes in the feature directory that owns the use case. Directory names describe what the code does, not what layer it belongs to.
- New entity → in the owning feature's `model.ts` (typed interface/class) + dedicated typed errors.
- New data source → typed interface in the feature, implementation in a dedicated feature directory (e.g. `api-client/`).
- New UI component → in the owning feature's `view.ts`, thin wrapper around feature controller logic.
- Each decision noted with its rationale.

### 5. Produce the implementation plan
Format, step order and verification commands: see `plan-format.md`.

### 6. Final plan validation
Checklist (no code, coherence, anticipated tests): see `plan-format.md`.

## Forbidden anti-patterns

- Plan mixed with detailed implementation (the plan describes the what/why, not the line-by-line how).
- Architecture decision without rationale.
- Step too broad ("refactor the whole app") or that leaves the repo broken along the way.
- Ignoring existing project patterns in favor of a generic approach.
- Generic layer directories (`components/`, `services/`, `utils/`) when screaming feature directories are the project convention.
- New code where the need does not exist or where the codebase, platform or an installed dependency already answers (`ponytail` ladder).
