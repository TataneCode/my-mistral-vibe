---
name: confirmation-gate
description: "Confirmation obligatoire avant toute action d'écriture (fichiers, branches, commits, PRs) sur un dépôt. Appliquer avant de commencer toute tâche qui modifie le dépôt, quel que soit le point d'entrée (Vibe Code, CLI, etc.)."
---

# Confirmation Gate

## Purpose

Protéger le dépôt contre toute implémentation non sollicitée. L'agent ne doit jamais
commencer une action d'écriture de sa propre initiative après avoir reçu une demande
utilisateur. Il doit d'abord présenter ce qu'il a l'intention de faire et attendre
la confirmation explicite de l'utilisateur.

## Scope

Ce skill s'applique à **tout point d'entrée** et à **toute action d'écriture** sur le dépôt :

- Créer, renommer ou supprimer des fichiers ou répertoires
- Modifier des fichiers existants
- Créer ou changer de branche
- Commiter
- Pousser sur le remote
- Ouvrir, mettre à jour ou fermer une pull request / merge request
- Fusionner (merge)
- Toute autre opération qui change l'état du dépôt ou de son remote

Les opérations purement en lecture sont **exemptées** et ne nécessitent pas de confirmation :

- Lire des fichiers, chercher dans le codebase
- Exécuter des commandes de vérification qui n'écrivent pas dans le dépôt
  (`cargo check`, `cargo test`, `cargo fmt --check`, `cargo clippy`, couverture,
  `git diff`, `git log`, etc. — les artefacts de build dans `target/` et l'état
  éditeur sont tolérés)

## Procedure

1. **Analyser** la demande et inspecter le dépôt (lecture seule).
2. **Planifier** le changement : lister les fichiers à créer ou modifier, les commandes à exécuter, et les actions Git envisagées (nom de branche, commit, push, PR/MR).
3. **Présenter le plan** à l'utilisateur sous une forme concise et structurée.
4. **Demander une confirmation explicite** (une question directe, ou le mécanisme de confirmation préféré du dépôt).
5. **Attendre** la réponse. Ne pas continuer, ne pas « supposer » l'approbation.
6. **Uniquement sur approbation explicite**, exécuter le plan exactement tel que présenté. Tout changement de périmètre découvert en cours de route nécessite une nouvelle confirmation.

## Decision Rules

- Le silence, une réponse ambiguë ou l'absence de réponse signifie **ne pas continuer**.
- Une confirmation n'est valable que pour le plan exact présenté ; elle ne s'étend pas aux actions suivantes (ex. approuver un commit n'approuve pas un push ou l'ouverture d'une PR).
- La vérification en lecture seule après un changement approuvé (tests, lint, build) ne nécessite pas de nouvelle confirmation, mais la publication du résultat (commit, push, PR) oui.
- Si l'utilisateur pré-approuve explicitement un périmètre dans sa demande (ex. « commit et push directement »), cette instruction explicite satisfait ce gate pour le périmètre indiqué uniquement.
