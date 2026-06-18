# 13 · Analytics & Back-Office Reports (מדידה (Analytics) ודוחות Back-Office) — Specification

> Owner: Product Manager (מנהל המוצר). Status: 🟡 partial. **Stub — not yet specified.** Screen(s): cross-cutting; applies across all screens (no single screen). Figma ref: cross-cutting; not a single screen. Source: `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §10, §12 #13.

## 1. The problem (מה הבעיה)

The new join flow needs quantitative measurement of how users move through each step, and the Digital division needs `Back-Office` reports on the flow — but no event taxonomy, `dataLayer` structure, consent handling, or BO-report requirement is defined yet.

## 2. What the user wants (מה המשתמש רוצה)

The business wants step/event analytics emitted across the whole flow (tag-based, quantitative) and `Back-Office` reports feeding Digital's overall requirement, so the team can see drop-off and conversion per step.

## 3. User stories

- Emit step/event analytics across the flow via **GTM + GA4** (tag-based, quantitative), and feed **Back-Office reports** per Digital's overall requirement. (Glassbox session-recording is a separate spec — see `16-glassbox`.)

## 4. Requirements

- Emit step/event analytics across the flow via **GTM** (Google Tag Manager) + **GA4** (Google Analytics 4) — tag-based, quantitative. 🟡 open / `TODO`
- Feed **Back-Office reports** per Digital's overall requirement. 🟡 BO reporting layer.
- **GTM/GA4 are an open reference for now:** the exact event taxonomy, `dataLayer` structure, and consent handling are not yet decided.

## 5. Edge cases

_TBD — for the Product Manager to complete._

## 6. Acceptance criteria

_TBD — for the Product Manager to complete._

## 7. Flows

_TBD — for the Product Manager to complete._

## 8. UX

_TBD — for the Product Manager to complete._

## 9. Open questions

- 🟡 GTM/GA4 plan (event taxonomy, `dataLayer`, consent) to define.
- 🟡 BO-reports requirement to define with Digital.
- **Out of scope:** session recording / replay (covered by `16-glassbox`).
