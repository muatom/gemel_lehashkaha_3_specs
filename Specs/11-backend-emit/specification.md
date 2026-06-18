# 11 · Back-Office Emission & Document Generation (שידור עורפי ויצירת מסמכים) — Specification

> Owner: Product Manager (מנהל המוצר). Status: 🟡 parity + new doc-gen. **Stub — not yet specified.** Screen(s): — (behind the scenes; the 3 PDFs are surfaced for download on the success screen, 15). Figma ref: — (no screen) — *internal numbering; the developer's Figma file has no screen numbers.* Source: `../../reference/flow-explanation-2026-06-17.md` (current flow) · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` (background).

## 1. The problem (מה הבעיה)

Once a customer finishes the join flow, the request must reach Migdal's back office and the completion documents must be produced and filed — exactly as today — without losing parity, while adding the new in-flow generation of the three completion PDFs.

## 2. What the user wants (מה המשתמש רוצה)

The customer wants their join request to be processed reliably after submission, and to be able to **download their three completion documents** (בקשת הצטרפות, הכר את הלקוח, עלות שנתית צפויה) at the end of the flow.

## 3. User stories

- Emit to the back office identically to today (Glikson → XML → Sigal; Noga 17:00 Sun–Thu; filing to IMAGE).
- **New:** generate the **three completion PDFs** (בקשת הצטרפות, הכר את הלקוח, עלות שנתית צפויה) between summary and success, make them downloadable, and transmit & file them as today. The document-generation feature belongs to the **Glikson** service.

## 4. Requirements

- Emit to the back office **identically to today**: Glikson → XML → Sigal; Noga 17:00 Sun–Thu; filing to IMAGE.
- **New:** generate the **three completion PDFs** — `בקשת הצטרפות`, `הכר את הלקוח`, `עלות שנתית צפויה` — between the summary and success screens.
- The three PDFs must be **downloadable** (surfaced on the success screen, 15).
- The three PDFs must be **transmitted & filed** as today.
- The document-generation feature belongs to the **Glikson** service.

## 5. Edge cases

_TBD — for the Product Manager to complete._

## 6. Acceptance criteria

_TBD — for the Product Manager to complete._

## 7. Flows

- Back-office emission path (parity): Glikson → XML → Sigal; `Noga` batch at 17:00 Sun–Thu; filing to IMAGE.
- New doc-gen path: generate the three completion PDFs **between summary and success**, surface them for download on the success screen (15), then transmit & file as today.
- Hold/created behavior depends on `14-aml-redpath`. 🟡

## 8. UX

- The **three completion PDFs** (`בקשת הצטרפות`, `הכר את הלקוח`, `עלות שנתית צפויה`) are surfaced for **download on the success screen (15)**.

## 9. Open questions

- 🟡 Which service generates each PDF (Glikson vs `OrderDocumentService`).
- Hold/created behavior depends on `14-aml-redpath`.
- 🟡 `Noga` (batch transmission scheduling) to verify.
