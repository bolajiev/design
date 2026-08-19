## Responsive and Mobile

**Applies to:** any design task whose layout appears at more than one viewport
— breakpoints, fluid grids, touch targets, and the mobile-first ordering of
content.

**Tier:** reference

---

### 1. Rule

Design mobile-first and let layout scale up: content order and density are
decided for the narrow screen first, then extended with `min-width` breakpoints.
Every interactive target meets touch-size minimums, and nothing overflows or
gets hidden at any supported width.

### 2. Why this matters (long-term cost of getting it wrong)

- Desktop-only design breaks at the second viewport a real user has; the
  "mobile pass" becomes a redesign because every component was sized for one
  width.
- Tiny touch targets (links, icon buttons under 44px) cause mis-taps and
  frustration on touch devices; every mis-tap is a failed task.
- Content that reflows awkwardly (a five-column table squashed into a phone)
  forces users to zoom and pan, which they won't — they leave.
- Deciding mobile layout after desktop means the primary action often gets
  buried in the reflow; mobile-first forces the priority decision first.

### 3. Decision checklist

- [ ] Is the layout designed mobile-first, with desktop as an extension, not
      a separate design?
- [ ] Are breakpoints defined from content, at a small set of widths (e.g.
      640/768/1024), using `min-width`, with fluid grids rather than pixel
      patching per screen?
- [ ] Do interactive targets meet touch-size minimums — 44×44px preferred,
      24×24px absolute minimum — with enough spacing between targets?
- [ ] Is the primary action reachable without scrolling on mobile, and in
      thumb range for the common grip?
- [ ] Does everything render at the minimum supported width with no horizontal
      overflow, truncation, or hidden content?
- [ ] Have I verified at real widths in a browser/device, not just in theory?

### 4. Default pattern

1. **Order content for the phone first.** Put the primary action and the most
   important content at the top, single column. What the user does most gets
   the thumb-zone and the top of the page.
2. **Build on a fluid grid, not per-width layouts.** One flexible grid
   (`grid`/`flex`, `auto-fill`/`minmax`), gutters from the spacing scale, and a
   small set of `min-width` breakpoints where the layout genuinely reflows —
   not a breakpoint per screen (see `layout-and-spacing.md`).

```
breakpoints: base (single col, 16px margins) · sm ≥ 640 · md ≥ 768 · lg ≥ 1024
rule       : layouts scale up with min-width; never design mobile by shrinking desktop
```

3. **Touch targets meet the minimums.** 44×44px preferred for anything
   tappable; 24×24px absolute minimum for secondary/inline targets, with
   spacing so targets don't touch. Enlarge targets at breakpoints where the
   device is touch-first.
4. **Tables, nav, and grids reflow or scroll by design.** Wide content either
   becomes cards at small widths, scrolls horizontally within a container, or
   gets a density switch — chosen deliberately, never left to overflow.
5. **Keep the hierarchy honest on mobile.** The strongest visual element is
   still the primary action; hiding the nav behind a menu is fine, hiding the
   primary action is not.
6. **Test at real widths.** Render at 320px (or the project's minimum), the
   breakpoints, and desktop: no overflow, no truncation, targets tappable,
   text readable (see `all-you-need-skill` `core/verification.md`).

### 5. When the default doesn't apply

- **Explicit desktop-only scope** — an internal tool the user confirmed is
   desktop-only; then design for that target but still set a sane minimum
   width so nothing breaks at slightly smaller windows.
- **Hard constraint — platform** — a native or embedded surface with fixed
   dimensions; responsive rules reduce to "fit the fixed viewport without
   overflow."
- **Explicit responsive spec** — the user provides breakpoints or a mobile
   mockup; adopt them and audit against the touch/hierarchy rules.

### 6. Red flags (stopgap smells specific to this file)

- Desktop layout built first, mobile as a shrinking afterthought.
- Media queries at random pixel values, one per screen, or only `max-width`
   desktop-first rules.
- Touch targets well under 44px, or targets that touch each other.
- A table or grid that overflows horizontally at mobile with no reflow or
   scroll decision.
- Content hidden on mobile that isn't reachable elsewhere.
- "Looks fine in devtools" with no test at the actual minimum width.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "shipping mobile as the desktop layout
   scaled down until the responsive pass."
2. Name the specific cost of not fixing it: e.g. "the first mobile user gets
   an unusable, overflowing screen, and the responsive fix is a layout rebuild,
   not a tweak."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "design the mobile-first layout and reflow points — owner: [name], trigger:
   the desktop layout is reviewed or the first mobile session is observed."

### 8. Cross-references

- Depends on: `layout-and-spacing.md` — the grid and spacing that reflow.
- See also: `interaction-and-states.md` — mobile feedback (tap, swipe, snackbar)
   is an interaction decision.
- See also: `accessibility-design.md` — target sizes and reflow are WCAG 2.2 AA
   requirements, not preferences.
- See also: `all-you-need-skill` `references/design/visual-design.md` for the
   process-level responsive rules.
- See also: `fullstack-web` `references/styling-and-css.md` for the
   implementation (tokens, breakpoints, mobile-first CSS).
