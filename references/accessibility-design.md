## Accessibility Design

**Applies to:** every design task that renders UI — semantic structure,
screen-reader support, focus management, contrast, and target sizes — built
into the design before the UI is considered complete. WCAG 2.2 AA is the
baseline, not a stretch goal.

**Tier:** reference

---

### 1. Rule

Design accessible by default: semantic structure, visible and ordered focus,
keyboard-complete flows, WCAG 2.2 AA contrast, and no meaning conveyed by color
alone. Accessibility is a property of the design, not a pass that happens
after the visual is done.

### 2. Why this matters (long-term cost of getting it wrong)

- An inaccessible pattern found in review (a keyboard trap, an unlabeled
  modal) requires rebuilding the interaction, not tweaking a style — the
  retrofit costs more than building it right.
- Keyboard and assistive-tech users are blocked outright by focus traps and
  missing labels; they hit a wall with no error message, and the abandonment
  is silent.
- Low contrast and tiny targets fail automated checks that block CI later, or
  quietly exclude a large share of users from day one.
- Color-only indicators are meaningless to the color-blind and often carry no
  semantic role; the product is unusable for people who would otherwise be
  loyal users.

### 3. Decision checklist

- [ ] Is the structure semantic (native `<button>`, `<a>`, `<nav>`, ordered
      headings) rather than `div` + click handler?
- [ ] Can the entire flow be completed with the keyboard alone, with a visible
      focus indicator at every step?
- [ ] Does every control have an accessible name (visible label, `aria-label`,
      or associated text)?
- [ ] Is body text contrast ≥ 4.5:1, large text ≥ 3:1, and non-text UI ≥ 3:1,
      and is no meaning conveyed only by color?
- [ ] Are target sizes ≥ 24×24px (44×44px preferred) and is text reflowable
      at 200% zoom without loss?
- [ ] Is there a focus-visible indicator and a `prefers-reduced-motion`
      fallback for any motion in the design?

### 4. Default pattern

1. **Design the semantics into the structure.** Headings in a real order
   (h1 → h2 → h3), one h1 per view, landmarks for nav/main. Native elements
   for interaction; ARIA only where HTML can't express the pattern. Reaching
   for `role` before native elements is a smell.
2. **Name every control.** A visible label, or `aria-label` when a visible
   label is impossible; icon-only buttons always have an accessible name.
   Status changes the user didn't trigger announce via `role="status"` /
   `aria-live`.
3. **Focus is designed, not accidental.** Tab order matches visual order;
   focus moves into a dialog on open and returns to the trigger on close;
   every modal has an `Escape` path and no trap without one. Focus is visible
   at all times (a non-text contrast check, ≥ 3:1 against adjacent color).
4. **Contrast from the palette, not from a guess.** Body 4.5:1, large text
   3:1, non-text (icons, focus rings, state borders) 3:1 — computed from the
   actual token pairs (see `color.md`). Use the color-pair check in
   `all-you-need-skill` `references/design/accessibility.md`.
5. **Never color-only.** Every status also carries text, an icon, or a shape.
   Error message under the field, not just a red border.
6. **Keyboard + touch floors.** Targets ≥ 24×24px (44×44px preferred), spaced
   so they don't touch; text reflows at 200% zoom with no horizontal scroll;
   any motion has a `prefers-reduced-motion` fallback.
7. **Verify before done.** Run an automated check (e.g. axe) and a keyboard
   walkthrough of every flow; fix failures in the same change (see
   `all-you-need-skill` `core/verification.md`).

### 5. When the default doesn't apply

- **Explicit non-UI scope** — an API-only change with no rendered output; this
   file doesn't engage until a UI surface exists.
- **Hard constraint — platform without keyboard events** — a touch-only kiosk
   where keyboard access is genuinely inapplicable; note the constraint, don't
   silently skip.
- **Explicitly scoped internal tool** — a single-power-user automation where
   the user waived screen-reader support in writing; still keep labels and
   contrast — they're nearly free.

### 6. Red flags (stopgap smells specific to this file)

- `div onClick` where a `<button>` would do, or unlabeled icon buttons.
- Focus invisible, or lost entirely during keyboard navigation.
- Status shown only as color (red border, red text) with no text or icon.
- A modal with no focus management and no Escape handler.
- "We'll run the accessibility pass later" with no pass scheduled.
- Targets under the minimums, or motion with no reduced-motion fallback.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "shipping the custom dropdown as a styled
   `div` without ARIA roles or keyboard support."
2. Name the specific cost of not fixing it: e.g. "keyboard and screen-reader
   users cannot operate it at all, and the fix is a rewrite of the control's
   interaction layer, not a style change."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "replace the `div` dropdown with an accessible pattern — owner: [name],
   trigger: the control ships or the next accessibility check runs."

### 8. Cross-references

- Depends on: `color.md` and `typography.md` — contrast and size floors come
   from the tokens.
- Depends on: `interaction-and-states.md` — keyboard flow, focus, and states
   are designed here first, then verified by this file.
- Depends on: `form-design.md` — labels, autocomplete, and error
   announcements live in the form rules.
- See also: `responsive-and-mobile.md` — target sizes and reflow are shared
   requirements.
- See also: `all-you-need-skill` `references/design/accessibility.md` for the
   full WCAG checklist.
- Escalates to: `all-you-need-skill` `core/verification.md` when a screen
   can't be keyboard-verified before it ships.
