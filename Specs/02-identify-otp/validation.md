# 02 · Mobile Verification (אימות מספר נייד · OTP) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

The Specification has no acceptance criteria yet (🔴 stub). The functional checks below are derived from the stated behavior; complete them once the PM fills section 6.

| Scenario | Expected |
|---|---|
| Customer reaches OTP after the personal-details screen | The OTP screen appears **after** the personal details (screen 2), not before |
| Customer enters the personal details with a mobile number on 1א/1ב, then reaches OTP | A code is sent to that phone; the customer can enter it to verify the number |
| Customer did not receive the SMS and selects "resend" | A new code is sent ("didn't receive — resend") |
| Customer cannot receive the SMS and selects "send the code to my email instead" | The code is delivered via the email option instead |
| Customer completes OTP | The mobile number is treated as verified (mobile verification only — not login) |

## Manual tests

1. Enter personal details including a mobile number on screen 1א/1ב and proceed.
2. Confirm the OTP code-entry screen appears (after personal details), showing a code field, a "didn't receive the code? resend" action, and a "send the code to my email instead" option.
3. Trigger "resend" and confirm a code can be requested again.
4. Choose "send the code to my email instead" and confirm the alternate delivery path.

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] OTP screen appears **after** the personal details (screen 2), not before.
- [ ] Code is sent to the phone entered on the details screen (1א/1ב).
- [ ] "Didn't receive — resend" action is available and works.
- [ ] "Send the code to my email instead" option is available and works.
- [ ] OTP verifies the mobile number only (not used as login).
