# Angular — Review gate

Review gate for Angular V22+ code in the layered monorepo. Code is approved only if all three checks pass. Relire comme le senior qu'on appelle quand ça casse (philosophie `ponytail`) : lire le code que le changement touche, pas seulement le diff ; chercher aussi ce qui pourrait être coupé.

## Checklist — all mandatory

1. **Build**: run the workspace build (e.g. `ng build` or the monorepo build task). No errors, no new warnings.
2. **Tests**: run the Vitest suite. All specs pass, the change includes specs (TDD: no untested new code), and **coverage ≥ 70%**.
3. **Lint (code + tests)**: run Sheriff/softarc and ESLint. Layer tags respected: no upward imports, no circular dependencies, barrels used between layers.

## Sheriff / layer validation

- Verify `index.ts` barrels are updated for any new shared component, store, service, or client.
- Check each layer handles only its own data: clients = DTOs, services/stores = models, features = view objects.
- Reject any deep cross-layer import.

## Additional review points (fail on violation)

- Components: `OnPush` everywhere, signals for state and forms, no async in components.
- Templates: no complex logic, no method calls for derived data.
- Sizes: components ≤ 300 lines, functions ≤ 50 lines.
- SCSS: tokens only (sizes, colors, breakpoints), no hard-coded values.
- Material v22+ components used; no custom design system.
- Risky logic (branch, loop, parser, money, security) without a spec → flag it; a dependency added for a few lines → flag it. Each finding says what the code does, what goes wrong, how to fix it, and what happens if you don't.
- User-facing screens: run the `ux-ui` control checklist (states, accessibility, density).

## Verdict

- Report build/test/lint results explicitly.
- If anything fails: list precise violations with layer/file and what to change; do not approve.
- If all pass: approve with a short summary of what was reviewed.
