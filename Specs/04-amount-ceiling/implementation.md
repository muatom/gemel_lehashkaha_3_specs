# 04 · Deposit Amount vs Annual Ceiling (בחירת סכום הפקדה מול תקרה) — Implementation

> Owner: Analyst (מאפיין) + technical / engineering. Status: ⬜ TBD — to be authored by the technical owner. Notes below are light hints only; nothing here is decided.

## Components

_TBD — technical owner._

## APIs

_TBD — technical owner._

## DB Schema

_TBD — technical owner._

## Services

- `SRV_Documents/GetAnnualCost` / ceiling service 🔴 — interface TBD, see `../../Constitution/contracts.md`.

## Functions

_TBD — technical owner._

## File structure

_TBD — technical owner._

## Algorithms

- Hint only: max logic stated in the Specification — one-time max = ceiling; monthly max = (ceiling − one-time) ÷ N, where N = months from the current month through December inclusive (current month always counts; June→7, December→1). Use a trusted server clock.
