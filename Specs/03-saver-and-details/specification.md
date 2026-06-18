# 03 · Choose Saver & Personal Details (בחירת החוסך, פרטים אישיים וכתובת) — Specification

> **Owner:** Product Manager (מנהל המוצר). **Status:** 🟡 partial. **Screen(s):** (1) *"עבור מי החיסכון?"* — choose **עבורי / עבור ילדי** + a **mandatory tax-residency checkbox**; (1א) **עבורי** → self details; (1ב) **עבור ילדי** → child details **and** parent details; (3) **address + gender**. **Flow note:** in the live flow, **OTP (board 2, spec `02`) runs between board 1 and board 3.** **Figma ref:** boards 1 / 1א / 1ב, and 3. **Source:** `../../reference/flow-explanation-2026-06-18.md` (current flow, board "מגדל גמל להשקעה 17") · PM narrative 2026-06-18 · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §7.2–7.3 (background).

## 1. The problem (מה הבעיה)
A new (unidentified) customer must declare **on whose behalf** the fund is opened (self or child) and supply the **personal + residential details** needed to make a suitable offer and open the fund — with **no Ministry-of-Interior data pull** in Epic 1 (everything is entered **manually**), and without unnecessary friction.

## 2. What the user wants (מה המשתמש רוצה)
To quickly say whether it's **עבורי** or **עבור ילדי**, fill a short, clear details form (including the tax-residency declaration), enter the address with autocomplete, and continue — without being blocked by non-mandatory fields.

## 3. User stories
- As a customer, I choose the saver — **עבורי** (self) or **עבור ילדי** (child).
- As a customer, I must tick the **tax-residency declaration** to proceed.
- For **עבורי**, I enter my personal details; for **עבור ילדי**, I enter **the child's** details **and my own** (the parent / depositor).
- As a customer, I enter my **residential address** (with autocomplete) and my **gender**.

## 4. Requirements
**Board 1 — "for whom" + declaration**
- ✅ Choose **עבורי / עבור ילדי** (default: nothing chosen).
- ✅ **Mandatory tax-residency checkbox:** *"אני מצהיר/ה שאני תושב/ת מס במדינת ישראל בלבד ואינני אזרח/ית או תושב/ת של ארה"ב או מדינה אחרת לצרכי מס."* — **declaration only** (no full FATCA/CRS questionnaire).
- ✅ **Cannot proceed** unless a for-whom option is chosen **and** the checkbox is ticked **and** the path's fields are complete.

**Board 1א — עבורי (self):** opens fields — **שם פרטי, שם משפחה, טלפון נייד, דוא"ל, תעודת זהות** (**ID number only — no ID issuance date**, removed in the 2026-06-18 design). All required.

**Board 1ב — עבור ילדי (child):** opens the **child's** fields (שם פרטי, שם משפחה, תעודת זהות) **and** the **parent's** self fields (same set as 1א). The **parent is the depositor and guardian (אפוטרופוס)**. All required.

**Board 3 — address + gender** (after OTP, `02`)
- ✅ **כתובת מגורים:** **יישוב\***, **רחוב\***, **מספר בית\*** are **mandatory**; **מספר דירה** and **מיקוד** are **optional**.
- 🔌 **יישוב / רחוב use the address service for autocomplete** — type a prefix (e.g. "גני"/"רג") → a dropdown of matching options (digital convention). `SRV_GeneralData`.
- ✅ **מגדר (כפי שמופיע בתעודת זהות):** **זכר / נקבה** — **mandatory**.

## 5. Edge cases
- **"המשך" with the tax-residency checkbox unticked** → blocked + a **`Gaia` error** ("חובה").
- **"המשך" with no for-whom chosen, or any required field empty** → blocked + error.
- **Child path:** both the child set **and** the parent set must be complete to proceed.
- **Address:** leaving **מספר דירה / מיקוד** empty must **still allow** "המשך".
- The blue banner on board 3 — *"מסך שיופיע למי שהסיר את הצ'ק בוקס של משרד הפנים"* — is a **future / Epic-3 hint** (MoI auto-fill). In **Epic 1 the address is always entered manually**; there is **no MoI** here.
- The *"ניתן להוסיף משתמשים נוספים"* text on board 3 is a **visual remnant** — **not in scope** (board 3 = address only).

## 6. Acceptance criteria
- [ ] Cannot proceed from board 1 unless **(for-whom chosen) AND (tax-residency ticked) AND (path fields complete)**.
- [ ] **עבורי** opens the 5 self fields; **עבור ילדי** opens the child fields **plus** the parent fields; all required.
- [ ] The **ID field is number-only** (no issuance date) on both paths.
- [ ] Board 3: **יישוב / רחוב / מספר בית** and **מגדר** are required; **מספר דירה / מיקוד** are optional and never block "המשך".
- [ ] **יישוב / רחוב** offer autocomplete via the address service.
- [ ] Unticked tax-residency on "המשך" → `Gaia` error, no progress.

## 7. Flows
**Self:** entry → **1** (for whom + checkbox) → **1א** (self details) → **2 OTP** (`02`) → **3** (address + gender) → **board 4 (`04`)**.
**Child:** entry → **1** → **1ב** (child details + parent details) → **2 OTP** → **3** → **board 4**.

## 8. UX
- **Board 1:** two cards **עבור ילדי / עבורי** + the tax-residency checkbox + **"המשך"**; stepper at `פרטים אישיים`.
- **Board 1א / 1ב:** the chosen card highlighted; the field set(s) revealed below; heading *"הכרות קצרצרה כדי שנוכל להציע לך את ההצעה המתאימה ביותר עבורך"*.
- **Board 3:** *"נשמח לעוד כמה פרטים"*; **כתובת מגורים** (יישוב\*, רחוב\*, מספר בית\*, מספר דירה, מיקוד) with autocomplete on יישוב/רחוב; **מגדר** (זכר / נקבה); **"המשך"**.

## 9. Open questions
- 🟡 **Required address fields** — confirm against LPS today (where מספר דירה + מיקוד are not mandatory); is **"תא דואר"** ever needed?
- 🟡 **`V-MINOR`** (minor) variant attaches here — confirm any extra child rules.
- 🟡 Confirm the **MoI banner** on board 3 is purely a future hint (no Epic-1 behavior).
- 🟡 Should the depositor be able to **edit the mobile** after OTP without restarting?
