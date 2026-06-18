# 09 · ID Photo Upload (העלאת צילום תעודת זהות) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

| Scenario | Expected |
|---|---|
| Standard ID upload | Customer can upload **ID photo** front **and** back. |
| Old ID upload | Only the **front** is required/uploaded (no back). |
| Minor join | Parent's **ספח** can additionally be uploaded. |
| Upload in progress | Upload-in-progress state is shown (screen 13א). |
| Upload fails | Upload-error state is shown (screen 13ב). |

_(Acceptance criteria are not yet stated in the Specification; refine these once the PM completes section 6.)_

## Manual tests

1. Reach the **ID-photo upload screen**; select a front image and confirm the in-progress state appears (13א), then success.
2. Upload the back image (standard ID); confirm both front & back are captured.
3. For an **old ID**, confirm only the front is requested.
4. For a **minor**, confirm the parent's **ספח** can be added.
5. Force a file error and confirm the upload-error state appears (13ב).

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] Fund owner can upload ID photo front & back.
- [ ] Old ID requires front only.
- [ ] Minor join allows uploading the parent's ספח.
- [ ] Upload-in-progress state is shown (13א).
- [ ] Upload-error state is shown (13ב).
- [ ] In-progress / error copy confirmed (13א / 13ב). 🟡
