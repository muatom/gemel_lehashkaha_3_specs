# 04 · Deposit Amount vs Annual Ceiling (בחירת סכום הפקדה מול תקרה) — Specification

> **Owner:** Product Manager (מנהל המוצר). **Status:** 🟡 partial — **max logic ✅ defined** (incl. the 2026-06-18 conservative monthly formula); the **ceiling + fee data source is 🔴 (Rafi)**. **Screen(s):** the "choose deposit amount" screens (**boards 4 / 4ב / 4ג**) — choose **חד-פעמית / חודשית / גם וגם**, enter the amount(s); the **per-box maximum** is shown (and used to cap entry). **Figma ref:** boards 4 / 4ב / 4ג. **Source:** `../../reference/flow-explanation-2026-06-18.md` (current flow) · PM narrative 2026-06-18 (updated monthly formula) · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §7.4 (background).

## 1. The problem (מה הבעיה)
The product is capped by a legal **annual ceiling (תקרה)**. For an **unidentified** customer there is **no history** — the limit is enforced **only on what they enter**. The customer must pick a deposit type and amount(s) and be prevented, gently and in real time, from ever exceeding the annual ceiling.

## 2. What the user wants (מה המשתמש רוצה)
To choose **one-time / monthly / both**, see the **maximum** they can put in each box, and be kept within the ceiling without having to do the math themselves.

## 3. User stories
- As the depositor, I choose **חד-פעמית**, **חודשית**, or **גם וגם** and enter the amount(s).
- As the depositor, I see the **maximum allowed per box**, shown before I type, and I'm stopped from exceeding it.

## 4. Requirements
- ✅ **Choose deposit type:** חד-פעמית / חודשית / גם וגם.
- ✅ **Per-box maximum shown.** Before the customer types, each box shows its **maximum value as a faded / translucent placeholder** (visible but clearly a hint, not an entered value). The max value is **pulled from a table** (data source — see `implementation.md`; 🔴 Rafi).
- ✅ **Validations on every box.** A value **above the box's maximum is auto-corrected (snapped) down to the maximum** — the customer can never submit above it. *(Conservative: never lead the customer above the ceiling.)*
- ✅ **Maximum formulas (confirmed 2026-06-18):**
  - **One-time max = the annual ceiling** (`התקרה השנתית`) — the most a one-time deposit may be.
  - **Monthly max = ( annual ceiling − one-time amount ) ÷ N**, where:
    - **one-time amount = 0** if none was entered;
    - **N = the number of months from the current month through December, inclusive** — the **current month always counts as a full deposit month, regardless of the day of month** (strict / conservative). E.g. **June → 7**, **December → 1**, **January → 12**. *(N = 13 − currentMonthNumber, with Jan=1 … Dec=12.)*
  - Applies to **חודשית** and to the **monthly part of גם וגם** (the one-time amount is subtracted first).
  - **Hierarchy:** the **one-time amount takes precedence** in the calculation; entering / changing it **recomputes the monthly max live**.
  - **Why conservative:** with N counting the current month, `monthly_max × N + one_time ≤ ceiling` always holds, so the customer can never be led to deposit more than their annual ceiling. *(This **supersedes** the earlier ÷12 formula.)*
- ✅ **Live updates:** changing the one-time amount updates the monthly box's max in real time; entering a monthly value above its (current) max snaps it down.

## 5. Edge cases
- **Enter above max** (one-time or monthly) → **snap to max** (do not just warn — correct the value).
- **December** → monthly max = the remaining ceiling (a single deposit this month).
- **גם וגם** → the one-time amount is consumed first; the monthly max = (ceiling − one-time) ÷ N.
- **No one-time entered** → monthly max = ceiling ÷ N.
- **Date source:** N depends on the **current month** — it must come from a **trusted server clock**, not the device, so the cap can't be gamed.

## 6. Acceptance criteria
- [ ] **One-time max = annual ceiling**; entering more snaps to the ceiling.
- [ ] **Monthly max = (ceiling − one-time) ÷ N**, where **N = months from the current month through December inclusive** (current month always counts); entering more snaps to the max.
- [ ] The per-box **max is shown as a faded placeholder** before entry, and updates **live** when the one-time amount changes.
- [ ] The implied annual total — `one_time + (monthly × N)` — **never exceeds the ceiling**.
- [ ] June → monthly divisor is 7; December → 1; January → 12.

## 7. Flows
`board 3 (address)` → **board 4 — choose type (חד-פעמית / חודשית / גם וגם)** → **4ב / 4ג — enter amount(s)** (faded max placeholder → live cap & snap-to-max) → **board 5 — tracks (`05`)**.

## 8. UX
- Three deposit-type options (חד-פעמית / חודשית / גם וגם).
- Per-box amount field showing the **maximum as a faded / translucent placeholder** until the customer types.
- On exceeding the max → the value visibly **snaps to the maximum**; the annual ceiling is shown on the page.
- Stepper at `סכום ובחירת מסלולים`.

## 9. Open questions
- 🔴 **Ceiling + management-fee data source** — today from LPS tables (edited ~annually); a service is under review by **Rafi**. Drives both the ceiling value and the per-box max. (`SS-RULES`.)
- 🟡 **Clock source** for N — confirm the server-side date is authoritative (timezone Asia/Jerusalem).
- 🟡 Confirm rounding of the monthly max (round down to the nearest ₪ to stay conservative?).
