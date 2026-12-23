# my-mistral-vibe

Configuration of Vibe agentic skills for Mistral AI.

## Content

- `HARNESS.md` — reference document describing the harness architecture, skills, their roles and the invocation chain
- `skills/` — the 46 skill files (13 SKILL.md + 33 reference files)

## Structure

```
skills/
├── challenge/          # Framing before planning
├── plan/               # Design plans (Architect role)
├── implement/          # Implementation (Developer role)
├── review/             # Code review (Reviewer role)
├── self-review/        # Re-reading your own diff
├── audit/              # Code area analysis
├── confirmation-gate/  # Confirmation before writing
├── ponytail/           # Lazy senior dev philosophy
├── ux-ui/              # Interface quality (framework-agnostic)
├── angular/            # Angular V22+ entry point
│   └── references/     # architecture.md, review.md, init.md
├── rust/               # Rust entry point
│   └── references/     # 10 reference files (planning, DDD, bugfix, etc.)
├── python/             # Python entry point (screaming architecture, MCP)
│   └── references/     # 10 reference files (planning, features, pytest, etc.)
└── vanillajs/          # Vanilla JS/TS entry point (Vite, screaming architecture)
    └── references/     # 10 reference files (planning, features, Vitest, etc.)
```

## Restoration

To restore this configuration on a new Vibe account, copy the content of `skills/` into the account's `skills/` directory.
