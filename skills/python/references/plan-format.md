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
   (each step leaves the repo importable and tests green)

## Risks and mitigations
- <risk> → <mitigation>

## Out of scope
- <what is explicitly excluded>
```

- One step = one potential commit; feature order: business features first, then infrastructure adapters, then MCP/presentation boundary (adapt to the project's screaming architecture).
- Each step cites its verification commands (`python -c "import ..."`, `pytest <name>`, etc.).

## Final validation checklist

- The plan contains no implementation code (short illustrative snippets admitted for key APIs).
- Coherence: each mentioned file exists or is explicitly created; no step violates the inward dependency flow (MCP → features → adapters).
- Anticipated tests: each business logic step has its associated test (see `testing.md`).
