# Service Contracts — Epic 1

> ⚠️ **This document is NOT ready — it requires authoring by the technical / engineering owner.**
> **Role:** the single source for **every service interface** the join flow uses — address,
> request/response schema, auth, errors. The detailed technical reference under `tech-stack.md`.
>
> **Status (2026-06-18): minimal / placeholder.** The **real interfaces are unknown** and must be
> provided by Digital / engineering. Below is a **DRAFT catalog** (which service each spec consumes)
> as a starting point — **not** the interfaces themselves. **Do not invent schemas.**

## What belongs in this file (for the technical owner to fill)

For **each** service: the `SS-ID`, base URL / address (per environment), operation(s)
(`METHOD path`), auth scheme, **request schema**, **response schema**, and **error codes + fallback**.

```
Service:   <SS-ID> / <ServiceName>
Base URL:  <env-specific>        # TBD
Operation: <METHOD> <path>       # TBD
Auth:      <scheme>              # TBD
Request:   { ...fields... }      # TBD
Response:  { ...fields... }      # TBD
Errors:    <codes + fallback>    # TBD
```

---

## Draft catalog (seeded from the business doc — interfaces TBD by engineering)

> ✅ exists today · 🟡 exists, shape/role to verify · 🔴 missing / blocked. **All schemas are `TODO`.**

| `SS-ID` | Service | Used by (spec) | Functional purpose | Status |
|---|---|---|---|---|
| `SS-OTP` | *(none — mechanism TBD)* | `02-identify-otp` | OTP send/verify for mobile verification (+ email fallback) | 🔴 |
| `SS-ADDRESS` | `SRV_GeneralData` | `03` | Address autocomplete (city/street) | ✅ |
| `SS-COUNTRIES` | `GetCountries` | `03` (tax residency), `06` (KYC abroad Qs) | Country list | ✅ |
| `SS-RULES` | ceiling + fee source *(Rafi)* | `04`, `05` | Annual ceiling + per-track management fees | 🔴 |
| `SS-COST` | `SRV_Documents /api/GetAnnualCost` | `04`, `10` | Expected annual cost | 🟡 |
| `SS-KYC` | `ReceivingFormCheckService` (RAM) | `06`, `07`, `14` | KYC — **collection only** in Epic 1; live check 🔴; **RAM placement open (Rafi)** | 🟡 |
| `SS-BANKS` | `BankAndBranchesService` | `08` | Banks / branches list | ✅ |
| `SS-PAYMENTS` | `ENTImmediatePaymentsAPI` (מס"ב) | `08` | מס"ב payments — role in Epic 1 uncertain | 🟡 |
| `SS-IMAGE` | `ImageServiceApi` | `09`, `11` | File documents to IMAGE | ✅ |
| `SS-DOCS` | `OrderDocumentService` | `10` | Generate letters & forms | ✅ |
| `SS-DISTRIBUTION` | `EnterpriseDistributionService` | `10`, notifications | Send email / SMS / letters | ✅ |
| `SS-INTAKE` | `MigdalFormsReqProcessing` | `11` | Completed-transaction intake to back office | ✅ |
| `SS-BACKEND-EMIT` | Glikson → XML → Sigal · Noga | `11` | End-of-process emission (parity — unchanged) | ✅ |
| `SS-LEADS` | `CreateServiceCallService` | `01`, `12` | Sales lead / service-call → Salesforce | ✅ |
| `SS-ANALYTICS` | GTM · GA4 *(external)* | `13` | Tag-based event analytics | 🟡 |
| `SS-GLASSBOX` | Glassbox *(external)* | `16` | Session recording | 🟡 |

**Known constraints (parity — do not change):** `SS-INTAKE` / `SS-BACKEND-EMIT` outbound payloads
are **identical to today**. `SS-IMAGE` filing is unchanged.

---
*Draft seeded from `../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` (§9, §10), 2026-06-17. Minimized to a placeholder pending the technical owner, 2026-06-18.*
