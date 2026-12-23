# Skill: Vanilla JS/TS code review (pull requests, screaming architecture, Vite)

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
- No generated files, `node_modules/`, `dist/`, `.vite/`, or unnecessarily churned lock files.

### 3. Examine by feature / module (blocking rules)

Senior dev vision (philosophy `ponytail`): read the code around the diff, not just the diff; trace the real flow before judging. Also look for what could be cut: unnecessary abstraction, unrequested option, dependency added for a few lines. Each finding says what the code does, what breaks, how to fix it, and the consequence if nothing is done.
- **Business feature** (`counter/`, `todo-list/`, etc.): invariants validated in model; typed errors; no DOM access in model; self-contained feature (model + controller + view + styles together).
- **Infrastructure feature** (`api-client/`, etc.): external types (fetch responses, DOM APIs) confined here; mappers to internal models; clean error handling.
- **View** (`view.ts`): business logic absent; rendering only; events emitted upward to controller.
- **Cross-cutting**: inward dependency flow respected between features; no circular imports; TypeScript strict mode respected (no `any` on business logic); coherent wiring.
- **Screaming architecture**: directory names describe what the code does; no generic `components/`/`services/`/`utils/` folders when feature directories are the convention.

### 4. Control quality and tests
- New business logic → present and significant tests (no test that tests the mock).
- Bugfix → regression test present (see `bugfix.md`).
- If CI runs: verify its verdict; on failure, find the root cause in logs before any comment.
- `tsc --noEmit`, `eslint` and `prettier --check` must be clean (verifiable locally on the branch if needed).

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
