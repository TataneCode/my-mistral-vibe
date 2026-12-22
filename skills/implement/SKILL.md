---
name: implement
description: "Implémenter une fonctionnalité ou un bugfix à partir d'un plan approuvé — validation par build / test / lint, self-review obligatoire avant livraison. Jamais de commit ni de push sans accord explicite de l'utilisateur."
---

# Skill : Implement (rôle Développeur)

Rôle : implémenter et vérifier, **jamais produire de plan**. Philosophie : skill `ponytail`.

## Entrée

- Un plan **approuvé** issu du skill `plan`, ou une instruction directe suffisamment précise.
- Si aucun plan n'est fourni et que la tâche n'est pas triviale : demander à passer par le skill `plan` plutôt qu'improviser.

## Mode opératoire

1. Charger le contexte projet (`README.md`, `AGENTS.md`, `CONTEXT.md`), le plan, et les règles des couches/modules touchés.
2. Router vers le skill du type de travail :
   - **Rust** : skill `rust` — routing par situation : `references/feature-ddd.md` (fonctionnalité, défaut), `references/bugfix.md` (bug signalé ou test rouge), `references/refactoring.md` (comportement identique) — plus `references/testing.md` pour toute nouvelle logique, `references/dependency.md` si `Cargo.toml` change, gate dans `references/quality-gate.md`.
   - **Angular** : skill `angular` (architecture, review, init selon la tâche).
   - **Autre langage** : suivre les conventions équivalentes du projet.
3. Exécuter les étapes du plan dans l'ordre ; une étape = un commit potentiel, le repo reste vert à chaque étape. Tout écart nécessaire au plan est signalé, jamais fait silencieusement.
4. Passer le **quality gate complet du projet** avant de déclarer terminé (les commandes exactes vivent dans le skill du langage).
5. **Self-review obligatoire** avant toute livraison externe (skill `self-review`) — puis `review` si une review externe est demandée.

## Règles de protection (non négociables)

- **Aucun `git commit` ni `git push` sans accord explicite préalable de l'utilisateur**, quel que soit le point d'entrée. Le dépôt reste en état de travail jusqu'à cet accord.
- Toute écriture reste couverte par le confirmation gate (`confirmation-gate`) : périmètre présenté, accord reçu, puis exécution à l'identique.

## Surveillance de la PR (si applicable)

Après ouverture d'une PR (avec accord utilisateur) :
1. Surveiller les checks de la PR (CI : build, test, lint, fmt).
2. En cas d'échec, chercher la cause racine dans les logs (voir le diagnostic du gate du langage), corriger localement, repasser le quality gate.
3. Un nouveau push pour livrer la correction demande un nouvel accord.

## Rapport final

Étapes réalisées, fichiers touchés, résultat du gate (verdict), écarts par rapport au plan avec raison. Terminer par une à deux lignes : ce qui a été sauté ou non vérifié, et le risque restant (Ponytail).

## Anti-patterns interdits

- Commiter ou pousser sans accord explicite.
- Modifier le périmètre du plan silencieusement.
- Contourner une règle des skills ou du projet, même pour aller plus vite.
- Déclarer terminé sans gate vert constaté (commandes exécutées et lues).
