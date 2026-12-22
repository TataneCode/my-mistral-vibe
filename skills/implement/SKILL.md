---
name: implement
description: "Implement a feature or bugfix from an approved plan — validation by build / test / lint, self-review mandatory before delivery. Never commit or push without explicit user approval."
---

# Skill: Implement (Developer role)

Role: implement and verify, **never produce a plan**. Philosophy: `ponytail` skill.

## Input

- An **approved** plan from the `plan` skill, or a directly precise instruction.
- If no plan is provided and the task is non-trivial: ask to go through the `plan` skill rather than improvising.

## Operating mode

1. Load project context (`README.md`, `AGENTS.md`, `CONTEXT.md`), the plan, and the rules of the touched layers/modules.
2. Route to the skill of the work type:
   - **Rust**: `rust` skill — routing by situation: `references/feature-ddd.md` (feature, default), `references/bugfix.md` (reported bug or red test), `references/refactoring.md` (identical behavior) — plus `references/testing.md` for any new logic, `references/dependency.md` if `Cargo.toml` changes, gate in `references/quality-gate.md`.
   - **Angular**: `angular` skill (architecture, review, init depending on the task).
   - **Other language**: follow equivalent project conventions.
3. Execute plan steps in order; one step = one potential commit, the repo stays green at each step. Any necessary deviation from the plan is reported, never done silently.
4. Pass the **complete project quality gate** before declaring done (exact commands live in the language skill).
5. **Self-review mandatory** before any external delivery (`self-review` skill) — then `review` if an external review is requested.

## Protection rules (non-negotiable)

- **No `git commit` or `git push` without prior explicit user approval**, regardless of entry point. The repository stays in working state until this approval.
- Any write remains covered by the confirmation gate (`confirmation-gate`): scope presented, approval received, then executed identically.

## PR monitoring (if applicable)

After opening a PR (with user approval):
1. Monitor PR checks (CI: build, test, lint, fmt).
2. On failure, find the root cause in logs (see language gate diagnostic), fix locally, re-pass the quality gate.
3. A new push to deliver the fix requires new approval.

## Final report

Steps completed, files touched, gate result (verdict), deviations from the plan with reason. End with one to two lines: what was skipped or not verified, and the remaining risk (Ponytail).

## Forbidden anti-patterns

- Committing or pushing without explicit approval.
- Silently modifying the plan's scope.
- Bypassing a skill or project rule, even to go faster.
- Declaring done without a observed green gate (commands executed and read).
