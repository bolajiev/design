## Interaction and States

**Applies to:** any design task that defines how a user moves through or acts
on a UI — flows, transitions, UI states (empty/loading/error/content), action
feedback, motion, and affordances.

**Tier:** reference

---

### 1. Rule

Every user action produces a visible, truthful response, and every screen that
can be in more than one state is designed for all of them before it's done.
Design the flow as a sequence of states with named triggers, not as static
frames, and let the interaction respond fast and truthfully — never silently.

### 2. Why this matters (long-term cost of getting it wrong)

- A happy-path-only UI ships broken-looking empty, loading, and error states;
  users report the whole app as buggy and trust drops even when the main flow
  works.
- Actions with no visible feedback make users double-submit or assume failure;
  that corrupts data and charges twice.
- Motion that is slow, random, or decorative makes the UI feel heavy and
  delays every task; bad motion is worse than no motion.
- A missing undo/confirmation on a destructive action converts one click into
  permanent data loss that no later fix can recover.

### 3. Decision checklist

- [ ] Can I draw this view as a state machine — empty, loading, error, partial,
      content — with the trigger for each transition?
- [ ] Does every action respond in under ~300 ms with visible feedback, then a
      definitive success or failure result?
- [ ] Are destructive or irreversible actions protected (confirmation or undo
      with a visible window)?
- [ ] Is motion functional (direction, state change, focus) and fast, with
      respect for reduced-motion settings?
- [ ] Does every element have one job and one affordance — buttons look
      pressable, links look clickable, static text never looks interactive?

### 4. Default pattern

1. **Model every view as a state machine.** Name each state, its trigger, and
   what it renders:

```
state empty    : "No alerts yet" + primary action (Create / Refresh)
state loading  : skeleton or spinner, layout stable (no layout shift)
state error    : what failed, why (one line), retry; same URL
state partial  : content + an inline "failed to load 2 of 10" + retry
state content  : data with the primary action reachable above the fold
```

2. **Every action responds fast and truthfully.** Disable the control while
   processing, show a pending state, then a definitive success or error
   result. Never a silent "did it work?" — a result that doesn't surface is a
   bug (see `all-you-need-skill` `references/quality/observability.md`).
3. **Standard states for every control.** Default, hover/focus, active/pressed,
   disabled, loading, error — each defined once in the component
   (`design-tokens-and-systems.md`), so screens inherit them instead of
   reinventing per screen.
4. **Protect the irreversible.** Confirmation dialog naming the consequence, or
   undo with a visible timer, for deletes, bulk/destructive actions, and
   anything that costs money.
5. **Motion is functional and fast.** 150–300 ms; animate only what changed and
   the direction of travel (list → detail slides forward, back returns);
   respect `prefers-reduced-motion` by collapsing to fades or none. Decorative
   animation is last, not part of the states.
6. **Keep context while transitioning.** Returning restores scroll position,
   filters, and selection. Progressive disclosure hides advanced options
   without removing them.
7. **Use patterns the user already knows.** Standard controls over invented
   gestures; a novel interaction needs a stated reason in the spec.

### 5. When the default doesn't apply

- **Explicit demo/throwaway scope** — the user confirmed only the happy path
  will be shown; states may be stubbed, but the omission is stated in the spec.
- **Internal tool, single expert operator** — the user explicitly asked for
  terse, keyboard-only feedback; speed over hand-holding is fine when stated.
- **Hard constraint — platform limits** — a framework that can't do skeletons
  or focus management cleanly; implement what's possible and record the gap.

### 6. Red flags (stopgap smells specific to this file)

- Screens built happy-path-only with no empty or error state drawn.
- A control with no visible pending/disabled state during processing.
- "The API never fails" as a reason to skip the error state.
- Motion that's slow, decorative, or re-animates the whole screen.
- A destructive action with no confirmation or undo.
- No affordance difference between a button and a label that navigates.
- Focus lost or invisible during keyboard navigation (see
  `accessibility-design.md`).

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "shipping the empty and error states as
   plain text until the data layer is finalized."
2. Name the specific cost of not fixing it: e.g. "users hitting an unhandled
   failure see a frozen screen and file bugs, and the empty state has no
   guided first-run, so onboarding stalls."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "replace text-only empty/error states with guided states — owner: [name],
   trigger: data layer ships or the first user hits the error path."

### 8. Cross-references

- Depends on: `information-architecture.md` — the flow this state machine
  encodes.
- Hands off to: `design-tokens-and-systems.md` — control states become
  component API.
- See also: `motion-and-animation.md` — transitions and feedback motion serve
  these states; the motion decision sequence gates when feedback animates.
- See also: `form-design.md` — field-level states and validation are a
  specialization of this file.
- See also: `accessibility-design.md` — keyboard, focus, and reduced motion are
  part of the same build.
- See also: `all-you-need-skill` `references/design/interaction-design.md` for
  the process-level state rules.
