# 05 · Investment Track Selection (בחירת מסלולי השקעה והקצאה) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

| Scenario | Expected |
|---|---|
| Customer checks a track | The track's card opens with a **0–100% slider** and a **percentage field starting at 0%**. |
| Customer types a percentage into the field | The slider moves to match; the **composition bar + percentages update in real time**. |
| Customer drags the slider | The percentage field updates to match; the **composition bar + percentages update in real time**. |
| Several tracks selected in any order | Composition-bar segment **colors follow the fixed order/palette of board 5ג**, regardless of selection order. |
| Mix totals less than 100% | **Continue (`המשך`) is disabled**; the composition bar shows "יש לך עוד X%…". |
| Mix totals exactly 100% | The bar shows "מעולה, הגעת להרכב מסלולים של 100%" and **`המשך` is enabled**. |
| Customer adds tracks to the mix | Up to **6** tracks can be combined in one mix. |
| Customer selects **מסלול כספי (שקלי)** | It behaves like any other track — **combinable** with others and may hold **any percentage**; **no** 100%-only / time-bound / target-track behavior. |
| Each track row is shown | **דמי ניהול** (e.g. 0.7%) is displayed per track (data source `SS-RULES` 🔴). |

## Manual tests

1. Reach the **"סכום ובחירת מסלולים"** stage (step 2 of 5) after the amount screen (`04`); confirm the chosen deposit amount appears in the side card.
2. Check **כללי**, set 34% by typing; check **כספי (שקלי)**, set 33% by dragging — confirm the two fields/sliders stay in sync and the composition bar reads ~67% with "יש לך עוד…".
3. Add tracks until the mix totals **exactly 100%**; confirm the "מעולה, הגעת להרכב מסלולים של 100%" message and that **`המשך`** becomes enabled.
4. Reduce the mix below 100% and confirm **`המשך`** is disabled again.
5. Build the same 100% mix selecting tracks in a different order; confirm the composition-bar colors are identical (fixed palette of board 5ג).

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] Up to **6** tracks selectable; checking a track opens a card with a **slider + a percentage field starting at 0%**.
- [ ] Percentage settable **by typing or by dragging**; the two stay in sync; **composition bar + percentages update in real time**.
- [ ] Composition-bar **colors follow the fixed order/palette of board 5ג**, regardless of selection order.
- [ ] **Continue is disabled** until the mix totals **exactly 100%**.
- [ ] **מסלול כספי behaves like any other track** — combinable, any percentage; **no** 100%-only / time-bound / target-track behavior.
- [ ] Management fees (e.g. 0.7%) shown per track.
