# Flow Revision — 2026-06-17 (screen-by-screen)

> **Source of truth for the *current* screen flow & numbering**, as revised 2026-06-17.
> Inputs: the updated screen board (`גמל להשקעה עמוד 2.pdf`) + the verbal explanation
> (`הנחיות עבודה.md`), reconciled with Tom (4 clarifications, see end).
>
> **Numbering note:** the screen numbers below are an **internal reference only** — the
> developer's Figma file has **no** screen numbers. Each spec therefore *describes* its
> screen so an agent can locate it.

## Screens
- **0 — Entry:** process-start screen, reachable from the top bar (before & after login).
- **1 — For whom:** default state; must choose **עבורי** or **עבור ילדיי**, which opens 1א / 1ב.
- **1א — Details (self):** first name, last name, mobile, email, **ID number only** (no ID
  issuance date — to be removed from the design) + a **mandatory checkbox = tax-residency
  declaration** (Gaia error if "continue" is pressed unchecked).
- **1ב — Details (child):** first collect the **child's** first/last name + ID, then the same
  personal details as 1א.
- **2 — OTP:** code sent to the entered phone; enter it. Options: "send the code to my email";
  "didn't receive — resend". (OTP now comes **after** the details.)
- **3 — Address:** customer details (residential address / gender) — **unchanged** from the previous version.
- **4 — Amount:** deposit amount (monthly / one-time) — **unchanged**.
- **5 — Tracks + KYC questions:** investment-track selection (**unchanged**) **and the KYC
  stage** — several yes/no questions, one being "are you a business owner?". Routing:
  - business-owner = **yes** → screen **7**.
  - any **other** question = **yes** → screen **6** (block).
  - all = **no** → screen **8**.
- **6 — KYC error / block:** error screen; **stops the digital process**; "בחזרה לאתר מגדל"
  returns the user to where they came from.
- **7 — Business field:** (= old screen 8) business domain — only for business owners.
- **8 — Source of income:** source-of-income selection (standard) — for all who pass.
- **9 — Income level:** choose income level (e.g. up to 15K / 15–30K / over 30K) → continue.
- **10 / 10א — Bank (monthly):** bank-account details for a **monthly** deposit; on completion
  a pop-up confirmation (חיווי) appears (10א).
- **11 — One-time:** for a **one-time** deposit via bank transfer — upload the transfer
  **reference (אסמכתא)**; in-progress / error views as in the ID screens.
- **12 — Both:** for **both** one-time + monthly / standing-order.
- **13 / 13א / 13ב — ID upload:** upload the fund owner's ID photo; 13א / 13ב show upload
  in-progress and file-error states.
- **14 — Summary:** summary screen (logic = old screen 15).
- **15 — Success:** success screen. **Between 14 and 15, three PDFs are generated in the back** —
  בקשת הצטרפות, הכר את הלקוח (KYC), עלות שנתית צפויה — downloadable by the user, then transmitted
  & filed as today. This document-generation feature belongs in the **Glikson** service spec.

## Confirmed with Tom (2026-06-17)
1. **Red-path:** a non-business "yes" (PEP, foreign deposits, AML rejection) → screen 6
   **blocks** and returns to the site (the digital process stops).
2. **KYC questionnaire** lives on **screen 5** (the KYC stage; yes/no questions incl. business-owner).
3. The **mandatory checkbox on 1א = the tax-residency declaration**.
4. **Screen 9 = income level**.
