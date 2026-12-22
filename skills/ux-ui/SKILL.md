---
name: ux-ui
description: "Design and control interface quality, framework-agnostic — user journey, visual hierarchy, states (empty/loading/error), accessibility, density, design system. Use as soon as a feature has a user-facing surface: in design via plan, in control via review or audit, before writing UI code. Inspired by ui-ux-pro-max-skill."
---

# Skill: UX/UI (interface quality, agnostic)

Role: decide interface quality before it is coded, and control it after. Philosophy: `ponytail` skill — the smallest design that does the job; accessibility is never on the chopping block.

## In design (via plan)

1. **Journey**: who does what, in how many steps. The shortest version wins; each additional step must justify itself.
2. **Hierarchy**: one primary action per screen; other actions are secondary or hidden.
3. **States**: each screen has empty, loading, error, partial states. Design the four, otherwise they will be improvised.
4. **Accessibility (non-negotiable)**: AA contrasts, visible focus, keyboard navigation, labels on every input, touch target sizes.
5. **Feedback**: every user action has an immediate visible response (optimistic or spinner, never silence).
6. **Coherence**: reuse existing design system components, tokens and patterns before introducing new ones (`ponytail` ladder).
7. **Content**: written texts (labels, errors, helps); no lorem ipsum or technical placeholder.

## In control (via review / audit)

- Is the implemented journey the designed one?
- Do the four states exist and are they reachable?
- Accessibility checklist re-passed on the real screen (rendered, not just code).
- Density: does the screen do more than the requested task? What is not required is flagged to cut.
- Verdict: what is well done, then findings with location and concrete correction.

## Deliverable in design

A short specification: journey, screens, the four states per screen, design system components and tokens to reuse, and one line on what is voluntarily discarded.
