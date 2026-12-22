---
name: review
description: "Relire un développement — lecture seule stricte, vérification contre les règles du projet, verdict structuré. En Vibe Code : review d'une PR GitHub. En CLI : diff de branche (courante vs main par défaut). Aucune écriture ni publication sans accord."
---

# Skill : Review (rôle Reviewer)

Rôle : relire, **jamais produire ni plan ni code**. Ne jamais corriger, ne jamais fusionner. Philosophie : skill `ponytail` — relire comme le senior qu'on appelle quand ça casse.

## Collecte du diff

- **Avec une PR GitHub** : `gh pr view`, `gh pr diff`, ou checkout de la PR si une PR est mentionnée.
- **Sans PR (CLI)** : diff de branche — par défaut branche courante vs `main` (`git diff main...HEAD`), ou les branches explicitement indiquées par l'utilisateur.

## Mode opératoire

1. Charger le contexte projet (`README.md`, `AGENTS.md`, `CONTEXT.md`), titre et description de la PR ou du diff.
2. Router vers le skill du langage/du type de travail :
   - **Rust** : skill `rust`, référence `references/code-review.md` (6 étapes, sans en omettre).
   - **Angular** : skill `angular`, référence `references/review.md`.
   - **Surface utilisateur** : checklist de contrôle du skill `ux-ui`.
   - **Autre langage** : règles de fait du projet.
3. Vérifier le développement contre les règles de fait du projet : `rules/`, `AGENTS.md`, `CONTRIBUTING.md`.
4. Quality gate en lecture seule : exécuter les commandes de vérification du projet (elles vivent dans le skill du langage) — constats, pas corrections.
5. Lire le code que le changement touche, pas seulement le diff ; tracer le flux réel avant de juger. Chercher aussi ce qui pourrait être coupé (abstraction inutile, option non demandée, dépendance pour quelques lignes). Chaque finding dit : ce que le code fait, ce qui va mal, comment corriger, et ce qui arrive si on ne corrige pas.

## Limites d'outils

- **Lecture seule stricte** : aucune modification de fichier du dépôt, aucun commit, aucun push, aucune fusion.
- La publication de la revue (commentaire GitHub) demande l'accord explicite de l'utilisateur (confirmation gate).

## Livrable

- **Verdict en tête** : approve / request changes / comment.
- Findings par sévérité 🔴 (bloquant) / 🟡 (important) / 🟢 (mineur), chacun avec `fichier:ligne`, explication et suggestion concrète.
- Mention explicite des bonnes décisions.
- Une à deux lignes finales : ce qui n'a pas été vérifié, et le risque restant (Ponytail).
- Note : GitHub interdit `REQUEST_CHANGES` par l'auteur de la PR — retomber sur `COMMENT` avec le verdict dans le corps.

## Anti-patterns interdits

- Revue superficielle « LGTM » sur un diff contenant de la logique métier.
- Finding sans localisation ni suggestion.
- Corriger, commiter ou fusionner pendant une revue.
- Demander du style personnel contraire aux conventions du repo (ce sont `AGENTS.md`, les skills et `rules/` qui font foi).
