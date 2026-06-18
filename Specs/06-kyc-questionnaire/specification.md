# 06 · KYC Screening Questionnaire (שאלון היכרות פיננסית · KYC) — Specification

> Owner: Product Manager (מנהל המוצר). Status: 🟡 partial — flow & routing defined (2026-06-18); question set confirmed from the design. **Not yet a final spec.** Screen(s): A KYC screen with **five yes/no toggles** (כן / לא), each defaulting to **לא**, under the `היכרות פיננסית` stepper stage; a **`המשך`** button. Followed by a **"מקור הכספים שיופקדו בחשבון"** picker and an **income-level** picker. Figma ref: the **KYC questionnaire** screen (5 yes/no Qs) → **source-of-funds** screen **8** (`8א` expanded) → **income-level** screen **9**. Business-owner branch → **7** (see `07`). Block → **6-block** (see `14`). *Numbers are an internal board reference; the developer's Figma file has no screen numbers.* Source: `../../reference/flow-explanation-2026-06-18.md` (current flow) · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §7.6 (background).

## 1. The problem (מה הבעיה)

The customer joining `קופת גמל להשקעה` must be screened for KYC/AML risk before money is deposited. Without a self-declaration stage, a disqualifying customer (AML rejection, PEP, cross-border activity) could pass through the digital flow, and the business cannot capture the **source of funds** and **income level** it is required to collect.

## 2. What the user wants (מה המשתמש רוצה)

The customer wants to answer a short set of yes/no questions quickly and continue joining, with sensible defaults so a low-risk customer can pass with minimal effort, while the business needs the answers to route correctly and collect the mandatory declarations.

## 3. User stories

- On its **own stage — `היכרות פיננסית`** (step 3 of 5; **separate from track selection** in the 2026-06-18 flow), the customer is presented with the **yes/no questions**. **All answers default to "לא" (No)** and are editable.
- The flow routes by the answers; then, **for everyone who passes**, it collects the **source of funds** and the **income level**.

## 4. Requirements

- The stage is `היכרות פיננסית` (step 3 of 5), **separate from track selection** (2026-06-18 flow).
- **Default state:** every question is set to **"לא" (No)**; the customer can edit/correct any answer. ✅
- **The questions (from the design):**
  1. **האם יש לך עסקים או מקורות הכנסה נוספים במדינות אחרות?** (businesses / income sources in other countries)
  2. **האם גוף פיננסי דחה את פנייתך בשל איסור הלבנת הון?** (rejected by a financial institution due to AML)
  3. **האם הנך בעל עסק?** (business owner)
  4. **האם צפויות הפקדות מחו"ל?** (deposits expected from abroad)
  5. **PEP** — *האם אתה או בן משפחתך (דרגה ראשונה / שניה) או שותף עסקי שלך, מכהנים/כיהנו בתפקיד ציבורי בכיר בארץ או בחו"ל ב-5 השנים האחרונות?*
- **"מקור הכספים שיופקדו בחשבון"** (source of the funds to be deposited — *not* "source of income"): a tile picker (חסכונות, השקעות, כספי ביטוח, משכורת, קצבה, מכירת דירה, משכנתא, מענקים, ירושה, תרומות, הכנסה מעסק, אחר → free-text "שם המקור הכספי") with a **"הצג יותר/פחות"** expander.
- **Income level** (`9`): **עד 15,000 / 15,000–30,000 / מעל 30,000 ₪**.
- **Source of funds (8) and income level (9) are collected from *everyone who passes*** — both the all-"No" path and the business-owner path. (This corrects the earlier note that 8–9 were business-owner-only.)
- **Epic 1 = data collection only** — answers are recorded; there is **no live blocking RAM query** inside the flow (the block on a non-business "Yes" is a UI/flow rule, not a service verdict). See §9.

### Out of scope
- The **block screen** itself and its copy → `14-aml-redpath`.
- The **business-field** picker → `07-kyc-business`.

## 5. Edge cases

- **"בעל עסק" = Yes *and* any non-business = Yes** → **block** (precedence — a non-business "Yes" wins over the business-owner branch).
- **Block takes precedence:** a non-business "Yes" blocks **regardless** of the business-owner answer.
- **`אחר`** as source of funds → requires free-text "שם המקור הכספי".

## 6. Acceptance criteria

- [ ] All five questions render with **default = "לא"**, editable.
- [ ] **All "No"** → source-of-funds (8) → income-level (9) → continue.
- [ ] **"בעל עסק" = Yes** (and nothing else) → business-field (7) → source-of-funds (8) → income-level (9).
- [ ] **Any non-business "Yes"** → **block** (`14`); the digital process stops and returns to the site — **even if** "בעל עסק" is also Yes.
- [ ] Source-of-funds and income-level are shown to **all** non-blocked customers.
- [ ] Field label is **"מקור הכספים שיופקדו בחשבון"** (source of funds), not "source of income".

## 7. Flows

Default all answers = **No**, then on **`המשך`**:

| Answers | Route |
|---|---|
| **All "No"** | → **source of funds (8)** → **income level (9)** → continue |
| **"בעל עסק" = Yes** (and no other "Yes") | → **business field (7)** (`07-kyc-business`) → **source of funds (8)** → **income level (9)** → continue |
| **Any *non-business* question = Yes** (Q1, Q2, Q4, Q5 — i.e. other-country income, AML rejection, deposits from abroad, PEP) | → **block** (screen **6-block**, `14-aml-redpath`): the digital process **stops** and the user is returned to the Migdal site |
| **"בעל עסק" = Yes *and* any non-business = Yes** | → **block** (precedence — a non-business "Yes" wins over the business-owner branch) |

## 8. UX

- **KYC questionnaire screen:** five yes/no toggles (כן / לא), each defaulting to **לא**, under the `היכרות פיננסית` stepper stage; a **`המשך`** button. Questions Q1–Q5 listed in §4.
- **Source-of-funds screen (8 / `8א` expanded):** label **"מקור הכספים שיופקדו בחשבון"**; tile picker (חסכונות, השקעות, כספי ביטוח, משכורת, קצבה, מכירת דירה, משכנתא, מענקים, ירושה, תרומות, הכנסה מעסק, אחר → free-text "שם המקור הכספי") with a **"הצג יותר/פחות"** expander.
- **Income-level screen (9):** **עד 15,000 / 15,000–30,000 / מעל 30,000 ₪**.

## 9. Open questions

- **Blocked by:** 🟡 confirm the source-of-funds option list; 🟡 RAM service placement (see below).
- 🔴/🟡 **RAM service placement (for Rafi):** where does the **`ReceivingFormCheckService` (RAM)** service enter? Is it invoked for **every** customer, or **only** for those who marked certain answers? Is it triggered **at the end of the flow** (by the customer)? *(Epic 1 is assumed collection-only; confirm.)*
- 🟡 **Source-of-funds option list** — confirm the final set of tiles.
