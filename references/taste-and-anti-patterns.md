## Taste and Anti-Patterns

**Applies to:** every design task that makes a visual or aesthetic choice —
the layer above mechanics that decides whether a design reads as distinctive,
intentional, and earned, or as templated, default, and AI-generated.

**Tier:** reference

---

### 1. Rule

Design as if the brief's subject is the only one you'll ever get: ground every
aesthetic choice in that subject, refuse the category defaults unless the brief
explicitly earns them, spend your boldness in one place, and cut anything that
does not serve the brief. A design that could be produced identically for any
other subject is a failure.

### 2. Why this matters (long-term cost of getting it wrong)

- AI-generated design clusters into three recognizable templates — cream
  background + high-contrast serif + terracotta accent; near-black + one acid
  accent; broadsheet hairlines with zero border-radius. Shipping one reads as
  unconsidered, and users transfer "looks templated" to "the product is fake."
- Every screen that reuses a default (Inter, purple-to-blue gradient, cards
  nested in cards) compounds the sameness; by the third screen the product has
  no identity and cannot be told apart from a hundred others.
- Taste is the layer models skip most reliably; without explicit anti-patterns
  the agent reproduces its training mean, which is exactly the slop users have
  learned to distrust.
- A "safe" design that takes no risk is itself a risk: it convinces no one and
  is forgotten the moment it's seen.

### 3. Decision checklist

- [ ] Would this design look the same if I ran the same prompt for a totally
      different subject? If yes, it's a template, not a design.
- [ ] Does every palette, type, and layout choice trace to the brief's subject,
      or is it my default for "any project"?
- [ ] Is there one memorable signature element, with everything else quiet —
      or is boldness spread everywhere (which is the same as no boldness)?
- [ ] Which category defaults am I reaching for, and can the brief's own words
      earn them?
- [ ] Have I verified against the AI-template list and the Refuse list before
      calling the design done?

### 4. Default pattern

1. **Ground in the subject.** Name the concrete subject, its audience, and the
   page's single job. The subject's world — its materials, artifacts,
   vernacular — is where distinctive choices come from. Never design in a
   vacuum (see `research-and-requirements.md`).
2. **Check the three AI templates and refuse them as defaults:**
   - cream (#F4F1EA-ish) + high-contrast serif + terracotta accent;
   - near-black + a single acid-green/vermilion accent;
   - broadsheet layout, hairline rules, zero radius, dense columns.
   Each is legitimate for some briefs; they are defaults, not choices, and
   appear regardless of subject. Where the brief leaves an axis free, don't
   spend that freedom on one of them.
3. **Refuse the category defaults** unless the brief's words earn them:

```
BANS (no brief earns these back)
- kicker/eyebrow label above a heading — the heading carries its own weight
- gradient text — emphasis comes from weight or size
- glass/blur as decoration rather than a specific effect
- emoji or unicode glyphs standing in for an icon system
- cards nested inside cards; same-size icon+heading+text cards as the page
  structure ("cards are the lazy container")
- section numbers (01 / 02 / 03) unless the sequence itself carries meaning
- monospace as a costume for "technical" (reserve for code/data/measurement)
- hard offset shadows (box-shadow 4px 4px 0) outside an actual neobrutalist world
- colored border-left/right > 1px on cards, list items, callouts
- overused fonts (Inter, Arial, system sans as display; Impact, Arial Black)
- bounce/elastic easing (feels dated)
- pure black/gray — always tint
- gray text on colored backgrounds
```

4. **Spend boldness in one place.** Let the signature element be the one
   memorable thing; keep everything around it quiet and disciplined. Chanel's
   rule: before leaving the house, remove one accessory.
5. **Typography carries the personality.** Pair display and body faces
   deliberately, not the families you'd reach for on any other project; set a
   clear scale with intentional weights and spacing (see `typography.md`).
6. **Structure encodes information, not decoration.** Numbering, dividers,
   labels, and eyebrows must encode something true about the content — a real
   sequence, a real hierarchy — not decorate it.
7. **Verify distinctness.** Re-run the same prompt for a different subject in
   your head; if you arrive somewhere similar, revise the parts that are
   generic and say what changed and why.

### 5. When the default doesn't apply

- **Brief pins the direction** — the brief explicitly asks for one of these
  looks, a brand spec, or a reference; follow it exactly. The brief's own words
  always win (see `design-context.md`).
- **Explicit standard/enterprise scope** — the user asked for a conventional,
  understated interface with a locked design system; the bans on overused fonts
  and slop still apply, but "distinctive" reduces to "clean and consistent."
- **Strict accessibility constraint** — a mandatory visual style that conflicts
  with these rules; accessibility and the brief outrank taste (see
  `accessibility-design.md`).

### 6. Red flags (stopgap smells specific to this file)

- The same design would appear for any subject.
- Every screen reaching for Inter + purple gradient + rounded icon tile.
- Cards nested in cards; icon+heading+text cards as the page structure.
- Gradient text, glass decoration, emoji as icons, or section numbers with no
  sequence meaning.
- A kicker/eyebrow above the hero heading.
- Boldness spread evenly across every element — no signature, no restraint.
- A hero that's the metric template (big number, small label, stats, accent)
  when a more characteristic opener exists.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "shipping the default cream/serif/terracotta
   look because the brief gave no direction and time is short."
2. Name the specific cost of not fixing it: e.g. "the design reads as templated,
   indistinguishable from any AI-generated page, and users transfer that
   distrust to the product — a rebrand later is a full visual rework."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "distinctive visual pass grounded in the subject — owner: [name], trigger:
   the first real content/assets arrive or the design is reviewed."

### 8. Cross-references

- Depends on: `research-and-requirements.md` — the subject this taste serves.
- Depends on: `design-modes.md` — the mode sets how much expression is earned.
- Depends on: `typography.md` and `color.md` — the bans apply to the tokens.
- See also: `design-context.md` — pinned brief aesthetics override these
  defaults.
- See also: `design-review-and-testing.md` — the AI-template check is part of
  the goal-fit pass.
- Source inspiration: Anthropic `frontend-design`, Paul Bakaus `impeccable`
  (Apache-2.0) — adapted into this skill's 8-section format.