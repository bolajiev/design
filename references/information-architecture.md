## Information Architecture

**Applies to:** any design task that decides how content and screens are
organized — navigation, grouping, labeling, hierarchy, and the paths a user
takes between views — before layout begins.

**Tier:** reference

---

### 1. Rule

Organize the interface around the user's tasks and mental model, not the
internal system or the org chart. Name every section and label in the user's
language, keep the structure shallow, and make each screen's place in the flow
visible so the user always knows where they are and what to do next.

### 2. Why this matters (long-term cost of getting it wrong)

- Navigation that mirrors the engineering codebase ("Manage > Billing > V2
  endpoints") forces users to learn the system, not use the product; every
  screen is one search away from being abandoned.
- A deep or inconsistent hierarchy hides features: the user can't find a screen
  that exists, and the fix is a re-architecture, not a link added later.
- Labels that differ from the user's words ("Transactions" vs "Activity") make
  the UI feel foreign and generate support tickets for things users can't find.
- Content organization that grows without a rule (every feature adds its own
  top-level item) degrades from "navigable" to "everything everywhere" in a
  few releases; fixing it late means re-training every user.

### 3. Decision checklist

- [ ] Is the structure organized by user tasks and mental model, not by
      codebase, org, or implementation?
- [ ] Are section and label names the user's own words, and consistent across
      every screen (same thing, same name)?
- [ ] Is the structure shallow enough — can the primary task reach its target
      in 3 or fewer clicks or taps?
- [ ] Does the navigation make the user's current location visible, and does
      every screen have a way back to where it came from?
- [ ] Does a new screen, feature, or section have an obvious home in the
      existing structure, or does it fight for one?
- [ ] Have I sketched the structure (sitemap/flow) before drawing any layout?

### 4. Default pattern

1. **Start from the flow in `research-and-requirements.md`.** List the user's
   actions in order; group them into 3–5 top-level sections maximum, named
   from the user's verbs and nouns. If a fifth section would grow, re-group.
2. **Draw the sitemap before the wireframe.** One line per screen with its
   parent, drawn as a tree or numbered flow. Verify each task can complete in
   ≤ 3 steps:

```
Flow: ops lead triages alerts
1  alert list (dashboard)          <- entry, first screen
2    alert detail                  <- context + mark real/noise
3      (back to list, same scroll)
Sections: Inbox | Triage | History | Settings   (4, not 7)
```

3. **Label in the user's words.** Match each label to the term in the task
   ("Triage" only if the user says triage; otherwise "Review"). Same concept,
   same label, everywhere. If two labels could mean the same thing, merge them.
4. **Make location visible.** Show the current section in the navigation and a
   breadcrumb or back path on deep views. Never strand a screen with no way
   back (see `interaction-and-states.md`).
5. **Give every new item a home.** Before adding a section, ask: does this fit
   an existing section? If yes, file it there. If no, is it important enough to
   justify a new top-level slot? A structure that can't absorb one new feature
   without growing is already too flat or too rigid.
6. **Don't bury the primary action.** The user's main job (from research)
   reaches its core screen from the entry point, above the fold, without
   hunting (hand off to `layout-and-spacing.md`).

### 5. When the default doesn't apply

- **Explicit user spec for the structure** — the user provides a sitemap,
  navigation model, or menu from a client/brand; adopt it and audit it against
  the task flow rather than reinventing.
- **Hard constraint — flat app requirement** — a single-screen tool with no
  navigation; then this file reduces to "label groups of content in the user's
  words" inside the screen.
- **Legacy structure with real users** — a shipped app whose menu users already
  know; re-organize incrementally and keep the old labels visible during the
  transition, per `all-you-need-skill` `references/architecture/migration-and-versioning.md`.

### 6. Red flags (stopgap smells specific to this file)

- Navigation sections named after code, tables, or org teams.
- A sitemap that only grows (7+ top-level items) with no grouping rule.
- The same concept under two different labels ("Files" here, "Documents" there).
- A task that needs 4+ clicks where the flow said 3 or fewer.
- Screens reachable only forward, with no back path or visible location.
- Layout started before any structure was written down.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "shipping the structure as it grew
   organically, with new items added as top-level nav."
2. Name the specific cost of not fixing it: e.g. "navigation reaches the
   point where users can't find features, and the re-architecture later
   re-trains every existing user."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "re-group navigation from 8 top-level items to 4 — owner: [name], trigger:
   any analytics or support pattern shows a screen being searched for but not
   found."

### 8. Cross-references

- Depends on: `research-and-requirements.md` — the user flow this structure
  organizes.
- Hands off to: `layout-and-spacing.md` — structure becomes visual hierarchy
  and placement.
- See also: `interaction-and-states.md` — navigation transitions and back
  paths are interaction decisions.
- See also: `all-you-need-skill` `references/design/ux-research.md` for
  card-sorting or tree-testing when the structure is genuinely contested.
- See also: `all-you-need-skill` `core/ambiguity-resolution.md` when a
  structure choice (e.g. renaming a shipped section) is expensive to reverse.
