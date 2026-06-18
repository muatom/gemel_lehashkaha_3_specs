# 16 · Glassbox — Session Recording (הקלטת סשנים) — cross-cutting ⚙️ — Specification

> Owner: Product Manager (מנהל המוצר). Status: 🟡 partial. **Stub — not yet specified.** Screen(s): — cross-cutting; applies across all screens (no single screen). Figma ref: — *(cross-cutting; not a single screen)*. Source: `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §10 (NFR), §9.2 (T4); split from `13-analytics-bo`.

## 1. The problem (מה הבעיה)

The team has no qualitative view into how customers actually move through the join flow — no way to replay a session, investigate (תחקורים) a failure, or see *where* in the funnel customers drop off. Without session recording, errors and friction can only be inferred from quantitative events.

## 2. What the user wants (מה המשתמש רוצה)

The business (analytics / ops / investigations) wants **Glassbox** session recording integrated across the whole flow — capturing customer sessions for replay, investigations (תחקורים), and funnel analytics — while keeping sensitive data masked.

## 3. User stories

- Integrate **Glassbox** session recording across the flow — capturing customer sessions for replay, investigations (תחקורים), and funnel analytics. Capture step parameters, Visual Name, red errors, and Ajax (per source §T4).

## 4. Requirements

- Integrate **Glassbox** (session-recording SDK / integration) 🟡 **across all screens** of the flow — cross-cutting, not tied to a single screen.
- Capture: **step parameters**, **Visual Name**, **red errors**, and **Ajax** (per source §9.2 / §T4).
- Must **mask sensitive fields** (PII, OTP, uploaded documents) per the security NFR.
- **In scope of the cross-cutting concern:** qualitative session replay + funnel analytics, complementary to the quantitative GTM/GA4 events in `13-analytics-bo`.
- **Out of scope:** tag-based event analytics / GA4 (covered by `13-analytics-bo`).

_TBD — for the Product Manager to complete (Goal, Context, and Scope decisions)._

## 5. Edge cases

_TBD — for the Product Manager to complete._

## 6. Acceptance criteria

_TBD — for the Product Manager to complete._

## 7. Flows

_TBD — for the Product Manager to complete._

## 8. UX

_TBD — for the Product Manager to complete._ *(Cross-cutting; no single screen — applies across all screens.)*

## 9. Open questions

- 🟡 **Blocked by:** integration details + **PII / OTP masking** policy to define — `TODO`.
- Glassbox = qualitative session replay + funnel analytics, complementary to the quantitative GTM/GA4 events in `13-analytics-bo`. Must **mask sensitive fields** (PII, OTP, uploaded documents) per the security NFR.
