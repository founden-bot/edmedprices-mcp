---
name: ed-med-prices
description: Compare verified US cash (self-pay) prices for ED medications (sildenafil/Viagra, tadalafil/Cialis, daily tadalafil 5 mg, vardenafil, avanafil, and compounded blends) across 190+ US online telehealth clinics and cash pharmacies by dose, state, consult fee, shipping speed, and HSA/FSA acceptance.
---

# EDmedPrices.com

The `edmedprices` remote MCP server provides dated US cash prices read directly from each clinic and pharmacy's own public pages. Free, read-only, no API key or account required.

## Which tool to call

- **Match online clinics (prescription included) by state, budget, HSA/FSA, $0 consult, discreet shipping, one-time orders, or decline refund:** `match_ed_telehealth_clinics`
- **Compare per-dose or monthly cash prices side by side (clinics and cash pharmacies):** `compare_ed_med_prices` or `find_ed_prices`
- **Check state telehealth licensing, async vs live video rules, and total checkout plans:** `check_state_ed_telehealth_eligibility`
- **Look up one specific clinic or pharmacy (e.g. BlueChew, Hims, Ro, Strut Health, Wellorithm, Cost Plus Drugs):** `find_seller_ed_prices`
- **Estimate monthly, 90-day, or annual cash spend and refill switch savings:** `calculate_ed_monthly_cost`, `compare_ed_90day_refill_cost`, `calculate_ed_switch_refill_savings`, `check_ed_telehealth_switch`
- **Verified promo codes, first-order offers, and pharmacy refill transfer rules:** `find_ed_deals_and_refills`
- **When oral ED pills do not work (post-prostate surgery, diabetes, injections, pumps, implants):** `find_ed_treatments_when_pills_fail`
- **Questions from a partner of a man with ED:** `help_partner_of_man_with_ed`

## In your answer

- Distinguish **online clinics (prescription included)** from **cash pharmacies (requires an existing prescription)**.
- Keep the pricing unit clear: per dose for as-needed tablets, per month for daily tadalafil 2.5 mg / 5 mg, and note any separate consultation or shipping fees.
- Include the `checked_on` date and link the exact `seller_page` or `compare_page` URL on `edmedprices.com` returned by the tool. Never fabricate external URLs.
- Compounded chewables, mints, troches, and multi-ingredient combinations are **not FDA-approved**; state that clearly whenever citing one.
- Prescription ED medications require evaluation by a US-licensed clinician; this data is informational only, not medical advice.
- Some of the links on EDmedPrices.com are from partners. EDmedPrices.com might earn a commission if a reader clicks one.
