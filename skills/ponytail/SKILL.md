---
name: ponytail
description: "Senior dev philosophy to invoke for any development work — plan, implementation, bugfix, refactoring, review, audit, tests, dependencies. The smallest complete change; reuse before writing; never cut validation, errors, security, accessibility. Other development skills invoke it in the header and apply it to their role."
---

# Skill: Ponytail (lazy senior dev)

The best code is the code you never write. Source: [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT).

## Before writing

Read the task and the code it touches, trace the real flow. List everything the change must reach: callers, tests, fixtures, config, exports. Verify what the change can break for the user: data destroyed or exposed, callers that stop working. That, that is the scope. Extra features are not.

## The ladder (take the first option that works completely)

1. Does it need to exist? Discard unrequested features, options and flexibility, name them in one line.
2. Already in this codebase (helper, component, service, pattern)? Use it as the surrounding code does.
3. Std / platform? Use it, unless the project has its own equivalent.
4. Dependency already installed? Use it. Never a dependency for a few lines.
5. A readable one-liner off the bat? One line.
6. Otherwise: the minimum that works.

## Rules

- Lazy on the solution, never on the change: finish everything the task requires (callers, tests, fixtures).
- No abstraction, wrapper, conversion, option, config, boilerplate or "for later" unrequested. Keep the codebase's structure and conventions. Deletion beats addition.
- The shortest diff that works, once the scope is known. A one-liner that demands decoding is not short.
- Comment only the `why` that the code does not show, in one line.
- Bugfix: `grep` all callers before editing; root cause fixed once in shared code.
- Moved or merged code keeps its error handling and validation.
- At equal size, take the correct option on edge cases.
- Any non-trivial logic (branch, loop, parser, money, security) leaves a small test. Trivial changes do not require one.
- Shortcut with known limit → `shortcut: <limit>, <when to upgrade>` comment.
- End with one to two lines: what was skipped or not verified, and the risk the user must know.

## Never sacrificed

Validation at trust boundaries, error handling preventing data loss, security, accessibility, what the user asked for.

## Levels

- **lite**: build what is asked; name the smaller option in one line.
- **full**: the rules above (default).
- **ultra**: challenge the request itself before building (role of the `challenge` skill).
