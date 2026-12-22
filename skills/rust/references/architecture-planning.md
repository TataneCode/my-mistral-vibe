
# Skill : Conception et planification Rust

Philosophie : skill `ponytail`.

## Contexte projet

Lire d'abord le `README.md`, `AGENTS.md` ou `CONTEXT.md` du projet pour comprendre son architecture (couches, flux de dépendances, stack). Adapter la procédure à cette architecture.

## Procédure — 6 étapes

### 1. Cadrer la demande
Reformuler en « <verbe> <périmètre> pour <bénéfice> » ; lister les contraintes non négociables (architecture, MSRV, pas de nouvelle dépendance sans justification, clippy `-D warnings`).

### 2. Auditer l'existant
Localiser les modules concernés ; identifier les symboles impactés (`grep -rn`) dans les couches concernées ; vérifier les précédents — un problème déjà résolu ailleurs est un pattern à réutiliser, pas à réinventer.

### 3. Proposer des options (2-3 max)
Description courte, impacts par couche, coût estimé, risques. Recommander une option avec justification — jamais d'options creuses.

### 4. Décider les points d'architecture
- Placement : le code va dans la couche/module le plus interne qui le concerne.
- Nouvelle entité → value objects + erreurs typées dédiées.
- Nouvelle source de données → trait (port) côté application, adapter côté infrastructure.
- Nouvel écran/comportement UI → composants dédiés + câblage.
- Chaque décision notée avec sa rationale.

### 5. Produire le plan d'implémentation
Format, ordre des étapes et commandes de vérification : voir `plan-format.md`.

### 6. Validation finale du plan
Checklist (pas de code, cohérence, tests anticipés) : voir `plan-format.md`.

## Anti-patterns interdits

- Plan mélangé à de l'implémentation détaillée (le plan décrit le quoi/pourquoi, pas le comment ligne à ligne).
- Décision d'architecture sans rationale.
- Étape trop large (« refacto l'UI ») ou qui laisse le repo cassé en cours de route.
- Ignorer les patterns existants du projet au profit d'une approche générique.
- Du neuf là où le besoin n'existe pas ou où le codebase, la std ou une dépendance installée répond déjà (échelle `ponytail`).
