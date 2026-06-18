# 10 · Summary, Confirmation & Success (סיכום, אישור והשלמת הבקשה) — Specification

> Owner: Product Manager (מנהל המוצר). Status: 🟡 partial. **Stub — not yet specified.** Screen(s): (summary) a review screen listing amount, fees, tracks and the mandatory declaration checkboxes that gate submit; (success) a confirmation screen with the fund number and links to download the three generated PDFs. Figma ref: screens 14 (summary), 15 (success) — *internal numbering; the developer's Figma file has no screen numbers.* Source: `../../reference/flow-explanation-2026-06-17.md` (current flow) · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` (background).

## 1. The problem (מה הבעיה)

Before submitting, the customer needs to review what they are about to commit to (amount, fees, tracks) and confirm the mandatory declarations; after submitting, they need clear confirmation that the join succeeded — with the fund number and the generated documents.

## 2. What the user wants (מה המשתמש רוצה)

To see a clear summary of their request, tick the required declaration checkboxes, submit, and then receive confirmation with their fund number and the ability to download the documents that were generated.

## 3. User stories

- Summary + confirmation (screen 14, logic as before — checkboxes gate submit) → success (screen 15) with the fund number.

## 4. Requirements

- **Summary screen (screen 14):** a review screen listing **amount, fees, tracks** and the **mandatory declaration checkboxes**; the checkboxes **gate submit** (logic as before).
- **Between 14 and 15:** three PDFs are generated in the back — **בקשת הצטרפות**, **טופס הכר את הלקוח (KYC)**, **עלות שנתית צפויה** — which the customer can **download**, and which are then transmitted & filed as today (see `11-backend-emit` / Glikson).
- **Success screen (screen 15):** a confirmation screen with the **fund number** and links to download the three generated PDFs.
- **No digital signature.** 🟡
- **Service(s):** `OrderDocumentService` + `EnterpriseDistributionService` + `SRV_Documents/GetAnnualCost` (the 3 PDFs). 🟡

## 5. Edge cases

_TBD — for the Product Manager to complete._

## 6. Acceptance criteria

_TBD — for the Product Manager to complete._

## 7. Flows

- Summary (screen 14): customer reviews amount, fees, tracks; ticks the mandatory declaration checkboxes (these gate submit) → submit.
- Between 14 and 15: three PDFs generated in the back (בקשת הצטרפות, טופס הכר את הלקוח (KYC), עלות שנתית צפויה), then transmitted & filed as today (see `11-backend-emit` / Glikson).
- Success (screen 15): confirmation screen shows the fund number and download links for the three generated PDFs.

## 8. UX

- **Summary screen (screen 14):** lists amount, fees, tracks; mandatory declaration checkboxes that gate submit.
- **Success screen (screen 15):** shows the fund number; links to download the three generated PDFs (בקשת הצטרפות, טופס הכר את הלקוח (KYC), עלות שנתית צפויה).

## 9. Open questions

- 🟡 Which service generates each of the 3 PDFs (Glikson vs `OrderDocumentService`) — see `11-backend-emit`. (**Blocked by**)
