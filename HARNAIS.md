# Harnais agentique Vibe — Skills personnels

Configuration des skills de développement enregistrés dans Vibe (Vibe Pro, Work mode). Ce document est la référence de sauvegarde de la configuration ; il décrit chaque skill, son rôle, ses références et la chaîne d'invocation. Philosophie transverse : senior dev paresseux (Ponytail), KISS, YAGNI, SOLID, architecture orientée domaine.

Dernière mise à jour : 22 décembre 2026.

## Architecture à deux couches

- Couche 1, rôles génériques : les skills de rôle (challenge, plan, implement, review, audit, self-review) sont agnostiques du langage. Ils orchestrent, routent et appliquent les règles de protection. Le détail technique ne vit pas dans ces fichiers.
- Couche 2, écosystèmes : un point d'entrée par écosystème (rust, angular) contient le routing par situation et les règles partagées ; le détail procédural vit dans des fichiers de référence chargés à la demande.
- Philosophie : le skill ponytail est la source unique de vérité pour la vision senior dev. Tous les autres skills l'invoquent en une ligne ; il n'est jamais dupliqué.
- Interfaces : le skill ux-ui couvre la conception et le contrôle de qualité d'interface, indépendamment du framework.

## Chaîne d'invocation type (full stack Rust + Angular)

1. challenge — cadre la demande avant tout plan.
2. plan — produit le plan, invoque rust/references/architecture-planning.md et ux-ui si surface utilisateur.
3. Approbation explicite de l'utilisateur, obligatoire.
4. implement — route vers la référence adaptée de rust ou angular.
5. self-review — filtre anti-bruit, gate local.
6. review — revue externe en lecture seule, route vers le code review du langage.
7. audit — à la demande, sur une zone du code.

Le skill ponytail est chargé une fois et appliqué partout. Aucun commit ni push sans accord explicite (confirmation-gate).

## Skills de rôle

### challenge
Cadrage avant planification. Reformule le besoin, détecte les ambiguïtés bloquantes et le scope creep, propose un périmètre minimal. Lecture seule, aucun code, aucune écriture. À invoquer avant plan sur toute demande non triviale. C'est aussi l'incarnation du niveau « ultra » de Ponytail : challenger la demande elle-même.

### plan (rôle Architecte)
Produit des plans de conception, jamais de code d'implémentation. Lecture seule sur les sources. Étapes : chargement du contexte projet, routage vers rust/references/architecture-planning.md (ou équivalent du langage), invocation d'ux-ui si la fonctionnalité a une surface utilisateur, invocation de rust/references/dependency.md si une dépendance est envisagée, audit de l'existant en lecture seule. Approbation explicite obligatoire : le silence ou une réponse ambiguë signifie ne pas continuer. Plan approuvé → skill implement.

### implement (rôle Développeur)
Implémente et vérifie, jamais de plan. Entrée : un plan approuvé ou une instruction précise ; tâche non triviale sans plan → demander plan. Routage : Rust → skill rust (feature-ddd par défaut, bugfix, refactoring, testing, dependency, quality-gate) ; Angular → skill angular ; autre langage → conventions du projet. Une étape = un commit potentiel, repo vert à chaque étape, écart au plan toujours signalé. Quality gate complet avant déclaration de fin. Self-review obligatoire avant toute livraison externe. Rapport final terminé par ce qui a été sauté ou non vérifié, et le risque restant.

### review (rôle Reviewer)
Relit en lecture seule stricte : jamais de plan, de code, de correction, de commit, de fusion. Collecte du diff via gh pr diff ou git diff main...HEAD. Routage : Rust → rust/references/code-review.md ; Angular → angular/references/review.md ; surface utilisateur → checklist de contrôle d'ux-ui. Lit le code que le changement touche, pas seulement le diff, trace le flux réel, cherche aussi ce qui pourrait être coupé. Livrable : verdict en tête (approve / request changes / comment), findings par sévérité avec fichier:ligne et suggestion, bonnes décisions saluées, lignes finales sur ce qui n'a pas été vérifié.

### self-review
Relit son propre diff avant toute review externe. Liste le diff, vérifie le périmètre exact, passe la checklist de blocage du projet (flux de dépendances, domaine, services, infrastructure, présentation, transverse, règle Ponytail de réutilisation), vérifie les tests, passe le gate local du langage, rédige un bilan incluant ce qui a été sauté et le risque. Filtre anti-bruit : économise le contexte de review.

### audit
Analyse une zone du code, jamais la corriger. Étape 0 : mapper d'abord (points d'entrée, flux de données, charge attendue), puis classer les findings par priorité. Examen par couche, évaluation de la dette incluant la sur-ingénierie et le code mort (la suppression bat l'ajout). Rapport structuré : synthèse, findings par sévérité avec fichier:ligne et suggestion, bonnes pratiques observées, pistes hors livraison. Lecture seule stricte.

### confirmation-gate
Confirmation obligatoire avant toute action d'écriture (fichiers, branches, commits, PRs) sur un dépôt, quel que soit le point d'entrée. Périmètre présenté, accord reçu, puis exécution à l'identique. S'appuie sur le reminder de protection de l'utilisateur : les demandes de modification du dépôt sont des demandes de configuration, pas des commandes à exécuter.

## Skills transverses

### ponytail
Source unique de la philosophie senior dev paresseux, d'après DietrichGebert/ponytail (MIT). Contenu : l'échelle de réutilisation (le besoin existe-t-il → déjà dans le codebase → std/plateforme → dépendance installée → une ligne → le minimum qui marche), les règles (paresseux sur la solution, jamais sur le changement ; jamais d'abstraction, d'option ou de « pour plus tard » non demandés ; la suppression bat l'ajout ; grep des appelants avant un bugfix ; le code déplacé garde ses erreurs et sa validation ; un petit test pour toute logique risquée ; raccourcis marqués `shortcut: <limite>, <quand upgrader>` ; finir par ce qui a été sauté et le risque), les jamais-sacrifiés (validation aux frontières de confiance, gestion d'erreurs empêchant la perte de données, sécurité, accessibilité, ce que l'utilisateur a demandé), et les niveaux lite / full (défaut) / ultra. Tous les skills de développement l'invoquent en une ligne en tête de fichier. Il ne s'exécute pas seul : il est cité.

### ux-ui
Conçoit et contrôle la qualité des interfaces, agnostique du framework. Inspiré de nextlevelbuilder/ui-ux-pro-max-skill. En conception (via plan) : parcours le plus court, une action primaire par écran, les quatre états (vide/chargement/erreur/partiel) conçus d'emblée, accessibilité non négociable (AA, focus, clavier, labels, cibles tactiles), feedback immédiat de chaque action, réutilisation du design system existant (échelle Ponytail), textes rédigés. En contrôle (via review/audit) : parcours implémenté conforme, quatre états atteignables, checklist accessibilité sur l'écran réel, densité (ce qui n'est pas exigé est signalé à couper). Livrable : une spécification courte, parcimonieuse.

## Skills d'écosystème

### angular
Point d'entrée unique pour tout travail Angular V22+ en monorepo en couches (clients > services > stores > features, une seule direction, aucun cycle). Routing : planifier/scaffolder → references/architecture.md ; reviewer → references/review.md ; initialiser/mettre à jour la config → references/init.md ; surface utilisateur → invoquer ux-ui en plus. Règles partagées : chaque couche ne manipule que son type de données (clients = DTOs, services/stores = models, features = view objects), signals partout (toSignal au bord pour le legacy RxJS), Angular Material v22+ (jamais de design system custom), tokens SCSS uniquement (aucune valeur magique), seuils (coverage ≥ 70 %, composants ≤ 300 lignes, fonctions ≤ 50 lignes, OnPush partout), l'init fusionne et n'écrase jamais la config existante, jamais en dessous d'Angular/Material v22 ni de Vitest v5.

### rust
Point d'entrée unique pour tout travail Rust. Routing : planifier/concevoir → references/architecture-planning.md (6 étapes, livrable plan-format.md) ; implémenter une fonctionnalité → references/feature-ddd.md (ordre des couches, checklists layer-checklists.md) ; corriger un bug/test rouge → references/bugfix.md (reproduire, localiser la couche fautive, test de régression d'abord) ; refactoriser sans changer le comportement → references/refactoring.md (baseline, pas atomiques, APIs publiques) ; écrire des tests → references/testing.md (UT vs IT, conventions par couche) ; dépendance Cargo → references/dependency.md (justification, MSRV, features minimales, Cargo.lock commité) ; relire une PR → references/code-review.md (6 étapes, examen par couche, verdict) ; quality gate/échec de CI → references/quality-gate.md (fmt, clippy -D warnings, test, style, diagnostic CI). Règles partagées : architecture en couches DDD à flux strictement inward (UI → application → domaine ← infrastructure), le code va dans la couche la plus interne qui le concerne, domaine pur (zéro crate externe, thiserror toléré), erreurs typées, jamais d'unwrap/expect hors tests sur un chemin d'erreur, renommer plutôt qu'ajouter #[allow], gate obligatoire avant toute livraison, jamais une dépendance pour quelques lignes ni qui force le domaine ou relève le MSRV.

## Historique de la configuration

- 22 décembre 2026 : intégration de la philosophie Ponytail dans tous les skills de développement ; création du skill de référence ponytail ; création du skill ux-ui (inspiré de ui-ux-pro-max) ; fusion des trois skills Angular (angular-architecture, angular-code-review, angular-init) en un skill angular à références ; fusion des sept skills Rust (architecture-planning, feature-ddd, bugfix, code-review, dependency, refactoring, testing) en un skill rust à références ; absorption de rust-quality-gate dans les références Rust ; amaigrissement des skills de rôle génériques en couche d'orchestration pure.
- Structure cible : rôles génériques (challenge, plan, implement, review, audit, self-review, confirmation-gate) + philosophie unique (ponytail) + interface (ux-ui) + un point d'entrée par écosystème (rust, angular) avec détail en références chargées à la demande.

## Notes de restauration

Les skills vivent dans le répertoire skills/ du compte Vibe (répertoire skills/ dans l'environnement Work). Chaque skill est un dossier avec un SKILL.md en frontmatter YAML (name, description) suivi du corps Markdown ; les références sont des fichiers Markdown sous references/ dans le dossier du skill. Pour restaurer cette configuration sur un nouveau compte ou une machine propre : recréer l'arborescence ci-dessous et copier les corps.

Arborescence :

- skills/challenge/SKILL.md
- skills/plan/SKILL.md
- skills/implement/SKILL.md
- skills/review/SKILL.md
- skills/self-review/SKILL.md
- skills/audit/SKILL.md
- skills/confirmation-gate/SKILL.md
- skills/ponytail/SKILL.md
- skills/ux-ui/SKILL.md
- skills/angular/SKILL.md
- skills/angular/references/architecture.md
- skills/angular/references/review.md
- skills/angular/references/init.md
- skills/rust/SKILL.md
- skills/rust/references/architecture-planning.md
- skills/rust/references/plan-format.md
- skills/rust/references/feature-ddd.md
- skills/rust/references/layer-checklists.md
- skills/rust/references/bugfix.md
- skills/rust/references/code-review.md
- skills/rust/references/refactoring.md
- skills/rust/references/testing.md
- skills/rust/references/dependency.md
- skills/rust/references/quality-gate.md

Compromis assumé de cette configuration : l'homogénéité et la lisibilité humaine priment sur l'optimisation du contexte ; le routing par situation passe par le point d'entrée de l'écosystème plutôt que par des skills séparés par langage.
