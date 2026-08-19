## Layout and Spacing

**Applies to:** any design task that arranges content on a screen — grids,
columns, spacing, alignment, grouping, and the visual hierarchy that makes the
primary content and action unmistakable.

**Tier:** reference

---

### 1. Rule

Build visual hierarchy first, decoration last: use space, alignment, and size
to make the most important content the most prominent. Draw every layout on a
defined grid with values from one spacing scale — never ad hoc pixels — and
verify the hierarchy in the rendered screen, not in the code.

### 2. Why this matters (long-term cost of getting it wrong)

- Without intentional hierarchy every element competes equally and the user
  can't find the primary action; the fix is a full layout rework, not a tweak.
- Ad hoc spacing (17px here, 23px there) becomes the de-facto scale; the next
  screen copies the mess, and unifying later is a cross-screen rewrite.
- Off-grid alignment reads as broken or careless, and users transfer "this
  looks amateur" to "this can't be trusted with my data."
- Layout designed only for one viewport breaks at the second width a real user
  has, and the responsive pass becomes a rebuild (see `responsive-and-mobile.md`).

### 3. Decision checklist

- [ ] Can I tell in two seconds what the primary content and primary action are?
- [ ] Does every spacing value come from one scale, and does every element
      align to the grid?
- [ ] Are related items grouped by proximity, and unrelated items separated?
- [ ] Is importance conveyed by size + weight + whitespace, not by decoration?
- [ ] Does the layout hold at the minimum supported width and at desktop, with
      no overflow or truncation?
- [ ] Have I rendered the screen and looked at it, rather than reading the
      layout from the code?

### 4. Default pattern

1. **Choose the scale before placing anything.** One spacing unit (4px or 8px)
   and only multiples of it; one type scale (see `typography.md`); one grid
   (8 columns mobile, 12 columns desktop). Every value on screen comes from
   these.

```
spacing : 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64
grid    : 12-col desktop, 8-col mobile, 16px gutters, 24px margins
type    : caption 12 · body 14 · subhead 16 · title 20 · display 28
```

2. **Compose by proximity and alignment.** Related items share tight, equal
   spacing; groups are separated by a larger gap; everything left-aligns (or
   center-aligns) on the grid. Grouping by proximity replaces boxes and lines:
   if you need a border to show grouping, the spacing is wrong.
3. **Define hierarchy as size + weight + whitespace first, color last.** More
   whitespace above a section than between items in it; the headline larger
   than the body; the primary action stronger than secondary. Apply color to
   reinforce, never to carry, the distinction.
4. **Place the primary action by task order, not layout symmetry.** The main
   job's control sits where the task flow puts it — top-right, bottom of the
   form, above the fold — and is the visually strongest control on screen.
5. **Design content states to the same standard.** Empty, loading, error, and
   content layouts use the same grid and spacing, so the screen looks finished
   in every state (see `interaction-and-states.md`).
6. **Verify in the browser.** Render at the minimum supported width and at
   desktop: no horizontal overflow, no truncated labels, spacing that reads
   intentional, and the two-second hierarchy test (ask "what's most
   important?" — the answer must match the design).

### 5. When the default doesn't apply

- **Explicit demo/throwaway scope** — a pitch mock can use inline values, but
  keep them close to the scale so the real build starts clean.
- **Hard constraint — locked design language** — the user provides an existing
  brand spec or design system; adopt its grid and spacing wholesale instead of
  inventing a new scale.
- **Severe asset limitation** — no fonts/icons available offline; use system
  fonts and the sharpest geometric spacing available, and record the constraint.

### 6. Red flags (stopgap smells specific to this file)

- Pixel values pulled from nowhere (17px margin, 23px gap) instead of the scale.
- Everything on screen carrying equal visual weight — no dominant element.
- Grouping shown with borders or dividers because spacing doesn't group.
- Title and body text the same size and weight.
- A screen that looks different in each state (content polished, error state
  raw), or that overflows at the minimum width.
- Decoration (shadows, gradients) added before hierarchy is solid.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "using one-off spacing and alignment for
   this screen instead of the shared scale."
2. Name the specific cost of not fixing it: e.g. "the next screen copies these
   values, so unifying into a real scale becomes a cross-screen retrofit that
   touches every file."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "extract this screen's values into the spacing scale — owner: [name],
   trigger: a second screen needs the same value or the design is reviewed."

### 8. Cross-references

- Depends on: `information-architecture.md` — the structure this layout makes
  visible.
- Depends on: `typography.md` — the type scale participates in the hierarchy.
- Hands off to: `design-tokens-and-systems.md` — spacing/grid become tokens so
  the next screen reuses them.
- See also: `taste-and-anti-patterns.md` — layout-level bans (cards-in-cards,
  icon+heading+text card grids, metric-template heroes).
- See also: `responsive-and-mobile.md` — the grid's behavior across viewports.
- See also: `all-you-need-skill` `references/design/visual-design.md` — the
  process-level rules this file operationalizes.
- See also: `all-you-need-skill` `core/verification.md` — render and check the
  layout, don't assume it from the code.
