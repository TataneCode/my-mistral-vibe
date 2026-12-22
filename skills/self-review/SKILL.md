---
name: self-review
description: "Relire son propre diff avant de demander une review externe — checklist projet, vérification des imports inter-couches, quality gate local. Utiliser systématiquement après implement et avant review ou une demande de review à un humain. Le filtre anti-bruit qui économise le plus de contexte."
---

# Skill : Self-review (relire son propre travail)

## Objectif

Filtrer le bruit avant une review externe : la plupart des findings d'une review sont détectables seul en 2 minutes. Un self-review systématique réduit le contexte consommé par `review` et le nombre d'allers-retours. Philosophie : skill `ponytail`.

## Procédure

1. **Lister le diff** : `git status` + `git diff` (unstaged) ou `git diff main...HEAD` (branche complète). Lire chaque fichier modifié **en entier**.
2. **Vérifier le périmètre** : le diff fait-il exactement ce que la tâche demandait ? Tout changement non lié est retiré ou signalé — jamais « au passage ».
3. **Checklist projet** (règles de blocage du projet — `rules/`, `AGENTS.md`, `CONTRIBUTING.md`) :
   - Flux de dépendances : aucun import d'une couche interne depuis une couche externe (`grep -rn "use crate::"` ou équivalent sur les fichiers modifiés).
   - Domaine/métier : invariants dans les types, pas d'I/O, pas de dépendance externe si interdit.
   - Services : stateless, DTO dédiés, erreurs typées.
   - Infrastructure : types externes confinés, conversion d'erreurs propre.
   - Présentation : logique métier absente de l'UI, erreurs catchées et affichées.
   - Transverse : pas de `unwrap()`/`expect()` ajouté hors tests sur chemin d'erreur ; pas de `#[allow]` ajouté pour contourner un lint (renommer/refactoriser à la place).
   - Ponytail (`ponytail`) : l'existant du repo est réutilisé avant d'écrire du neuf ; tout ajout non exigé par la tâche est retiré ; le code déplacé garde ses erreurs et sa validation.
4. **Vérifier les tests** : logique nouvelle = test co-localisé ; comportement user-facing nouveau = scénario IT ; bugfix = test de régression qui échouait avant la correction. Logique risquée sans test = finding.
5. **Passer le quality gate local du langage** (détail dans le skill du langage ; Rust : skill `rust`, `references/quality-gate.md` — `cargo fmt`, `cargo clippy -- -D warnings`, `cargo test`). Tout rouge → corriger avant de continuer. **Ne jamais déclarer « ça marche » sans preuve exécutée.**
6. **Rédiger le bilan** : ce qui a été vérifié, ce qui a été sauté ou non vérifié, tout risque à connaître, et les points ouverts (ex. test IT à ajouter, point à discuter en review).

## Quand s'arrêter

- Le gate est vert et la checklist est cochée → le diff est prêt pour `review` ou une review humaine.
- Un point de la checklist révèle un doute structurel → corriger, ou le noter explicitement pour la review (ne pas le cacher).

## Anti-patterns interdits

- Self-review « de mémoire » sans relire le diff.
- Tests verts mais lint non passé (le gate est un tout).
- Corriger un finding de review en « commit rapide » sans repasser le self-review complet.
- Demander une review externe pour un diff qui n'a pas passé le gate local.
