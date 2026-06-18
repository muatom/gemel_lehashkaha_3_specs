# Epic 1 — Gemel Le'Hashkaa (Investment Provident Fund) · New Join Flow — SDD Repo

> ⛔ **MANDATORY — read first.** Before acting in this repo, read
> **`Constitution/guardrails.md`** (Information Security / אבטחת מידע) and comply with it.
> It is the **highest authority** and **overrides every other file — including this one —**
> on security & privacy. *(Owned by InfoSec; stored verbatim — do not edit its content.)*

This repository is the **Spec-Driven Development (SDD)** workspace for **Epic 1:
onboarding a new, unidentified customer** (לקוח לא-מזוהה) to Migdal's investment
provident fund (**קופת גמל להשקעה**). It is the source of truth that drives
implementation by AI coding agents and human developers.

The flow already exists in production; this is a **re-build in internal
development** (replacing today's LPS configured-forms engine) — first at
functional parity, on existing services only.

## What's in here

- **`Constitution/`** — the foundational, slow-changing context every agent reads first:
  - `guardrails.md` — **hard Information-Security limits (אבטחת מידע) — highest authority.**
    Always load & respect. *(Owned by InfoSec; placeholder for now.)*
  - `mission.md` — business context & product intent (the *what & why*). PRD-like.
  - `tech-stack.md` — technical context (architecture, frameworks, environments, service
    catalog, NFRs). **Minimal placeholder — requires the technical / engineering owner;**
    a draft seed is kept as an explicit suggestion.
  - `contracts.md` — where the **interface contract for every service** (address, request /
    response, auth, errors) goes. **Minimal placeholder — requires engineering;** holds a
    draft service catalog as a suggestion.
  - `roadmap.md` — the build plan: capability areas → stories/specs, build waves, status.
  - `principles.md` — non-negotiable governing principles (product / governance; a few
    architecture items tagged 🔧 need technical confirmation).
- **`Specs/`** — one folder per business user story (`NN-slug/`), each holding **three docs**:
  `specification.md` (PM — what / why), `implementation.md` (analyst + engineering — how; mostly
  TBD), `validation.md` (PM + QA — proof; functional checks seeded). See **Per-spec document
  structure** below. Filled one at a time, just-in-time.
- **`CHANGELOG.md`** — living log of decisions & changes (a communication tool for
  the team and for the agents that read it).

## Per-spec document structure (the 3 docs)

Every `Specs/NN-slug/` folder holds **three** documents, each with a clear owner:

| Doc | Owner | Purpose | Contains |
|---|---|---|---|
| `specification.md` | **Product Manager** | the feature in depth — *what & why* | problem · what the user wants · user stories · requirements · edge cases · acceptance criteria · flows · UX · open questions |
| `implementation.md` | **Analyst (מאפיין) + engineering** | *how* it's built | components · APIs · DB schema · services · functions · file structure · algorithms |
| `validation.md` | **Product Manager + QA** (+ technical) | proof the build meets the spec | test cases · manual tests · evals · performance tests · acceptance checklist |

- **`specification.md`** is the PM's to complete. The AI-PM may seed it from known material; gaps say *"TBD — for the Product Manager to complete."*
- **`implementation.md`** is **deliberately near-empty** until the technical owner authors it — only light hints (e.g. the relevant service) are pre-filled; everything else is `⬜ TBD`. **Don't invent technical design.**
- **`validation.md`** seeds **functional** checks only (from the acceptance criteria); **evals / performance / technical** test design is `TBD` for QA / engineering.

## Source of truth

All content here derives from the validated business+context doc:
**`../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md`** (§-numbered). Each file cites the
sections it was seeded from. When this repo and that doc disagree, reconcile
deliberately and log it in `CHANGELOG.md`.

## How we work (SDD conventions)

- **The spec is the brain, the agent is the muscle.** Each spec separates *what / why*
  (`specification.md`) from *how* (`implementation.md`) and *proof* (`validation.md`).
  Agree the specification before building the implementation.
- **Architect, not foreman.** Humans supervise, verify, and decide; we don't dictate
  line-by-line implementation. **Review every diff.**
- **Small steps.** Build a thin **walking skeleton** first, then grow vertically.
  One task group at a time; commit frequently.
- **Fresh context per spec.** Start each spec with a clean agent context (`/clear`);
  load the `Constitution/` + that one spec.
- **Use the service contracts.** When a spec touches a service, open
  `Constitution/contracts.md`, find that service, and copy its interface (address,
  request/response, errors) into the spec's `implementation.md`. `contracts.md` is the
  single source for interfaces (currently a placeholder — engineering fills the real
  interfaces there, not per-spec).
- **Screen numbers are internal only.** The board's screen numbering (e.g. "screen 5")
  is an internal reference; the developer's Figma file has **no** numbers. Every spec must
  **describe** its screen (heading, key elements) so an agent can locate the right screen.
  Current flow & numbering: `reference/flow-explanation-2026-06-18.md` (supersedes 06-17).
- **Living documents.** The Constitution and specs are updated as we learn —
  ideally on a separate branch, reviewed.
- **Blocked = don't finalize.** Any item marked 🔴 (open question) must **not** be
  turned into a final spec until the question is closed. See `Constitution/roadmap.md`
  and the source doc §11.
- **Don't invent the unknown.** Where a technical decision isn't known yet
  (frameworks, environments, service schemas), it is marked `TODO` — leave it as a
  hole until Digital/engineering provides it.
- **Provenance discipline.** Distinguish ✅ confirmed · 🟡 assumption/to-verify ·
  🔴 blocked · ⬜ placeholder/not-final.

## Document hierarchy (precedence)

When two documents conflict, the **higher one wins** — or you change the higher one
deliberately and log it in `CHANGELOG.md`. Highest first:

1. **`Constitution/guardrails.md`** — hard InfoSec / privacy / regulatory limits. Never violated. *(Owned by InfoSec.)*
2. **`Constitution/principles.md`** — non-negotiable governing principles (the constitution's articles).
3. **`Constitution/mission.md`** — product intent & scope (what / why / for whom).
4. **`Constitution/tech-stack.md`** + **`contracts.md`** — technical context & service interfaces (how, technically).
5. **`Constitution/roadmap.md`** — the plan (sequence / waves; living).
6. **`Specs/NN-*/specification.md`** (+ `implementation.md`, `validation.md`) — concrete per-story specs (most detailed, most volatile).

`CLAUDE.md` (this file) is the **operating manual**: it governs *process*, points to the
order above, and defers to the Constitution on *content*. The upstream business doc
(`אפיק 1 — דרישה וקונטקסט מלא…`) is **provenance** — the Constitution was seeded from it;
once seeded, the Constitution is the working truth.

## Building a spec's `implementation.md` (developer / analyst workflow)

When a developer says they want to prepare the **implementation** for a spec — one they
name, or one **you** suggest from `roadmap.md` — your job is to **guide the analyst
(מאפיין), not to guess**. Work like an architect pairing with the team:

1. **Load context first.** Read `Constitution/guardrails.md` → `principles.md` → `mission.md`,
   then that spec's `specification.md` (and `validation.md`). Confirm the specification is
   agreed and not 🔴-blocked; if it is blocked, surface that **before** any implementation work.
2. **Confirm readiness.** Check the spec's status & open questions. If key **product** decisions
   are open, route them back to the PM rather than inventing them.
3. **Ask directed, one-topic-at-a-time questions** to fill `implementation.md`:
   - *Services:* which existing service(s)? Is the interface in `contracts.md` real yet or still
     `TODO` (then it's an engineering question)? Auth, errors, fallbacks?
   - *Data:* what state / fields does this screen own? Draft / session persistence? Validation rules?
   - *Components:* which UI components / reuse, new vs. existing, RTL & accessibility constraints?
   - *Flows & edge cases:* error, empty, loading, timeout, back-navigation states.
   - *Parity:* what must stay **identical to today** (back-office output, IMAGE filing)?
   - *NFRs:* analytics events, Glassbox masking (PII / OTP), performance budget.
4. **Propose, don't dictate.** Draft `implementation.md` section by section (Components / APIs /
   DB Schema / Services / Functions / File structure / Algorithms); mark unknowns `TODO`
   (owner: engineering). Stay grounded in real contracts — **don't invent schemas**.
5. **Tie back to validation.** For each requirement, ensure `validation.md` has a check; add
   functional test cases; leave technical / perf / eval tests flagged for QA / engineering.
6. **Small steps, review every diff.** Walking skeleton first, then grow; commit frequently.

Use `AskUserQuestion` when a decision is genuinely the team's to make; otherwise propose a
best-practice default and say so.

## Status — 2026-06-18

Scaffold / infrastructure stage. Constitution seeded from the business doc (gaps
marked). 16 spec folders created (mostly stubs). Known-missing technical context (dev
environments, full service schemas, frontend/backend stack) is flagged `TODO` in
`Constitution/tech-stack.md` — **do not invent it**.

**2026-06-18** (Figma "מגדל גמל להשקעה 17", see `reference/flow-explanation-2026-06-18.md`):
**split KYC off the tracks screen** into its own `היכרות פיננסית` stage; defined **KYC routing** +
**source-of-funds-for-all** in `06`/`14`. **Track slider mechanism** specified in `05-tracks`
(select → slider + % field from 0%, type/drag, real-time composition bar, fixed 5ג color order);
**money-market (כספי) = a normal track** (a special 100%/time-bound rule was drafted then **removed
from scope** — see `mission.md`). **Screen 1 ID-issuance-date field removed.** Open for Rafi:
**RAM service placement** + the **fee/ceiling data source**. Before-snapshots:
`../_snapshot-2026-06-18-pre-tracks-kyc/` and `../_snapshot-2026-06-18b-with-kaspi-rule/`.

**Repo-maturity pass (2026-06-18):** each spec restructured into the **3-doc** form
(`specification` / `implementation` / `validation`); `tech-stack.md` & `contracts.md`
**minimized to placeholders** pending the technical owner; `principles.md` architecture
items tagged 🔧. Snapshot: `../_snapshot-2026-06-18c-pre-3doc-restructure/`.

## Language

Repo files are in **English** for agent/dev consumption; **Hebrew product terms and
labels are kept inline** where they are the real names (service names and screen
labels, e.g. הרשאה לחיוב, היכרות פיננסית, קוד מוסד 602, מסלולי השקעה).
