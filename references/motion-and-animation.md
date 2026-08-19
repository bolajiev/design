## Motion and Animation

**Applies to:** any design task that adds, reviews, or modifies motion — the
animation decision sequence, easing and duration choices, choreography, and the
vocabulary to name and direct motion precisely.

**Tier:** reference

---

### 1. Rule

Motion is purposeful, fast, and sparse. Decide in order: should it animate at
all (frequency gate), what is its purpose, what is the cheapest tool, which
properties, which curve and duration, how it interrupts and exits, and reduced
motion — and if you can't name a purpose, don't animate.

### 2. Why this matters (long-term cost of getting it wrong)

- Wrong ingredients sink an otherwise good interface: `ease-in` on an entrance
  starts slow exactly when the user is watching, and a 400ms dropdown feels
  sluggish where a 180ms one feels responsive.
- Animating frequently-seen elements (a command palette toggled 100× a day) is
  noise that wears out in a week; the animation becomes the complaint.
- Scattered, identical entrances ("everything fades in the same way") are the
  #1 tell of AI-generated design — more motion than necessary reads as slop.
- Animating `width`/`height`/`top`/`left` forces layout and paint every frame,
  dropping frames and making the interface feel broken on real hardware.

### 3. Decision checklist

- [ ] Does the frequency gate pass — and is a keyboard-initiated or 100+/day
      action being animated (a disqualifier)?
- [ ] Can I name the purpose in one word — feedback, spatial consistency,
      state indication, preventing a jarring change, explanation, or delight?
- [ ] Is the tool the cheapest that works — CSS transition/`@starting-style`,
      CSS animation, WAAPI, or a spring library?
- [ ] Do I animate only `transform` and `opacity` (plus `clip-path` where
      needed), never layout properties?
- [ ] Is the easing correct (ease-out on enter/exit, ease-in-out on movement,
      linear for constant motion) and the duration under 300ms for UI?
- [ ] Is the animation interruptible, does it exit the way it entered, and do
      `prefers-reduced-motion` + hover/pointer gating ship with it?

### 4. Default pattern

1. **Run the sequence in order — steps 1 and 2 gate everything.**

```
1. Frequency  → 100+/day or keyboard-initiated: NO ANIMATION. Stop.
               tens/day: near-imperceptible only.
               occasional (modals, drawers, toasts): standard.
               rare/first-time: the delight budget lives here.
2. Purpose    → name it (feedback · spatial consistency · state indication ·
               prevent jarring change · explanation · delight) or don't build.
3. Tool       → cheapest that works: CSS transition → @starting-style →
               CSS animation → WAAPI → spring library (for gestures/springs).
4. Properties → transform + opacity only. Never scale(0) — start 0.9–0.97.
               transform-origin at the trigger for popovers/dropdowns.
5. Easing     → enter/exit: ease-out · on-screen movement: ease-in-out ·
               hover/color: ease · constant: linear. NEVER ease-in on UI.
6. Duration   → button press 100–160ms · tooltip/popover 125–200ms ·
               dropdown/select 150–250ms · modal/drawer 200–500ms.
               UI stays under 300ms. Prefer strong custom curves.
7. Interrupt  → transitions (not keyframes) for anything fired twice a second;
               springs for gestures; exit the way it entered.
8. Reduce     → @media (prefers-reduced-motion: reduce) = gentler, not zero;
               gate hover with (hover: hover) and (pointer: fine).
```

2. **Use strong curves, not the built-in weak ones:**

```css
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);     /* strong ease-out for UI */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1); /* on-screen movement */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);  /* iOS-like drawer */
```

   Springs when motion is drag/gesture/lively: `{ type: "spring", duration: 0.5,
   bounce: 0.2 }` — keep bounce 0.1–0.3 and reserve it for playful/drag moments.

3. **Choreograph, don't scatter.** One authored moment per screen is stronger
   than five effects; stagger 30–80ms instead of everything-at-once; use
   direction-aware transitions (slide forward in, slide back out); keep spatial
   consistency so users never lose track of where things went.
4. **Name motion precisely.** Use the vocabulary — *stagger, crossfade, morph,
   shared-element transition, origin-aware, rubber-banding, ease-out, spring,
   parallax, scroll-reveal, press feedback* — so a motion request becomes an
   exact spec, not "make it fancy."
5. **Never ship these:** `transition: all`; `scale(0)`; `ease-in` on UI;
   built-in `ease-out` for a deliberate animation; animation on keyboard or
   100+/day actions; UI duration > 300ms without reason; keyframes on toasts or
   toggles; animating layout properties; motion `x`/`y`/`scale` shorthand under
   load; un-gated `:hover`; missing reduced-motion; everything entering at once.

### 5. When the default doesn't apply

- **Explicit marketing/explanation scope** — persuasive or educational surfaces
  earn longer, showier motion; the delight budget is the mode's currency (see
  `design-modes.md`).
- **Hard constraint — platform** — React Native/Expo or native: springs,
  gestures, and haptics replace CSS timing; keep the frequency gate and purpose
  rule unchanged.
- **Explicit ambient/artistic scope** — a portfolio or showcase where motion is
  the artifact; orchestration rules still apply, but "less is more" is relaxed
  by the brief.

### 6. Red flags (stopgap smells specific to this file)

- `ease-in` on an entrance, or `transition: all`.
- `scale(0)` entrances, or everything animating in the same way at once.
- Animation on keyboard shortcuts or frequently-used controls.
- UI motion over 300ms, or a dropdown that feels sluggish.
- Animating width/height/margin/top/left.
- No `prefers-reduced-motion` variant, or hover effects that fire on touch.
- Motion with no nameable purpose — "it looks cool" on a task surface.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "shipping the entrance animation with the
   default `ease-in` and a 400ms duration until the curve tokens exist."
2. Name the specific cost of not fixing it: e.g. "the animation starts slow and
   drags, reads as sluggish, and re-tuning every entry later touches every
   animated component."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "apply strong ease-out curves and ≤ 250ms durations across animated
   components — owner: [name], trigger: the motion token set ships or the
   animation is reviewed."

### 8. Cross-references

- Depends on: `interaction-and-states.md` — motion serves the state machine
  (feedback, transitions between states).
- Depends on: `design-modes.md` — how much motion the surface earns.
- See also: `accessibility-design.md` — reduced-motion is WCAG-required.
- See also: `design-review-and-testing.md` — motion is part of the review
  passes and the "one authored moment" check.
- See also: `all-you-need-skill` `references/design/interaction-design.md` for
  the process-level motion rules.
- Source inspiration: Emil Kowalski `animate` / `animation-vocabulary`
  (MIT) — adapted into this skill's 8-section format.