# 12 · Draft Save & Abandonment Lead (שמירת טיוטה והפניית ליד (נטישה)) — Specification

> Owner: Product Manager (מנהל המוצר). Status: 🟡 partial. **Stub — not yet specified.** Screen(s): cross-cutting; applies across all screens (no single screen). Figma ref: cross-cutting; not a single screen. Source: `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §10, §12 #12.

## 1. The problem (מה הבעיה)

A customer who starts the join flow but does not finish leaves no trace — the in-flight data is lost and there is no way to follow up. We need to preserve the in-flight draft / session and turn an abandonment into a follow-up opportunity.

## 2. What the user wants (מה המשתמש רוצה)

The customer wants their progress preserved so they don't have to re-enter everything if they pause or drop off. The business wants an abandoned session to generate a Salesforce lead so the customer can be re-engaged.

## 3. User stories

- Save the in-flight draft / session; on abandonment, create a Salesforce lead.

## 4. Requirements

- Save the in-flight draft / session. 🟡
- On abandonment, create a lead in Salesforce (via `CreateServiceCallService`). 🟡
- Session duration governs when a session is treated as abandoned — value to verify (**20 vs 30 min**). 🟡

## 5. Edge cases

_TBD — for the Product Manager to complete._

## 6. Acceptance criteria

_TBD — for the Product Manager to complete._

## 7. Flows

- Customer progresses through the flow → draft / session is saved 🟡.
- Customer abandons → a Salesforce lead is created via `CreateServiceCallService` 🟡.

## 8. UX

_TBD — for the Product Manager to complete._

## 9. Open questions

- **Blocked by:** 🟡 session duration (**20 vs 30 min**) to verify.
- Session save mechanism not yet specified. 🟡
