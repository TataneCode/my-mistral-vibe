# Angular — Architecture et planning de fonctionnalité

## Layering (strict, one direction)

`clients > services > stores > features` — dependencies flow only downward; **never circular dependencies**.

- **clients**: API/http wrappers. Own and expose **DTOs** only. No business logic.
- **services**: business logic. Convert DTOs → **models** (domain types). No component concerns.
- **stores**: signal-based state. Own **models**. Expose selectors via `computed`/signals; update via explicit command methods.
- **features**: UI. Own view **objects** (view models) mapped from models. Never import clients or raw DTOs.

Each layer manipulates only its own data kind: clients = DTOs, services/stores = models, features = objects.

## Core rules

- **Signals everywhere** for reactivity: `signal`, `computed`, `linkedSignal`, `effect`. Avoid RxJS-subject state; bridge legacy RxJS with `toSignal` at the edge.
- **SOLID while planning**: single responsibility per file/class; depend on abstractions (interfaces at service boundaries); keep stores open for extension via composed signals.
- **Atomic components**: one responsibility per component, small and dumb. Reusable components go in `features/shared`. Use standalone components with `input()`/`output()` signals.
- **Design system**: Angular Material (v22+). Never build a custom design system; wrap/customize Material via shared components and theme overrides.
- **SCSS**: shared design tokens for sizes, colors, breakpoints in a global `_tokens.scss`; components consume tokens, no magic numbers or hard-coded colors.

## Enforcement & testing

- Enforce layer boundaries with **Sheriff (softarc)**: tag layers (`clients`, `services`, `stores`, `features`) and forbid upward imports; CI fails on violations.
- **Vitest v5+**, test each layer in isolation:
  - clients: mock HTTP, assert DTO mapping
  - services: mock clients, assert DTO→model mapping and logic
  - stores: assert signal state transitions via commands/selectors
  - components: render with mocked store inputs, assert view objects and outputs

## Planning checklist for a new feature

0. **Ponytail senior-dev pass**: does the feature need to exist in full? Check first what the platform and Material v22+ already provide (e.g. native date picker), then existing components in `features/shared` — reuse before creating. Plan the smallest version that does the core job; name skipped options in one line. Never cut validation, error handling, security, or accessibility. Invoke `ux-ui` for the interface specification.
1. Identify DTOs (client), models (service/store), and view objects (feature).
2. Define the client API call(s) and DTO types.
3. Design the service method(s) and mapping to models.
4. Design the store: signals, computed selectors, command methods.
5. Plan atomic component tree; extract reusable parts into `features/shared`.
6. Map Material components and tokens needed; check breakpoints.
7. Plan Vitest specs per layer in isolation.
8. Verify Sheriff tags and no upward/circular imports.
