# 07 · Business-Owner Branch (ענף בעל-עסק — תחום עסק) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

| # | Scenario | Expected |
|---|---|---|
| 1 | Customer answered **"כן"** to **"האם הנך בעל עסק?"** in `06` (and no non-business "Yes") | The **"באיזה תחום העיסוק שלך?"** screen (7) is shown. |
| 2 | Customer answered **"לא"** to **"האם הנך בעל עסק?"** in `06` | Screen 7 is **not** shown; customer continues without the business-domain picker. |
| 3 | Customer has a **non-business "Yes"** in `06` | Routed to the block (`14`) — screen 7 is **not** reached. |
| 4 | On screen 7, customer picks a **business field** tile (e.g. יהלומים) and continues | Field captured; customer routed to **source of funds (8)** → **income level (9)**. |
| 5 | On screen 7, customer selects **אחר** | Free-text **"שם תחום העיסוק"** field appears (board `7א`) and must be filled. |
| 6 | Customer taps **"הצג יותר/פחות"** | The tile list expands / collapses accordingly. |

## Manual tests

1. Complete `06` answering **"כן"** to **"האם הנך בעל עסק?"** with no non-business "Yes"; confirm the **"באיזה תחום העיסוק שלך?"** screen appears.
2. Tap **"הצג יותר/פחות"** and confirm the full tile list shows/hides.
3. Select **אחר**, confirm the **"שם תחום העיסוק"** free-text field appears, fill it, and continue.
4. Pick a standard tile and confirm the flow routes to **source of funds (8)** then **income level (9)**.

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] Screen 7 is shown **only** to customers who answered **"כן"** to **"האם הנך בעל עסק?"** in `06` (and have no non-business "Yes").
- [ ] A non-business "Yes" routes to the block (`14`) instead of screen 7.
- [ ] The **business-domain tile picker** lets the customer pick a **business field** (תחום עסק).
- [ ] Selecting **אחר** reveals the free-text **"שם תחום העיסוק"** field (`7א`).
- [ ] **"הצג יותר/פחות"** expands/collapses the tile list.
- [ ] After selection, the customer continues to **source of funds (8)** → **income level (9)**.
