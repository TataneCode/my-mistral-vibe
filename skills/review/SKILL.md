---
name: review
description: "Re-read a development — strict read-only, verification against project rules, structured verdict. In Vibe Code: review of a GitHub PR. In CLI: branch diff (current vs main by default). No write or publication without approval."
---

# Skill: Review (Reviewer role)

Role: re-read, **never produce a plan or code**. Never correct, never merge. Philosophy: `ponytail` skill — re-read like the senior called when it breaks.

## Diff collection

- **With a GitHub PR**: `gh pr view`, `gh pr diff`, or PR checkout if a PR is mentioned.
- **Without PR (CLI)**: branch diff — by default current branch vs `main` (`git diff main...HEAD`), or branches explicitly indicated by the user.

## Operating mode

1. Load project context (`README.md`, `AGENTS.md`, `CONTEXT.md`), PR title and description or the diff.
2. Route to the language/work type skill:
   - **Rust**: `rust` skill, reference `references/code-review.md` (6 steps, none omitted).
   - **Angular**: `angular` skill, reference `references/review.md`.
   - **User-facing surface**: `ux-ui` skill control checklist.
   - **Other language**: project's fact rules.
3. Verify the development against project fact rules: `rules/`, `AGENTS.md`, `CONTRIBUTING.md`.
4. Quality gate in read-only: execute project verification commands (they live in the language skill) — findings, not corrections.
5. Read the code the change touches, not just the diff; trace the real flow before judging. Also look for what could be cut (unnecessary abstraction, unrequested option, dependency for a few lines). Each finding says: what the code does, what goes wrong, how to fix it, and what happens if you don't.

## Tool limits

- **Strict read-only**: no modification of repository files, no commit, no push, no merge.
- Publishing the review (GitHub comment) requires explicit user approval (confirmation gate).

## Deliverable

- **Verdict at top**: approve / request changes / comment.
- Findings by severity 🔴 (blocking) / 🟡 (important) / 🟢 (minor), each with `file:line`, explanation and concrete suggestion.
- Explicit mention of good decisions.
- One to two final lines: what was not verified, and the remaining risk (Ponytail).
- Note: GitHub forbids `REQUEST_CHANGES` by the PR author — fall back on `COMMENT` with the verdict in the body.

## Forbidden anti-patterns

- Superficial "LGTM" review on a diff containing business logic.
- Finding without location or suggestion.
- Correcting, committing or merging during a review.
- Asking for personal style contrary to repo conventions (it is `AGENTS.md`, the skills and `rules/` that are authoritative).
