# Vibe Agentic Harness — Personal Skills

Configuration of development skills registered in Vibe (Vibe Pro, Work mode). This document is the backup reference of the configuration; it describes each skill, its role, its references and the invocation chain. Cross-cutting philosophy: lazy senior dev (Ponytail), KISS, YAGNI, SOLID, domain-oriented architecture.

Last updated: December 22, 2026.

## Two-layer architecture

- Layer 1, generic roles: the role skills (challenge, plan, implement, review, audit, self-review) are language-agnostic. They orchestrate, route and apply protection rules. Technical detail does not live in these files.
- Layer 2, ecosystems: one entry point per ecosystem (rust, angular, python, vanillajs) contains situation-based routing and shared rules; procedural detail lives in reference files loaded on demand.
- Philosophy: the ponytail skill is the single source of truth for the senior dev vision. All other skills invoke it in one line; it is never duplicated.
- Interfaces: the ux-ui skill covers interface design and quality control, independently of the framework.

## Typical invocation chain (full stack Rust + Angular + Python + Vanilla JS)

1. challenge — frames the request before any plan.
2. plan — produces the plan, invokes the ecosystem reference (rust/angular/python/vanillajs) and ux-ui if user-facing surface.
3. Explicit user approval, mandatory.
4. implement — routes to the adapted reference of the ecosystem.
5. self-review — noise filter, local gate.
6. review — external read-only review, routes to the language's code review.
7. audit — on demand, on a code area.

The ponytail skill is loaded once and applied everywhere. No commit or push without explicit approval (confirmation-gate).

## Role skills

### challenge
Framing before planning. Reformulates the need, detects blocking ambiguities and scope creep, proposes a minimal scope. Read-only, no code, no writes. To invoke before plan on any non-trivial request. It is also the incarnation of Ponytail's "ultra" level: challenging the request itself.

### plan (Architect role)
Produces design plans, never implementation code. Read-only on sources. Steps: loading project context, routing to the ecosystem reference (rust/references/architecture-planning.md, angular/references/architecture.md, python/references/architecture-planning.md, vanillajs/references/architecture-planning.md), invoking ux-ui if the feature has a user-facing surface, invoking the dependency reference if a dependency is envisaged, read-only audit of existing code. Explicit approval mandatory: silence or an ambiguous response means do not continue. Approved plan → implement skill.

### implement (Developer role)
Implements and verifies, never plans. Input: an approved plan or a precise instruction; non-trivial task without plan → ask for plan. Routing: Rust → rust skill (feature-ddd by default, bugfix, refactoring, testing, dependency, quality-gate); Angular → angular skill; Python → python skill (feature-implementation, bugfix, refactoring, testing, dependency, quality-gate); Vanilla JS/TS → vanillajs skill (feature-implementation, bugfix, refactoring, testing, dependency, quality-gate); other language → project conventions. One step = one potential commit, repo green at each step, deviation from plan always reported. Complete quality gate before declaring done. Self-review mandatory before any external delivery. Final report ended by what was skipped or not verified, and the remaining risk.

### review (Reviewer role)
Re-reads in strict read-only: never a plan, code, correction, commit, merge. Diff collection via gh pr diff or git diff main...HEAD. Routing: Rust → rust/references/code-review.md; Angular → angular/references/review.md; Python → python/references/code-review.md; Vanilla JS/TS → vanillajs/references/code-review.md; user-facing surface → ux-ui control checklist. Reads the code the change touches, not just the diff, traces the real flow, also looks for what could be cut. Deliverable: verdict at top (approve / request changes / comment), findings by severity with file:line and suggestion, good decisions saluted, final lines on what was not verified.

### self-review
Re-reads its own diff before any external review. Lists the diff, verifies exact scope, passes the project blocking checklist (dependency flow, domain, services, infrastructure, presentation, cross-cutting, Ponytail reuse rule), verifies tests, passes the language's local gate, writes a report including what was skipped and the risk. Noise filter: saves review context.

### audit
Analyzes a code area, never corrects it. Step 0: map first (entry points, data flows, expected load), then rank findings by priority. Layer-by-layer examination, debt evaluation including over-engineering and dead code (deletion beats addition). Structured report: summary, findings by severity with file:line and suggestion, good practices observed, out-of-delivery leads. Strict read-only.

### confirmation-gate
Mandatory confirmation before any write action (files, branches, commits, PRs) on a repository, regardless of entry point. Scope presented, approval received, then executed identically. Relies on the user's protection reminder: repository modification requests are configuration requests, not commands to execute.

## Cross-cutting skills

### ponytail
Single source of the lazy senior dev philosophy, after DietrichGebert/ponytail (MIT). Content: the reuse ladder (does the need exist → already in the codebase → std/platform → installed dependency → one line → the minimum that works), the rules (lazy on the solution, never on the change; never an unrequested abstraction, option or "for later"; deletion beats addition; grep callers before a bugfix; moved code keeps its errors and validation; a small test for any risky logic; shortcuts marked `shortcut: <limit>, <when to upgrade>`; end with what was skipped and the risk), the never-sacrificed (validation at trust boundaries, error handling preventing data loss, security, accessibility, what the user asked for), and the lite / full (default) / ultra levels. All development skills invoke it in one line at the top of file. It does not execute alone: it is cited.

### ux-ui
Designs and controls interface quality, framework-agnostic. Inspired by nextlevelbuilder/ui-ux-pro-max-skill. In design (via plan): shortest journey, one primary action per screen, the four states (empty/loading/error/partial) designed from the start, non-negotiable accessibility (AA, focus, keyboard, labels, touch targets), immediate feedback of each action, reuse of the existing design system (Ponytail ladder), written texts. In control (via review/audit): implemented journey conformant, four states reachable, accessibility checklist on the real screen, density (what is not required is flagged to cut). Deliverable: a short, sparing specification.

## Ecosystem skills

### angular
Single entry point for any Angular V22+ work in a layered monorepo (clients > services > stores > features, one direction, no cycles). Routing: plan/scaffold → references/architecture.md; review → references/review.md; initialize/update config → references/init.md; user-facing surface → also invoke ux-ui. Shared rules: each layer manipulates only its data type (clients = DTOs, services/stores = models, features = view objects), signals everywhere (toSignal at the edge for legacy RxJS), Angular Material v22+ (never a custom design system), SCSS tokens only (no magic values), thresholds (coverage ≥ 70%, components ≤ 300 lines, functions ≤ 50 lines, OnPush everywhere), init merges and never overwrites existing config, never below Angular/Material v22 or Vitest v5.

### rust
Single entry point for any Rust work. Routing: plan/design → references/architecture-planning.md (6 steps, plan-format.md deliverable); implement a feature → references/feature-ddd.md (layer order, layer-checklists.md checklists); fix a bug/red test → references/bugfix.md (reproduce, locate faulty layer, regression test first); refactor without changing behavior → references/refactoring.md (baseline, atomic steps, public APIs); write tests → references/testing.md (UT vs IT, conventions per layer); Cargo dependency → references/dependency.md (justification, MSRV, minimal features, committed Cargo.lock); review a PR → references/code-review.md (6 steps, layer examination, verdict); quality gate/CI failure → references/quality-gate.md (fmt, clippy -D warnings, test, style, CI diagnostic). Shared rules: DDD layered architecture with strictly inward flow (UI → application → domain ← infrastructure), code goes in the most inner layer that concerns it, pure domain (zero external crate, thiserror tolerated), typed errors, never unwrap/expect outside tests on an error path, rename rather than adding #[allow], gate mandatory before any delivery, never a dependency for a few lines nor one that forces the domain or raises the MSRV.

### python
Single entry point for any Python work, **screaming architecture** (feature-based directories that reveal what the code does, suited for MCP servers). Routing: plan/design → references/architecture-planning.md (6 steps, plan-format.md deliverable); implement a feature → references/feature-implementation.md (feature order, feature-checklists.md checklists); fix a bug/red test → references/bugfix.md (reproduce, locate faulty feature, regression test first); refactor without changing behavior → references/refactoring.md (baseline, atomic steps, public APIs); write tests → references/testing.md (unit vs integration, pytest conventions); dependency → references/dependency.md (venv, requirements.txt, minimal pins); review a PR → references/code-review.md (6 steps, feature examination, verdict); quality gate/CI failure → references/quality-gate.md (pytest, mypy, ruff, style, CI diagnostic). Shared rules: screaming architecture — top-level directories named after features/use cases (`memories/`, `search/`, `sqlite_fts/`, `mcp_server/`), each self-contained (models + service + repository port + errors together), inward dependency flow (MCP → features → adapters), business feature models pure (zero external dependency), typed errors (custom exception classes), never bare except, gate mandatory before any delivery (pytest, mypy, ruff), never a dependency for a few lines nor one that forces business features, venv for isolation, requirements.txt pinned.

### vanillajs
Single entry point for any Vanilla JS/TS work with **Vite + TypeScript**, **screaming architecture** (feature-based directories that reveal what the code does). Routing: plan/design → references/architecture-planning.md (6 steps, plan-format.md deliverable); implement a feature → references/feature-implementation.md (feature order, feature-checklists.md checklists); fix a bug/red test → references/bugfix.md (reproduce, locate faulty feature, regression test first); refactor without changing behavior → references/refactoring.md (baseline, atomic steps, public APIs); write tests → references/testing.md (unit vs integration, Vitest conventions); dependency → references/dependency.md (npm, package.json, minimal pins); review a PR → references/code-review.md (6 steps, feature examination, verdict); quality gate/CI failure → references/quality-gate.md (tsc, ESLint, Prettier, Vitest, style, CI diagnostic). Shared rules: screaming architecture — top-level directories named after features/use cases (`counter/`, `todo-list/`, `api-client/`), each self-contained (model + controller + view + styles together), inward dependency flow between features (no circular imports), TypeScript strict mode (no `any` on business logic), typed errors, gate mandatory before any delivery (tsc, ESLint, Prettier, Vitest, Vite build), never a dependency for a few lines, Vite for build and dev server, native ES modules.

## Configuration history

- December 22, 2026: integration of the Ponytail philosophy into all development skills; creation of the ponytail reference skill; creation of the ux-ui skill (inspired by ui-ux-pro-max); merge of the three Angular skills (angular-architecture, angular-code-review, angular-init) into one reference-based angular skill; merge of the seven Rust skills (architecture-planning, feature-ddd, bugfix, code-review, dependency, refactoring, testing) into one reference-based rust skill; absorption of rust-quality-gate into Rust references; slimming of generic role skills into pure orchestration layer; creation of the python skill (pytest, venv, requirements.txt) for MCP server development; migration of the python skill to pure screaming architecture; creation of the vanillajs skill (Vite + TypeScript, Vitest, screaming architecture).
- Target structure: generic roles (challenge, plan, implement, review, audit, self-review, confirmation-gate) + unique philosophy (ponytail) + interface (ux-ui) + one entry point per ecosystem (rust, angular, python, vanillajs) with detail in references loaded on demand.

## Restoration notes

Skills live in the skills/ directory of the Vibe account (skills/ directory in the Work environment). Each skill is a folder with a SKILL.md in YAML frontmatter (name, description) followed by the Markdown body; references are Markdown files under references/ in the skill folder. To restore this configuration on a new account or clean machine: recreate the tree below and copy the bodies.

Tree:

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
- skills/python/SKILL.md
- skills/python/references/architecture-planning.md
- skills/python/references/plan-format.md
- skills/python/references/feature-implementation.md
- skills/python/references/feature-checklists.md
- skills/python/references/bugfix.md
- skills/python/references/code-review.md
- skills/python/references/refactoring.md
- skills/python/references/testing.md
- skills/python/references/dependency.md
- skills/python/references/quality-gate.md
- skills/vanillajs/SKILL.md
- skills/vanillajs/references/architecture-planning.md
- skills/vanillajs/references/plan-format.md
- skills/vanillajs/references/feature-implementation.md
- skills/vanillajs/references/feature-checklists.md
- skills/vanillajs/references/bugfix.md
- skills/vanillajs/references/code-review.md
- skills/vanillajs/references/refactoring.md
- skills/vanillajs/references/testing.md
- skills/vanillajs/references/dependency.md
- skills/vanillajs/references/quality-gate.md

Assumed compromise of this configuration: homogeneity and human readability take precedence over context optimization; situation-based routing goes through the ecosystem entry point rather than through separate per-language skills.
