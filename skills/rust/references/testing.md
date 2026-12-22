
# Skill : Tests Rust

Philosophie : skill `ponytail`.

## Choisir : UT ou IT

| Situation | Où |
|---|---|
| Logique pure (invariant, mapper, service mocké, presenter, vue pure) | **UT** — `#[cfg(test)]` dans le fichier |
| Comportement user-facing (écran × touche × état, CLI × entrée × sortie) | **IT** — scénario dans `tests/` |
| Bugfix de logique métier | **UT** de régression d'abord (rouge), puis correction |
| Nouveau comportement visible à l'utilisateur | **IT** + entrée dans la matrice de couverture si elle existe |

## UT — conventions par couche

### Domaine / logique pure
- Tester les invariants : construction valide, rejet des entrées invalides (`new() → Err(...)`).
- Aucun mock : le domaine est pur.

### Services / application
- `#[cfg_attr(test, mockall::automock)]` sur le trait de port/repository s'il n'y est pas déjà.
- Attentes explicites : `mock.expect_xxx().with(eq(...)).returning(|_| Ok(...))`.
- Cas : succès, erreur propagée, mappage correct.
- Async : `#[tokio::test]`.

### Infrastructure / adapters externes
- Pas de test contre un vrai service externe (démon, réseau) dans la suite standard.
- Tester les mappers (type externe → domaine) avec des fixtures construites à la main.

### Présentation / UI
- Tester les fonctions de rendu pur (références → widgets/struct), testables sans terminal.
- Tester la logique de sélection, scroll, filtrage sans mock lourd.

## IT — `tests/`

- Construire l'application réelle via un helper `build_app()` (vrais adapters, client externe lazy — **pas de démon requis** pour le rendu et les actions).
- Pilotage : appeler les méthodes publiques de l'app (actions, gestion de touches).
- Rendu : backend de test du framework UI utilisé (ex. `ratatui::backend::TestBackend`), assertions sur le buffer aplati.
- Toute fonctionnalité user-facing nouvelle → scénario ajouté à la matrice de couverture si le projet en tient une.

## Conventions communes

Paresse (`ponytail`) : toute logique risquée (branche, boucle, parser, argent, sécurité) laisse un petit test ; les changements triviaux n'en exigent pas — pas de tests de couverture sur du code sans logique.

- Un test par comportement, nom descriptif : `rejects_empty_container_id`, pas `test_1`.
- Arrange / Act / Assert, une assertion logique par test.
- Bugfix : test de reproduction d'abord (rouge), puis correction.

## Vérification

```bash
cargo test                 # tout (UT + IT)
cargo test --lib           # UT seuls
cargo test --test <suite>  # une suite IT seule
cargo test <name>          # un test ciblé
cargo llvm-cov             # couverture (objectif : au moins 70 % sur la logique métier)
```

## Anti-patterns interdits

- Mocker ce qu'on ne possède pas (types externes entiers) — mapper à la main dans des fixtures.
- Tests dépendant d'un environnement externe (démon, réseau) dans la suite standard.
- `#[ignore]` sans justification écrite.
- Modifier un test pour « faire passer » un refactor.
