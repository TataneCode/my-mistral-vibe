
# Skill : Gestion des dépendances Cargo

## Procédure systématique — 5 étapes

### 1. Justifier la dépendance
- Répondre avant d'ajouter : quel problème ne peut pas être résolu avec la std ou les crates existantes ?
- Vérifier si un crate déjà présent couvre le besoin.
- Jamais une dépendance pour quelques lignes implémentables à la main (`ponytail`) : c'est le signal que le besoin n'existe pas.

### 2. Contraintes du projet
- Lire le MSRV dans `Cargo.toml` (`rust-version`) : vérifier que le crate (et sa version) supporte ce toolchain.
- Noter l'édition du projet (2018 / 2021 / 2024).
- Si le projet a une couche domaine pure : celle-ci reste à **zéro crate externe** (éventuellement `thiserror` toléré pour les erreurs). Jamais de nouvelle dépendance utilisée par le domaine.

### 3. Déclarer avec les features minimales
- Lister explicitement les features (ex. tokio limité à `rt-multi-thread, macros, sync, time` — pas de `full`).
- Version contrainte mineure (`"0.30"`, pas `"*"` ni `^` large inutile).
- Dev-dependencies séparées (`mockall`, `tokio-test`, etc.).

### 4. Verrouiller et vérifier
```bash
cargo update -p <crate>       # ou ajout manuel + cargo build
cargo check                   # résolution + compilation MSRV
cargo clippy -- -D warnings
cargo test
```
- `Cargo.lock` est commité : l'inclure dans le commit.
- Vérifier qu'aucune feature d'un crate existant n'a été élargie au passage (`cargo tree -e features` si doute).

### 5. Documenter dans Cargo.toml
- Regrouper par rôle avec commentaires, comme l'existant (`# TUI Framework`, `# Async Runtime`, `# Error Handling`...).

## Anti-patterns interdits

- Ajouter un crate « au cas où » ou pour une seule fonction triviale implémentable en quelques lignes.
- Élargir des features (`default-features = true` implicite + features larges) sans nécessité.
- Mettre à jour des dépendances non liées à la tâche dans le même commit.
- Introduire une dépendance qui force le domaine ou relève le MSRV.
