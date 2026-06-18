# 14 · AML "Yes" Handling / Red Path (טיפול בתשובות "כן" / מסלול אדום · AML) — Specification

> Owner: Product Manager (מנהל המוצר). Status: 🟡 defined — was 🔴🔴. **Stub — not yet a full spec.** Screen(s): The **KYC block / error** screen — heading along the lines of **"לא ניתן להמשיך בתהליך… לפי הנתונים…"**, a customer-service note (**מוקד שירות הלקוחות, טלפון 076-5678903**, days/hours), and a primary button **"בחזרה לאתר מגדל"** that returns the user to where they came from. Figma ref: the **6-block** screen (the "cannot continue" state in the `היכרות פיננסית` stage). *Numbers are an internal board reference; the developer's Figma file has no screen numbers.* Source: `../../reference/flow-explanation-2026-06-18.md` (current flow) · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §7.6, §11 (background).

## 1. The problem (מה הבעיה)

A customer whose self-declared KYC answers indicate a disqualifying AML/regulatory condition must not be allowed to complete the join **digitally**. Without a clear stop, such a customer could proceed to deposit/standing-order set-up the digital flow is not allowed to serve.

## 2. What the user wants (מה המשתמש רוצה)

A clear, non-confusing "we can't continue online" message when their answers disqualify the digital path, plus a way to reach a human (customer-service contact) and a route back to the Migdal site — rather than a dead end or a silent failure.

## 3. User stories

- When the customer answers **"כן"** to a **non-business** KYC question on `06` (Q1 other-country income, Q2 AML rejection, Q4 deposits from abroad, Q5 PEP), they reach the **block screen**, which **stops the digital process** and returns them to the Migdal site.
- **Business-owner "Yes" does *not* block** (→ business field, `07`); **all "No" continues** (→ source of funds `08` → income `09`). A non-business "Yes" **blocks regardless** of the business-owner answer.

## 4. Requirements

- **Triggers (any one):** Q1 (other-country businesses/income) · Q2 (financial-institution AML rejection) · Q4 (deposits from abroad) · Q5 (PEP) = **"כן"** → navigate to the **block screen**; the digital process **does not continue**.
- **Non-trigger:** Q3 (**"בעל עסק"**) = "כן" → business field (`07`), **not** a block.
- **Precedence:** if a customer answers "כן" to both Q3 and a non-business question → **block wins** (the non-business "Yes" blocks regardless of the business-owner answer).
- The block screen offers a single primary action: **"בחזרה לאתר מגדל"** (return to origin). **No deposit / standing order** is set up from this path in the digital flow.
- **Epic 1 = collection only:** the block is enforced by the **flow** on the self-declared answers; there is **no live RAM blocking query** inside the flow (`ReceivingFormCheckService` (RAM) `SS-KYC` 🟡 — confirm; see `06` Open questions). The answers are recorded (collection-only).

### Out of scope
- The KYC **questionnaire & routing table** → `06-kyc-questionnaire`.
- Back-office handling of a blocked applicant (operations) — flag to `11-backend-emit` if any record is emitted.

## 5. Edge cases

- Customer answers "כן" to **both** Q3 (בעל עסק) **and** a non-business question (Q1/Q2/Q4/Q5) → **block wins** (block screen, not `07`).

## 6. Acceptance criteria

- [ ] Any non-business "Yes" (Q1/Q2/Q4/Q5) → **block screen**; flow stops.
- [ ] Business-owner-only "Yes" → **not** blocked (→ `07`).
- [ ] Block screen shows the can't-continue message + customer-service contact + **"בחזרה לאתר מגדל"**.
- [ ] Block occurs **even if** "בעל עסק" is also "Yes".

## 7. Flows

- **Block path:** non-business KYC "כן" (Q1/Q2/Q4/Q5) on `06` → **block screen** → primary action **"בחזרה לאתר מגדל"** returns the user to where they came from. The digital process does not continue; no deposit / standing order is set up.
- **Continue path (for contrast):** all "No" → source of funds (`08`) → income (`09`); business-owner-only "Yes" (Q3) → business field (`07`).

## 8. UX

- **KYC block / error** screen in the `היכרות פיננסית` stage:
  - Heading along the lines of **"לא ניתן להמשיך בתהליך… לפי הנתונים…"**
  - Customer-service note: **מוקד שירות הלקוחות, טלפון 076-5678903**, days/hours.
  - Primary button **"בחזרה לאתר מגדל"** that returns the user to where they came from.

## 9. Open questions

- 🟡 Confirm the exact customer-service **copy & phone** on the block screen (design shows 076-5678903 — confirm).
- 🟡 **Operational handling** of a blocked applicant (is anything recorded/emitted to the back office?).
- 🔴/🟡 **RAM placement** — see `06` (for Rafi): is a live RAM check ever invoked, or is Epic 1 strictly collection-only?
