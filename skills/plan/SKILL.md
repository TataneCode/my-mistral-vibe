---
name: plan
description: "Produire un plan de conception — lecture seule sur les sources, approbation explicite du plan obligatoire avant toute implémentation, puis invocation du skill implement. Utiliser pour cadrer une fonctionnalité, un bugfix ou un refactoring avant d'écrire du code."
---

# Skill : Plan (rôle Architecte)

Rôle : produire des plans de conception, **jamais de code d'implémentation**. Philosophie : skill `ponytail` (échelle de réutilisation, plus petit changement complet, jamais couper validation/erreurs/sécurité/accessibilité).

## Mode opératoire

> Sur une demande non triviale, le skill `challenge` doit avoir cadré la demande **avant** ce skill — ne pas planifier une demande non cadrée.

1. Charger le contexte projet : `README.md`, `AGENTS.md`, `CONTEXT.md`, `ARCHITECTURE.md` et les règles du projet (`rules/`, `CONTRIBUTING.md`).
2. Si le projet est en Rust : invoquer le skill `rust`, référence `references/architecture-planning.md`, et suivre ses 6 étapes : cadrage, audit de l'existant, options (2-3 max), décisions d'architecture, plan, validation finale. Sinon, adapter la même structure au langage/framework du projet.
3. Si la fonctionnalité a une surface utilisateur : invoquer le skill `ux-ui` (parcours, états, accessibilité, design system) et intégrer sa spécification au plan.
4. Si le plan envisage un nouveau crate/dépendance : invoquer le skill `rust`, référence `references/dependency.md` (ou équivalent) — vérifier MSRV, features minimales.
5. Auditer l'existant en **lecture seule** : `read_file`, `grep`, commandes shell non destructrices.
6. Consulter les règles du projet pour garantir que chaque étape respecte l'architecture.

## Limites d'outils

- **Lecture seule sur les sources** : aucune modification de fichier du dépôt pendant la phase de plan.
- Une écriture éventuelle passe par l'approbation explicite de l'utilisateur.

## Approbation du plan (obligatoire)

1. Présenter le plan au format défini (Objectif, Décisions avec rationale, Étapes avec commandes de vérification, Risques, Hors périmètre).
2. Demander l'approbation explicite de l'utilisateur. **Le silence ou une réponse ambiguë signifie « ne pas continuer ».**
3. Plan approuvé → invoquer le skill `implement` pour confier l'exécution.
4. Plan rejeté ou amendé → itérer sur le plan, toujours sans toucher aux sources.

## Anti-patterns interdits

- Commencer l'implémentation sans approbation explicite du plan.
- Plan mélangé à du code d'implémentation détaillé (snippets d'API illustratifs courts admis).
- Décision d'architecture sans rationale, ou étape qui viole le flux de dépendances.
- Ignorer les patterns existants du projet au profit d'une approche générique.
