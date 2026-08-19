## Design Review and Testing

**Applies to:** any task where a design is about to be built or shipped and
needs to be evaluated against principles — a layout, a flow, a component, a
full screen, or a visual choice — before it costs anything to change, and
again after build to confirm it works.

**Tier:** reference

---

### 1. Rule

Critique a design as designed, before build, using named principles and
heuristics — not taste. Every design, including your own, gets a structured
pass against usability, hierarchy, consistency, and goal-fit, plus a task-based
check that it actually works for a person, before it's called done.

### 2. Why this matters (long-term cost of getting it wrong)

- An uncritiqued design ships its mistakes into code; the fix is a rebuild
  plus the regression risk of touching a screen users already depend on.
- Critique-as-opinion ("this looks off") produces directionless churn — the
  next reviewer reverses the last reviewer's taste, and the design drifts with
  whoever complained loudest.
- A design that "should be obvious" is regularly not; shipping it unverified
  converts every user into the first tester, at your cost — support tickets,
  churned sessions, and abandoned flows.
- Hierarchy and goal-fit problems are cheapest to catch on a static screen and
  most expensive after launch analytics prove the wrong thing is prominent.

### 3. Decision checklist

- [ ] What is the single goal of this screen, and does the design's strongest
      visual element serve that goal?
- [ ] Is the visual hierarchy truthful — does the most important thing look
      most important?
- [ ] Does the design break the app's established patterns, and is the break
      justified in the spec?
- [ ] Are all four states (empty/loading/error/content) at least accounted
      for, not just the happy path?
- [ ] Have I watched (or run as a stranger) a real task against the design,
      and written down every stumble?
- [ ] Did I critique with named heuristics and written findings, or only said
      "looks good"?

### 4. Default pattern

1. **Critique before build, in three passes.** Do them in order; each catches
   what the previous misses.

```
Pass 1 — Goal-fit: does every element earn its place for THIS screen's job?
          Cut anything that serves another screen's goal.
Pass 2 — Heuristics (Nielsen-style scan): visibility of state, match to real
          world terms, user control (undo/escape), consistency, error
          prevention, recognition over recall.
Pass 3 — Hierarchy & consistency: visual weight order, alignment, spacing
          rhythm, and match against existing components (design-tokens-and-systems).
```

2. **Write findings as severity-tagged, principle-backed items**, not taste:

```
[BLOCKER] Primary action "Save" is visually quieter than "Cancel" —
          hierarchy false, violates goal-fit.
[MAJOR ] Destructive "Delete" has no confirmation — error prevention.
[MINOR ] Label "File" vs "Document" differs from onboarding copy — consistency.
```

3. **Run a task-based check.** If a real user is available, watch one task
   execution without steering; if not, run the task script cold as a stranger
   and record every place the design had to be helped (see
   `all-you-need-skill` `references/design/usability-testing.md`).
4. **Verify in bounded passes, not an open loop.** Build fully, then inspect
   once in a batched round (desktop and mobile together), fix everything it
   shows in one batch, confirm with at most one more round, and stop. Open-ended
   self-QA burns budget doing worse what the finish pass does better.
   Triage: broken/blocked tasks + data loss → missing states → flow/hierarchy/
   responsive/system drift → visual & motion inconsistency → code/asset cleanup.
   Don't perfect one corner while the rest sits below the same bar.
5. **Verify the build against the spec.** After implementation, check the
   rendered screen against the handoff spec (`prototyping-and-handoff.md`):
   states exercised, tokens used, contrast verified, keyboard flow complete.
   Visual regression (screenshot diff at the breakpoints) catches drift the
   eye misses; check the built UI against `DESIGN.md`, not memory (see
   `design-context.md`).
6. **Fix or formally defer every finding before build.** A finding that stays
   open is a shortcut — it goes through Section 7, not into the code silently.
7. **Keep the critique record** next to the design (spec or ADR) so later
   changes don't reintroduce the same blocker.

### 5. When the default doesn't apply

- **Explicit throwaway/demo scope** — "quick mock for the pitch, don't
   overthink it"; a single goal-fit pass is enough, and demo-only status is
   stated in the spec.
- **Hard constraint — time-boxed fix on a shipped screen** — a small change to
   a live screen; critique only the delta against the existing pattern, not
   the whole screen.
- **Designer/decision-owner overrides a finding** — a human explicitly accepts
   a trade-off (e.g. brand wants a louder hero); record the decision in an ADR
   and move on — that's a decision, not a shortcut.

### 6. Red flags (stopgap smells specific to this file)

- "Looks good" as the whole critique, with no named principle.
- Criticism expressed as taste ("it feels off") with no fix or severity.
- A blocker found in critique shipped anyway "to save time" with no record.
- Only the happy path critiqued or tested; error/empty/loading never mentioned.
- A screen that contradicts the design system because "this case is special"
   with no rationale.
- The same task script run by the author immediately after writing it
   (answers are still fresh) — that's smoke-testing, not usability testing.
- Critique done after build ("let's see how it feels once it's running") as
   the first pass.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "shipping the primary action with equal
   visual weight to its neighbors, known to hurt task completion."
2. Name the specific cost of not fixing it: e.g. "users hesitate or miss the
   main action, measurable as lower completion on the core task, and the
   hierarchy fix later becomes a visual rework of the screen."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "restore hierarchy on primary action — owner: [name], trigger: next
   usability pass or first completion-rate event below target."

### 8. Cross-references

- Depends on: `research-and-requirements.md` — the goal-fit pass needs the
   stated user and job.
- Depends on: `design-modes.md` — the goal-fit pass checks the strongest
   element against the mode's success.
- Depends on: `interaction-and-states.md` — state coverage is critiqued
   against the flow's states.
- Depends on: `prototyping-and-handoff.md` — the build is verified against the
   spec, not against memory.
- See also: `taste-and-anti-patterns.md` — the AI-template and Refuse checks
   are part of the goal-fit pass.
- See also: `motion-and-animation.md` — motion is reviewed against the
   "one authored moment" and never-ship rules.
- See also: `all-you-need-skill` `references/design/design-critique.md` and
   `references/design/usability-testing.md` for the process-level versions.
- See also: `all-you-need-skill` `core/verification.md` — the design-side of
   verifying the code actually works for a person.
- See also: `all-you-need-skill` `references/quality/observability.md` — usage
   events re-validate the same assumptions after launch.
