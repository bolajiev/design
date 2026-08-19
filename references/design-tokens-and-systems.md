## Design Tokens and Systems

**Applies to:** any design task that adds a component, color, spacing value,
type style, or interaction pattern that a future screen will likely reuse —
before hand-writing another one-off version of something that already exists.

**Tier:** reference

---

### 1. Rule

Extend the shared system before building bespoke: use existing components and
tokens, and when something genuinely new is needed, add it to the system as a
reusable, documented component with a defined API — never silently grow a
one-off.

### 2. Why this matters (long-term cost of getting it wrong)

- Every one-off UI ("just for this screen") becomes a second source of truth;
  the next screen copies whichever is nearest, and drift compounds with each
  new screen until the system is unidentifiable.
- Token drift is a silent breaking change: an inline color that "looks the
  same" today diverges tomorrow, and a rebrand or theme change then touches
  every file by hand.
- Components built without a defined API (props, variants, states) can't be
  reused safely, so the same control gets reimplemented repeatedly with subtly
  different behavior.
- A system nobody documents is a system nobody trusts; unreviewed "helpers"
  accumulate and the next designer can't tell the sanctioned from the
  accidental.

### 3. Decision checklist

- [ ] Does a component or token already exist that covers this need, in the
      system this project has declared?
- [ ] If nothing fits, is this truly new, or a variant of something that
      exists (which should be extended instead)?
- [ ] Have I defined the new component's API — props, variants, states,
      accessibility behavior — rather than a one-off markup blob?
- [ ] Are all color/spacing/type values from the token scale, never literal
      new values?
- [ ] Is the new addition documented where the next designer will look for it?

### 4. Default pattern

1. **Search before you build.** Check the project's declared system and this
   skill's scales (`layout-and-spacing.md`, `typography.md`, `color.md`) for
   an existing fit. If it exists, use it as-is — including for edge cases,
   even when a tweak feels tempting.
2. **Only build new when the need is real and recurring.** A pattern used in
   one screen is a candidate, not a component; a pattern used or predicted in
   two or more screens is a component.
3. **Add components as tokens + a component, not as isolated markup.** Define
   the design tokens first (color, spacing, type from the scales), then the
   component's API — props for variants, defined states (default/hover/focus/
   disabled/loading/error), and the accessibility behavior (see
   `accessibility-design.md`).
4. **Make the component API the contract.** One way to express a variant; if
   two screens need different markup for the "same" button, the API is
   incomplete — fix the API, not the screens.
5. **Consume the system, don't fork it.** Screens use the component; they
   don't restyle it per screen. A real per-screen need becomes a variant on
   the component, not a local override.
6. **Land documentation with the component.** Name, props, variants, and an
   example, in the place the next designer looks — so the default becomes
   "use it."
7. **Extract, don't re-invent, when a system already exists.** To pull the
   system out of existing code or a public UI: inventory the values actually
   used (colors, spacing, radii, type, shadows) and the repeated markup; group
   near-identical values into tokens; merge duplicated components into one with
   a variant API; then document the result in `DESIGN.md` (see
   `design-context.md`). Ship the extraction as a before/after table so each
   change is independently reviewable.

```
// tokens (from color.md, typography.md, layout-and-spacing.md)
color.primary       = accent-600
spacing.control     = 8px
radius.control      = 6px

// component API — one way per variant
<Button variant="primary|secondary|danger" size="md" disabled loading>
  {label}
</Button>

// never — two bespoke flavors of the same thing
<button class="buy-btn">Buy</button>   <button class="checkout-btn">Buy</button>
```

### 5. When the default doesn't apply

- **Explicit demo/throwaway scope** — a pitch mock that won't ship; inline
  values are fine, but keep them close to the tokens so the real build starts
  clean.
- **Hard constraint — no system declared** — the project genuinely has no
  component system and the screen is standalone; start the token discipline
  here instead of inventing it silently.
- **Externally imposed system** — the user brings a design system (brand
  library, shadcn, MUI); adopt it, and this file's guidance becomes how you
  extend that system, not a replacement.

### 6. Red flags (stopgap smells specific to this file)

- A component duplicated in two files with slightly different classes.
- Literal color/px values inline where a token exists.
- "It's just for this screen" attached to something a future screen obviously
  needs.
- A new component with no props/variant/state API, just markup.
- A screen restyling a shared component locally instead of extending it.
- Copy-paste "extend" that adds a flag with no documentation.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "building this screen's input as inline
   markup instead of adding it to the system."
2. Name the specific cost of not fixing it: e.g. "the next form copies the
   inline version, so the input exists in two places and fixing a focus bug
   means fixing it twice — or missing one."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "extract the input into a system component with API + tokens — owner:
   [name], trigger: a second screen needs the same input or the component is
   reviewed."

### 8. Cross-references

- Depends on: `layout-and-spacing.md`, `typography.md`, `color.md` — the
   token scales this file builds on.
- Depends on: `color-science.md` — token values are built in a perceptually
   uniform space before they land here.
- Depends on: `interaction-and-states.md` — component states must cover the
   UI state machine.
- Depends on: `accessibility-design.md` — components carry the accessible
   behavior so screens inherit it.
- Hands off to: `prototyping-and-handoff.md` — tokens and component APIs
   become part of the handoff spec.
- See also: `design-context.md` — the extracted system is documented in
   DESIGN.md.
- See also: `all-you-need-skill` `references/design/design-systems.md` for the
   process-level rules.
- Escalates to: `all-you-need-skill` `core/architecture-decisions.md` when a
   new component is architecturally significant (sets precedent across many
   screens).
