# 14 · AML "Yes" Handling / Red Path (טיפול בתשובות "כן" / מסלול אדום · AML) — Implementation

> Owner: Analyst (מאפיין) + technical / engineering. Status: ⬜ TBD — to be authored by the technical owner. Notes below are light hints only; nothing here is decided.

## Components

_TBD — technical owner._

## APIs

_TBD — technical owner._

## DB Schema

_TBD — technical owner._

## Services

- `ReceivingFormCheckService` (RAM) — `SS-KYC` 🟡 (Epic 1 = collection only; the block is a **flow rule**, not a live RAM verdict); interface TBD, see `../../Constitution/contracts.md` → `SS-KYC`.

## Functions

_TBD — technical owner._

## File structure

_TBD — technical owner._

## Algorithms

- Routing rule hint (from the Specification): any non-business "Yes" (Q1/Q2/Q4/Q5) → block screen; Q3 (בעל עסק)-only "Yes" → `07`; non-business "Yes" **wins** over a concurrent Q3 "Yes". See Specification §4 / §7.
