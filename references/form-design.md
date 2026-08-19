## Form Design

**Applies to:** any design task that collects input — forms, filters, settings,
search, checkout — including field layout, labels, validation, error handling,
and keyboard/submission behavior.

**Tier:** reference

---

### 1. Rule

Design forms so the user never has to think about the form: one column, clear
labels always visible, the right input type per field, inline and specific
validation, and a primary submit that is obvious and safe. Errors say what to
do, not just what's wrong.

### 2. Why this matters (long-term cost of getting it wrong)

- A multi-column or over-dense form multiplies confusion: users skip fields,
   submit wrong data, and the support cost of bad data outlives the build by
   years.
- Placeholder-only labels vanish on input, forcing users to remember what the
   field was; the result is error-prone data entry on the most-read element of
   your product.
- Vague validation ("Invalid input") makes users guess the fix; each guess is a
   failed submission, and failed submissions are churned sessions.
- Forms that don't handle submit/processing/error states visibly cause double
   submissions, which charge twice or create duplicates that corrupt data.

### 3. Decision checklist

- [ ] Is the form single-column (or a justified two-column exception), with
      one primary action that is obvious?
- [ ] Does every field have a visible label (not placeholder-only), and is the
      label wording the user's own term?
- [ ] Is the input type correct for the data — email, number, password
      (with show/hide), date, select vs free-text?
- [ ] Is validation inline, specific, and actionable — field-level, on the
      right field, with the fix stated?
- [ ] Is the submit flow complete: disabled/pending state while processing, a
      definitive result, and no silent failure?
- [ ] Does the form work with the keyboard alone — tab order matches visual
      order, Enter submits, focus lands on the first invalid field?

### 4. Default pattern

1. **One column, one primary action.** Fields stack vertically; group related
   fields with a heading; the primary submit sits at the bottom (or top-right
   for filters) and is visually strongest. A second action (Cancel) is
   secondary, never equal.
2. **Labels always visible, above the field.** Top-aligned labels above the
   input are fastest to scan. Placeholder text only hints at examples, never
   replaces the label. Mark optional fields (`(optional)`), not required ones
   — required is the default.
3. **Use the right input type.** Email/number/date/tel input modes, a native
   `<select>` over custom menus unless a real reason, autocomplete attributes
   on address/name/email fields so browsers can fill (see
   `accessibility-design.md`).
4. **Validate inline, at the right moment.** Validate on blur or submit (not
   on every keystroke); show the error under the failing field with a clear
   message and a non-color indicator. On submit, focus the first invalid field.

```
BAD : "Invalid input" on the whole form.
GOOD: under the email field: "Enter an email like name@example.com." + error icon
```

5. **Write errors that give the fix.** Format, example, or range, not a code:
   "Password must be at least 8 characters" beats "Weak password."
6. **Handle the full submit lifecycle.** Disable the button while processing,
   show pending state, then success (a confirmation view/message) or a
   field-level error. Never leave the user unsure whether it went through
   (see `interaction-and-states.md`).
7. **Default values and smart defaults.** Pre-fill what you can (from account,
   location, history); every pre-filled field is one fewer error. Guard
   destructive controls behind confirmation (see `interaction-and-states.md`).

### 5. When the default doesn't apply

- **Explicit dense/advanced scope** — a power-user or data-entry tool where the
   user asked for compact multi-field rows and hotkeys; justified exceptions,
   kept stated.
- **Hard constraint — legal/compliance fields** — regulated fields must keep
   their exact wording and layout; wrap surrounding UI in the standard voice.
- **Explicit inline-edit scope** — in-place editing on a data grid; then field
   rules still apply (labels, validation), but layout adapts to the cell.

### 6. Red flags (stopgap smells specific to this file)

- Placeholder text used as the only label.
- A two- or three-column form with no stated reason.
- Validation only on submit, or only on the whole form, with generic text.
- Error messages that name the field state but not the fix.
- No visible pending/processing state on submit, so double-submit is possible.
- Inputs that don't map to the right type/autocomplete (a date typed by hand
  where a date picker exists).
- Tab order that jumps because the visual order was changed without the
  keyboard order.

### 7. If a shortcut is genuinely necessary

Never silent. Required output:

1. Name what's being deferred: e.g. "shipping validation as a single generic
   error banner until field-level rules are defined."
2. Name the specific cost of not fixing it: e.g. "users can't tell which field
   failed or how to fix it, so submissions keep failing and sessions churn —
   and the field-level retrofit touches every form."
3. Write it into an ADR or a tracked TODO with an owner and a trigger: TODO
   "implement field-level validation and focus-first-invalid — owner: [name],
   trigger: the form's data contract is finalized or the first failed
   submission is observed."

### 8. Cross-references

- Depends on: `interaction-and-states.md` — field and submit states follow the
  same rules.
- Depends on: `accessibility-design.md` — labels, autocomplete, keyboard, and
  error announcements are WCAG-required.
- See also: `layout-and-spacing.md` — the single-column rhythm comes from the
  spacing scale.
- See also: `all-you-need-skill` `references/design/ux-writing.md` for
  form-copy patterns (labels, errors, confirmations).
- See also: `fullstack-web` `references/forms-and-validation.md` for the
  implementation side (client vs server validation).
