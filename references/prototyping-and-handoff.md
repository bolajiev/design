## Prototyping and Handoff

**Applies to:** any design task that produces a design artifact — wireframes,
mockups, clickable prototypes, or the design-to-code spec that turns a design
decision into an implementable contract.

**Tier:** reference

---

### 1. Rule

Match fidelity to what the decision needs, and capture the final design as an
implementable spec before building: the user and flow, every state, the tokens
and components, and the verification steps. If a build decision can't be
stated in the handoff spec, it's still a guess, not a design.

### 2. Why this matters (long-term cost of getting it wrong)

- Prototyping at the wrong fidelity wastes work — hi-fi mockups don't answer
  structure questions, and lo-fi wireframes can't be used to judge a visual
  brand.
- Design kept in a loose sentence produces a build that misses intent; the
  "that's not what I meant" review repeats until someone rewrites the screen.
- A spec that names screens but not states yields happy-path-only UIs and
  rework for every empty/error path (see `interaction-and-states.md`).
- A spec with no verification steps can't be checked; "done" becomes "the
  agent says it's done," and the design intent decays on every iteration.

### 3. Decision checklist

- [ ] Does the artifact match the decision being made — wireframe for
      structure, mockup for visual, clickable for flow — at the lowest fidelity
      that answers the question?
- [ ] Does the final spec name the user, the job, and the primary flow, or
      only describe a screen?
- [ ] Does it enumerate all states (empty/loading/error/partial) and what each
      renders?
- [ ] Are components, tokens, and interaction patterns referenced by name
      (from `design-tokens-and-systems.md`), not described anew?
- [ ] Can an implementer copy concrete values — spacing, type, palette — from
      the spec without asking?
- [ ] Does the spec include how to verify the outcome (what "matches the
      design" looks like when rendered)?

### 4. Default pattern

1. **Escalate fidelity with the question being answered:**

```
lo-fi wireframe → is the structure, grouping, and flow right?  (see layout-and-spacing)
clickable proto → do the states and transitions work end-to-end? (see interaction-and-states)
hi-fi mockup   → does the visual identity land?  (see color, typography, design-tokens)
spec + tokens  → does the build match intent?     (this file, below)
```

   Stop at the fidelity that answers the current question — don't polish a
   mockup before the structure is agreed.
2. **Make the prototype functional before pretty.** A clickable flow that
   covers the states beats a static visual. Stub data, link every state the
   flow can hit (empty/loading/error/content), and let reviewers move through
   the task, not scroll past frames.
3. **Write the handoff spec in one pass, merged from the other references:**
   user + flow from `research-and-requirements.md`, states from
   `interaction-and-states.md`, tokens from `layout-and-spacing.md` /
   `typography.md` / `color.md`, components from `design-tokens-and-systems.md`,
   gates from `accessibility-design.md`.

```
SPEC — Alert triage list
intent      : ops lead classifies alerts real/noise in < 10s
states      : empty ("No alerts" + Refresh) · loading (skeleton rows) ·
              error (reason + Retry, same URL) · content (rows + action)
components  : AlertRow (variant: unread/read), Button (primary / size md)
tokens      : spacing 8/16 · type body 14, title 20 · text-900, accent-600
accessibility: body on surface-200 ≥ 4.5:1 · keyboard: list then row action
verify      : render at 320px no overflow · keyboard to every row action ·
              trigger error via network block · empty via zero rows
```

4. **Resolve ambiguity before handoff.** Any step that can't be stated
   concretely goes back to the user or is written as an explicit assumption
   with a revisit trigger — never resolved by the implementer's taste (see
   `all-you-need-skill` `core/ambiguity-resolution.md`).
5. **Hand the spec to the build as the source of truth.** The implementer
   checks work against the spec, and review compares output to the spec — not
   to the original vague request.

### 5. When the default doesn't apply

- **Explicit demo/throwaway scope** — a mock that won't ship; a lighter spec
   (intent + one layout) is fine, still written down so the next real build
   starts from evidence.
- **User provides the spec** — a written design doc with concrete states and
   values exists; adopt and verify it rather than rewriting.
- **Hard constraint — timeboxed spike** — an hour to answer "is this
   feasible"; capture intent + verification goal only, and record what wasn't
   specced for the real build.

### 6. Red flags (stopgap smells specific to this file)

- Hi-fi mockup used to answer a structure question, or a wireframe judged for
  visual polish.
- A spec that says "a dashboard with the alerts" and nothing about states.
- "You know what I mean" as the resolution mechanism for ambiguity.
- Components referenced without names, or tokens described as "similar to".
- A spec with no verification steps, because it can't be checked.
- Skipping the spec entirely and building from a sentence.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "building from a written intent without
   enumerating the empty/error states in the spec."
2. Name the specific cost of not fixing it: e.g. "the states get designed by
   the implementer by habit, so the shipped screen mismatches intent and the
   review cycle burns a full revision."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "complete the state and verification section of the spec — owner: [name],
   trigger: first UI review of the built screen."

### 8. Cross-references

- Depends on: every other reference in this skill — this file merges them into
   the handoff artifact.
- Depends on: `design-context.md` — the spec reads PRODUCT.md/DESIGN.md as the
   source of truth rather than starting from scratch.
- See also: `design-review-and-testing.md` — the spec's verification steps
   feed the review and testing pass.
- See also: `all-you-need-skill` `references/design/design-to-code-handoff.md`
   for the process-level handoff rules.
- See also: `all-you-need-skill` `templates/spec-template.md` — the structure
   to fill in.
- Escalates to: `all-you-need-skill` `core/ambiguity-resolution.md` when a
   spec step can't be made concrete and getting it wrong is costly.
