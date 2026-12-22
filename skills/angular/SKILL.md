---
name: angular
description: "Load this skill for any Angular (V22+) work in a layered monorepo: planning or scaffolding features, reviewing code, or initializing/updating workspace config. Layers clients > services > stores > features, signals, SOLID, Sheriff/softarc, Angular Material, SCSS tokens, Vitest. Detailed references: references/architecture.md, references/review.md, references/init.md."
---

# Skill: Angular (V22+, layered monorepo)

Single entry point for any Angular work. Philosophy: `ponytail` skill — first verify what Material v22+ and the platform provide, then the repo's existing code, before creating.

## Routing

- **Plan/scaffold a feature** → `references/architecture.md` (layers, data types, planning checklist).
- **Review code** → `references/review.md` (build/test/lint gate, all mandatory).
- **Initialize/update workspace config** → `references/init.md` (package.json, Sheriff, ESLint, Vitest, SCSS tokens).
- **User-facing surface** → invoke the `ux-ui` skill in addition to the relevant reference.

## Shared rules (all three references obey them)

- Layering `clients > services > stores > features`, one direction only, no cycles. Each layer manipulates only its own data type: clients = DTOs, services/stores = models, features = view objects.
- Signals everywhere (`signal`, `computed`, `linkedSignal`, `effect`); bridge legacy RxJS via `toSignal` at the edge.
- Angular Material v22+ only; never a custom design system (wrap/customize Material).
- SCSS: shared tokens only (`_tokens.scss`), no magic values or hard-coded colors.
- Thresholds: coverage ≥ 70%, components ≤ 300 lines, functions ≤ 50 lines, OnPush everywhere.
- Init merges with existing config, never overwrites it; preserve customizations and report differences.
- Never below Angular/Material v22 or Vitest v5.
