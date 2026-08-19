## Color

**Applies to:** any design task that chooses or uses color — building a
palette, assigning semantic meaning, setting contrast, theming, and every
place a color value appears on screen.

**Tier:** reference

---

### 1. Rule

Define a small, accessible palette and use it consistently: colors come from
tokens, text always meets the contrast floors, and no meaning is ever conveyed
by color alone. If two colors don't reach the required contrast, fix the pair —
don't waive it for "aesthetics."

### 2. Why this matters (long-term cost of getting it wrong)

- Raw hex values scattered through a project guarantee drift: the next screen
  re-invents "brand blue" slightly differently, and a rebrand touches every
  file by hand.
- Low-contrast text is a silent exclusion: color-blind and low-vision users are
  blocked without an error message, and automated accessibility checks will
  block CI later.
- Color-only status (red = failed) is meaningless to the color-blind and often
  carries no semantic role for assistive tech; the fix is a retrofit of every
  state, not a style tweak.
- A palette with no semantic mapping ("which green is success?") makes every
  screen choose its own meaning, so the product looks uncoordinated and states
  contradict each other.

### 3. Decision checklist

- [ ] Does every color come from a defined, small palette (tokens), with no
      literal hex in components?
- [ ] Does body text reach ≥ 4.5:1 and large text ≥ 3:1 contrast on every
      background it appears on?
- [ ] Is every color that carries meaning (success, error, warning, active)
      paired with a non-color indicator — text, icon, or pattern?
- [ ] Is there a documented semantic map (which token means what), and is
      light/dark theming planned as token swaps, not per-screen overrides?
- [ ] Is the palette verified against real color pairs, not assumed from
      appearance?

### 4. Default pattern

1. **Build a small palette as tokens.** Start minimal; expand only when a real
   need appears. Prefer building the ramp in a perceptually uniform space
   (OKLCH) so equal steps look equal and hue stays stable — see
   `color-science.md` for the math and thresholds:

```
bg-50         surface background
surface-100   cards, raised areas
border-200    hairline dividers
text-700      secondary text
text-900      primary text
accent-600    primary action, selected state
danger-600    destructive / error          -> always paired with an icon/text
success-600   positive confirmation        -> always paired with an icon/text
```

2. **Verify every text pair.** Body text ≥ 4.5:1, large text ≥ 3:1, non-text UI
   (icons, focus rings, borders carrying state) ≥ 3:1 — computed from the
   actual hex pairs (see `accessibility-design.md` for the check). If a pair
   fails, shift the token (darken/lighten), don't ship the violation.
3. **Map semantics once, in the tokens.** Success, error, warning, info, and
   the active/selected states each have exactly one token, used everywhere.
   Never define "a different red" for a second screen.
4. **Never rely on color alone.** Every state rendered with color also carries
   text, an icon, or a shape — error message under the field, a warning icon,
   a checkmark on success (see `interaction-and-states.md`).
5. **Theme as token swaps.** Light/dark (or brand variants) swap token values
   in one place; screens consume tokens, so theming never touches component
   files (see `design-tokens-and-systems.md`).
6. **Use accent sparingly.** One accent for the primary action and selection;
   the rest of the screen stays neutral so the accent means something.
   Decoration (gradients, shadows) is last, after hierarchy is solid (see
   `layout-and-spacing.md`).

### 5. When the default doesn't apply

- **Explicit brand spec** — the user provides brand colors; adopt them, but
   still verify the text pairs and build the semantic map, flagging any pair
   that fails the floors instead of silently shipping it.
- **Hard constraint — locked external system** — a design system (MUI, shadcn,
   etc.) with its own palette; consume its tokens and map semantics onto them,
   rather than duplicating the palette.
- **Explicit data-viz scope** — charts need a categorical palette; extend the
   system with a documented categorical token set that still meets the
   non-text contrast floors.

### 6. Red flags (stopgap smells specific to this file)

- Literal hex values in component files where a token exists.
- Body text that visually "looks fine" but fails the computed 4.5:1 check.
- Status conveyed only by color (a red border with no message).
- Two greens/reds used for the same meaning in different screens.
- A palette that grows one hex at a time with no semantic map.
- Dark mode implemented as per-screen color overrides instead of token swaps.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "using a couple of inline hex values for
   this screen instead of extracting the palette into tokens."
2. Name the specific cost of not fixing it: e.g. "the next screen copies these
   values, so unifying and theming later becomes a cross-screen retrofit that
   touches every file."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "extract screen colors into the token palette and verify contrast — owner:
   [name], trigger: a second screen uses the same color or the design is
   reviewed."

### 8. Cross-references

- Depends on: `typography.md` — contrast floors apply to the text sizes chosen.
- Hands off to: `design-tokens-and-systems.md` — the palette lives as tokens.
- See also: `color-science.md` — OKLCH, perceptually uniform ramps, and gamut
  handling under the same palette.
- See also: `accessibility-design.md` — the contrast checks are WCAG-required,
   and include non-text UI contrast.
- See also: `interaction-and-states.md` — states carry color + a non-color
   indicator.
- See also: `all-you-need-skill` `references/design/accessibility.md` for the
   full accessible-color checklist.
