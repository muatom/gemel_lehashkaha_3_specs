# 08 · Bank Account & Payment Routing (פרטי חשבון בנק וניתוב תשלום) — Specification

> Owner: Product Manager (מנהל המוצר). Status: 🟡 partial — routing ✅. **Stub — not yet specified.** Fill just-in-time per `../../Constitution/roadmap.md`. Do not finalize a spec while it is blocked (🔴). Screen(s): (monthly) a bank-account details form followed by a pop-up confirmation (חיווי); (one-time) a screen to upload the bank-transfer reference (אסמכתא) with upload progress / error states; (both) a screen combining both. Figma ref (internal only): screens 10 / 10א (monthly), 11 (one-time), 12 (both) — *internal numbering; the developer's Figma file has no screen numbers.* Source: `../../reference/flow-explanation-2026-06-17.md` (current flow) · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` (background).

## 1. The problem (מה הבעיה)

After the customer has chosen a deposit frequency, the flow must collect the right payment details for that frequency and route the customer down the correct path — a **monthly** (חודשית) debit authorization, a **one-time** (חד-פעמית) bank transfer, or **both** — without showing irrelevant fields.

## 2. What the user wants (מה המשתמש רוצה)

The user wants to provide their bank/payment details once, on a screen that matches how they chose to deposit, and get clear confirmation (חיווי) that the payment instruction was set up correctly.

## 3. User stories

- As a customer depositing **monthly**, I enter my bank-account details (screen 10) and then see a pop-up confirmation/חיווי (screen 10א); I set up a debit authorization (הרשאה לחיוב) at my own bank under קוד מוסד 602.
- As a customer making a **one-time** deposit, I make a bank transfer (העברה בנקאית) and upload the transfer **reference/אסמכתא** (screen 11), with in-progress / error views as in the ID screens.
- As a customer doing **both**, I go through **both** paths (screen 12).

## 4. Requirements

- Route by deposit frequency:
  - **monthly** → bank-account details (screen 10) then a pop-up confirmation/חיווי (screen 10א). The customer sets up a debit authorization (הרשאה לחיוב) at their own bank, קוד מוסד 602. ✅ routing
  - **one-time** → bank transfer (העברה בנקאית) + upload the transfer **reference/אסמכתא** (screen 11; in-progress / error views as in the ID screens). ✅ routing
  - **both** → both paths (screen 12). ✅ routing
- Service(s) involved: `BankAndBranchesService` (+ `ENTImmediatePaymentsAPI` 🟡). Pull interfaces from `../../Constitution/contracts.md`.

## 5. Edge cases

- One-time upload (אסמכתא) in-progress and error states — mirror the ID screens' upload behavior.
- _TBD — for the Product Manager to complete._

## 6. Acceptance criteria

_TBD — for the Product Manager to complete._

## 7. Flows

- **monthly:** bank-account details form (screen 10) → pop-up confirmation/חיווי (screen 10א); debit authorization (הרשאה לחיוב) set up at the customer's own bank under קוד מוסד 602.
- **one-time:** bank transfer (העברה בנקאית) → upload transfer reference/אסמכתא (screen 11), with upload progress / error states.
- **both:** combine both of the above (screen 12).

## 8. UX

- **Monthly (screen 10 / 10א):** a bank-account details form, followed by a pop-up confirmation (חיווי). Confirm the 10א pop-up text (602).
- **One-time (screen 11):** a screen to upload the bank-transfer reference (אסמכתא) with upload progress / error states (as in the ID screens).
- **Both (screen 12):** a screen combining both paths.

## 9. Open questions

- 🟡 role of `ENTImmediatePaymentsAPI` (מס"ב) uncertain.
- Confirm the 10א pop-up text (602).
- Spec is a **stub — not yet specified**; sections marked TODO in the source remain to be filled.
