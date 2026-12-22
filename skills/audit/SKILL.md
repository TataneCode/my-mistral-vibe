---
name: audit
description: "Analyze a code area — compliance with project rules, technical debt, architecture violations, quality. Produces a structured report. Use to audit an area, prepare a refactor, or evaluate the state of part of the code. Strict read-only."
---

# Skill: Code audit (critical eye on produced code)

Role: analyze produced code, **never correct it**. Philosophy: `ponytail` skill.

## Input

- An area to audit: a folder, a layer, a theme (error handling, tests, UI architecture), or "the whole project".
- Failing a specified area: audit the most recently modified area (`git log --name-only -20`).

## Procedure

0. **Map first**: entry points, data flows, expected load — understand the system before judging. Then rank findings by priority: say what to fix first, not just list.
1. **Frame**: read project context (`README.md`, `AGENTS.md`, `CONTEXT.md`) and rules (`rules/`, `CONTRIBUTING.md`). The audit is judged against these fact rules — never against personal preferences.
2. **Delimit**: list files in scope (do not read the whole project; follow the context map).
3. **Examine by layer/module** (blocking rules in priority):
   - **Dependency flow**: no import of an inner layer from an outer layer (`grep` imports on scope).
   - **Domain/business**: invariants in types, no I/O, no external dependency if forbidden.
   - **Application/services**: stateless, dedicated DTOs, typed errors, no domain entity exposed.
   - **Infrastructure**: external types confined, clean error conversion, dedicated mappers.
   - **Presentation/UI**: business logic absent, errors caught and displayed, pure testable components.
   - **Cross-cutting**: no `unwrap()`/`expect()` outside tests on error path; no accumulated `#[allow]`; tests present for business logic.
4. **Evaluate debt**: duplicated code, abnormally large files, accumulated `#[allow]`, TODOs, missing tests on recent logic — and the inverse: over-engineering, unrequested options and abstractions, dead code to delete (deletion beats addition).
5. **Verify in read-only** (if useful): project verification commands (e.g. `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` for Rust) — findings, not corrections.

## Report format

```markdown
# Audit: <area>

## Summary
<3-5 lines: global state, architecture compliance, main debt>

## Findings
| # | Severity | Location | Finding | Suggestion |
|---|---|---|---|---|
| 1 | 🔴/🟡/🟢 | `file:line` | <what> | <what to do, without code> |

- 🔴 blocking (violates rules, bug, test hole on business logic)
- 🟡 important (debt, bypassed pattern, readability)
- 🟢 minor (style, naming)

## Good practices observed
<what is well done — an audit is not just a list of defects>

## Leads (out of delivery)
<refactors or improvements envisageable, to plan via plan if retained>
```

## Limits

- **Strict read-only**: no file modified, no commit, no "along the way" correction.
- A finding without `file:line` and without a concrete suggestion is not a finding.
- Do not suggest style contrary to repo conventions (the rules are authoritative).
- The report is a text deliverable; its publication (issue, PR comment) goes through the confirmation gate.

## Forbidden anti-patterns

- "At first glance" audit without reading scope files.
- Confusing debt and violation: a debt is planned, a violation is reported 🔴.
- Proposing code in the report (descriptive suggestions only).
- Auditing the whole project when an area suffices — the scope is delimited.
