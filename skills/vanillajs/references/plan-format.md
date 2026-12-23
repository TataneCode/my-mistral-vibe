# Reference: Plan format and validation checklist

Detail of the deliverable and final validation of `architecture-planning.md` (steps 5 and 6). Loaded on demand.

## Deliverable format

```markdown
# Plan: <title>

## Objective
<one sentence>

## Architecture decisions
- D1: <decision> — <reason>
- D2: ...

## Steps
1. <atomic step> — files: <paths> — verification: <command>
2. ...
   (each step leaves the repo buildable and tests green)

## Risks and mitigations
- <risk> → <mitigation>

## Out of scope
- <what is explicitly excluded>
```

- One step = one potential commit; feature order: business features first, then shared/infrastructure features, then entry point (adapt to the project's screaming architecture).
- Each step cites its verification commands (`npm run typecheck`, `vitest run <name>`, etc.).

## Final validation checklist

- The plan contains no implementation code (short illustrative snippets admitted for key APIs).
- Coherence: each mentioned file exists or is explicitly created; no step violates the inward dependency flow between features.
- Anticipated tests: each business logic step has its associated test (see `testing.md`).
