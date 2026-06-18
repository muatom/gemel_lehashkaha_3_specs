# 06 · KYC Screening Questionnaire (שאלון היכרות פיננסית · KYC) — Implementation

> Owner: Analyst (מאפיין) + technical / engineering. Status: ⬜ TBD — to be authored by the technical owner. Notes below are light hints only; nothing here is decided.

## Components

_TBD — technical owner._

## APIs

_TBD — technical owner._

## DB Schema

_TBD — technical owner._

## Services

- `ReceivingFormCheckService` (**RAM**) — `SS-KYC` 🟡 (Epic 1 = collection only; live check 🔴). Interface TBD, see `../../Constitution/contracts.md` → `SS-KYC`.

## Functions

_TBD — technical owner._

## File structure

_TBD — technical owner._

## Algorithms

Hint — the spec already states explicit routing logic (see `specification.md` §7): all-"No" → source-of-funds (8) → income-level (9); "בעל עסק" = Yes only → business-field (7) → 8 → 9; any non-business "Yes" (Q1/Q2/Q4/Q5) → block (`14`), with a non-business "Yes" taking precedence over the business-owner branch.
