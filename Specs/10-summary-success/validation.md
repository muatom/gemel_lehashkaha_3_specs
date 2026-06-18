# 10 · Summary, Confirmation & Success (סיכום, אישור והשלמת הבקשה) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

| Scenario | Expected |
|---|---|
| Summary screen (14) shown | Lists amount, fees, tracks and the mandatory declaration checkboxes |
| Mandatory declaration checkboxes not all ticked | Submit is gated (cannot proceed) |
| All mandatory declaration checkboxes ticked → submit | Request submitted; flow proceeds toward success |
| Between submit (14) and success (15) | Three PDFs generated in the back — בקשת הצטרפות, טופס הכר את הלקוח (KYC), עלות שנתית צפויה |
| Success screen (15) shown | Confirmation screen displays the fund number |
| Success screen (15) — documents | Customer can download the three generated PDFs |
| Digital signature | None is required anywhere in this flow |

## Manual tests

1. Reach the summary screen (14); verify amount, fees and tracks match the request entered earlier.
2. Attempt to submit without ticking all mandatory declaration checkboxes; verify submit is blocked.
3. Tick all mandatory declaration checkboxes and submit; verify the flow proceeds.
4. On the success screen (15), verify the fund number is displayed.
5. On the success screen (15), verify the three PDFs (בקשת הצטרפות, טופס הכר את הלקוח (KYC), עלות שנתית צפויה) can be downloaded.

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] Summary screen (14) lists amount, fees and tracks.
- [ ] Mandatory declaration checkboxes gate submit (submit blocked until all ticked).
- [ ] Three PDFs (בקשת הצטרפות, טופס הכר את הלקוח (KYC), עלות שנתית צפויה) are generated between screens 14 and 15.
- [ ] Success screen (15) displays the fund number.
- [ ] Customer can download the three generated PDFs from the success screen.
- [ ] No digital signature is required.
