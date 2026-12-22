# Reference: Implementation checklists by layer

Detail of `feature-ddd.md` (steps 1 to 5). Loaded on demand, layer by layer. Complete normative rules live in the project's `rules/` files or equivalent — this file is only an operational memo.

## 1. Domain (`src/domain/<area>/`)

- Entity / value object in pure Rust: **zero external crate** (`thiserror` tolerated for errors).
- Value objects: private fields + `new() -> Result<Self, DomainError>` (never an infallible constructor for validated data).
- Invariants in the type, not in upper layers.
- Errors: dedicated variants with `#[thiserror::error]`.
- Unit tests in `#[cfg(test)]` within the same file.

## 2. Application (`src/application/<area>/`)

- Trait (port) if new capability: `#[async_trait]`, return `Result<T, AppError>`, `#[cfg_attr(test, mockall::automock)]`.
- Stateless service: `pub struct XxxService { repo: Arc<dyn XxxRepository> }`.
- Dedicated DTO + `domain ↔ DTO` mapper in `mapper.rs` (unit struct, associated functions). Never a domain entity exposed to the UI.
- Errors: extend `AppError`.

## 3. Infrastructure (`src/infrastructure/<area>/`)

- Adapter implementing the application trait, conversion of external types to domain entities via a dedicated mapper.
- External errors → `InfraError` → `AppError` via `From`.

## 4. Presentation (`src/presentation/<area>/`)

- Triad **presenter / view / actions**:
  - `presenter.rs` — mutable state (selection, scroll offset, loaded data)
  - `view.rs` — pure rendering functions (references → widgets)
  - `actions.rs` — thin async wrappers around services
- Extend the enumeration of screens/actions if a new screen; overlays (confirmation, error) processed before specific handlers.
- The UI catches application errors and displays them via a dedicated mechanism.

## 5. Wiring (`src/main.rs` and `src/lib.rs`)

- Manual upward wiring, without a DI framework:
  `External Client → Arc<XxxAdapter> → XxxService → XxxActions → App::new(...)`
- Expose modules in the corresponding `mod.rs` / `lib.rs`.
