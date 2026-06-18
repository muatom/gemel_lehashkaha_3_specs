# 08 · Bank Account & Payment Routing (פרטי חשבון בנק וניתוב תשלום) — Implementation

> Owner: Analyst (מאפיין) + technical / engineering. Status: ⬜ TBD — to be authored by the technical owner. Notes below are light hints only; nothing here is decided.

## Components
_TBD — technical owner._

## APIs
_TBD — technical owner._

## DB Schema
_TBD — technical owner._

## Services
- `BankAndBranchesService` — interface TBD, see `../../Constitution/contracts.md`.
- `ENTImmediatePaymentsAPI` (מס"ב) 🟡 — role uncertain; interface TBD, see `../../Constitution/contracts.md`.

## Functions
_TBD — technical owner._

## File structure
_TBD — technical owner._

## Algorithms
- Routing rule (hint): route by deposit frequency — **monthly** → screens 10 + 10א (הרשאה לחיוב, קוד מוסד 602); **one-time** → screen 11 (upload אסמכתא); **both** → screen 12.
