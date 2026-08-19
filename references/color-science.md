## Color Science

**Applies to:** any design task that builds or modifies a color system — palette
generation, color conversion, contrast, theming, and gamut handling — the
mathematics under the color decisions in `color.md`.

**Tier:** reference

---

### 1. Rule

Build palettes in a perceptually uniform space — OKLCH — so equal lightness
steps look equal and hue stays stable across the ramp. Adjust contrast with the
lightness (L) channel, never by fudging chroma, and always handle gamut
boundaries with fallbacks.

### 2. Why this matters (long-term cost of getting it wrong)

- HSL's `lightness: 50%` varies wildly by hue, so ramps built in HSL look
  uneven and drift toward purple as lightness changes — a "gradient" users
  perceive as broken.
- Hue drift over 10° across a palette's steps reads as a color change, not a
  shade; the palette looks uncoordinated and gets rebuilt from scratch.
- Contrast that's fixed by tweaking chroma or by "looks fine" fails the WCAG
  floors on real pairs; the accessibility retrofit touches every color.
- High-chroma values outside the sRGB gamut silently clip in browsers without a
  fallback — the color ships as a slightly different, usually duller, version
  of what was designed.

### 3. Decision checklist

- [ ] Am I working in OKLCH (`oklch(L C H)`) rather than hex/HSL for palette
      decisions?
- [ ] Is hue constant across each palette ramp (≤ 10° spread), with chroma as
      a percentage of each hue's maximum rather than an absolute value?
- [ ] Are lightness steps perceptually even, and does the light/dark boundary
      follow the L thresholds rather than eyeball guesses?
- [ ] Is contrast adjusted via the L channel (chroma has negligible effect)?
- [ ] Are gamut boundaries handled — high-chroma colors clamped and P3 colors
      wrapped in an sRGB fallback?
- [ ] Is dark mode derived from the light palette by reversing the L mapping,
      not hand-picked per screen?

### 4. Default pattern

1. **Use OKLCH as the working space and the output format:**

```
oklch(L C H / alpha)      L 0–1 (lightness, perceptually uniform)
                          C 0–~0.4 (chroma; 0 = gray)
                          H 0–360 (hue angle)
oklch(0.637 0.237 25.331) — a warm red
Format: L and C 3 decimals, H up to 3, drop trailing zeros, slash for alpha.
Browser support: Baseline 2023, 96%+ coverage.
```

2. **Build ramps with the OKLCH rules:**

```
Light/dark boundary : L > 0.6 = light background → use dark text
Light bg text       : foreground L < 0.45 when background L > 0.85
Dark bg text        : foreground L > 0.75 when background L < 0.25
Hue drift threshold : > 10° spread across a ramp = visible drift
Chroma              : use the SAME % of each hue's max chroma for equal vividness,
                      never the same absolute C across different hues
```

3. **Fix contrast with L, not C or H.** To lift a failing pair, move the
   foreground's L toward the opposite side of the boundary (WCAG 4.5:1 normal,
   7:1 AAA, or APCA |Lc| ≥ 60). Chroma has negligible effect on contrast —
   don't desaturate to pass.
4. **Handle gamut before shipping.** Not every oklch value maps to displayable
   sRGB; clamp high-chroma colors to the max chroma for their L/H, and wrap P3
   colors in `@media (color-gamut: p3)` with an sRGB fallback first.
5. **Derive dark mode, don't hand-pick it.** Reverse the L mapping of the light
   palette with hues and chroma kept constant, then re-verify the text pairs.
6. **Convert existing hex/HSL systems** in bulk to oklch, keeping the semantic
   mapping from `color.md`; ship the conversion as a diff-friendly before/after
   table so each change is independently reviewable.

### 5. When the default doesn't apply

- **Locked brand system** — the user provides exact hex/CMYK brand colors; keep
   them as the source of truth and convert them to oklch for the ramp, auditing
   the ramps against the thresholds above.
- **Hard constraint — no OKLCH support** — a target that can't render oklch;
   design in oklch, convert to the target space with the same L/C/H logic, and
   record the constraint.
- **External design system tokens** — the system's tokens are already defined
   (e.g. Tailwind v4 `@theme`); consume them, converting values to oklch where
   the platform allows.

### 6. Red flags (stopgap smells specific to this file)

- Hex/HSL palettes built with lightness that visibly varies by hue.
- Hue drift > 10° across a ramp (a "blue" ramp that goes purple at one end).
- The same absolute chroma used across different hues (uneven vividness).
- Contrast "fixed" by desaturating instead of moving lightness.
- High-chroma colors shipped with no gamut check, or P3 with no sRGB fallback.
- Dark mode hand-picked per screen instead of derived from the light palette.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "keeping the palette in HSL with drifted
   hues until the color science pass."
2. Name the specific cost of not fixing it: e.g. "the ramps read uneven and
   hue-drifted, contrast fails on real pairs, and converting later touches
   every color in the token set."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "rebuild palettes in oklch with constant hue and % chroma — owner: [name],
   trigger: the token set grows beyond one accent color or the design is
   reviewed."

### 8. Cross-references

- Depends on: `color.md` — the semantic palette this science builds; the
  contrast floors are the same WCAG numbers.
- Depends on: `design-tokens-and-systems.md` — converted values land as tokens.
- See also: `accessibility-design.md` — contrast verification is the check on
  the L adjustments.
- See also: `all-you-need-skill` `references/design/visual-design.md` for the
  process-level palette rules.
- Source inspiration: Jakub Krehel `oklch-skill` — adapted into this skill's
  8-section format.