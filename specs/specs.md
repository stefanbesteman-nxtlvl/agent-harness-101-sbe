# Bill Splitter — Feature Specs

## 1. Split Evenly

**Status:** shipped  
**Logic:** `src/lib/split.ts` → `splitEvenly(totalCents, people)`

- Accepts total bill in integer cents and number of people (≥ 1)
- Returns per-person amount, rounded down to the nearest cent
- Throws if `people < 1`

---

## 2. Tip Percentage

**Status:** to build

- User selects a tip percentage (e.g. 0 %, 15 %, 18 %, 20 %, custom)
- Tip is calculated on the pre-tax subtotal in cents
- Tip amount is added to the bill total before splitting
- Display: subtotal, tip amount, grand total, per-person share

**Logic to add:** `addTip(subtotalCents, tipPercent): number`

---

## 3. Per-Person Custom Amounts

**Status:** to build

- Each person can be assigned a custom item amount (in cents)
- Unassigned remainder is split evenly among remaining people
- Validation: sum of custom amounts must not exceed the total

**Logic to add:** `splitWithCustom(totalCents, shares: number[]): number[]`

---

## 4. Distribute the Rounding Remainder

**Status:** to build

- `splitEvenly` rounds down, leaving up to `people - 1` cents unaccounted for
- The remainder must be distributed one cent at a time, starting from the first person
- Result: an array of per-person amounts that sum exactly to `totalCents`

**Logic to add:** `splitWithRemainder(totalCents, people): number[]`

---

## UI Requirements (all features)

- Input: bill total (dollars, converted to cents internally)
- Input: number of people (integer ≥ 1)
- Input: tip selector (preset buttons + optional custom field)
- Display: per-person breakdown as a list
- All logic lives in `src/lib/` as pure functions
- Every function in `src/lib/` has a Vitest test
