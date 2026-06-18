# 01 · Entry to the Join Flow (כניסה לתהליך ההצטרפות) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

| Scenario | Expected |
|---|---|
| Open the top bar **before login** | The entry / process-start CTA for the join flow is visible and reachable |
| Open the top bar **after login** | The entry / process-start CTA for the join flow is visible and reachable |
| Click the begin CTA on the process-start / landing screen | The join flow starts |
| Click the request-callback CTA (שיחזרו אלי) | A callback request is submitted (via `CreateServiceCallService`) 🟡 |

_Note: the Specification's acceptance criteria are still TBD; expand these cases once the PM completes section 6._

## Manual tests

1. From the top bar **before login**, locate the join-flow entry and open the process-start / landing screen.
2. From the top bar **after login**, locate the join-flow entry and open the process-start / landing screen.
3. From the landing screen, start the join flow via the begin CTA.
4. From the landing screen, request a callback (שיחזרו אלי) and confirm the request is acknowledged.

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] Entry to the join flow is reachable from the top bar **before login**
- [ ] Entry to the join flow is reachable from the top bar **after login**
- [ ] The process-start / landing screen offers a CTA to begin the join flow
- [ ] The process-start / landing screen offers a CTA to request a callback (שיחזרו אלי)
