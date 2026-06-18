# 11 · Back-Office Emission & Document Generation (שידור עורפי ויצירת מסמכים) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

The Specification's acceptance criteria are still `TBD`. The following functional checks are derived from the stated Story / behavior:

| Scenario | Expected |
|---|---|
| Customer completes the join flow | Request is emitted to the back office identically to today (Glikson → XML → Sigal; `Noga` 17:00 Sun–Thu; filing to IMAGE) |
| Customer reaches the step between summary and success | The three completion PDFs (`בקשת הצטרפות`, `הכר את הלקוח`, `עלות שנתית צפויה`) are generated |
| Customer is on the success screen (15) | The three PDFs are available for download |
| Documents are produced | They are transmitted & filed as today |

_Note: full functional test cases are blocked until the Specification's acceptance criteria are completed by the PM._

## Manual tests

1. Complete a join flow end-to-end and confirm the request reaches the back office as today.
2. At the step between summary and success, confirm the three PDFs (`בקשת הצטרפות`, `הכר את הלקוח`, `עלות שנתית צפויה`) are generated.
3. On the success screen (15), download each of the three PDFs and confirm they open.
4. Confirm the three documents are transmitted & filed as today.

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] Request is emitted to the back office identically to today (Glikson → XML → Sigal; `Noga` 17:00 Sun–Thu; filing to IMAGE)
- [ ] The three completion PDFs (`בקשת הצטרפות`, `הכר את הלקוח`, `עלות שנתית צפויה`) are generated between summary and success
- [ ] The three PDFs are downloadable on the success screen (15)
- [ ] The three PDFs are transmitted & filed as today
