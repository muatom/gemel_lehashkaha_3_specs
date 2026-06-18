# 09 · ID Photo Upload (העלאת צילום תעודת זהות) — Specification

> Owner: Product Manager (מנהל המוצר). Status: 🟡 partial. **Stub — not yet specified.** Screen(s): The ID-photo upload screen (front & back), with visible upload-in-progress and upload-error states. Figma ref: screens 13 / 13א / 13ב — *internal numbering; the developer's Figma file has no screen numbers.* Source: `../../reference/flow-explanation-2026-06-17.md` (current flow) · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` (background).

## 1. The problem (מה הבעיה)

The fund owner's identity document must be captured as part of the join flow. The flow needs the customer to upload a photo of their **תעודת זהות** (front & back), including the variant rules (old ID, minor's ספח), with clear feedback while the file uploads and when it fails.

## 2. What the user wants (מה המשתמש רוצה)

The customer wants to upload their ID photo simply and know whether the upload succeeded — seeing an in-progress indicator and a clear error if a file fails, without losing their place in the flow.

## 3. User stories

- As a fund owner, I want to upload my **ID photo** — front & back (old ID — front only) — so my identity document is captured for the join.
- As a parent joining on behalf of a minor, I also want to add the parent's **ספח** so the minor's record is complete.
- As a customer uploading a file, I want to see the **upload-in-progress** and **upload-error** states (screens 13א / 13ב) so I know whether my upload worked.

## 4. Requirements

- Upload the fund owner's **ID photo** — front & back (`old ID` — front only). ✅
- A **minor** also adds the parent's **ספח**. ✅
- **Upload-in-progress** and **file-error** states are defined (screens 13א / 13ב). 🟡 — confirm copy.

## 5. Edge cases

- **Old ID:** front only (no back). ✅
- **Minor:** parent's **ספח** is additionally uploaded. ✅
- **File error:** upload-error state shown (screen 13ב). 🟡 — confirm copy.

## 6. Acceptance criteria

_TBD — for the Product Manager to complete._

## 7. Flows

- ID-photo upload screen (front & back) → on file selection, show **upload-in-progress** state (screen 13א) → on success, file is captured; on failure, show **upload-error** state (screen 13ב).

## 8. UX

- The **ID-photo upload screen** (front & back), with visible **upload-in-progress** and **upload-error** states (screens 13 / 13א / 13ב).
- Variant: **old ID** — front only; **minor** — additionally the parent's **ספח**.
- Copy for the in-progress and error states (13א / 13ב) is to be confirmed.

## 9. Open questions

- 🟡 The upload state/error views are now shown (13א / 13ב) — **confirm copy**.
