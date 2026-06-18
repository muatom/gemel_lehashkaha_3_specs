# 06 · KYC Screening Questionnaire (שאלון היכרות פיננסית · KYC) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

| Scenario | Expected |
|---|---|
| Open the `היכרות פיננסית` stage | All five yes/no questions render with **default = "לא"**, each editable |
| Leave all answers = **No**, press **`המשך`** | Route to **source of funds (8)** → **income level (9)** → continue |
| Set **"בעל עסק" = Yes**, all others No, press **`המשך`** | Route to **business field (7)** (`07-kyc-business`) → **source of funds (8)** → **income level (9)** → continue |
| Set any **non-business** question = Yes (Q1 other-country income / Q2 AML rejection / Q4 deposits from abroad / Q5 PEP), press **`המשך`** | **Block** (`14`): digital process stops, user returned to the Migdal site |
| Set **"בעל עסק" = Yes** *and* any non-business question = Yes, press **`המשך`** | **Block** (`14`) — non-business "Yes" takes precedence over the business-owner branch |
| Reach the source-of-funds screen on the all-"No" path and on the business-owner path | Source-of-funds (8) and income-level (9) are shown to **all** non-blocked customers |
| Inspect the source-of-funds field label | Label reads **"מקור הכספים שיופקדו בחשבון"** (not "source of income") |
| Pick `אחר` as source of funds | Free-text "שם המקור הכספי" is required |
| Reach the income-level screen (9) | Options shown: **עד 15,000 / 15,000–30,000 / מעל 30,000 ₪** |

## Manual tests

1. Navigate to the `היכרות פיננסית` stage; confirm all five toggles default to **לא** and can be switched.
2. Run the all-"No" path end-to-end: `המשך` → source-of-funds → income-level → continue.
3. Run the business-owner path: toggle **"בעל עסק" = Yes** only → `המשך` → business-field → source-of-funds → income-level → continue.
4. Run a block path: toggle Q5 (PEP) = Yes → `המשך` → confirm the process stops and returns to the Migdal site.
5. Run the precedence case: toggle **"בעל עסק" = Yes** and Q2 (AML rejection) = Yes → `המשך` → confirm **block**, not the business-field branch.

## Evals

_TBD — QA / technical._

## Performance tests

_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] All five questions render with **default = "לא"**, editable.
- [ ] **All "No"** → source-of-funds (8) → income-level (9) → continue.
- [ ] **"בעל עסק" = Yes** (and nothing else) → business-field (7) → source-of-funds (8) → income-level (9).
- [ ] **Any non-business "Yes"** → **block** (`14`); the digital process stops and returns to the site — **even if** "בעל עסק" is also Yes.
- [ ] Source-of-funds and income-level are shown to **all** non-blocked customers.
- [ ] Field label is **"מקור הכספים שיופקדו בחשבון"** (source of funds), not "source of income".
