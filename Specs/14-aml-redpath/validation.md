# 14 · AML "Yes" Handling / Red Path (טיפול בתשובות "כן" / מסלול אדום · AML) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

| # | Scenario | Expected |
|---|---|---|
| 1 | Customer answers "כן" to Q1 (other-country income) on `06` | Routed to the **block screen**; digital flow stops |
| 2 | Customer answers "כן" to Q2 (financial-institution AML rejection) | Routed to the **block screen**; digital flow stops |
| 3 | Customer answers "כן" to Q4 (deposits from abroad) | Routed to the **block screen**; digital flow stops |
| 4 | Customer answers "כן" to Q5 (PEP) | Routed to the **block screen**; digital flow stops |
| 5 | Customer answers "כן" to Q3 (בעל עסק) **only** | **Not** blocked; routed to business field (`07`) |
| 6 | Customer answers "כן" to Q3 **and** a non-business question (Q1/Q2/Q4/Q5) | **Block wins** — routed to the **block screen**, not `07` |
| 7 | Customer answers "לא" to all KYC questions | Continues to source of funds (`08`) → income (`09`) |
| 8 | On the block screen | Shows can't-continue message + customer-service contact + **"בחזרה לאתר מגדל"**; no deposit / standing order is set up |
| 9 | Customer clicks **"בחזרה לאתר מגדל"** | Returns the user to where they came from (Migdal site) |

## Manual tests

1. Start the join flow, reach the `היכרות פיננסית` KYC screen (`06`).
2. Answer "כן" to Q5 (PEP); confirm navigation to the block screen and that the flow does not continue.
3. Confirm the block screen shows the can't-continue heading, the customer-service contact, and the **"בחזרה לאתר מגדל"** button.
4. Click **"בחזרה לאתר מגדל"** and confirm return to the Migdal site of origin.
5. Restart; answer "כן" to Q3 (בעל עסק) only and confirm routing to `07` (no block).
6. Restart; answer "כן" to Q3 **and** Q1 and confirm the block screen is shown (block wins).

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] Any non-business "Yes" (Q1/Q2/Q4/Q5) → **block screen**; flow stops.
- [ ] Business-owner-only "Yes" → **not** blocked (→ `07`).
- [ ] Block screen shows the can't-continue message + customer-service contact + **"בחזרה לאתר מגדל"**.
- [ ] Block occurs **even if** "בעל עסק" is also "Yes".
- [ ] No deposit / standing order is set up from the block path.
