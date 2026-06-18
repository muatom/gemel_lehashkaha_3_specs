# Roadmap — Epic 1

> **Role:** the plan — sequencing into stories/specs and build waves
> (*when / in what order*). **Authority:** organizes the work; it does **not** override
> what/why (`mission`), the rules (`principles` / `guardrails`), or how (`tech-stack`).

> Living document. Build a **thin walking skeleton first**, then grow vertically.
> Each spec is the translation of one business user story.
> **Do not finalize a spec marked 🔴 until its open question is closed.**
> **Flow revised 2026-06-18** — see `../reference/flow-explanation-2026-06-18.md`
> (supersedes 06-17; KYC split off the tracks screen, money-market rule, source-of-funds for all).

## Spec map (at a glance)

> **Figma file:** `zVX5Kk776enOYqwlBy1SqT` — "קופת גמל להשקעה- פרטי שלי" (pages: `mobile`, desktop).
> The **Screen (#)** column uses the board's **internal numbering only** — the developer's
> Figma file has **no** screen numbers, so each spec *describes* its screen. Exact per-frame
> deep-links are `TODO`.
> **Wave:** A = build now · B = story now / contract stub · C = blocked on a decision · ⚙️ = cross-cutting.
> **אפיון (status):** ✅ characterized · 🟡 partial · 🔴 not characterized.
> **Service contracts** (address, schemas, errors) for every service in the table → `contracts.md`.

| # | Feature | Screen (#) | Spec | Service(s) | Wave | Blocked? | אפיון |
|---|---|---|---|---|---|---|---|
| 01 | Entry (multi-entry) | 0 | `01-entry` | `CreateServiceCallService` | A | — | 🟡 |
| 02 | Mobile verification (OTP) | 2 | `02-identify-otp` | `SS-OTP` (none) | B | 🔴 OTP mechanism | 🔴 |
| 03 | Choose saver & details | 1 / 1א / 1ב, 3 | `03-saver-and-details` | `SRV_GeneralData`, `GetCountries` | A | — | 🟡 |
| 04 | Amount vs ceiling | 4 | `04-amount-ceiling` | `GetAnnualCost` / ceiling | B | 🔴 source (Rafi) | 🟡 logic ✅ |
| 05 | Track selection (slider mechanism) | 5 | `05-tracks` | fees (as 04) | B | 🔴 fee source (Rafi) | 🟡 logic ✅ |
| 06 | KYC questionnaire + routing | KYC stage → 8, 9 | `06-kyc-questionnaire` | `ReceivingFormCheckService` | A | 🔴 RAM placement (Rafi) | 🟡 routing ✅ |
| 07 | Business-owner branch | 7 | `07-kyc-business` | `GetCountries` / RAM | A | — | ✅ |
| 08 | Bank & payment routing | 10 / 10א, 11, 12 | `08-bank-and-payment` | `BankAndBranchesService` (+מס"ב 🟡) | A | — | 🟡 |
| 09 | ID photo upload | 13 / 13א / 13ב | `09-id-upload` | `ImageServiceApi` | A | — | 🟡 |
| 10 | Summary & success (+3 PDFs) | 14, 15 | `10-summary-success` | `OrderDocumentService`, `EnterpriseDistributionService`, `GetAnnualCost` | A | — | 🟡 |
| 11 | Back-office emission + doc-gen ⚙️ | — (docs on 15) | `11-backend-emit` | Glikson→XML→Sigal · `OrderDocumentService` · Noga · IMAGE | ⚙️ | 🟡 dep. `14` | 🟡 |
| 12 | Draft save & lead ⚙️ | — | `12-draft-and-lead` | `CreateServiceCallService` + session | ⚙️ | — | 🟡 |
| 13 | Analytics & BO reports ⚙️ | — | `13-analytics-bo` | GTM + GA4 (open) + BO | ⚙️ | — | 🟡 |
| 14 | AML "yes" / red-path (block) | 6-block | `14-aml-redpath` | `ReceivingFormCheckService` (RAM) | A | — | 🟡 defined |
| 15 | Accessibility ⚙️ | all screens | `15-accessibility` | — (standard) | ⚙️ | — | 🟡 TBD |
| 16 | Glassbox recording ⚙️ | all screens | `16-glassbox` | `Glassbox` | ⚙️ | — | 🟡 |

## Capability areas → specs

One line per spec. Screen numbers are the internal board reference (see the flow doc).

**🟦 Entry & identity**
- `01-entry` — Enter the flow from the marketing site + personal area / app (bar, before/after
  login); callback option. 🟡 to verify.
- `03-saver-and-details` — Choose the saver (self / child), then personal details (name, mobile,
  email, **ID number only**) + **tax-residency checkbox**; then address & gender (screen 3).
  (`V-MINOR` attaches here.)
- `02-identify-otp` — **OTP** mobile verification (screen 2, **after** the details; + email
  fallback). 🔴 OTP mechanism.

**🟩 Amount & tracks**
- `04-amount-ceiling` — Deposit (one-time / monthly / both) vs the annual ceiling; max logic ✅.
  🔴 ceiling + fees source (Rafi).
- `05-tracks` — Investment tracks (up to 6, 100%) + fees; **slider mechanism** (select → slider +
  % field from 0%, type/drag, real-time composition bar with the fixed **5ג** color order).
  **Money-market (כספי) = normal track** (special 100%/time-bound logic **removed**, 2026-06-18).
  KYC is a **separate stage** (see `06`). 🟡 logic ✅; 🔴 fee source (Rafi).

**🟨 Financial acquaintance (KYC / AML)**
- `06-kyc-questionnaire` — KYC yes/no questions on a **separate `היכרות פיננסית` stage** + routing
  (business→`07`, **non-business-yes**→block `14`, all-no→continue); **source of funds (8)** +
  income level (9) for **all who pass**. Default all "No". 🔴 RAM placement (Rafi).
- `07-kyc-business` — Business-owner branch: business field (screen 7), business owners only. ✅
- `14-aml-redpath` — **Red-path now defined:** a non-business "yes" → screen 6 **block** (returns
  to the Migdal site, process stops). 🟡 confirm exact triggers.

**🟪 Payment, documents & closing**
- `08-bank-and-payment` — Bank account + routing (monthly→602 + pop-up 10א / one-time→transfer +
  reference / both). 🟡 מס"ב role.
- `09-id-upload` — Upload ID photo (front/back; parent ספח for a minor). **Post-upload states now
  shown** (13א/13ב). 🟡 copy.
- `10-summary-success` — Summary (14) + success (15) with fund number. **3 PDFs generated 14→15**
  (join request, KYC form, expected annual cost), downloadable. No signature.

**⚙️ Cross-cutting / back office**
- `11-backend-emit` — Back-office emission (Glikson→XML→Sigal, Noga, IMAGE) **+ generation of the
  3 completion PDFs** (Glikson / `OrderDocumentService`). 🟡 which service generates each; dep. `14`.
- `12-draft-and-lead` — Draft / session save + abandonment lead to Salesforce. 🟡 session duration.
- `13-analytics-bo` — Analytics via **GTM + GA4** (open) + Back-Office reports. 🟡 to define.
- `15-accessibility` — Accessibility (נגישות) across all screens; standard TBD (IS 5568 ≈ WCAG 2.0 AA). 🟡
- `16-glassbox` — Glassbox session recording (replay, investigations, funnel). 🟡 PII/OTP masking.

## Build waves (delivery order)

- **Wave A — build now (full story):** `01`, `03`, `06`, `07`, `08`, `09`, `10`, `14`
  (red-path & the ID-upload states are now defined).
- **Wave B — story now, service contract as a stub:** `02` (`SS-OTP` 🔴), `04` + `05`
  (`SS-RULES` 🔴 — shared fee/ceiling data source, Rafi). *(05's slider logic is now defined;
  money-market special rule removed — only the fee data source remains open.)*
- **Cross-cutting (alongside):** `11`, `12`, `13`, `15`, `16` — parity-oriented;
  finalize `11` after the red-path / doc-gen detail.

## Suggested walking skeleton

A thin end-to-end path first:
`01-entry → 03-saver-and-details → 04-amount-ceiling → 10-summary-success →
11-backend-emit` (with stubbed services), then grow KYC, payment, tracks, and uploads.

---
*Source: `../reference/flow-explanation-2026-06-18.md` (current flow; supersedes 06-17) · `../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` (§12, §7 — background). Updated 2026-06-18.*
