
# Skill : Implémentation d'une fonctionnalité Rust (par couches)

Philosophie : skill `ponytail`.

## Contexte projet

Lire d'abord l'architecture du projet (`ARCHITECTURE.md`, `CONTEXT.md` ou `AGENTS.md`). Ce skill suppose une architecture en couches avec flux de dépendances strictement inward :

```
UI (présentation) → application → domaine ← infrastructure
```

Adapter les noms de répertoires à ceux du projet.

## Procédure — 5 étapes

Ordre des couches : **domaine → application → infrastructure → présentation → wiring**. Une étape = un commit potentiel ; le repo reste vert à chaque étape.

1. **Domaine** (`src/domain/` ou équivalent)
2. **Application** (`src/application/` ou équivalent)
3. **Infrastructure** (`src/infrastructure/` ou équivalent)
4. **Présentation** (`src/presentation/` ou équivalent)
5. **Wiring** (`src/main.rs`, `src/lib.rs`)

Checklists détaillées de chaque étape : `layer-checklists.md`.

## Tests (obligatoire)

- Logique nouvelle → UT co-localisé ; comportement user-facing nouveau → scénario IT. Voir `testing.md`.

## Vérification (obligatoire avant livraison)

Quality gate complet : `quality-gate.md` (commandes, style, diagnostic CI).

## Anti-patterns interdits

- Importer un crate externe dans le domaine (s'il doit rester pur).
- Utiliser un type d'adapter externe en dehors de l'infrastructure.
- Exposer une entité domaine à l'UI (toujours un DTO).
- Logique métier dans les adapters ou les actions UI.
- Nouveau constructeur qui bypass la validation (`pub fn new` infallible sur un value object validé).
