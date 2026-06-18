# 08 · Bank Account & Payment Routing (פרטי חשבון בנק וניתוב תשלום) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

The source spec has no `Acceptance criteria` (TODO). Functional cases below are derived from the routing decisions (✅) that are stated:

| Scenario | Expected |
|---|---|
| Customer chose **monthly** (חודשית) deposit | Show bank-account details form (screen 10), then a pop-up confirmation/חיווי (screen 10א); customer sets up a debit authorization (הרשאה לחיוב) at their own bank under קוד מוסד 602 |
| Customer chose **one-time** (חד-פעמית) deposit | Show bank-transfer (העברה בנקאית) screen with upload of the transfer reference/אסמכתא (screen 11), including in-progress / error states as in the ID screens |
| Customer chose **both** | Show both paths combined (screen 12) |
| Upload of אסמכתא is in progress / fails | Show upload progress / error views as in the ID screens |

## Manual tests

1. Select **monthly** frequency upstream → confirm screen 10 (bank-account details) appears, then the 10א pop-up confirmation (חיווי) is shown.
2. Select **one-time** frequency upstream → confirm screen 11 appears and an אסמכתא can be uploaded, with visible progress and an error state on failure.
3. Select **both** → confirm screen 12 presents both paths.

## Evals
_TBD — QA / technical._

## Performance tests
_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] **monthly** routes to bank-account details (screen 10) → pop-up confirmation/חיווי (screen 10א).
- [ ] **monthly** path reflects a debit authorization (הרשאה לחיוב) at the customer's own bank, קוד מוסד 602.
- [ ] **one-time** routes to bank transfer + upload of the transfer reference/אסמכתא (screen 11).
- [ ] **one-time** upload shows in-progress and error states (as in the ID screens).
- [ ] **both** routes to the combined path (screen 12).
