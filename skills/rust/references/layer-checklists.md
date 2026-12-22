# Référence — Checklists d'implémentation par couche

Détail de `feature-ddd.md` (étapes 1 à 5). Chargé à la demande, couche par couche. Les règles normatives complètes vivent dans les fichiers `rules/` ou équivalent du projet — ce fichier n'est qu'un aide-mémoire opérationnel.

## 1. Domaine (`src/domain/<area>/`)

- Entité / value object en Rust pur : **zéro crate externe** (thiserror toléré pour les erreurs).
- Value objects : champs privés + `new() -> Result<Self, DomainError>` (jamais de constructeur infallible pour une donnée validée).
- Invariants dans le type, pas dans les couches supérieures.
- Erreurs : variantes dédiées avec `#[thiserror::error]`.
- Tests unitaires dans `#[cfg(test)]` au sein même du fichier.

## 2. Application (`src/application/<area>/`)

- Trait (port) si nouvelle capacité : `#[async_trait]`, retour `Result<T, AppError>`, `#[cfg_attr(test, mockall::automock)]`.
- Service stateless : `pub struct XxxService { repo: Arc<dyn XxxRepository> }`.
- DTO dédié + mapper `domaine ↔ DTO` dans `mapper.rs` (unit struct, fonctions associées). Jamais d'entité domaine exposée à l'UI.
- Erreurs : étendre `AppError`.

## 3. Infrastructure (`src/infrastructure/<area>/`)

- Adapter implémentant le trait application, conversion des types externes en entités domaine via un mapper dédié.
- Erreurs externes → `InfraError` → `AppError` via `From`.

## 4. Présentation (`src/presentation/<area>/`)

- Triade **presenter / view / actions** :
  - `presenter.rs` — état mutable (sélection, offset de scroll, données chargées)
  - `view.rs` — fonctions de rendu pures (références → widgets)
  - `actions.rs` — wrappers async minces autour des services
- Étendre l'énumération des écrans/actions si nouvel écran ; overlays (confirmation, erreur) traités avant les handlers spécifiques.
- L'UI catch les erreurs applicatives et les affiche via un mécanisme dédié.

## 5. Wiring (`src/main.rs` et `src/lib.rs`)

- Câblage manuel ascendant, sans framework DI :
  `Client externe → Arc<XxxAdapter> → XxxService → XxxActions → App::new(...)`
- Exposer les modules dans les `mod.rs` / `lib.rs` correspondants.