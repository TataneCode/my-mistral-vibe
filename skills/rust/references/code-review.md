# Skill: Rust code review (pull requests)

## Systematic procedure — 6 steps

### 1. Collect context
```bash
gh pr view <n> --repo <owner/repo>
gh pr diff <n>
```
- Read the title, description and linked issue.
- Verify diff size: a PR > ~400 lines of logic is a signal of insufficient splitting (to note in comment, not blocking by default).

### 2. Verify scope
- Does the diff do exactly what the title/description announces? Any unrelated change = extraction request.
- No generated file or unnecessarily churned `Cargo.lock` (unless a justified dependency change).

### 3. Examine by layer / module (blocking rules)

Senior dev vision (philosophy `ponytail`): read the code around the diff, not just the diff; trace the real flow before judging. Also look for what could be cut: unnecessary abstraction, unrequested option, dependency added for a few lines. Each finding says what the code does, what breaks, how to fix it, and the consequence if nothing is done.
- **Domain / core business**: invariants validated in types; typed errors (`thiserror`) for any construction failure; no external dependency if the project forbids it.
- **Application / services**: async traits + mocks for tests; stateless services; dedicated DTO/mappers; no domain entity exposed externally.
- **Infrastructure / adapters**: external types confined here; mappers to domain; clean error conversion.
- **Presentation / UI**: business logic absent from UI; errors caught and cleanly displayed.
- **Cross-cutting**: error chain respected; no new `unwrap()`/`expect()` on error path; coherent wiring.

### 4. Control quality and tests
- New business logic → present and significant tests (no test that tests the mock).
- Bugfix → regression test present (see `bugfix.md`).
- If CI runs: verify its verdict; on failure, find the root cause in logs before any comment.
- `cargo clippy -- -D warnings` and `cargo fmt` must be clean (verifiable locally on the branch if needed).

### 5. Write the review
- Structure: **Verdict** (approve / request changes / comment) at top, then findings by severity:
  - 🔴 **Blocking** — violates architecture, breaks CI, bug, security
  - 🟡 **Important** — bypassed pattern, missing test, readability
  - 🟢 **Minor / nit** — style, naming (non-blocking)
- Each finding: `file:line`, problem explanation, concrete suggestion. No "it's ugly" without an alternative.
- Explicitly salute good decisions (a review is not just a list of defects).

### 6. Publish and follow up
- Publish via `gh pr review` with a structured body (temp file + `--body-file`).
- After author feedback: re-verify only corrected points, not the whole PR.

## Forbidden anti-patterns

- Superficial "LGTM" review on a diff containing business logic.
- Findings without location or suggestion.
- Asking for personal style contrary to repo conventions (they are authoritative, via `AGENTS.md`, `CONTRIBUTING.md` and the skills).
- Approving a PR that violates the dependency flow "because it's small".
