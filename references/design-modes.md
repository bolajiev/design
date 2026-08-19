## Design Modes

**Applies to:** the start of any design task — naming what the visitor's
success looks like on the surface being designed, before hierarchy, motion, or
copy decisions are made.

**Tier:** reference

---

### 1. Rule

Name the surface's mode first: **Persuade** (the visitor decides and acts),
**Operate** (the visitor completes a task), **Read** (the visitor understands),
or **Experience** (the visitor is inside the work). The mode decides what wins —
expression, scanability, comprehension, or immersion — and every design choice
must serve that winner.

### 2. Why this matters (long-term cost of getting it wrong)

- Applying Operate rules to a landing page flattens it into a feature list;
  applying Persuade rules to a dashboard buries the task in decoration.
- Mode confusion produces the wrong hierarchy, the wrong density, and the wrong
  motion everywhere — a design that is "nice" but doesn't do its job, and the
  rework is a full re-cut because every layer was aimed at the wrong goal.
- Without a named mode, the agent defaults to the Operate template for every
  surface, so even marketing pages ship as dull app shells.
- Motion and copy budgets are mode-dependent; spending a landing page's
  delight budget on a settings screen is noise, and vice versa.

### 3. Decision checklist

- [ ] What does the visitor's success look like on this surface — decide, act,
      understand, or be inside it?
- [ ] Which of the four modes does that success map to, and is it named in the
      spec/design context before any layout exists?
- [ ] Does the mode's winning quality (expression / scanability / comprehension
      / immersion) drive the hierarchy, motion, and density choices?
- [ ] Does the strongest visual element serve the mode's goal, not the
      designer's default?
- [ ] Is the mode chosen from the surface, not from the product category (a
      tool's landing page is still Persuade)?

### 4. Default pattern

1. **Choose the mode from the surface, not the product.** A tool's landing
   page is Persuade; a fashion house's docs are Read; a docs index is Read,
   not Persuade. Name it and write it into the design context
   (`design-context.md`) so it survives across sessions.
2. **Apply the mode's rules:**

```
PERSUADE   (decide & act — landing, marketing, pricing)
  - Design is the product. Earn attention and action in the first viewport.
  - The hero is a thesis: open with the most characteristic thing in the
    subject's world (headline, image, live demo, interactive moment).
  - Real imagery when the brief needs it; signature element front and center.
  - Bolder motion and longer moments are earned here.

OPERATE    (complete a task — app UI, dashboard, editor, admin, settings)
  - Scanability, consistency, and the real usage scene outrank expression.
  - Brand lives in precise details (tokens, spacing, states), not in
    decoration. The primary task and current state are always obvious.
  - Motion stays under 300ms and serves feedback/state change only.

READ       (understand — docs, articles, guides, help, changelogs)
  - Structure for comprehension first: headings, hierarchy, scannable chunks.
  - Then make the reading experience worth staying in — typography, measure,
    spacing — but never at the cost of findability.
  - Decorative motion is out; nothing competes with the text.

EXPERIENCE (be inside it — portfolios, galleries, showcases)
  - Let the artifact lead from the first viewport; the interface recedes.
  - Chrome, nav, and chrome-like decoration minimize themselves.
  - Ambient motion and atmosphere are welcome when they serve the artifact.
```

3. **Let the mode set the budgets** — hierarchy weight, density, motion, and
   copy tone all inherit from the mode. When two modes could apply (a tool with
   a marketing home), pick the one for the surface being designed and keep it
   in the surface's brief.
4. **Verify mode-fit in review.** The goal-fit pass in
   `design-review-and-testing.md` checks that the strongest element serves the
   mode's success — not just that the screen looks finished.

### 5. When the default doesn't apply

- **Explicit user mode** — the user names the goal ("make it feel like a
   flagship product page" = Persuade); adopt it, don't relitigate.
- **Mixed/multi-surface scope** — a single app with landing + app + docs; name
   the mode per surface in the design context, not one global mode.
- **Hard constraint — locked template** — an enterprise template with a fixed
   structure; apply the mode's rules where the template leaves room and note
   where it doesn't.

### 6. Red flags (stopgap smells specific to this file)

- A dashboard styled like a landing page, or a landing page shipped as an app
  shell.
- No mode named before layout, so Operate wins silently for every surface.
- Decorative motion on a Read or Operate surface, or none on a Persuade one.
- A hero that's the metric template (big number + stats + accent) when the
  mode and subject call for something more characteristic.
- Mode decisions contradicted by the strongest visual element on screen.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "designing this landing page with the
   Operate defaults instead of naming Persuade and designing for action."
2. Name the specific cost of not fixing it: e.g. "the page reads as a
   dashboard, the visitor doesn't act, and converting it to a persuasive
   surface later is a full re-cut of hierarchy, copy, and motion."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "re-cut this surface for the named mode — owner: [name], trigger: the
   first conversion/task-completion metric shows the surface underperforming
   its goal."

### 8. Cross-references

- Depends on: `research-and-requirements.md` — the visitor's success defines
  the mode.
- Depends on: `taste-and-anti-patterns.md` — expression budget varies by mode.
- Depends on: `motion-and-animation.md` — the motion budget is mode-driven.
- Hands off to: `layout-and-spacing.md`, `typography.md`, `color.md` — the mode
  sets hierarchy, type, and color direction.
- See also: `design-context.md` — the mode is persisted with the design brief.
- Source inspiration: Paul Bakaus `impeccable` (Apache-2.0) — adapted into
  this skill's 8-section format.