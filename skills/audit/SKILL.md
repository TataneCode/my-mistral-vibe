---
name: audit
description: "Analyser une zone du code — conformité aux règles du projet, dette technique, violations d'architecture, qualité. Produit un rapport structuré. Utiliser pour auditer une zone, préparer un refactor, ou évaluer l'état d'une partie du code. Lecture seule stricte."
---

# Skill : Audit de code (œil critique sur le code produit)

Rôle : analyser le code produit, **jamais le corriger**. Philosophie : skill `ponytail`.

## Entrée

- Une zone à auditer : un dossier, une couche, un thème (gestion d'erreurs, tests, architecture UI), ou « tout le projet ».
- À défaut de zone précisée : auditer la zone la plus modifiée récemment (`git log --name-only -20`).

## Procédure

0. **Mapper d'abord** : points d'entrée, flux de données, charge attendue — comprendre le système avant de juger. Puis classer les findings par priorité : dire quoi corriger en premier, pas seulement lister.
1. **Cadrer** : lire le contexte projet (`README.md`, `AGENTS.md`, `CONTEXT.md`) et les règles (`rules/`, `CONTRIBUTING.md`). L'audit se juge contre ces règles de fait — jamais contre des préférences personnelles.
2. **Délimiter** : lister les fichiers du périmètre (ne pas lire tout le projet ; suivre la map du contexte).
3. **Examiner par couche/module** (règles de blocage en priorité) :
   - **Flux de dépendances** : aucun import d'une couche interne depuis une couche externe (`grep` des imports sur le périmètre).
   - **Domaine/métier** : invariants dans les types, pas d'I/O, pas de dépendance externe si interdit.
   - **Application/services** : stateless, DTO dédiés, erreurs typées, pas d'entité domaine exposée.
   - **Infrastructure** : types externes confinés, conversion d'erreurs propre, mappers dédiés.
   - **Présentation/UI** : logique métier absente, erreurs catchées et affichées, composants purs testables.
   - **Transverse** : pas de `unwrap()`/`expect()` hors tests sur chemin d'erreur ; pas de `#[allow]` accumulés ; tests présents pour la logique métier.
4. **Évaluer la dette** : code dupliqué, fichiers anormalement gros, `#[allow]` accumulés, TODOs, tests manquants sur de la logique récente — et l'inverse : sur-ingénierie, options et abstractions non demandées, code mort à supprimer (la suppression bat l'ajout).
5. **Vérifier en lecture seule** (si utile) : commandes de vérification du projet (ex. `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` pour Rust) — constats, pas corrections.

## Format du rapport

```markdown
# Audit : <zone>

## Synthèse
<3-5 lignes : état global, conformité architecture, dette principale>

## Findings
| # | Sévérité | Localisation | Finding | Suggestion |
|---|---|---|---|---|
| 1 | 🔴/🟡/🟢 | `fichier:ligne` | <quoi> | <quoi faire, sans code> |

- 🔴 bloquant (viole les règles, bug, trou de test sur logique métier)
- 🟡 important (dette, pattern contourné, lisibilité)
- 🟢 mineur (style, nommage)

## Bonnes pratiques observées
<ce qui est bien fait — un audit n'est pas qu'une liste de défauts>

## Pistes (hors livraison)
<refactors ou améliorations envisageables, à planifier via plan si retenus>
```

## Limites

- **Lecture seule stricte** : aucun fichier modifié, aucun commit, aucune correction « au passage ».
- Un finding sans `fichier:ligne` et sans suggestion concrète n'est pas un finding.
- Ne pas suggérer de style contraire aux conventions du repo (les règles font foi).
- Le rapport est un livrable texte ; sa publication (issue, commentaire de PR) passe par le confirmation gate.

## Anti-patterns interdits

- Audit « à vue » sans lire les fichiers du périmètre.
- Confondre dette et violation : une dette se planifie, une violation se signale 🔴.
- Proposer du code dans le rapport (suggestions descriptives uniquement).
- Auditer tout le projet quand une zone suffit — le périmètre se délimite.
