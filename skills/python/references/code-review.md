# Skill: Python code review (pull requests, screaming architecture)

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
- No generated files, `.pyc`, `__pycache__/`, `.venv/`, or unnecessarily churned lock files.

### 3. Examine by feature / module (blocking rules)

Senior dev vision (philosophy `ponytail`): read the code around the diff, not just the diff; trace the real flow before judging. Also look for what could be cut: unnecessary abstraction, unrequested option, dependency added for a few lines. Each finding says what the code does, what breaks, how to fix it, and the consequence if nothing is done.
- **Business feature** (`memories/`, `search/`, etc.): invariants validated in models; typed errors; zero external dependency in models; self-contained feature (models + service + port + errors together).
- **Infrastructure feature** (`sqlite_fts/`, etc.): external types (SQLAlchemy, MCP SDK, HTTP) confined here; mappers to domain models; clean error conversion with `raise ... from ...`.
- **MCP / Presentation feature** (`mcp_server/`): business logic absent from handlers; errors caught and translated to MCP error responses; DTOs serialized properly.
- **Cross-cutting**: inward dependency flow respected (MCP → features → adapters); no bare `except:`; coherent wiring; type hints present.
- **Screaming architecture**: directory names describe what the code does; no generic `domain/`/`application/`/`infrastructure/` folders when feature directories are the convention.

### 4. Control quality and tests
- New business logic → present and significant tests (no test that tests the mock).
- Bugfix → regression test present (see `bugfix.md`).
- If CI runs: verify its verdict; on failure, find the root cause in logs before any comment.
- `mypy` and `ruff` must be clean (verifiable locally on the branch if needed).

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
- Approving a PR that violates the inward dependency flow "because it's small".
