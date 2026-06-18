# Mission — Epic 1: Unidentified-Customer Join Flow (קופת גמל להשקעה)

> **Role:** product intent — the *what & why* (vision, scope, personas). **Authority:**
> the source of product truth; obeys `guardrails.md` & `principles.md`, and governs
> `tech-stack.md`, `roadmap.md`, and `Specs/`. (See `CLAUDE.md` → Document hierarchy.)

## Overview

Migdal's **Digital division** is rebuilding the online join flow for **קופת גמל
להשקעה** (Investment Provident Fund — a liquid, tax-advantaged long-term savings
product). The flow already exists in production; this is a **re-build in internal
development** (replacing the current **LPS** configured-forms engine), not a new
product.

**Epic 1** delivers that same flow for a **new, unidentified customer**
(לקוח לא-מזוהה), using **only services that exist in Digital today**. It is the
modular base on which Epics 2–3 (identified customer / MDM; Ministry-of-Interior,
automatic standing-order, UX) will be built.

Why it matters strategically:

1. **First SDD pilot in the organization** — prove fast, end-to-end
   spec → implementation delivery (~3 weeks).
2. **AI Product Managers in the loop** — PMs co-produce the specs and context that
   drive the build.

## The problem

Today's digital join runs on **LPS** — configured forms that emit a "form" the
back office then processes. It is not real screen development: no control over UX,
no foundation to extend. To enable the digital vision (and later grow digital's
share of joins), the flow must be rebuilt in internal development — first at
**functional parity**, on existing services only.

## Goals & outcomes

- **Functional parity** with the existing flow, in our own development.
- Improved **UI/UX**.
- A **modular base** for Epics 2–3.
- **Compliance** (KYC/AML, tax residency) as it exists today.

Outcome: full reproduction of current functionality in internal development, and a
measurable baseline for future conversion.

**Top business KPI (context):** grow the **digital share of joins** (today ~**8%**)
— not total growth. On-time delivery (~3 weeks) as proof of SDD capability.

## Personas

- **New unidentified customer (adult, for self):** joins with no login or history;
  enters all details manually; wants a fast, clear process.
- **Unidentified parent (for their child):** the **parent is the depositor**,
  acting as **guardian (אפוטרופוס)** for the child (the saver); enters the child's
  details alongside their own.
- **Existing customer (with or without an existing fund) — still unidentified:**
  may join, but receives the **same generic flow** as any unidentified customer.
  No special handling in Epic 1.

## Scope

**In Epic 1:** unidentified customer (adult for self, or parent for child) ·
**OTP** mobile verification · full manual data entry · tax-residency declaration
(checkbox) · annual-ceiling display + track selection (up to 6) · **KYC for all**
(data collection, with a digital **block** for a non-business "yes") · payment:
**bank transfer** (one-time) and **debit authorization the customer sets up at their
own bank** (monthly) · ID-photo upload · **3 downloadable completion PDFs** ·
back-office emission as today (Glikson / XML / Sigal / Noga / IMAGE) · analytics
& leads (Glassbox / Salesforce). **Existing services only.**

**Out of Epic 1:**
- ❌ **Ministry-of-Interior** (משרד הפנים) verification → Epic 3.
- ❌ **Automatic standing-order** (הו"ק) from within the flow → Epic 3.
- ❌ **MDM** / existing-customer identification → Epic 2.
- ❌ **Digital signature** — not part of this flow.
- ❌ **Money-market (כספי) special logic** (100%-only / time-bound / auto-transition to a target
  track) — **out of scope (2026-06-18)**; the כספי track behaves like **any other track**
  (combinable, any %). See `roadmap.md` / `Specs/05-tracks`.

## Business assumptions (source §8; flow revised 2026-06-18)

- Product: liquid, tax-advantaged provident fund.
- Annual ceiling ≈ **83,641 ₪** per calendar year; for an unidentified customer —
  only by what they enter (no history). *Data source: `TODO` 🔴 — see `tech-stack.md`.*
- Customer types: unidentified adult (self) · parent as guardian (for child).
- OTP required — for **mobile verification** (not login / not identification);
  now **after** the personal details (screen 2).
- KYC for all; the yes/no questions are a **separate `היכרות פיננסית` stage** (default all "No").
  A non-business **"yes"** routes to a **digital block** (returns to the Migdal site, process stops);
  business-owner "yes" → business field; all "no" → continue (source of funds + income level for all).
  *(Defined 2026-06-17; KYC split off the tracks screen 2026-06-18.)*
- Tax residency = **mandatory checkbox on the personal-details screen (1א)** (no full
  FATCA/CRS questionnaire).
- Identity: **ID number only** — the ID issuance date is **removed from the design** (confirmed in the 2026-06-18 Figma; only "תעודת זהות" remains, for self/child/parent).
- Payment: one-time = bank transfer + reference (אסמכתא); monthly = debit
  authorization (הרשאה לחיוב) the customer sets up at their own bank
  (**קוד מוסד 602**).
- **No digital signature.**
- Fund number assigned only at completion (not shown to the customer until the fund
  is actually created).
- **Completion documents:** between summary and success, **3 PDFs** are generated
  (join request, KYC form, expected annual cost) — downloadable, then transmitted &
  filed as today (Glikson).
- Glassbox analytics + Salesforce lead on abandonment — existing, in scope.

## Success metrics

- Full functional parity with the existing flow, in internal development.
- On-time delivery (~3 weeks) as SDD proof.
- A measurable baseline for future conversion (digital share > ~8%).

## Open questions (business) — do not finalize dependent specs

Key blockers (others resolved in the 2026-06-17 flow revision — see `roadmap.md`):
- Ceiling + management-fee **data source** (under review by Rafi).
- **OTP** service / mechanism.
- ✅ **Resolved 2026-06-18:** tracks **slider / visual logic** (select → slider + % field from 0%,
  type or drag, real-time composition bar with the fixed **5ג** color order); **money-market special
  logic removed from scope** — כספי behaves like any other track.
- ✅ **Resolved 2026-06-17:** the KYC **red-path / digital block** (screen 6), and the
  **post-ID-upload** view & error states (13א / 13ב).

---
*Source: `../reference/flow-explanation-2026-06-18.md` (current flow; supersedes 06-17) · `../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` (§1–5, §8, §11 — background). Updated 2026-06-18.*
