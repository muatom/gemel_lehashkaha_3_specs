# 07 · Business-Owner Branch (ענף בעל-עסק — תחום עסק) — Specification

> Owner: Product Manager (מנהל המוצר). Status: ✅ characterized (flow confirmed 2026-06-18). **Stub — not yet a full spec.** Fill just-in-time per `../../Constitution/roadmap.md`. Screen(s): A **"באיזה תחום העיסוק שלך?"** screen — a **business-domain tile picker** (יהלומים, קרן הון סיכון, מלכ"ר, בית השקעות, חלפנות כספים, הימורים, ייעוץ נדל"ן, גיוס תרומות, מסחר/כריית מטבעות דיגיטליים, סחר בנשק, הלוואות פרטיות, **אחר** → free-text "שם תחום העיסוק") with a **"הצג יותר/פחות"** expander; shown only to business owners. Figma ref: screen **7** (`7א` = expanded with the "אחר" free-text field; internal-only board numbers — the developer's Figma file has no screen numbers). Source: `../../reference/flow-explanation-2026-06-18.md` (current flow) · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §7.6 (background).

## 1. The problem (מה הבעיה)

For AML/KYC profiling, the customer's **business field** (תחום עסק) carries different risk levels. When the customer is a business owner, the flow must capture that field before continuing the financial-acquaintance (היכרות פיננסית) collection.

## 2. What the user wants (מה המשתמש רוצה)

A business-owner customer wants to declare their line of business quickly — picking from a clear list of domains, or typing their own under **אחר** — and then continue the join flow without extra friction.

## 3. User stories

- As a customer who answered **"כן"** to **"האם הנך בעל עסק?"** on the KYC questionnaire (`06`), I am shown the **"באיזה תחום העיסוק שלך?"** screen so I can declare my **business field** (תחום עסק), then I continue to **source of funds (8)** and **income level (9)** like everyone else.

## 4. Requirements

- The screen is shown **only** when the customer answered **"כן"** to **"האם הנך בעל עסק?"** on the KYC questionnaire (`06`). ✅
- Entry: **only** from `06` when **"בעל עסק" = Yes** *and* no non-business "Yes" (a non-business "Yes" routes to the block, `14`). ✅
- Collect the **business field** (תחום עסק) via a **business-domain tile picker**: יהלומים, קרן הון סיכון, מלכ"ר, בית השקעות, חלפנות כספים, הימורים, ייעוץ נדל"ן, גיוס תרומות, מסחר/כריית מטבעות דיגיטליים, סחר בנשק, הלוואות פרטיות, **אחר** → free-text "שם תחום העיסוק". ✅
- A **"הצג יותר/פחות"** expander reveals/collapses the full tile list. ✅
- Exit: → **source of funds (8)** → **income level (9)** (both defined in `06`). ✅
- **Source of funds** and **income level** are collected for everyone in `06`, **not** on this screen. ✅
- No country list on this screen — board 7 is a domestic business-domain picker; the "abroad" KYC questions live in `06`. 🟡

## 5. Edge cases

- **אחר** selected → the **free-text "שם תחום העיסוק"** field is shown (board `7א`) and must be captured.

_TBD — for the Product Manager to complete._

## 6. Acceptance criteria

_TBD — for the Product Manager to complete._

## 7. Flows

- **Entry:** only from `06` when **"בעל עסק" = Yes** *and* no non-business "Yes" (a non-business "Yes" routes to the block, `14`). ✅
- **On screen 7:** customer picks a **business field** (תחום עסק) tile; choosing **אחר** reveals the free-text "שם תחום העיסוק" field (`7א`); **"הצג יותר/פחות"** expands/collapses the tile list. ✅
- **Exit:** → **source of funds (8)** → **income level (9)** (both defined in `06`). ✅

## 8. UX

- Screen heading: **"באיזה תחום העיסוק שלך?"**
- A **business-domain tile picker** with tiles: יהלומים, קרן הון סיכון, מלכ"ר, בית השקעות, חלפנות כספים, הימורים, ייעוץ נדל"ן, גיוס תרומות, מסחר/כריית מטבעות דיגיטליים, סחר בנשק, הלוואות פרטיות, **אחר**.
- Selecting **אחר** shows a free-text field **"שם תחום העיסוק"** (board `7א`).
- A **"הצג יותר/פחות"** expander controls how many tiles are visible.
- Shown only to business owners.

## 9. Open questions

- **Blocked by:** — (none recorded).
- The service `ReceivingFormCheckService` (RAM) / `SS-KYC` is marked 🟡 (to verify) — see `../../Constitution/contracts.md`.
- 🟡 Confirm there is no country list on this screen (board 7 is a domestic business-domain picker; "abroad" KYC questions live in `06`).
