# 16 · Glassbox — Session Recording (הקלטת סשנים) — cross-cutting ⚙️ — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

_TBD — derive from the Specification once the PM completes it._ *(The Specification's acceptance criteria are still `TODO`; only the capture scope and masking policy are seeded.)*

| Scenario | Expected |
|---|---|
| Customer completes a session across flow screens | Session is captured for replay; **step parameters**, **Visual Name**, **red errors** and **Ajax** are recorded. |
| Customer enters PII / OTP / uploads a document | Those sensitive fields are **masked** in the recording (not visible on replay). |

## Manual tests

- Run an end-to-end join session as a test customer; confirm the session appears in Glassbox for replay.
- Trigger a red error mid-flow; confirm it is captured.
- Enter PII and OTP and upload a document; replay the session and confirm those values are masked.

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] Glassbox session recording is active across all flow screens (cross-cutting).
- [ ] Step parameters, Visual Name, red errors, and Ajax are captured.
- [ ] PII, OTP, and uploaded documents are masked in recordings.
- [ ] Tag-based event analytics / GA4 remain out of scope (handled by `13-analytics-bo`).
