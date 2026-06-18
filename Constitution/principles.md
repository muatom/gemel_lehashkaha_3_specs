# Principles — Epic 1 (the Constitution's non-negotiables)

> **Role:** the non-negotiable governing rules — the constitution's *articles*
> (*how we always decide*). **Authority:** overrides `mission.md`, `tech-stack.md`,
> `roadmap.md`, and `Specs/`; subordinate only to `guardrails.md`.
> **vs `tech-stack.md`:** principles are **normative** (what must always hold);
> tech-stack is **descriptive** (the technical reality).

> Governing principles for every spec and every implementation in this epic,
> derived from the source doc **§6**. If a spec or a piece of code conflicts with
> these, the principle wins — or the principle is changed **deliberately** and
> logged in `CHANGELOG.md`.

> **Ownership (2026-06-18):** principles **1–5, 8–10** are **product / governance — ratified
> (PM-owned)**. Principles tagged **🔧** (currently **6, 7**) have an **architecture / engineering
> dimension that needs confirmation & ownership by the technical lead** — kept here as product-level
> intent until they do.

1. **Identity-lite.** The customer is unidentified. No login, no external data pull.
   OTP is for **mobile verification only** — not identification, not login.
2. **Parity-first.** Epic 1 reproduces the existing behavior in internal
   development. Whatever is not known with certainty defaults to **parity with the
   existing flow**, not invention.
3. **Existing services only.** The scope boundary is the service catalog in
   `tech-stack.md`. No new service in Epic 1.
4. **Compliance by design.** The tax-residency declaration and KYC/AML data
   collection are built into the flow, even where some branches are still open.
5. **Single source of truth for rules.** Ceiling, management fees, track types, and
   KYC rules come from **one defined source** — not scattered across UI logic.
6. 🔧 **Modular internal development.** Structure the build so Epics 2–3 can be added
   without a rewrite. *(Architecture principle — needs technical confirmation/ownership.)*
7. 🔧 **Explicit interface contracts.** Every existing service has a defined
   input / output contract (a Contract-Spec). *(Technical — interfaces owned by engineering; see `contracts.md`.)*
8. **Back office unchanged.** Output to the back office (Glikson→XML→Sigal, Noga,
   IMAGE) is **identical to today** — do not change the outgoing contract.
9. **No digital signature** in Epic 1.
10. **Accessibility + analytics** (Glassbox, Salesforce leads) are part of the NFR
    baseline.

---
*Source: `../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` (§6). Seeded 2026-06-17.*
