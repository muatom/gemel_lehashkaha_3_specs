# 02 · Mobile Verification (אימות מספר נייד · OTP) — Specification

> **Owner:** Product Manager (מנהל המוצר). **Status:** 🟡 partial — behavior confirmed from the design; the **OTP service / mechanism is 🔴** (engineering). **Screen(s):** the OTP screen (**board 2**, under the `פרטים אישיים` stage) — title *"מה הקוד שקיבלת?"*, a line showing the **destination mobile** the code was sent to (e.g. *"…ששלחנו לנייד מספר 050-7520320"*), a **single code-input field** (*"פה מקלידים את הקוד"*), a *"תשלחו לי את הקוד לכתובת המייל"* link, a *"לא קיבלתי את הקוד, שלחו שוב"* link, and **"המשך"**. **Figma ref:** board 2. **Source:** `../../reference/flow-explanation-2026-06-18.md` (current flow) · PM narrative 2026-06-18 · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §7.1 (background).

## 1. The problem (מה הבעיה)
The mobile number the customer entered on the details screen is unverified. Before the flow relies on that number, it must confirm the customer actually controls it — this is **mobile verification, not login and not identification**.

## 2. What the user wants (מה המשתמש רוצה)
To confirm the number quickly: receive a code, type it, and continue — with an email fallback if the SMS doesn't arrive, and a way to resend.

## 3. User stories
- As the depositor, I receive an **OTP** on **the mobile I entered** and type it in to continue.
- As a customer opening **for my child**, the code still goes to **my (the parent's) mobile**, never the child's number.
- As a customer who prefers email, I can **have the code sent to my email** instead.
- As a customer who didn't receive the code, I can **resend** it.

## 4. Requirements
- ✅ **Position:** OTP comes **after** the personal-details screen (board 2), before the address screen (`03`, board 3).
- ✅ **Destination = the entered mobile (the depositor / parent's).** For the **עבור ילדי** path the code is sent to the **parent's** mobile (the one entered in the parent's details) — **not** the child's number.
- ✅ **No phone entry on this screen.** The customer does **not** type a phone number; the screen **displays the destination number** it was sent to, and the customer enters **only the code** in a single field. *(Verified against the design.)*
- ✅ **Email fallback:** *"תשלחו לי את הקוד לכתובת המייל"* — sends the code to the customer's email instead of SMS.
- ✅ **Resend:** *"לא קיבלתי את הקוד, שלחו שוב"* — re-sends the code via the **last chosen channel** (SMS or email).
- ✅ **On a valid code → continue** (to the address screen, `03` board 3).
- ✅ **OTP = mobile verification only** — not login, not identification.

## 5. Edge cases
- **Wrong / expired code** → error; the customer can retry or resend. *(Exact copy / expiry / rate-limit — 🔴 engineering.)*
- **SMS not received** → email fallback, or resend.
- After switching to email, **resend** must re-send to **email** (the last channel), and vice-versa.
- Child path: the code must target the **parent's** number even though a child phone may have been captured.

## 6. Acceptance criteria
- [ ] The code is sent to the **entered (depositor / parent) mobile**; the **child's** number is never used.
- [ ] The screen **shows** the destination number; the customer **does not** enter a phone number — only the code.
- [ ] **"send to email"** delivers the code to the email; **"resend"** re-sends via the **last chosen channel**.
- [ ] A **valid** code enables **"המשך"** and advances to board 3; an **invalid** code shows an error and does not advance.
- [ ] OTP is presented **after** the details screen, not before.

## 7. Flows
`details (1א/1ב)` → **OTP (2)**: code auto-sent to the depositor/parent mobile → `[enter code]` → **valid** → **address (3, `03`)**.
Branches: `[תשלחו לי לאימייל]` → code to email · `[שלחו שוב]` → resend via last channel · **invalid code** → error → retry.

## 8. UX
- Icon (phone + code), title *"מה הקוד שקיבלת?"*, sub-line showing the destination mobile.
- A **"send the code to my email"** link, a **single code field** (*"פה מקלידים את הקוד"*), a **"didn't receive — resend"** link, and **"המשך"**.
- Stepper at `פרטים אישיים`.

## 9. Open questions
- 🔴 **OTP service / mechanism** — there is **no dedicated OTP service** in the catalog; the send + verify mechanism and the email-fallback path are unknown (engineering · `SS-OTP`). **Do not finalize until closed.**
- 🟡 **Error / expiry / rate-limit** copy and behavior (wrong code, too many attempts, code lifetime).
- 🟡 Confirm whether the depositor can **edit** the number from here (today: go back to details) or only resend.
