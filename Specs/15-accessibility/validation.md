# 15 · Accessibility (התאמות נגישות) — cross-cutting ⚙️ — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

The Specification's acceptance criteria are still a stub (🟡 / `TODO`), so only the
high-level functional intent can be seeded here.

| Scenario | Expected |
|---|---|
| Tester runs the automated a11y check across every screen of the join flow | All automated accessibility checks pass on every screen 🟡 |
| Tester performs a manual screen-reader pass per screen | All content and errors are announced; user can complete the screen via screen reader 🟡 |
| Tester performs a manual keyboard-only pass per screen | All controls reachable and operable by keyboard; focus order is logical 🟡 |

_Further test cases TBD — derive from the Specification once the PM completes the
acceptance criteria and confirms the binding standard (likely **IS 5568** ≈ WCAG 2.0 AA)._

## Manual tests

1. On each screen of the join flow, navigate using only the keyboard (Tab / Shift+Tab /
   Enter) and confirm every control is reachable and operable, with a logical focus order. 🟡
2. On each screen, run a screen reader and confirm headings, fields, and error messages
   are announced and understandable. 🟡
3. Trigger validation errors on each screen and confirm the error messages are accessible
   (announced and associated with their fields). 🟡

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] Automated a11y checks pass on every screen of the join flow. 🟡
- [ ] Manual screen-reader pass completed per screen. 🟡
- [ ] Manual keyboard-navigation pass completed per screen. 🟡
- [ ] Color contrast verified across all screens. 🟡
- [ ] Focus order verified across all screens. 🟡
- [ ] Error messages are accessible across all screens. 🟡
- [ ] Binding standard & level confirmed with Digital (likely **IS 5568** ≈ WCAG 2.0 AA). 🟡
