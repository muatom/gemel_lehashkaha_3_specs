# 15 · Accessibility (התאמות נגישות) — cross-cutting ⚙️ — Specification

> Owner: Product Manager (מנהל המוצר). Status: 🟡 partial. **Stub — not yet specified.** Screen(s): cross-cutting; applies across all screens (no single screen). Figma ref: cross-cutting; not a single screen. Source: `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §10 (NFR), §6 #10.

## 1. The problem (מה הבעיה)

The join flow must be usable by people with disabilities and must comply with the
binding Israeli accessibility regulation. Without an explicit, cross-cutting
accessibility standard, individual screens may ship inaccessible (poor keyboard
navigation, missing screen-reader support, low contrast), exposing the flow to
regulatory and usability risk.

## 2. What the user wants (מה המשתמש רוצה)

A user with a disability wants to complete the entire join flow independently —
navigating by keyboard, using a screen reader, perceiving content at adequate color
contrast, and understanding errors — on every screen of the flow.

## 3. User stories

- As any user (including users with disabilities), I want the entire join flow to meet
  the required **accessibility standard** across all screens — keyboard navigation,
  screen-reader support, color contrast, focus order, and accessible error messages —
  so I can complete the flow independently.

## 4. Requirements

- The entire join flow must meet the required **accessibility standard** across **all
  screens** (cross-cutting; not a single screen). 🟡
- The standard covers, at minimum: **keyboard navigation**, **screen-reader support**,
  **color contrast**, **focus order**, and **accessible error messages**. 🟡
- Standards-based; no service is involved.

## 5. Edge cases

_TBD — for the Product Manager to complete._

## 6. Acceptance criteria

- TODO — e.g. automated a11y checks pass + a manual screen-reader / keyboard pass per screen. 🟡

## 7. Flows

_TBD — for the Product Manager to complete._

## 8. UX

- Keyboard navigation across all screens. 🟡
- Screen-reader support. 🟡
- Color contrast. 🟡
- Focus order. 🟡
- Accessible error messages. 🟡

## 9. Open questions

- 🟡 **Blocked by:** exact standard & level to confirm (likely Israeli Standard **IS 5568**
  ≈ **WCAG 2.0 AA**) — `TODO`.
- 🟡 Israeli accessibility regulation typically requires **IS 5568** (≈ WCAG 2.0 level AA).
  Confirm the binding level and scope with Digital before fixing acceptance criteria.
  Applies to every screen in the flow.
