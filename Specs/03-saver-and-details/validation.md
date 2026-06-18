# 03 · Choose Saver & Personal Details (בחירת החוסך והשלמת פרטים אישיים) — Validation

> Owner: Product Manager + QA (+ technical where needed). Status: 🟡 functional draft — technical tests (evals / performance) to be completed by QA / engineering. Only functional checks are seeded below, from the Specification's acceptance criteria.

## Test cases (functional)

| Scenario | Expected |
|---|---|
| Land on the "for whom is the savings?" screen | Default state forces a choice; details form is hidden until **עבורי** or **עבור ילדיי** is selected. |
| Choose **עבורי** (self) | Personal-details form is revealed (first/last name, mobile, email, ID number — no issuance date, tax-residency checkbox). |
| Choose **עבור ילדיי** (child) | Child's first/last name + ID are collected **first**, then the personal-details form. |
| Tick the tax-residency checkbox and continue | Flow proceeds (after OTP in 02) to the address & gender screen (screen 3). |
| Leave the tax-residency checkbox unticked and press "continue" | A `Gaia` error is shown and progress is blocked. |
| Reach the address screen (3) | Residential **address** (city/street lookup) + **gender** are collected. |

## Manual tests

1. Open the saver-choice screen; confirm no details form is visible until an option is selected.
2. Select **עבורי**, fill name/mobile/email/ID number, tick tax-residency, continue — confirm the address & gender screen appears.
3. Select **עבור ילדיי**, confirm the child name + ID fields appear first, then the rest of the form.
4. Press "continue" with the tax-residency checkbox unticked — confirm the `Gaia` error appears and the flow does not advance.

## Evals
_TBD — QA / technical._

## Performance tests
_TBD — QA / technical._

## Acceptance checklist (functional)

- [ ] Saver-choice screen forces choosing **עבורי** / **עבור ילדיי** before revealing the details form.
- [ ] Personal-details form collects first/last name, mobile, email, and **ID number only (no issuance date)**.
- [ ] Child path collects the child's first/last name + ID first.
- [ ] Mandatory tax-residency checkbox is enforced; continuing while unticked shows a `Gaia` error and blocks progress.
- [ ] Address screen (3) collects residential address (city/street lookup) + gender.
