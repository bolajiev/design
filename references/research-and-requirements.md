## Research and Requirements

**Applies to:** the start of any design task — before the first wireframe or
component, the moment when the user, their job, the success criteria, and the
constraints are named and written down.

**Tier:** reference

---

### 1. Rule

Design from evidence about the actual user and their task, not from opinion
about what a screen should look like. Before any layout, write down who the
user is, the one job this design completes, the success criteria, and the hard
constraints — then keep that note in the spec the build references.

### 2. Why this matters (long-term cost of getting it wrong)

- Building on an assumed user solves the wrong problem well; the rework is a
  full redesign of the flow, not a patch, because every screen was sized for
  the wrong task.
- Without written success criteria, "done" is whoever reviews last's opinion,
  and the design churns with each author instead of converging on a target.
- Unstated constraints (platform, performance, brand, deadline) get discovered
  mid-build, and the design has to be re-cut around them after the layout is
  already set.
- A design with no named user is a target for the next agent to "improve" with
  their own guesses — the drift is permanent.

### 3. Decision checklist

- [ ] Can I name the primary user in one sentence — role, context, goal?
- [ ] What is the one job-to-be-done this design exists to complete, and is
      that stated as a user action ("classify this alert in < 10s"), not a
      feature list?
- [ ] What are the success criteria — how will we know the design works, and
      can each criterion be measured or observed?
- [ ] What are the hard constraints — platform, viewport, performance,
      brand/assets available, deadline — and which are confirmed vs assumed?
- [ ] Is the user/job/success note written where the build and review will see
      it, or only in my head?

### 4. Default pattern

1. **Write the user + job in one or two sentences.** Role, context, goal, and
   the primary action:
   `primary user = ops lead triaging nightly alerts; job = classify each alert
   as real or noise in under 10 seconds.`
2. **State success criteria as observable outcomes**, not completion:
   `task done when the user has marked 50 alerts in 5 minutes without opening
   more than 2 screens.` Each criterion must be checkable during review or by a
   usage event (see `all-you-need-skill` `references/quality/observability.md`).
3. **List constraints in three buckets**:
   - confirmed (user said it) — platform, brand assets, existing components;
   - inferred from the repo (check before assuming) — framework, viewport,
     patterns already in use;
   - assumed (state it and mark unverified) — everything else, with a revisit
     trigger (see `core/ambiguity-resolution.md`).
4. **Do a two-minute reality check.** If a user is reachable, ask one targeted
   question about the core step ("do you triage from a list or from pushed
   alerts?"). If not, write the assumption and mark it unverified — never
   silently skip.
5. **Grill the design before it starts.** Ask the sharpening questions that
   expose gaps while they're still cheap: what happens when the user already
   knows the answer, and when they don't? What's the one assumption that, if
   wrong, would require redesigning the flow? What does the user do the
   instant before this surface, and the instant after? If a question can't be
   answered, that gap is a risk to resolve or record — not a detail to smooth
   over.
6. **Record the output as a note in the spec or ADR**: user, job, flow, success
   criteria, constraints. The build references this note; it is not buried in
   a chat.
7. **Keep the note to one screen of text.** If it won't fit, the scope is
   too broad — cut secondary users to a one-liner each and flag them.

```
USER   : ops lead, 15 alerts/hour, hostile to clicks
JOB    : classify alert as real/noise in < 10s
FLOW   : open list -> scan -> open -> read context -> mark -> back at same scroll
SUCCESS: 50 alerts marked in 5 min, < 2 screens opened per alert
CONSTRAINT (confirmed) : existing component system, mobile-first
CONSTRAINT (assumed)   : users triage from the list, not inline — UNVERIFIED
```

### 5. When the default doesn't apply

- **Explicit demo/throwaway scope** — a pitch mock with a clear persona sketch
  marked as such is enough; success criteria can be "looks plausible" if the
  user said so.
- **Hard constraint — no user access** — building against an internal API with
  no reachable end user; then user and job are stated as explicit assumptions
  with a revisit trigger, not skipped.
- **Pure infrastructure UI** — a settings screen whose only user is the
  operator; name the operator, keep the note to two lines, and move on.

### 6. Red flags (stopgap smells specific to this file)

- Design starting with "I'll just put X on the screen" and no stated user or job.
- A persona that is a demographic (age, title) with no task attached.
- Success criteria written as features ("have a dashboard") instead of outcomes.
- "We know what the user wants" with no source for that knowledge.
- Constraints discovered mid-build that would have been obvious in a first pass
  of the repo (framework, viewport, existing components).
- A user/job note that lives only in the conversation, not in the spec.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "building from the assumed triage flow
   without validating it against a real ops lead."
2. Name the specific cost of not fixing it: e.g. "if the flow is wrong, the
   interaction layer gets a full redesign after the first usage event, rather
   than a one-line reorder now."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "validate assumed flow against a real user — owner: [name], trigger: first
   usage event shows < target task completion."

### 8. Cross-references

- Hands off to: `information-architecture.md` — the user flow becomes the
  screen structure and navigation.
- Hands off to: `design-modes.md` — the visitor's success names the surface
  mode.
- Hands off to: `design-context.md` — this note becomes PRODUCT.md so it
  survives across sessions.
- See also: `all-you-need-skill` `references/design/ux-research.md` for the
  full research process (interviews, evidence gathering).
- See also: `all-you-need-skill` `references/planning/requirements-elicitation.md`
  for turning the note into a full spec.
- See also: `all-you-need-skill` `core/ambiguity-resolution.md` — which
  constraints to ask about vs. assume.
- Escalates to: `all-you-need-skill` `core/architecture-decisions.md` when a
  research finding changes product direction (it's a decision, not a note).
