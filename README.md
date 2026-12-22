# my-mistral-vibe

Configuration des skills de l'agentique Vibe pour Mistral AI.

## Contenu

- `HARNAIS.md` — document de référence décrivant l'architecture du harnais, les skills, leurs rôles et la chaîne d'invocation
- `skills/` — les 24 fichiers de skills (11 SKILL.md + 13 fichiers de références)

## Structure

```
skills/
├── challenge/          # Cadrage avant planification
├── plan/               # Plans de conception (rôle Architecte)
├── implement/          # Implémentation (rôle Développeur)
├── review/             # Revue de code (rôle Reviewer)
├── self-review/        # Relecture de son propre diff
├── audit/              # Analyse de zone de code
├── confirmation-gate/  # Confirmation avant écriture
├── ponytail/           # Philosophie senior dev paresseux
├── ux-ui/              # Qualité d'interface (agnostic framework)
├── angular/            # Point d'entrée Angular V22+
│   └── references/     # architecture.md, review.md, init.md
└── rust/               # Point d'entrée Rust
    └── references/     # 10 fichiers de référence (planning, DDD, bugfix, etc.)
```

## Restauration

Pour restaurer cette configuration sur un nouveau compte Vibe, copier le contenu de `skills/` dans le répertoire `skills/` du compte.
