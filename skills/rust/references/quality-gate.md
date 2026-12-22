# Quality gate Rust

## Commandes de vérification (dans cet ordre)

```bash
cargo fmt                  # formate — aucun diff ne doit rester
cargo clippy -- -D warnings  # lint strict : la CI traite les warnings en erreurs
cargo test                 # tous les tests
cargo check                # compilation rapide (vérifier le MSRV du projet)
cargo build --release      # seulement si la livraison concerne le binaire
```

Toute livraison doit passer `fmt` + `clippy -D warnings` + `test` sans erreur.

## Règles de style générales

- Lire le `Cargo.toml` pour connaître l'édition et le MSRV (`rust-version`). Respecter le toolchain déclaré — pas de feature nightly ni de crates exigeant un toolchain plus récent.
- **Gestion d'erreurs** : préférer `thiserror` pour les erreurs typées des couches métier. `anyhow` réservé au bord de `main.rs` ou aux cas vraiment transverses. Jamais de `String` dans les erreurs attendues.
- **Async** : tout l'I/O via `tokio` (ou l'executor du projet) ; traits async avec `#[async_trait]` (ou `async fn` en trait si édition 2024/MSRV suffisant) ; features tokio minimales — ne pas activer `full` par défaut.
- **Sécurité mémoire** : éviter les `clone()` superflus, préférer les références ; `Arc` uniquement au point d'injection DI.
- **Noms** : suivre les conventions Rust (snake_case fonctions, PascalCase types) ; renommer plutôt que d'ajouter `#[allow(clippy::...)]`.
- **Dépendances** : minimum nécessaire, features les plus étroites possibles.
- **Ponytail** : le diff le plus court qui marche, une fois connu tout ce qu'il doit toucher ; commenter uniquement le why que le code ne montre pas, en une ligne. Ne jamais couper validation, gestion d'erreurs, sécurité ou accessibilité pour faire passer le gate.

## Échec de CI — diagnostic

1. Lire le premier message d'erreur du haut (`cargo clippy` ou `cargo test`), pas les erreurs en cascade.
2. Reproduire localement avec la commande exacte de la CI.
3. Corriger la cause démontrée, pas un symptôme deviné.
4. Re-vérifier la chaîne complète avant de pousser.

## Anti-patterns interdits

- Livrer avec des warnings clippy (le projet les traite comme des erreurs).
- Ajouter `#[allow(clippy::...)]` pour faire taire un lint sans comprendre le problème.
- Modifier un test pour « faire passer » un refactor (un refactor ne change pas les tests).
- Mélanger `cargo fmt` non passé et livraison dans la même PR.
