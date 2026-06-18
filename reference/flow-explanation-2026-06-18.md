# Flow Revision — 2026-06-18 (screen-by-screen)

> **Source of truth for the *current* screen flow & numbering** — supersedes
> `flow-explanation-2026-06-17.md`. Revised after Tom re-walked the flow with the
> digital PM, against the updated board **"מגדל גמל להשקעה 17"** (single wide canvas;
> orange badges = internal screen numbers). *Updated again 2026-06-18 after a further Figma update.*
>
> **What changed vs. 2026-06-17 (read this):**
> 1. **KYC is its own stage.** The **KYC yes/no questionnaire is a *separate* screen/stage
>    (`היכרות פיננסית`)** — it is **no longer hosted on the track-selection screen (5)**.
>    The 5-step stepper is: `פרטים אישיים` → `סכום ובחירת מסלולים` → `היכרות פיננסית`
>    → `פרטי חשבון` → `העלאת מסמכים`.
> 2. **Track slider behavior detailed** (select → slider + % field from 0%, type or drag, real-time
>    composition bar with the fixed **5ג** color order). **Money-market (כספי) is a normal track** —
>    the special 100%-only / time-bound rule was dropped (**out of scope, 2026-06-18**).
> 3. **"Source of funds" (מקור הכספים שיופקדו בחשבון)**, shown to **everyone who passes**
>    KYC — corrects the earlier "source of income / business-owner-only" reading.
> 4. **Screen 1 — ID issuance date field removed** (only "תעודת זהות" remains).
>
> **Numbering note:** screen numbers are an **internal board reference only** — the
> developer's Figma file has **no** screen numbers. Each spec therefore *describes* its screen.

## Screens

- **0 — Entry:** marketing/process-start ("הצטרפו לקופת גמל להשקעה של מגדל", CTA "מתחילים"). Unchanged.
- **1 — For whom:** **עבורי / עבור ילדיי**; personal details (first/last name, **ID number only — the ID issuance date field was removed (2026-06-18)**, mobile, **email**) + **tax-residency checkbox** (mandatory). **1ב** = child details first, then the same personal fields.
- **2 — OTP:** code to the entered phone; "send to my email" + "didn't receive — resend". OTP comes **after** details. *(Carried.)*
- **3 — Address:** residential address (city/street/house/apt/zip) + gender. *(Carried, unchanged.)*
- **4 — Amount:** "בוחרים סכום להפקדה" — **חד-פעמית / חודשית / גם וגם**; annual ceiling + max logic (✅). **4ב** = monthly entry, **4ג** = both entry.
- **5 — Track selection (`סכום ובחירת מסלולים`):** header *"בחירת מסלולי מגדל גמל להשקעה:"*; **checkbox list** of tracks (כללי, עוקב מדדים גמיש, **כספי (שקלי)**, אג"ח ממשלות, אשראי ואג"ח, מניות סחיר/חו"ל, עוקב מדדי אג"ח), each with **דמי ניהול** (e.g. 0.7%) + **"להבין עוד"**. Checking a track → **0–100% slider**; a **composition bar** tracks total/remaining; **continue enabled only at 100%**; up to 6 tracks.
  - **5א** = one track selected (slider + % field, "85% remaining"); **5ב** = two tracks selected (כללי 34% + כספי 33% = 67%, mix not yet complete — confirming **כספי is a normal, combinable track**); **5ג** = component/example board showing the **slider color palette & the fixed fill order**, the composition-bar states, and the risk indicator.
  - **Track slider behavior:** checking a track opens its card with a **slider + a percentage field starting at 0%**; the customer **types** the % **or drags** the slider (kept in sync), and the **composition bar + percentages update in real time**. The composition-bar **colors follow a fixed palette/order** (per board **5ג**) — always the same sequence (e.g. green first, then dark-blue, then blue …), **independent of which track was selected first**. Up to 6 tracks; **continue enabled only at 100%**.
  - **Money-market (כספי):** behaves like **any other track** — combinable, any %. *(The special 100%-only / time-bound / target-track logic is **out of scope**, 2026-06-18.)* → spec `05-tracks`.
- **KYC questionnaire (`היכרות פיננסית` stage):** **five yes/no questions, default all "לא"**, editable:
  1. עסקים/מקורות הכנסה במדינות אחרות? · 2. גוף פיננסי דחה בשל איסור הלבנת הון? · 3. **בעל עסק?** · 4. צפויות הפקדות מחו"ל? · 5. **PEP** (תפקיד ציבורי בכיר, 5 שנים). → spec `06-kyc-questionnaire`.
  - **Routing:** all "No" → **source of funds (8)** → **income (9)**. **"בעל עסק" = Yes** → **business field (7)** → 8 → 9. **Any non-business "Yes"** (Q1/Q2/Q4/Q5) → **block (6-block)**; non-business "Yes" **blocks regardless** of the business-owner answer.
- **6-block — KYC error / block:** "לא ניתן להמשיך… לפי הנתונים…", customer-service note (**076-5678903**), **"בחזרה לאתר מגדל"** → returns to origin; the digital process **stops**. → spec `14-aml-redpath`.
- **7 — Business field:** "באיזה תחום העיסוק שלך?" — domain tile picker (יהלומים, קרן הון סיכון, מלכ"ר, בית השקעות, חלפנות כספים, הימורים, ייעוץ נדל"ן, גיוס תרומות, מסחר/כריית מטבעות דיגיטליים, סחר בנשק, הלוואות פרטיות, **אחר**). **7א** = expanded ("הצג פחות" + "שם תחום העיסוק"). Business owners only. → spec `07-kyc-business`.
- **8 — Source of funds:** "מה מקור הכספים שיופקדו בחשבון?" — tile picker (חסכונות, השקעות, כספי ביטוח, משכורת, קצבה, מכירת דירה, משכנתא, מענקים, ירושה, תרומות, הכנסה מעסק, **אחר** → "שם המקור הכספי"). **8א** = expanded. **Shown to everyone who passes** (all-"No" *and* business owners). → spec `06-kyc-questionnaire`.
- **9 — Income level:** "מהי רמת ההכנסה שלך?" — **עד 15,000 / 15,000–30,000 / מעל 30,000 ₪**. Shown to everyone who passes. → `06`.
- **10 + — Bank & payment / ID upload / summary / success:** continue as in the 2026-06-17 flow (monthly → 602 debit authorization + confirmation pop-up; one-time → bank transfer + אסמכתא; both → both; ID photo upload; summary with 3 generated PDFs → success with fund number). **Exact new-board numbers for these screens to be re-verified against "מגדל גמל להשקעה 17".** → specs `08`, `09`, `10`, `11`.

## Confirmed with Tom (2026-06-18)
1. **Money-market (כספי) = a normal track** — combinable, any %; the special 100%-only / time-bound / target-track logic is **out of scope** (2026-06-18, reversing the earlier draft). **Track slider:** select → slider + % field from 0%, type or drag, **real-time** composition bar with the **fixed 5ג color order**.
2. **KYC questionnaire is a separate stage** from track selection; **default all "No"**.
3. **Routing:** all-No → 8 → 9; business-owner → 7 → 8 → 9; **any non-business "Yes" → block (6)**.
4. **Source of funds (8)** is collected from **everyone who passes** (not business-owner-only); it is **"מקור הכספים שיופקדו בחשבון"**, not "source of income".
5. **Open for Rafi:** where does the **RAM** (`ReceivingFormCheckService`) service enter — every customer, or only certain answers; and is it at the **end** of the flow?
6. **Screen 1 — ID issuance date field removed** (only "תעודת זהות" remains, for self/child/parent).
