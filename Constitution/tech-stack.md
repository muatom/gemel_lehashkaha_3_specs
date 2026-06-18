# Tech Stack & Integration Context — Epic 1

> ⚠️ **This document is NOT ready — it requires authoring by the technical / engineering owner.**
> **Role:** the technical context — *how, technically* (architecture, frameworks, environments,
> the existing-service catalog & integration constraints, persistence/session, testing/CI, NFRs).
> **Authority:** serves `mission.md` within `principles.md`; **descriptive**, not a source of product rules.
>
> **Status (2026-06-18): minimal / placeholder.** Everything below the line is a **DRAFT SUGGESTION**
> seeded by the AI-PM from the business doc — **a starting point, not decisions.** The engineering
> owner must validate, correct, and complete it. **Do not treat the draft as agreed.**

## What belongs in this file (for the technical owner to fill)

- **Frontend** framework / stack for the new screens.
- **Backend / orchestration** platform hosting the flow.
- **Environments** (dev / test / staging / prod), configuration, secrets management.
- **Persistence** for in-flight drafts / session, and the **session-timeout** policy.
- **The existing-service catalog** & integration constraints (the scope boundary) — with real
  details captured per service in **`contracts.md`**.
- **NFRs** — availability/fallback, accessibility standard, security/privacy (PII/OTP/documents),
  analytics stack, performance.
- **Testing / CI** approach.

---

## Draft suggestion (seeded from the business doc — to be validated/completed by engineering)

> Provenance only. ✅ stated in the business doc · 🟡 inferred/to-verify · 🔴 unknown/blocked.

### Architecture — known constraints (from the business context)
- **Internal development** replacing the current **LPS** (configured-forms) engine — full control of screens & UX.
- **Existing services only** (Epic 1). The service catalog below is the scope boundary.
- **Back office unchanged:** the outbound contract (Glikson → existing XML service → **Sigal**;
  daily **Noga** interface 17:00 Sun–Thu; filing to **IMAGE**) is **identical to today**.
- **Completion documents:** at completion the flow generates **3 PDFs** (join request, KYC form,
  expected annual cost), downloadable then filed as today. See `Specs/11-backend-emit`.
- **Modular base** for Epics 2–3 — do not hard-wire Epic-1-only assumptions.

### Core technical decisions **not yet known** (do not invent — engineering to provide)
- 🔴 **Frontend** framework / stack · 🔴 **Backend / orchestration** platform · 🔴 **Environments**,
  config, secrets · 🔴 **Persistence / session** + **session timeout** (doc shows 20-vs-30-min) ·
  🔴 **Testing / CI** · 🔴 **OTP** send/verify mechanism (`SS-OTP` — no service in the catalog) ·
  🔴 **Ceiling & management-fee data source** (`SS-RULES` — under review by Rafi) ·
  🔴 **Per-service request/response schemas** → captured in `contracts.md`.

### Existing-service catalog (scope boundary — interfaces TBD in `contracts.md`)
> Stage/purpose mapping is **inferred (🟡)** — verify with Digital/engineering.

| Service | Purpose | Used by (spec) |
|---|---|---|
| `SRV_GeneralData` | Addresses (city/street/postal) | `03-saver-and-details` |
| `BankAndBranchesService` | Banks / branches | `08-bank-and-payment` |
| `GetCountries` | Countries | `03` (tax residency), `06` (KYC abroad questions) |
| `ReceivingFormCheckService` (RAM) | Know-Your-Customer | `06`, `07`, `14` — **collection only** in Epic 1; live check 🔴 |
| `SRV_Documents /api/GetAnnualCost` | Expected annual cost | `04-amount-ceiling`, `10-summary-success` |
| `ENTImmediatePaymentsAPI` | מס"ב payments | `08-bank-and-payment` — role uncertain 🟡 |
| `EnterpriseDistributionService` | Email / SMS / letters | `10-summary-success`, notifications |
| `OrderDocumentService` | Letters & forms | `10-summary-success` |
| `MigdalFormsReqProcessing` | Transaction intake → back office | `11-backend-emit` |
| `ImageServiceApi` | Filing to IMAGE | `09-id-upload`, `11-backend-emit` |
| `CreateServiceCallService` | Sales leads → Salesforce | `01-entry`, `12-draft-and-lead` |
| `SS-OTP` *(no such service)* | OTP send / verify | `02-identify-otp` — 🔴 mechanism TBD |

### NFRs (from the business doc §10 — to be turned into engineering requirements)
- Availability + fallback for existing interfaces · Accessibility (likely IS 5568 ≈ WCAG 2.0 AA — confirm) →
  `15-accessibility` · Security/privacy (PII, OTP, uploaded documents) · Draft/progress save for X days
  (duration 🟡) · Analytics: **GTM + GA4** (open) → `13-analytics-bo`, **Glassbox** → `16-glassbox`,
  **Salesforce** leads → `12-draft-and-lead` · **No change** to back-office output (parity).

---
*Draft seeded from `../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` (§9, §10, §6), 2026-06-17. Minimized to a placeholder pending the technical owner, 2026-06-18.*
