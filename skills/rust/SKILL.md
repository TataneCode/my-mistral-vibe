---
name: rust
description: "Point d'entrée unique pour tout travail Rust — architecture en couches DDD (UI → application → domaine ← infrastructure), implémentation de fonctionnalité, bugfix, refactoring, tests, dépendances Cargo, revue de PR, quality gate. Utiliser pour toute tâche Rust, quelque soit le rôle : le routing ci-dessous charge la référence adaptée. Détail : references/architecture-planning.md, feature-ddd.md, bugfix.md, refactoring.md, testing.md, dependency.md, code-review.md, quality-gate.md."
---

# Skill : Rust (point d'entrée, routing par situation)

Philosophie : skill `ponytail`.

## Routing

- **Planifier / concevoir une fonctionnalité** → `references/architecture-planning.md` (6 étapes ; livrable : `plan-format.md`).
- **Implémenter une fonctionnalité** → `references/feature-ddd.md` (ordre des couches ; checklists détaillées : `layer-checklists.md`).
- **Corriger un bug / test rouge** → `references/bugfix.md` (reproduire, localiser la couche fautive, test de régression d'abord).
- **Refactoriser sans changer le comportement** → `references/refactoring.md` (baseline, pas atomiques, APIs publiques).
- **Écrire des tests** → `references/testing.md` (UT vs IT, conventions par couche).
- **Ajouter / mettre à jour une dépendance Cargo** → `references/dependency.md` (justification, MSRV, features minimales).
- **Relire une PR** → `references/code-review.md` (6 étapes, examen par couche, verdict).
- **Quality gate / échec de CI** → `references/quality-gate.md` (commandes, style, diagnostic).

## Règles partagées (toutes les références y obéissent)

- Architecture en couches, flux de dépendances strictement inward : `UI (présentation) → application → domaine ← infrastructure`. Le code va dans la couche/module le plus interne qui le concerne. Adapter les noms de répertoires à ceux du projet.
- Lire d'abord l'architecture du projet (`README.md`, `AGENTS.md`, `CONTEXT.md`, `ARCHITECTURE.md`) et s'y conformer.
- Le domaine reste pur : **zéro crate externe** (`thiserror` toléré pour les erreurs).
- Erreurs typées (`thiserror`) côté métier ; jamais de `unwrap()`/`expect()` hors tests sur un chemin d'erreur ; renommer plutôt que d'ajouter `#[allow]`.
- Quality gate obligatoire avant toute livraison : `references/quality-gate.md` (`cargo fmt`, `cargo clippy -- -D warnings`, `cargo test`).
- Toute logique non triviale (branche, boucle, parser, argent, sécurité) laisse un petit test.
- Jamais une dépendance pour quelques lignes, ni une qui force le domaine ou relève le MSRV.
