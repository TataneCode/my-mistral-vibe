# Angular — Init du workspace

Bootstrap or update the tooling of the Angular V22+ layered monorepo so the architecture and review rules can be enforced. Never install a dependency for something the platform, the Angular shell, or an already-present package provides (ponytail).

## Steps

1. **Dependencies (package.json)**: key requirements:
   - Angular CLI / Angular Material **v22+**, `@angular/build`
   - **sheriff** (softarc) for dependency rules
   - **vitest v5+**, `jsdom`, plus Angular test integration (use `ng test` swapped for Vitest runner)
   - ESLint flat config + `@angular-eslint` + `eslint-plugin-sheriff`
2. **Layer tags (Sheriff)**: adapt paths to the repo. Layers: `clients > services > stores > features`, plus `shared` under features. Enforce one-way dependencies, no cycles; deep imports across layers forbidden.
3. **ESLint**: wire sheriff rules and Angular conventions (OnPush, signals, barrel imports).
4. **Vitest**: coverage thresholds at **70%** (`branches`, `functions`, `lines`, `statements`), jsdom environment, per-layer isolation-friendly config.
5. **SCSS tokens**: create `styles/_tokens.scss` with size, color, and breakpoint variables; reference it in `angular.json` styles and expose to Material theme overrides.
6. **Build config**: `angular.json` with strict TS templates, budget defaults; confirm `ng build` passes after init.
7. **Validate**: run build + vitest + sheriff lint; all green before declaring the init done.

## Rules

- Never downgrade Angular/Material below v22, Vitest below v5.
- Keep the 4 top-level layers as tagged folders; new shared code must land in the right layer and its barrel.
- If the repo already has config, merge rather than overwrite; preserve existing customizations and report differences.
