# 04 · Deposit Amount vs Annual Ceiling (בחירת סכום הפקדה מול תקרה) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

| Scenario | Expected |
|---|---|
| Customer selects one-time deposit type | One-time amount field is available; one-time max = ceiling |
| Customer selects monthly deposit type | Monthly amount field is available; monthly max = (ceiling − one-time) ÷ N (N = months from the current month through December, inclusive) |
| Customer selects both | Both one-time and monthly fields are available |
| Customer enters a one-time amount | Monthly field max recomputes dynamically to (ceiling − one-time) ÷ N (N = months from the current month through December, inclusive) |
| Screen loads | The annual ceiling (תקרה) is displayed |

_Note: the Specification's acceptance criteria are now defined (2026-06-18); the ceiling **data source** remains 🔴 (Rafi). Add boundary cases — June → ÷7, December → ÷1, January → ÷12 — and the **snap-to-max** behavior when a value exceeds the box max._

## Manual tests

1. Open the "choose deposit amount" screen and confirm the annual ceiling (תקרה) is shown.
2. Choose one-time only; confirm the one-time max equals the ceiling.
3. Enter a one-time amount; confirm the monthly field's max updates dynamically to (ceiling − one-time) ÷ N (N = months from the current month through December, inclusive).
4. Choose both; confirm both fields are present and constrained by the max logic.

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] Customer can choose one-time / monthly / both deposit types.
- [ ] One-time max = ceiling.
- [ ] Monthly max = (ceiling − one-time) ÷ N (N = months from the current month through December, inclusive).
- [ ] Per-field max amounts update dynamically as the customer enters values.
- [ ] The annual ceiling (תקרה) is shown on screen.
