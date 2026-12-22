---
name: self-review
description: "Re-read your own diff before asking for an external review — project checklist, inter-layer import verification, local quality gate. Use systematically after implement and before review or a request for review from a human. The noise filter that saves the most context."
---

# Skill: Self-review (re-read your own work)

## Objective

Filter noise before an external review: most findings from a review are detectable alone in 2 minutes. A systematic self-review reduces the context consumed by `review` and the number of back-and-forths. Philosophy: `ponytail` skill.

## Procedure

1. **List the diff**: `git status` + `git diff` (unstaged) or `git diff main...HEAD` (complete branch). Read each modified file **in full**.
2. **Verify scope**: does the diff do exactly what the task asked? Any unrelated change is removed or reported — never "along the way".
3. **Project checklist** (project blocking rules — `rules/`, `AGENTS.md`, `CONTRIBUTING.md`):
   - Dependency flow: no import of an inner layer from an outer layer (`grep -rn "use crate::"` or equivalent on modified files).
   - Domain/business: invariants in types, no I/O, no external dependency if forbidden.
   - Services: stateless, dedicated DTOs, typed errors.
   - Infrastructure: external types confined, clean error conversion.
   - Presentation: business logic absent from UI, errors caught and displayed.
   - Cross-cutting: no `unwrap()`/`expect()` added outside tests on an error path; no `#[allow]` added to bypass a lint (rename/refactor instead).
   - Ponytail (`ponytail`): existing repo code is reused before writing new; any addition not required by the task is removed; moved code keeps its errors and validation.
4. **Verify tests**: new logic = co-located test; new user-facing behavior = IT scenario; bugfix = regression test that failed before the fix. Risky logic without test = finding.
5. **Pass the local language quality gate** (detail in the language skill; Rust: `rust` skill, `references/quality-gate.md` — `cargo fmt`, `cargo clippy -- -D warnings`, `cargo test`). Anything red → fix before continuing. **Never declare "it works" without executed proof.**
6. **Write the report**: what was verified, what was skipped or not verified, any risk to know, and open points (e.g. IT test to add, point to discuss in review).

## When to stop

- The gate is green and the checklist is checked → the diff is ready for `review` or a human review.
- A checklist point reveals a structural doubt → fix, or note it explicitly for the review (do not hide it).

## Forbidden anti-patterns

- Self-review "from memory" without re-reading the diff.
- Green tests but lint not passed (the gate is a whole).
- Fixing a review finding in a "quick commit" without re-passing the complete self-review.
- Asking for an external review for a diff that has not passed the local gate.
