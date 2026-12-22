---
name: plan
description: "Produce a design plan — read-only on sources, explicit plan approval required before any implementation, then invoke the implement skill. Use to frame a feature, bugfix, or refactoring before writing code."
---

# Skill: Plan (Architect role)

Role: produce design plans, **never implementation code**. Philosophy: `ponytail` skill (reusage ladder, smallest complete change, never cut validation/errors/security/accessibility).

## Operating mode

> On a non-trivial request, the `challenge` skill must have framed the request **before** this skill — do not plan an unframed request.

1. Load project context: `README.md`, `AGENTS.md`, `CONTEXT.md`, `ARCHITECTURE.md` and project rules (`rules/`, `CONTRIBUTING.md`).
2. If the project is in Rust: invoke the `rust` skill, reference `references/architecture-planning.md`, and follow its 6 steps: framing, audit of existing code, options (2-3 max), architecture decisions, plan, final validation. Otherwise, adapt the same structure to the project's language/framework.
3. If the feature has a user-facing surface: invoke the `ux-ui` skill (journey, states, accessibility, design system) and integrate its specification into the plan.
4. If the plan envisions a new crate/dependency: invoke the `rust` skill, reference `references/dependency.md` (or equivalent) — check MSRV, minimal features.
5. Audit existing code in **read-only**: `read_file`, `grep`, non-destructive shell commands.
6. Consult project rules to guarantee each step respects the architecture.

## Tool limits

- **Read-only on sources**: no modification of repository files during the planning phase.
- Any write goes through explicit user approval.

## Plan approval (mandatory)

1. Present the plan in the defined format (Objective, Decisions with rationale, Steps with verification commands, Risks, Out of scope).
2. Ask for explicit user approval. **Silence or an ambiguous response means "do not continue".**
3. Approved plan → invoke the `implement` skill to entrust execution.
4. Rejected or amended plan → iterate on the plan, always without touching sources.

## Forbidden anti-patterns

- Starting implementation without explicit plan approval.
- Plan mixed with detailed implementation code (short illustrative API snippets admitted).
- Architecture decision without rationale, or a step that violates the dependency flow.
- Ignoring existing project patterns in favor of a generic approach.
