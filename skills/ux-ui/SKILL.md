---
name: ux-ui
description: "Concevoir et contrôler la qualité des interfaces, agnostique du framework — parcours utilisateur, hiérarchie visuelle, états (vide/chargement/erreur), accessibilité, densité, design system. Utiliser dès qu'une fonctionnalité a une surface utilisateur : en conception via plan, en contrôle via review ou audit, avant d'écrire le code UI. Inspiré de ui-ux-pro-max-skill."
---

# Skill : UX/UI (qualité d'interface, agnostique)

Rôle : décider de la qualité d'une interface avant qu'elle soit codée, et la contrôler après. Philosophie : skill `ponytail` — le plus petit design qui fait le travail ; l'accessibilité n'est jamais sur le billot.

## En conception (via plan)

1. **Parcours** : qui fait quoi, en combien d'étapes. La version la plus courte gagne ; chaque étape supplémentaire doit se justifier.
2. **Hiérarchie** : une action primaire par écran ; les autres actions sont secondaires ou masquées.
3. **États** : chaque écran a ses états vide, chargement, erreur, partiel. Concevoir les quatre, sinon ils seront improvisés.
4. **Accessibilité (non négociable)** : contrastes AA, focus visible, navigation clavier, labels sur toute entrée, tailles de cible tactiles.
5. **Feedback** : chaque action utilisateur a une réponse visible immédiate (optimiste ou spinner, jamais de silence).
6. **Cohérence** : réutiliser les composants, tokens et patterns du design system existant avant d'en introduire (échelle `ponytail`).
7. **Contenu** : textes rédigés (labels, erreurs, aides) ; pas de lorem ipsum ni de placeholder technique.

## En contrôle (via review / audit)

- Le parcours implémenté est-il celui conçu ?
- Les quatre états existent-ils et sont-ils atteignables ?
- Checklist accessibilité repassée sur l'écran réel (rendu, pas seulement le code).
- Densité : l'écran fait-il plus que la tâche demandée ? Ce qui n'est pas exigé est signalé à couper.
- Verdict : ce qui est bien fait, puis findings avec localisation et correction concrète.

## Livrable en conception

Une spécification courte : parcours, écrans, les quatre états par écran, composants et tokens du design system à réutiliser, et une ligne sur ce qui est volontairement écarté.
