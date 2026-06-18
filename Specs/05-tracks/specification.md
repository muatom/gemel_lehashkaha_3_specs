# 05 · Investment Track Selection (בחירת מסלולי השקעה והקצאה) — Specification

> **Owner:** Product Manager (מנהל המוצר). **Status:** 🟡 partial — selection & **slider mechanism defined** (2026-06-18). Fee/ceiling **data source** still 🔴 (Rafi) — do not finalize that part. **Screen(s):** the track-selection screen — header *"בחירת מסלולי מגדל גמל להשקעה:"*; a **checkbox list of tracks** on one side (each with **דמי ניהול**, e.g. 0.7%, and a **"להבין עוד"** link); on the other side a **card with the chosen deposit amount** (one-time / monthly / both) plus an **edit (pencil) icon** and a **colored composition slider/bar**. Checking a track **opens a card with a 0–100% slider + a percentage field**. **Figma ref:** board **5** (list), **5א** (one track → slider + % field, "85% remaining"), **5ב** (two tracks combined — e.g. כללי 34% + כספי 33% = 67%), **5ג** (component board: the **slider color palette & fixed fill order**, composition-bar states, risk indicator). **Source:** `../../reference/flow-explanation-2026-06-18.md` (board "מגדל גמל להשקעה 17") · PM narrative 2026-06-18 · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §7.5 (background).

## 1. The problem (מה הבעיה)
A customer who has chosen a deposit amount must decide **how to allocate** it across Migdal's investment tracks. Without a clear, live way to build a mix that sums to exactly **100%**, the customer cannot complete the join with a valid portfolio.

## 2. What the user wants (מה המשתמש רוצה)
To compose a track allocation that sums to **100%**, set each track's percentage by **dragging a slider or typing**, see the colored mix and the management fees update **live**, optionally **jump back to edit the amount**, and continue once the mix is valid. **All tracks — including מסלול כספי — behave identically.**

## 3. User stories
- On the **"סכום ובחירת מסלולים"** stage, I build a track mix that sums to **100%** (up to **6** tracks), with management fees shown per track.
- I can **edit my deposit amount** from here (a pencil icon next to the amount).
- **All tracks behave the same** — including **מסלול כספי** (no special 100% / time-bound rule).
- *(KYC questions are a **separate stage** — `06-kyc-questionnaire`.)*

## 4. Requirements
**Track-selection / slider mechanism**
- ✅ **Check a track → its card opens** with a **0–100% slider** and a **percentage field that always starts at 0%**.
- ✅ The customer sets the percentage **by typing it or by dragging the slider** — the two are kept in sync.
- ✅ The **colored composition slider/bar** and the displayed percentages **update in real time** as the value changes (drag or type).
- ✅ **Composition colors follow a fixed palette & order** shown on board **5ג** — **up to 6 colors, always the same sequence** (e.g. first green, then dark-blue, then blue, …), **independent of which track was selected first or of the chosen tracks**.
- ✅ **Reaching 100% is required to proceed.** **"המשך" is enabled only when the mix totals exactly 100%.** Below 100%, proceeding is blocked and an **error message** is shown ("complete the allocation to 100%"). Up to **6** tracks in the mix.

**Deposit-amount card + edit**
- ✅ The side card shows the **chosen deposit amount** (one-time, monthly, or both — whatever was selected in `04`).
- ✅ An **edit (pencil) icon** next to the amount → **returns to the amount screen (`04`)** to edit it — equivalent to pressing the **back arrow**.

**Available tracks (from the design)**
- **כללי**, **עוקב מדדים גמיש**, **כספי (שקלי)**, **אג"ח ממשלות**, **אשראי ואג"ח**, **מניות סחיר/חו"ל**, **עוקב מדדי אג"ח** — **7 tracks offered; a mix may combine up to 6**. Each row: track name · **דמי ניהול** (e.g. 0.7%) · **"להבין עוד"**.

**Money-market track (מסלול כספי שקלי)**
- ✅ **Behaves like any other track** — combinable, **any percentage** (not required to be 100%). No special period / target-track behavior.

**Out of scope**
- **Money-market special logic** (100%-only / time-bound / auto-transition) — **removed from scope (2026-06-18)**; see `../../Constitution/mission.md`.
- The **KYC questions** — separate stage (`06`).
- The **fee/ceiling data source** — 🔴 Rafi (`SS-RULES`).

## 5. Edge cases
- **Total < 100%** → "המשך" disabled; on attempt, show the **"complete to 100%"** error.
- **Total would exceed 100%** → the UI must prevent the sum from passing 100% (cap the entry / remaining headroom).
- **Unchecking a track** → its slice is removed and the composition (and remaining %) recomputes live; the fixed color order still applies to the remaining tracks.
- **Pencil / edit icon** → back to `04` (amounts); returning to board 5 should preserve the in-progress mix where possible.
- **"להבין עוד"** → track info (may be deferred — behavior to confirm).
- **כספי mixed with other tracks** at any percentage is **valid** (normal track).

## 6. Acceptance criteria
- [ ] Checking a track opens a card with a **slider + a % field starting at 0%**; up to **6** tracks.
- [ ] The percentage can be set **by typing or dragging** (kept in sync); the **colored composition bar + percentages update in real time**.
- [ ] Composition **colors follow the fixed order/palette of board 5ג**, regardless of selection.
- [ ] **"המשך" is disabled until the mix = exactly 100%**; below 100% an **error message** is shown.
- [ ] The **edit (pencil) icon** returns to the amount screen (`04`).
- [ ] **מסלול כספי behaves like any other track** — combinable, any %.
- [ ] **דמי ניהול** (e.g. 0.7%) shown per track (data source `SS-RULES` 🔴).

## 7. Flows
`board 4 (amount, 04)` → **board 5 (tracks)**: side card shows the chosen amount + **pencil → back to 04**.
Check a track → card opens (slider + % field from 0%) → set by drag/type → colored bar updates live → repeat for up to 6 tracks until **exactly 100%** ("מעולה, הגעת להרכב מסלולים של 100%") → **"המשך"** enabled → **`היכרות פיננסית` (`06`)**.

## 8. UX
- Header *"בחירת מסלולי מגדל גמל להשקעה:"*; **checkbox list** of tracks (each with **דמי ניהול** + **"להבין עוד"**).
- Side **card with the chosen deposit amount** + an **edit (pencil) icon**; a **colored composition bar** with states "כאן תוכל לראות את הרכב המסלולים שלך" → "יש לך עוד X%…" → "מעולה, הגעת להרכב מסלולים של 100%".
- Checking a track opens a **0–100% slider + a % field** (starts at 0%).
- The **palette, fixed fill order, and risk indicator** are a visual contract on board **5ג** — copy the exact colors / order when implementing.

## 9. Open questions
- 🔴 **Fee/ceiling data source** (Rafi) — `SS-RULES`.
- 🟡 **Exact slider palette / order** — the 6 colors and their order are a visual contract on board **5ג**; copy them exactly.
- 🟡 **"להבין עוד"** behavior (info panel vs. deferred).
- 🟡 On returning from the **pencil → 04** edit, confirm the in-progress mix is preserved or reset.
- 🟡 **Track catalog** — the 7 track names and the "up to 6 in a mix" cap are taken from the **design (board 5)** + the business doc; confirm the final list & cap with product.
