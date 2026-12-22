---
name: angular
description: "Load this skill for any Angular (V22+) work in a layered monorepo: planning or scaffolding features, reviewing code, or initializing/updating workspace config. Layers clients > services > stores > features, signals, SOLID, Sheriff/softarc, Angular Material, SCSS tokens, Vitest. Detailed references: references/architecture.md, references/review.md, references/init.md."
---

# Skill : Angular (V22+, monorepo en couches)

Point d'entrée unique pour tout travail Angular. Philosophie : skill `ponytail` — vérifier d'abord ce que Material v22+ et la plateforme fournissent, puis l'existant du repo, avant de créer.

## Routing

- **Planifier/scaffolder une fonctionnalité** → `references/architecture.md` (couches, types de données, checklist de planning).
- **Reviewer du code** → `references/review.md` (gate build/test/lint, tout obligatoire).
- **Initialiser/mettre à jour la config du workspace** → `references/init.md` (package.json, Sheriff, ESLint, Vitest, tokens SCSS).
- **Surface utilisateur** → invoquer le skill `ux-ui` en plus de la référence concernée.

## Règles partagées (les trois références y obéissent)

- Layering `clients > services > stores > features`, une seule direction, aucun cycle. Chaque couche ne manipule que son type de données : clients = DTOs, services/stores = models, features = view objects.
- Signals partout (`signal`, `computed`, `linkedSignal`, `effect`) ; bridge RxJS legacy via `toSignal` au bord.
- Angular Material v22+ uniquement ; jamais de design system custom (wrap/customize Material).
- SCSS : tokens partagés uniquement (`_tokens.scss`), aucune valeur magique ni couleur codée en dur.
- Seuils : coverage ≥ 70 %, composants ≤ 300 lignes, fonctions ≤ 50 lignes, OnPush partout.
- L'init fusionne avec la config existante, ne l'écrase jamais ; conserver les customizations et rapporter les différences.
- Jamais de version en dessous d'Angular/Material v22 ni de Vitest v5.
