---
name: design
description: >-
  The universal design skill: designing and building UI/UX that is intentional,
  usable, and distinctive. Covers research and requirements, information
  architecture, layout and spacing, typography, color, color science (OKLCH),
  interaction and states, motion and animation, form design, responsive/mobile,
  accessibility, design tokens and systems, surface modes, taste and
  anti-patterns, persistent design context, prototyping and design-to-code
  handoff, and design review and testing. Use when the task is to design a
  screen, flow, component, or visual system, or to build UI that must look
  intentional, work well, and not read as templated. Routes to per-concern
  reference files. Complements the all-you-need-skill doctrine (planning,
  verification, scope, no-stopgaps); this skill carries the design-craft
  knowledge, all-you-need-skill carries the process.
---

# UI/UX Design

The universal design skill: knowledge for designing and building interfaces
that are intentional, usable, distinctive, and shippable. Load this skill when
the task is UI/UX design — a new screen, a flow, a form, a design system, a
visual pass, a motion pass, or any interface that must look deliberate, work
for a real user, and not read as AI-generated. Load `all-you-need-skill`
alongside it for the operating doctrine (plan, verify, no stopgaps, scope
discipline).

This skill synthesizes the strongest design craft from the ecosystem — the
anti-patterns of Anthropic's frontend-design and Paul Bakaus' impeccable, the
motion rules of Emil Kowalski's skills, the OKLCH color science of Jakub
Krehel's skill — distilled into this skill's 8-section reference format, with
attribution in each file.

## When to load

Load when the user asks to design, build, or improve a user interface —
wireframes, mockups, layout, color and typography, component design, responsive
behavior, interaction states, accessibility, design-to-code handoff, or a
design review. Also load when the deliverable is a written design artifact
(spec, tokens, component API) rather than code.

## Design loop

Run this loop for every design task; the reference files carry the details for
each step.

```
0. Context      → name the mode + write/read the design context  (design-modes ·
                                                                    design-context)
1. Understand   → name the user, job, constraints                (research-and-requirements)
2. Structure    → organize content, navigation, flow             (information-architecture)
3. Layout       → grid, spacing, hierarchy                       (layout-and-spacing)
4. Voice        → type, color, color science, taste              (typography · color ·
                                                                    color-science ·
                                                                    taste-and-anti-patterns)
5. Behavior     → states, motion, forms, responsive              (interaction-and-states ·
                                                                    motion-and-animation ·
                                                                    form-design ·
                                                                    responsive-and-mobile)
6. Verify       → accessibility, review, test, hand off          (accessibility-design ·
                                                                    design-review-and-testing ·
                                                                    prototyping-and-handoff)
```

## Intent Routing

Match the intent to a row, then read the reference file before acting. When
several apply, read the files for every concern the task touches.

| Intent | Reference |
|---|---|
| Naming the user, their job, and the constraints before designing; requirements elicitation | [`references/research-and-requirements.md`](./references/research-and-requirements.md) |
| Naming the surface mode (Persuade / Operate / Read / Experience) and what it demands | [`references/design-modes.md`](./references/design-modes.md) |
| Persisting design intent across sessions (PRODUCT.md / DESIGN.md) | [`references/design-context.md`](./references/design-context.md) |
| Organizing content, navigation, screens, and flows; labeling | [`references/information-architecture.md`](./references/information-architecture.md) |
| Layout, grids, spacing scales, composition, and visual hierarchy | [`references/layout-and-spacing.md`](./references/layout-and-spacing.md) |
| Type scales, hierarchy, pairing, readability | [`references/typography.md`](./references/typography.md) |
| Color palettes, contrast, semantics, theming | [`references/color.md`](./references/color.md) |
| Color science — OKLCH, perceptually uniform ramps, gamut, contrast math | [`references/color-science.md`](./references/color-science.md) |
| Aesthetic direction, anti-patterns, AI-slop detection, one-risk rule | [`references/taste-and-anti-patterns.md`](./references/taste-and-anti-patterns.md) |
| Interaction behavior, UI states, feedback, microinteractions | [`references/interaction-and-states.md`](./references/interaction-and-states.md) |
| Motion and animation — easing, duration, choreography, vocabulary | [`references/motion-and-animation.md`](./references/motion-and-animation.md) |
| Form layout, fields, validation, and error handling | [`references/form-design.md`](./references/form-design.md) |
| Mobile-first layout, breakpoints, touch targets | [`references/responsive-and-mobile.md`](./references/responsive-and-mobile.md) |
| WCAG accessibility, focus, keyboard, semantic structure | [`references/accessibility-design.md`](./references/accessibility-design.md) |
| Design tokens, component APIs, design systems, documentation | [`references/design-tokens-and-systems.md`](./references/design-tokens-and-systems.md) |
| Fidelity levels, prototypes, and the design-to-code handoff spec | [`references/prototyping-and-handoff.md`](./references/prototyping-and-handoff.md) |
| Critiquing a design, heuristic review, usability testing, visual regression | [`references/design-review-and-testing.md`](./references/design-review-and-testing.md) |

## Design operations

A shared design vocabulary for directing a pass. Match the operation to the
reference that carries its rules.

| Operation | Meaning | Route to |
|---|---|---|
| `shape` | Plan UX/UI before writing code | `information-architecture` → `design-modes` |
| `audit` | Technical quality checks (a11y, perf, responsive) | `accessibility-design` · `responsive-and-mobile` |
| `critique` | UX design review with heuristic scoring | `design-review-and-testing` |
| `polish` | Final quality pass before shipping | `design-review-and-testing` · `taste-and-anti-patterns` |
| `distill` | Strip to essence, remove complexity | `taste-and-anti-patterns` · `layout-and-spacing` |
| `bolder` / `quieter` | Amplify or tone down a design | `design-modes` · `taste-and-anti-patterns` |
| `typeset` | Fix fonts, hierarchy, sizing | `typography` |
| `colorize` | Add strategic color | `color` · `color-science` |
| `animate` | Add purposeful motion | `motion-and-animation` |
| `clarify` | Improve UX copy and labels | `all-you-need-skill` `references/design/ux-writing.md` |
| `harden` | Error states, edge cases, i18n | `interaction-and-states` · `form-design` |
| `extract` | Pull reusable tokens/components into the system | `design-tokens-and-systems` |
| `adapt` | Fit different devices/screens | `responsive-and-mobile` |

## Operating rules (from all-you-need-skill)

This skill is design knowledge; the doctrine lives in `all-you-need-skill`.
Before acting on any reference above, apply its rules:

1. **Plan before you act** — output a structured plan before any file-modifying
   or network command (`core/agent-loop.md`).
2. **No stopgaps** — name, cost, and track any shortcut with an owner and a
   trigger (`core/architecture-decisions.md`, `templates/adr-template.md`).
3. **Verify, don't assume** — render and check the design in the browser or
   against the spec; don't declare it works (`core/verification.md`).
4. **Stay in scope** — every change traces to the request
   (`core/scope-discipline.md`).
5. **Treat the user as the product owner** — check in on choices that are
   expensive to reverse (brand, structure, accessibility waivers) and state
   assumptions (`core/ambiguity-resolution.md`).

## What this skill does not cover

- Process/doctrine (planning, verification, decision records, scope) — see
  `all-you-need-skill`.
- Research and testing *process* — see `all-you-need-skill`'s
  `references/design/` tier (`ux-research.md`, `usability-testing.md`,
  `design-critique.md`, `ux-writing.md`, `accessibility.md`) for the process
  side; this skill's references carry the concrete craft and decision rules.
- Mechanical design detection — deterministic linting of UI code for
  anti-patterns is best done by a tool (e.g. `npx impeccable detect`); this
  skill carries the *judgment* rules those tools encode, not the tooling.
- Frontend implementation details (components, state, CSS delivery) — see the
  `fullstack-web` skill (`frontend-architecture.md`, `styling-and-css.md`).
