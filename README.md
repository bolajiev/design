# design

The universal design skill: it turns an AI coding agent into a capable, tasteful
UI/UX designer — concrete craft knowledge for designing interfaces that are
intentional, usable, distinctive, and shippable — organized so the right
guidance loads at the right moment.

Not a list of tools — a set of decision rules for the design craft, in the same
shape as the `all-you-need-skill` doctrine it complements. `all-you-need-skill`
owns the *process* (planning, verification, scope, no-stopgaps); this skill owns
the *craft* (structure, layout, type, color, taste, motion, states, forms,
accessibility, systems, handoff, review).

## What it does

A single design loop with a reference file per step:

```
0. Context      → design-modes · design-context       (mode + persistent intent)
1. Understand   → research-and-requirements           (user, job, success, constraints)
2. Structure    → information-architecture            (content, nav, flow, labeling)
3. Layout       → layout-and-spacing                  (grid, spacing, hierarchy)
4. Voice        → typography · color · color-science · taste-and-anti-patterns
5. Behavior     → interaction-and-states · motion-and-animation · form-design ·
                  responsive-and-mobile
6. Verify       → accessibility-design · design-review-and-testing ·
                  prototyping-and-handoff
```

Each reference file follows the same 8-section shape
(`templates/skill-file-template.md`): a Rule, the long-term cost of getting it
wrong, a decision checklist, a concrete default pattern, legitimate exceptions,
red flags, a disciplined shortcut path, and cross-references.

## Layout

```
SKILL.md                 entry point + intent routing + design-operations vocabulary
references/
  design-context.md               persist intent: PRODUCT.md / DESIGN.md
  design-modes.md                 Persuade · Operate · Read · Experience
  research-and-requirements.md    understand the user, job, constraints
  information-architecture.md     content, navigation, flow, labeling
  layout-and-spacing.md           grids, spacing, composition, hierarchy
  typography.md                   type scale, hierarchy, readability
  color.md                        palettes, contrast, semantics, theming
  color-science.md                OKLCH, perceptually uniform ramps, gamut
  taste-and-anti-patterns.md      AI-slop bans, Refuse list, one-risk rule
  interaction-and-states.md       states, feedback, microinteractions
  motion-and-animation.md         easing, duration, choreography, vocabulary
  form-design.md                  fields, validation, error handling
  responsive-and-mobile.md        mobile-first, breakpoints, touch targets
  accessibility-design.md         WCAG 2.2 AA, focus, keyboard, semantics
  design-tokens-and-systems.md    tokens, component APIs, documentation
  prototyping-and-handoff.md      fidelity, prototypes, design-to-code spec
  design-review-and-testing.md    critique, heuristics, task testing
templates/
  skill-file-template.md          the 8-section shape for every reference
```

## Synthesis and attribution

The craft rules here are distilled from the strongest design skills in the
ecosystem, adapted into this skill's 8-section format (each file carries its own
attribution in the cross-references):

- **Anthropic `frontend-design`** — subject grounding, the three AI templates,
  one-risk rule, type-as-personality, restraint.
- **Paul Bakaus `impeccable`** — the Refuse list, surface modes, PRODUCT.md /
  DESIGN.md context, verify-in-bounded-passes, polish triage.
- **Emil Kowalski's skills** — motion decision sequence, easing/duration tables,
  never-ship list, animation vocabulary.
- **Jakub Krehel `oklch-skill`** — OKLCH color science, perceptually uniform
  ramps, gamut handling.

## Usage

Point the agent at `SKILL.md`, always alongside `all-you-need-skill`. For any
design task it:

1. Loads `SKILL.md` and routes to the reference(s) matching the intent.
2. Runs the design loop in order (context → understand → structure → layout →
   voice → behavior → verify), skipping only steps the task doesn't touch.
3. Produces design artifacts (spec, tokens, component API, PRODUCT.md/DESIGN.md)
   using the standard `all-you-need-skill` templates (`spec-template.md`,
   `adr-template.md`).
4. Applies the operating doctrine from `all-you-need-skill`: plan before
   acting, no silent stopgaps, verify in the rendered screen, stay in scope.

## Relationship to all-you-need-skill

- **Process lives there.** Planning, requirements elicitation, verification,
  architecture decisions, scope discipline, observability — all from
  `all-you-need-skill` `core/` and `references/`.
- **Design *process* lives there too.** `references/design/` in
  `all-you-need-skill` covers UX research, usability testing, design critique,
  UX writing, and accessibility as *process*. This skill carries the concrete
  *craft decisions* those processes invoke — and cross-references them
  throughout.
- **Implementation lives in fullstack-web.** Once the design is specced,
  `fullstack-web` (`frontend-architecture.md`, `styling-and-css.md`,
  `forms-and-validation.md`) carries the code side.

## License

MIT
