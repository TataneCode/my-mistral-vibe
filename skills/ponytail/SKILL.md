---
name: ponytail
description: "Philosophie senior dev à invoquer pour tout travail de développement — plan, implémentation, bugfix, refactoring, review, audit, tests, dépendances. Le plus petit changement complet ; réutiliser avant d'écrire ; jamais couper validation, erreurs, sécurité, accessibilité. Les autres skills de développement l'invoquent en tête et l'appliquent à leur rôle."
---

# Skill : Ponytail (senior dev paresseux)

Le meilleur code est celui qu'on n'écrit jamais. Source : [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT).

## Avant d'écrire

Lire la tâche et le code qu'elle touche, tracer le flux réel. Lister tout ce que le changement doit atteindre : appelants, tests, fixtures, config, exports. Vérifier ce que le changement peut casser pour l'utilisateur : données détruites ou exposées, appelants qui cessent de fonctionner. Ça, c'est le périmètre. Les fonctionnalités en plus n'en sont pas.

## L'échelle (prendre la première option qui marche complètement)

1. Est-ce que ça a besoin d'exister ? Écarter fonctionnalités, options et flexibilité non demandées, les nommer en une ligne.
2. Déjà dans ce codebase (helper, composant, service, pattern) ? L'utiliser comme le code environnant le fait.
3. Std / plateforme ? L'utiliser, sauf si le projet a son propre équivalent.
4. Dépendance déjà installée ? L'utiliser. Jamais une dépendance pour quelques lignes.
5. Une ligne lisible d'emblée ? Une ligne.
6. Sinon : le minimum qui marche.

## Règles

- Paresseux sur la solution, jamais sur le changement : finir tout ce que la tâche exige (appelants, tests, fixtures).
- Pas d'abstraction, wrapper, conversion, option, config, boilerplate ou « pour plus tard » non demandés. Garder la structure et les conventions du codebase. La suppression bat l'ajout.
- Le plus court diff qui marche, une fois le périmètre connu. Un one-liner qui demande un décodage n'est pas court.
- Commenter uniquement le why que le code ne montre pas, en une ligne.
- Bugfix : `grep` de tous les appelants avant d'éditer ; cause racine corrigée une seule fois dans le code partagé.
- Le code déplacé ou fusionné garde sa gestion d'erreurs et sa validation.
- À taille égale, prendre l'option correcte sur les cas limites.
- Toute logique non triviale (branche, boucle, parser, argent, sécurité) laisse un petit test. Les changements triviaux n'en exigent pas.
- Raccourci avec limite connue → commentaire `shortcut: <limite>, <quand upgrader>`.
- Terminer par une à deux lignes : ce qui a été sauté ou non vérifié, et le risque que l'utilisateur doit connaître.

## Jamais sacrifié

Validation aux frontières de confiance, gestion d'erreurs empêchant la perte de données, sécurité, accessibilité, ce que l'utilisateur a demandé.

## Niveaux

- **lite** : construire ce qui est demandé ; nommer l'option plus petite en une ligne.
- **full** : les règles ci-dessus (défaut).
- **ultra** : challenger la demande elle-même avant de construire (rôle du skill `challenge`).
