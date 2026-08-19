## Typography

**Applies to:** any design task that sets text on screen — choosing fonts,
defining a type scale and hierarchy, setting line lengths and spacing, and
making long content readable.

**Tier:** reference

---

### 1. Rule

Define one type scale and apply it consistently: a small set of sizes, weights,
and line heights that carry the hierarchy, with the most important text the
most legible. Never invent sizes per screen, never go below the readable floor,
and treat readability as a requirement, not a preference.

### 2. Why this matters (long-term cost of getting it wrong)

- Random sizes and weights per screen become the de-facto system; unifying them
  later is a cross-screen rewrite that touches every file.
- Tiny, low-contrast, or over-cramped text fails accessibility checks and
  excludes a large share of users; the retrofit costs more than building it
  right.
- A flat scale (title and body the same size/weight) destroys hierarchy and
  forces users to read everything to find the point.
- Line lengths and line heights that are wrong make even good copy hard to
  read; users skim less, give up more, and support cost climbs.

### 3. Decision checklist

- [ ] Is there one defined type scale (sizes/weights/line-heights) and is it
      used consistently, with no per-screen invention?
- [ ] Does the hierarchy read at a glance — headings clearly above body, the
      primary label/action visibly stronger?
- [ ] Is body text ≥ 14px (16px preferred) at ≥ 4.5:1 contrast, with nothing
      below 12px?
- [ ] Are line lengths ~45–75 characters and line heights 1.4–1.6 for body
      text?
- [ ] Are font files (or fallbacks) selected and licensed, and is loading
      accounted for (see `fullstack-web` `references/performance-web.md`)?

### 4. Default pattern

1. **Pick one type scale before building.** A modular scale (1.25 or 1.333
   ratio) or a fixed set of 5–6 steps is enough for most products:

```
display 28/36 (weight 600)   — page or hero title
title   20/28 (weight 600)   — section title
subhead 16/24 (weight 500)   — card or group title
body    14/22 (weight 400)   — default reading text
caption 12/16 (weight 400)   — metadata, only where tiny is acceptable
```

2. **Limit typefaces to one family (two max).** One family with varied
   weights/sizes covers almost everything. A second display font is a
   deliberate brand decision, not a default — and each font adds load and
   layout risk.
3. **Carry hierarchy with size + weight, not color alone.** Headings bigger and
   heavier than body; emphasis via weight, not by making everything bold.
   Use color to reinforce, never to carry meaning (see `color.md`).
4. **Set readable text metrics.** Body line length 45–75 characters (cap line
   length with the layout, see `layout-and-spacing.md`), line height 1.4–1.6
   for body, 1.2–1.4 for headings, and no letter-spacing experiments on body
   text.
5. **Mind the floors.** Body text ≥ 14px, nothing below 12px, contrast ≥ 4.5:1
   for body and ≥ 3:1 for large text (≥ 24px/18.66px bold). Verify with the
   color pairs in `color.md` (see `accessibility-design.md`).
6. **Make every text level a token.** Sizes, weights, and line-heights live as
   tokens (`design-tokens-and-systems.md`) so the scale is one source of truth
   and any screen reads from it.
7. **Verify in the rendered screen.** Check: no truncation or clipping at the
   minimum width, headings readable at a glance, and body text comfortable to
   read — not just "the font loads."

### 5. When the default doesn't apply

- **Explicit brand spec** — the user provides fonts and a type system; adopt
  them wholesale (including the loading constraints) and audit against the
  floors above.
- **Hard constraint — no font assets** — offline or no licensing; use system
  font stacks (e.g. `system-ui` / platform fonts) and the sharpest hierarchy
  available, and record the constraint.
- **Explicitly technical/compact surfaces** — data-dense tables or consoles
  where 12px dense rows are the user's expectation; keep 14px for anything
  users must actually read carefully.

### 6. Red flags (stopgap smells specific to this file)

- New sizes/weights invented per screen instead of the scale.
- Title and body the same size and weight.
- Body text below 12–13px, or contrast below the floors.
- Line lengths that span the full desktop width.
- Multiple font families loaded "for variety" with no stated reason.
- Text that truncates or clips at the minimum supported width.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "using per-screen font sizes instead of
   extracting a shared type scale."
2. Name the specific cost of not fixing it: e.g. "every screen re-sets its own
   sizes, so a global type change requires touching every file, and readability
   issues are fixed screen-by-screen."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "extract the shared type scale into tokens — owner: [name], trigger: a
   second screen defines its own text sizes or the design is reviewed."

### 8. Cross-references

- Depends on: `layout-and-spacing.md` — the grid sets line lengths; the type
  scale participates in hierarchy.
- Hands off to: `design-tokens-and-systems.md` — type steps become tokens.
- See also: `color.md` — text contrast is verified against the palette.
- See also: `taste-and-anti-patterns.md` — the overused-font bans and "type
  carries the personality" rule.
- See also: `accessibility-design.md` — the floors (size, contrast, spacing)
  are WCAG-required, not taste.
- See also: `all-you-need-skill` `references/design/visual-design.md` for the
  process-level hierarchy rules.
