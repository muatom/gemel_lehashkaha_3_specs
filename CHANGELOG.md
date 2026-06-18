# Changelog

A living log of significant decisions and changes to this SDD repo — newest first.
This is a communication tool, for the team and for the AI agents that read it.

> **How to use:** when a decision is made, a spec is filled, or the Constitution
> changes, add a dated entry here (ideally in the same branch/PR as the change).

## [Unreleased]

### 2026-06-18 — Specifications authored for Specs 01–05 (boards 0–5)
> PM-driven authoring pass over the entry → tracks screens, against the Figma board "מגדל גמל להשקעה 17".
- Authored the full **`specification.md`** for **`01-entry`, `02-identify-otp`, `03-saver-and-details`,
  `04-amount-ceiling`, `05-tracks`** (problem · what-the-user-wants · stories · requirements · edge cases ·
  acceptance · flows · UX · open questions), from the PM narrative + the verified screens.
- **Verified from the screens:** OTP (board 2) shows the destination mobile and takes **only the code** —
  **no phone entry**; on the **עבור ילדי** path the code goes to the **parent's** mobile. Board 3 address:
  `יישוב`/`רחוב`/`מספר בית` + `מגדר` mandatory, `מספר דירה`/`מיקוד` optional, autocomplete on `יישוב`/`רחוב`.
  Entry (board 0) has a **phone icon** whose action is **🔴 open (for the team)**.
- **Monthly-deposit max formula changed (confirmed):** monthly max = (ceiling − one-time) **÷ N**, where
  **N = months from the current month through December, inclusive** (current month always counts, regardless
  of day — conservative; never leads above the ceiling). June→7, December→1, January→12. **Supersedes ÷12.**
  Above-max entries **snap to the max**. Updated `04` specification / implementation / validation.
- Note: `03` spans boards 1/1א/1ב + 3, with **OTP (`02`) running between board 1 and board 3** in the flow.

### 2026-06-18 — Repo-maturity pass: per-spec 3-doc structure + Constitution staged by owner
> Preparing the repo for real sharing. Before-snapshot: `../_snapshot-2026-06-18c-pre-3doc-restructure/`.
- **Per-spec 3-doc structure.** Each `Specs/NN-*/` folder now holds **`specification.md`** (PM — what/why),
  **`implementation.md`** (analyst + engineering — how; near-empty `⬜ TBD`, only a service hint pre-filled),
  and **`validation.md`** (PM + QA — functional checks seeded; evals/perf `TBD`). The old single
  `requirements.md` was **converted into `specification.md` and removed** (16 folders). Owners & contents
  documented in `CLAUDE.md` (**Per-spec document structure** table).
- **Constitution staged by owner.** `tech-stack.md` & `contracts.md` **minimized to placeholders**
  ("requires the technical/engineering owner" + "what belongs here"), with prior content kept as an explicit
  **draft suggestion**. `principles.md` kept (product/governance) with architecture items **6, 7** tagged 🔧
  (need technical confirmation). `guardrails.md` / `mission.md` / `roadmap.md` unchanged in role.
- **Developer workflow added to `CLAUDE.md`.** "Building a spec's `implementation.md`" — how to guide the
  analyst (מאפיין): load context → confirm readiness → directed questions → propose-don't-dictate → tie to
  validation. Hierarchy + `requirements.md`→`specification.md` references updated.
- Generated via a 16-way fan-out and audited (all 48 files present; `implementation` near-empty, `validation` functional-only).

### 2026-06-18 — Figma update ("מגדל גמל להשקעה 17"): money-market reverted to normal; slider behavior; ID-date removed
> Light update from the Digital PMs on a refreshed Figma. A **before-snapshot** of the prior
> (money-market-rule) state is at `../_snapshot-2026-06-18b-with-kaspi-rule/`.
- **Money-market (כספי) special logic REMOVED from scope** — **reverses the earlier same-day entry
  below.** כספי now behaves like **any other track** (combinable, any %); the design (5ב) always
  showed this. Recorded in `mission.md` (Out-of-scope) and updated in `05-tracks`, `roadmap.md`, the
  06-18 flow doc. The earlier auto-transition / period / target-track open questions are dropped.
- **Track slider behavior detailed** (`05-tracks` + flow doc): select a track → card opens with a
  **slider + a % field starting at 0%**; set by **typing or dragging** (synced); the composition bar +
  percentages **update in real time**; composition colors follow a **fixed palette/order** (board 5ג,
  e.g. green first), independent of selection order. `05`: slider logic ✅ — only the fee source is 🔴.
- **Screen 1 — ID issuance date field removed** (confirmed in the design; only "תעודת זהות" remains,
  for self/child/parent). Updated `03-saver-and-details`, `mission.md`, the 06-18 flow doc.
- `05` moved **Wave C → B** (buildable like `04`; only the shared `SS-RULES` fee/ceiling source 🔴).

### 2026-06-18 — Flow re-walk (new board "מסכי פיגמה 5"): money-market rule + KYC split
> Tom re-walked the flow with the digital PM and read the updated board. A **before-snapshot**
> of the repo was taken at `../_snapshot-2026-06-18-pre-tracks-kyc/` for version comparison.
- **New canonical flow doc** `reference/flow-explanation-2026-06-18.md` (supersedes 06-17).
- **Money-market track (מסלול כספי) rule** added to `05-tracks` (authoritative): **100%-only,
  cannot be combined**, **time-bound** (period e.g. 6/12/24 mo — TBC) + a **target track** the fund
  auto-moves to at period end. Two behaviors specified (chosen-first → locks 100% + 2 dropdowns;
  chosen-after → 0% locked + "cancel the rest" disclaimer). The current Figma (5ב, כספי combined at
  33%) is **superseded — design must be updated**. `05` status 🔴 → 🟡 (fee source still 🔴, Rafi).
- **KYC is now a separate stage** (`היכרות פיננסית`) — **no longer on the track-selection screen (5)**.
  `05`, `06`, roadmap updated accordingly.
- **KYC routing** (`06`, `14`): default **all "No"**; all-No → **source of funds (8)** → income (9);
  **"בעל עסק"** = Yes → business field (7) → 8 → 9; **any non-business "Yes"** → **block (6)**
  (stops digital, returns to site) — blocks **regardless** of the business-owner answer.
- **"Source of funds" (מקור הכספים שיופקדו בחשבון)** corrected (was "source of income") and is
  **collected from everyone who passes** (not business-owner-only).
- **Open questions logged:** RAM service placement (for Rafi) added to `contracts.md` (SS-KYC),
  `06`, `14`; money-market period-end auto-transition **service-vs-hard-coded** added to `05`.
- **Correction (verification pass):** removed a mis-mapped `GetCountries` / `SS-COUNTRIES`
  dependency from `07` and `contracts.md` (board 7 is a **domestic** business-domain picker — the
  "abroad" KYC questions live in `06`); made the RAM-placement open item **🔴 consistent** across
  `roadmap.md` and `contracts.md`.
- Updated `05`, `06`, `07`, `14`, `roadmap.md`, `contracts.md`; added the 06-18 flow doc.

### 2026-06-17 — InfoSec guardrails content received (stored verbatim)
- `Constitution/guardrails.md` now holds the **Information Security** secure-development
  policy, **stored verbatim** as supplied (note: the source has markdown-escaping artifacts).
- `CLAUDE.md` opens with a **MANDATORY read-first** directive making `guardrails.md` the
  supreme authority (Claude Code auto-loads `CLAUDE.md`, so it is always read).
- Kept as a separate top-hierarchy file (**not** merged into `CLAUDE.md`) — to preserve it
  verbatim and avoid its embedded role-persona overriding the repo's operating instructions.

### 2026-06-17 — Flow revision (screen renumbering + content updates)
- Synced the repo to the **2026-06-17 flow** (`reference/flow-explanation-2026-06-17.md`).
- **Renumbered screens** across the affected specs; OTP now comes **after** the personal details (screen 2).
- **Tax-residency** declaration moved to the personal-details screen (1א); **ID issuance date removed** (ID number only); **email** added.
- **KYC red-path now defined:** a non-business "yes" → **block** (screen 6, returns to the site) — `14-aml-redpath` unblocked (🔴🔴 → 🟡). KYC questions live on **screen 5**; income level = screen 9.
- **Post-ID-upload** states now shown (13א/13ב) — `09-id-upload` unblocked.
- **3 completion PDFs** (join request, KYC form, expected annual cost) generated between summary & success, downloadable — added to `10-summary-success` & `11-backend-emit` (Glikson).
- Added **per-spec screen descriptions** (numbers are internal-only) and a `reference/` flow doc.
- Updated `roadmap.md`, `mission.md`, `tech-stack.md`, `contracts.md`, `CLAUDE.md`; regenerated the HTML viewer.

### 2026-06-17 — Document hierarchy + InfoSec guardrails + per-file role banners
- Added **`Constitution/guardrails.md`** (Information Security, אבטחת מידע) — **top of
  the hierarchy**; placeholder to be filled by InfoSec.
- Added a **Document hierarchy (precedence)** section to `CLAUDE.md`
  (guardrails > principles > mission > tech-stack/contracts > roadmap > specs).
- Each Constitution file now opens with a **Role / Authority banner** (self-documenting;
  clarifies the principles-vs-tech-stack distinction).
- HTML viewer: added a per-file **Hebrew explanation panel** (purpose, rationale, how to
  build per best practice) and the new guardrails file.

### 2026-06-17 — Added `Constitution/contracts.md` (service interface contracts)
- New `Constitution/contracts.md`: one **interface contract per service** (SS-IDs ·
  address · request/response schema · auth · errors). Known fields filled; technical
  details `TODO` (not invented). The single source for service interfaces.
- Cross-linked from `CLAUDE.md`, `tech-stack.md`, `roadmap.md`, and every spec stub.
- HTML viewer regenerated to include it (23 files).

### 2026-06-17 — Roadmap: added at-a-glance spec-map table
- `Constitution/roadmap.md`: added a tabular **Spec map** (feature · Figma frame ·
  spec · service · wave · blocked? · status) covering all 16 specs. Figma per-frame
  deep-links left as `TODO`.

### 2026-06-17 — Analytics split; added accessibility & Glassbox specs
- `13-analytics-bo`: analytics now via **GTM + GA4** (open reference, `TODO`) + Back-Office reports.
- Added cross-cutting **`15-accessibility`** (נגישות; standard TBD — IS 5568 ≈ WCAG 2.0 AA).
- Added cross-cutting **`16-glassbox`** (session recording for replay / investigations /
  funnel) — **split out of** `13`; PII/OTP masking to define.
- Synced `Constitution/roadmap.md` + `tech-stack.md`. Spec count: 14 → **16**.

### 2026-06-17 — Repo scaffold created
- Established the SDD repo skeleton for **Epic 1 (unidentified customer)**.
- Added **`Constitution/`** — `mission.md`, `tech-stack.md`, `roadmap.md`,
  `principles.md` — seeded from the validated business doc
  `אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md`.
- Created **`Specs/`** with 14 story folders (`01-entry` … `14-aml-redpath`),
  each a stub `requirements.md`.
- **Conventions set:** English with Hebrew terms inline · `NN-slug` spec folders ·
  gaps marked `TODO`/Open-Question (not invented).
- **Open blockers carried from the doc (§11):** KYC "yes"/red-path & whether a
  digital block exists (`14-aml-redpath`) · ceiling + management-fee data source,
  under review by Rafi (`04`, `05`) · tracks slider/visual logic, needs product
  (`05`) · OTP service/mechanism (`02`) · post-ID-upload view & errors (`09`).
- **Known technical holes (do not invent):** frontend/backend stack, environments,
  per-service request/response schemas, session/timeout, testing/CI — see
  `Constitution/tech-stack.md`.
