## Design Context

**Applies to:** the start of any project that will be designed more than once —
before the first design pass, and before every design pass after that — the
pattern for persisting design intent so it survives across sessions and agents.

**Tier:** reference

---

### 1. Rule

Persist design intent in context files at the start of a project — a
`PRODUCT.md` (audience, brand lane, voice, anti-references) and a `DESIGN.md`
(colors, type, components, tokens, signature, mode per surface) — and read them
before any design work. The brief's pinned choices win over your defaults;
refinement preserves the incumbent identity, redesign replaces it deliberately,
and the two are never confused.

### 2. Why this matters (long-term cost of getting it wrong)

- Without persistent context, every session re-asks the same questions
  ("who's the audience?", "which blue?"), and the design drifts with each
  author toward whoever is loudest or last.
- Design knowledge kept in chat history is invisible to the next agent;
  every new session starts from zero and contradicts the decisions already
  shipped.
- Confusing refinement with redesign is the expensive failure: a "polish"
  that replaces the identity loses the incumbent's equity and forces a
  migration no one approved; a redesign that is really polish misses the
  chance to fix the wrong concept.
- Pinned aesthetics get overridden by agent taste when context is absent —
  "the brief's words lose" is the most common way an intended design is lost.

### 3. Decision checklist

- [ ] Does `PRODUCT.md` exist (audience, brand lane, voice, anti-references),
      or must I create it before designing?
- [ ] Does `DESIGN.md` exist (colors, type, tokens, components, signature,
      mode per surface), or must I create/document it from the code?
- [ ] Is this task refinement or redesign — and is that distinction stated,
      not silently chosen?
- [ ] Do the pinned aesthetics conflict with my defaults, and does the brief
      win?
- [ ] Are the context files version-controlled and referenced by the spec and
      review, so later passes read them?

### 4. Default pattern

1. **Write the context before designing.** Two files at the project root:

```
PRODUCT.md  — audience + their job (see research-and-requirements)
            — brand lane / personality (what this product is and isn't)
            — voice + anti-references (what it never says, who it's not)
            — success criteria for the product

DESIGN.md   — palette + type + tokens (see color, typography,
              design-tokens-and-systems)
            — components in use, with their APIs
            — the signature element(s) of the visual world
            — mode per surface (see design-modes)
            — build path: comp-first (compose, then build) or code-first
```

   Create `PRODUCT.md` by asking the user; create `DESIGN.md` by extracting
   the existing visual truth from tokens, theme, CSS, and components.
2. **Read context before every design pass.** Load `PRODUCT.md` + `DESIGN.md`
   (and any surface brief) at the start of a session, and follow their
   directives. Do not re-ask what they answer.
3. **The brief wins.** Honor pinned aesthetics, eras, materials, fonts, and
   palettes even when they conflict with a taste default (see
   `taste-and-anti-patterns.md`). Redirecting a clear brief toward your own
   taste is a failure.
4. **State refinement vs redesign explicitly.**
   - *Refinement* keeps the incumbent identity, behavior, copy, and everything
     outside scope; it fixes within the existing world.
   - *Redesign* keeps product truth, content, and function, but treats the old
     look as evidence and anti-reference; it replaces the visual world and
     updates `DESIGN.md`.
   - Never "split the difference" into polish on a look you've decided to
     discard — pick one.
5. **Keep context under version control** and update it when a decision
   actually changes; the files are the source of truth the spec and review
   check against (see `prototyping-and-handoff.md`).

### 5. When the default doesn't apply

- **Explicit one-off scope** — a single throwaway mock the user confirmed will
  never ship; a two-line persona note suffices, and the files are optional.
- **User refuses context files** — the user wants design kept in the
  conversation only; then state the assumption and flag that later sessions
  won't have it (that's a known cost, not a hidden one).
- **Locked external system** — the brand system lives in the client's own
  tokens/docs; `DESIGN.md` references them rather than duplicating.

### 6. Red flags (stopgap smells specific to this file)

- Re-asking audience/voice questions that `PRODUCT.md` already answers.
- A "polish" pass that silently swaps the visual identity — refinement
  pretending to be redesign, or vice versa.
- Agent taste overriding a pinned aesthetic with no user sign-off.
- `DESIGN.md` absent while design work proceeds on "whatever the code had."
- Context files that drift from the shipped UI because nothing updates them.
- New screens inventing tokens/type/colors instead of reading the files.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "designing without writing PRODUCT.md, so
   the next session won't know the audience or voice."
2. Name the specific cost of not fixing it: e.g. "the next session re-derives
   the audience from guesses, drifts from the shipped identity, and the
   product's visual voice becomes whoever edited last."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "capture PRODUCT.md/DESIGN.md from the current design — owner: [name],
   trigger: a second session touches this project or the design is reviewed."

### 8. Cross-references

- Depends on: `research-and-requirements.md` — supplies PRODUCT.md's content.
- Depends on: `design-modes.md` — mode per surface is recorded here.
- Depends on: `design-tokens-and-systems.md` — DESIGN.md's token/component
  inventory.
- Hands off to: `prototyping-and-handoff.md` — the spec reads the context files.
- See also: `design-review-and-testing.md` — review checks the built UI
  against DESIGN.md, not against memory.
- Source inspiration: Paul Bakaus `impeccable` (Apache-2.0) — the
  PRODUCT.md/DESIGN.md pattern, adapted into this skill's 8-section format.