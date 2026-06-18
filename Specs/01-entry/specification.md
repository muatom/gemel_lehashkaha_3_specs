# 01 · Entry to the Join Flow (כניסה לתהליך ההצטרפות) — Specification

> **Owner:** Product Manager (מנהל המוצר). **Status:** 🟡 partial — entry behavior clear; the **phone-icon action is an open question**. **Screen(s):** the entry / landing screen (**board 0**) — title *"הצטרפו לקופת גמל להשקעה של מגדל"*, a value-prop subtitle, a green **"מתחילים"** CTA, a top bar with the מגדל logo (right), *"גמל להשקעה"* + a **back arrow (→)**, and a **phone / chat icon (top-left)**; a **Lottie animation** placeholder at the bottom. **Figma ref:** board 0. **Source:** `../../reference/flow-explanation-2026-06-18.md` (current flow, board "מגדל גמל להשקעה 17") · PM narrative 2026-06-18 · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §7.0 (background).

## 1. The problem (מה הבעיה)
A prospective member can arrive from different places — the **marketing site** or the **personal area (מגדל שלי)**, and **before or after login**. They need a single, consistent starting point that explains the product and lets them begin immediately, with an easy way to reach help.

## 2. What the user wants (מה המשתמש רוצה)
A clear, inviting opening: understand the product in one line, **start with one click**, go back if they arrived by mistake, and have a way to contact Migdal.

## 3. User stories
- As a prospective member, I can **start the join flow from the marketing site or from my personal area / app**, **before or after login**, and it is **the same flow** either way.
- As a prospective member, I can **begin** the flow with one click (**"מתחילים"**).
- As a prospective member, I can **go back** to where I came from.

## 4. Requirements
- ✅ **Multi-entry, one flow.** Reachable from (a) the marketing site and (b) the personal-area top bar, **both before and after login** — the flow is identical regardless of entry point or login state.
- ✅ **Content:** product title + value-proposition subtitle (*"חיסכון שמבטיח כסף נזיל בכל רגע, לצד הטבות מס משמעותיות בגיל הפרישה"*).
- ✅ **Primary CTA "מתחילים"** → advances to the for-whom / details screen (`03`, board 1).
- ✅ **Top bar — back arrow (→)** returns the user to the origin (marketing site / personal area).
- 🔴 **Phone / chat icon (top-left)** — present in the design, but **its action is not defined.** Per the design it surfaces **Migdal's phone number (which cannot be dialed from here)**. Needs a product/team decision — see §9.
- ⬜ **Bottom Lottie animation** — placeholder ("כאן יהיה קובץ לוטי"), **not final**.

## 5. Edge cases
- **Back** from the entry screen → returns to the origin (marketing site or personal area), preserving login state.
- Pre-login vs. post-login entry must render and behave **identically**.
- _Phone-icon interaction — TBD (see §9)._

## 6. Acceptance criteria
- [ ] The entry screen renders and behaves **identically** whether reached pre- or post-login, from the marketing site or the personal area.
- [ ] **"מתחילים"** advances to board 1 (`03`).
- [ ] The **back arrow** returns the user to the origin.
- [ ] The **phone icon** behaves per the confirmed decision — _currently TBD_.

## 7. Flows
`Origin (marketing site OR personal area · pre/post login)` → **Entry (0)** → `[מתחילים]` → **board 1 — for whom + details (`03`)**.
Side actions: `[back arrow]` → origin · `[phone icon]` → _TBD_.

## 8. UX
- Centered title + subtitle + green **"מתחילים"** button.
- Top bar: מגדל logo (right) · *"גמל להשקעה"* + **back arrow** · **phone / chat icon (left)**.
- Illustrative background; **Lottie** animation placeholder at the bottom (not final).

## 9. Open questions
- 🔴 **Phone icon (top-left) — what does it do?** The design shows Migdal's number that **cannot be dialed**. Is it reveal-a-number, click-to-call, a "call me back" lead, or decorative? **Confirm with the team.** *(If it becomes a "call me back" lead it would use `CreateServiceCallService` → Salesforce — see `12-draft-and-lead`. There is **no** explicit "שיחזרו אלי" CTA on board 0 in the current design.)*
- ⬜ **Final copy + Lottie animation** are placeholders.
- 🟡 Confirm there is **no** "existing / new customer" gate here — all entrants are treated as **unidentified** (Epic 1).
