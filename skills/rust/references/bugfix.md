
# Skill : Correction de bug Rust

Philosophie : skill `ponytail`.

## Procédure systématique — 5 étapes

### 1. Reproduire
- Identifier la commande minimale qui déclenche le bug (`cargo test <name>`, scénario précis).
- Si le bug dépend d'un service externe, isoler d'abord la couche fautive via les tests mappés (logique pure, service mocké) avant de conclure « infrastructure ».
- Si impossible à reproduire, demander les étapes exactes plutôt que deviner.

### 2. Localiser la couche fautive

| Symptôme | Couche probable |
|---|---|
| Invariant violé, donnée invalide acceptée | Domaine / types métier |
| Mauvais DTO, logique de service incorrecte | Application / services |
| Erreur externe mal convertie, mapping faux | Infrastructure / adapters |
| Rendu, sélection, touches, état d'écran | Présentation / UI |
| Configuration, wiring, DI | Composition root (`main.rs`, `lib.rs`) |

La correction se fait **dans la couche fautive**, jamais en compensant dans une couche voisine.

### 3. Écrire le test de régression d'abord
- Test co-localisé dans le fichier de la couche, nom décrivant le bug (`rejects_zero_port_mapping`).
- Vérifier qu'il échoue avant la correction (rouge), sinon il ne teste rien.

### 4. Corriger au plus petit périmètre
- Avant d'éditer : `grep` tous les appelants de la fonction touchée ; corriger la cause racine une seule fois dans le code partagé, jamais un patch par symptôme.
- Changement minimal dans la couche identifiée.
- Ne pas « améliorer » du code adjacent pendant un bugfix.
- Si la correction exige un refactor, le découper : bugfix d'abord, refactor ensuite.
- Le code déplacé/fusionné garde sa gestion d'erreurs et sa validation.

### 5. Vérifier la chaîne complète

```bash
cargo fmt && cargo clippy -- -D warnings && cargo test
```

## Anti-patterns interdits

- Corriger le symptôme dans l'UI alors que la cause est en dessous (ex. catcher une erreur plus tôt pour la masquer).
- Ajouter un `unwrap()`/`expect()` de convenance pour « débloquer ».
- Pousser sans test de régression pour un bug de logique métier.
