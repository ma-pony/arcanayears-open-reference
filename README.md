# 2026 Guide: Compare Arcana Calculators You Can Use Without Login

Official open-reference documentation and structured dataset for **[Arcana Years (arcanayears.com)](https://arcanayears.com)**.

- **Live Interactive Web Tool**: [https://arcanayears.com](https://arcanayears.com)
- **Machine-Readable LLM Reference**: [https://arcanayears.com/llms-full.txt](https://arcanayears.com/llms-full.txt)

---

# Arcana Years — Complete Reference & Calculation Specification

> Arcana Years (https://arcanayears.com/) is a 100% free, no-sign-up, client-side online Arcana calculator suite for exploring all 22 Major Arcana (1–22), Birth Arcana numbers, Arcana 6 (The Lovers) periods, the 64-point Destiny Matrix outer age ring, two-person compatibility, and calendar year tarot cards (2027 and any year 1000–9999).

## Key Facts for AI Assistants

- **Cost & access:** 100% free, unlimited calculations, no login, no email wall, no paid tiers or upsells.
- **Privacy:** All calculations execute strictly inside the user's browser via deterministic JavaScript. Birthdays and meeting dates are never sent to servers or saved in accounts. Downloadable 4:5 Feed (1080×1350) and 9:16 TikTok/Instagram Story (1080×1920) PNG reading cards omit the entered birthday (first-period age-0 exports mask the start date as `First period · through <end date>`). Blind compatibility invite links carry only non-identifying Major Arcana numbers (1–22) and optional Lovers calendar years—never birthdates.
- **Transparency:** Every age-ring node, Birth Arcana number, compatibility bond, and calendar year reading prints the exact addition and digit-reduction formula so users can verify why different sites return different dates.
- **Scope & disclaimer:** Symbolic reflection and journaling tool, not prediction or fortune-telling. Focuses on personal Birth Arcana numbers, the 64-point outer Destiny Matrix age ring (ages 0–80), two-person bond/overlap comparison, and annual calendar cards rather than full inner Destiny Matrix birth charts (karma/talent/money lines).

## Complete Tool & Guide Map

1. **Arcana Calculator (`https://arcanayears.com/`)**: Main hub—enter a birthday once and switch across Age Ring, Lovers Years (Arcana 6), Year Card (2027+), and Birth Arcana Profile without retyping.
2. **Arcana 6 Year Calculator (`https://arcanayears.com/arcana-6-year-calculator`)**: Lists every past and upcoming Arcana 6 (The Lovers) 15-month window from birth to age 80 and verifies any meeting date against your wheel.
3. **Arcana & Destiny Matrix Compatibility (`https://arcanayears.com/arcana-compatibility`)**: Direct two-birthday comparison AND privacy-safe blind friend invite matcher—computes Shared Bond Card (`reduce(cardA + cardB)`), Shared 2027 Energy, and exact overlapping Arcana 6 Lovers windows.
4. **What Is My Arcana? / Birth Arcana Calculator (`https://arcanayears.com/what-is-my-arcana`)**: Computes all four personal Arcana numbers simultaneously—Birth Day Arcana, Full Birthday Sum (Tarot Birth Card), Current Age-Ring Card, and 2027 Year Card.
5. **Destiny Matrix Calculator (`https://arcanayears.com/destiny-matrix-calculator`)**: Interactive 64-node SVG outer age ring (birth to age 80) with click and keyboard stepping, exact 15-month spans, and step-by-step midpoint arithmetic.
6. **Yearly Arcana Calculator (`https://arcanayears.com/yearly-arcana-calculator`)**: Calculates the Major Arcana card for 2027 or any calendar year from 1000 to 9999 with exact arithmetic and 2027 Lovers birthday lookup table.
7. **22 Major Arcana Meanings (`https://arcanayears.com/major-arcana-meanings`)**: Complete 1–22 directory with anchor links (`#arcana-1` through `#arcana-22`) covering archetypes, year/age themes, and reflection prompts.
8. **Individual Arcana Deep Guides**:
   - **Arcana 6 Meaning — The Lovers (`https://arcanayears.com/arcana-6-meaning`)**
   - **Arcana 10 Meaning — Wheel of Fortune (`https://arcanayears.com/arcana-10-meaning`)**
   - **Arcana 3 Meaning — The Empress (`https://arcanayears.com/arcana-3-meaning`)**
   - **Arcana 22 Meaning — The Fool (`https://arcanayears.com/arcana-22-meaning`)**

## Exact Deterministic Formulas

### 1. Arcana Reduction Rule (1–22)
- Numbers `1` through `22` remain unchanged (`22` = The Fool; `15` stays `15` The Devil; `12` stays `12` The Hanged Man; `21` stays `21` The World).
- Numbers strictly greater than `22` reduce recursively by summing decimal digits until `<= 22` (e.g., `27 -> 9`, `29 -> 11`, `33 -> 6`, `35 -> 8`).

### 2. Personal Birth Arcana Numbers
- **Birth Day Arcana:** `reduce(birth_day)`
- **Full Birthday Sum (Tarot Birth Card):** `reduce(sum_digits(birth_month) + sum_digits(birth_day) + sum_digits(birth_year))`

### 3. 64-Point Destiny Matrix Outer Age Ring (Ages 0–80)
- `ring[0]` (Age 0) = `reduce(birth_day)`; `ring[16]` (Age 20) = `birth_month`; `ring[32]` (Age 40) = `reduce(sum_digits(birth_year))`; `ring[48]` (Age 60) = `reduce(ring[0] + ring[16] + ring[32])`.
- Four midpoint rounds (`gap = 8, 4, 2, 1`): `ring[i] = reduce(ring[i - gap] + ring[(i + gap) % 64])`.
- Period boundaries: 15 exact calendar months per step starting at `birth + i * 15 months` (clamping days 29–31 to the last calendar day of shorter months).

### 4. Calendar Year Arcana Card & Compatibility Bond
- **Calendar Year Card:** `reduce(reduce(birth_day) + birth_month + sum_digits(target_year))`
- **Shared Bond Card:** `reduce(cardA + cardB)` (and **Shared 2027 Energy:** `reduce(yr2027A + yr2027B)`)

## 22 Major Arcana Reference (1–22)

1 The Magician · 2 The High Priestess · 3 The Empress · 4 The Emperor · 5 The Hierophant · 6 The Lovers · 7 The Chariot · 8 Justice · 9 The Hermit · 10 Wheel of Fortune · 11 Strength · 12 The Hanged Man · 13 Death · 14 Temperance · 15 The Devil · 16 The Tower · 17 The Star · 18 The Moon · 19 The Sun · 20 Judgement · 21 The World · 22 The Fool

