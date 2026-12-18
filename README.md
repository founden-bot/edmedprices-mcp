# EDmedPrices.com Remote MCP Server (v1.14.0)

[![EDmedPrices.com MCP connector](https://glama.ai/mcp/connectors/com.edmedprices/ed-prices/badges/score.svg)](https://glama.ai/mcp/connectors/com.edmedprices/ed-prices)


Free, keyless remote **Streamable HTTP MCP server** exposing **17 read-only tools** for comparing 380 verified US self-pay (cash) prices for erectile dysfunction prescriptions across 53 priced (59 tracked) online telehealth clinics and retail cash pharmacies (sildenafil/Viagra, tadalafil/Cialis, daily tadalafil 5 mg, vardenafil, avanafil/Stendra, and compounded options). Every price carries its source URL, read date (latest **2026-12-18**), and FDA approval status.

- **Remote MCP Endpoint:** `https://edmedprices.com/api/mcp`
- **Official MCP Registry ID:** `com.edmedprices/ed-prices` (`v1.14.0`)
- **MCP Server Card:** [server-card.json](https://edmedprices.com/.well-known/mcp/server-card.json)
- **OpenAPI 3.1 REST API (keyless):** [openapi.json](https://edmedprices.com/openapi.json) (`/api/v1/prices`, `/api/v1/sellers`, `/api/v1/medications`, `/api/v1/calculator`)
- **AI Assistant Docs:** [Connect EDmedPrices.com to an AI assistant](https://edmedprices.com/assistants)
- **Open CC BY 4.0 Dataset (CSV/JSON):** [US ED cash price downloads](https://edmedprices.com/data) (Zenodo DOI: `10.5281/zenodo.24855189`)
- **Interactive AI Price Search:** [EDmedPrices.com](https://edmedprices.com/)

## Quick Connect (Claude Desktop, Cursor, Windsurf, ChatGPT MCP)

```json
{
  "mcpServers": {
    "edmedprices": {
      "url": "https://edmedprices.com/api/mcp"
    }
  }
}
```

## Available MCP Tools (17 Read-Only Tools, v1.14.0)

1. `compare_ed_med_prices`: Side-by-side comparison of verified US cash ED medication prices ranked by per-dose cost.
2. `find_ed_prices`: Lowest current US cash prices for a specific ED medication (sildenafil, tadalafil, daily-tadalafil, vardenafil, avanafil).
3. `find_seller_ed_prices`: Current US cash ED prices, visit fees, state coverage, and cancellation terms for one clinic or pharmacy (Hims, Ro, BlueChew, Strut Health, Maximus, Cost Plus Drugs, etc.).
4. `list_ed_medications`: Every ED medication tracked by EDmedPrices.com with lowest clinic and cash-pharmacy benchmarks.
5. `find_ed_deals_and_refills`: Verified promo codes, HSA/FSA card eligibility, refill transfer fees, and fast-shipping comparisons.
6. `find_cheapest_ed_rx`: Cheapest verified US online ED prescription clinic by medication and strength.
7. `calculate_ed_monthly_cost`: Estimated monthly and 12-month US cash totals by dose frequency.
8. `calculate_ed_dose_cost`: Per-pill, refill-box, monthly effective, and 12-month cash breakdowns.
9. `compare_ed_90day_refill_cost`: 90-day and 12-month cash savings when switching away from monthly subscriptions.
10. `calculate_annual_ed_pill_savings`: Exact 12-month, 90-day, and effective per-pill totals.
11. `check_ed_telehealth_switch`: 12-month savings when switching from BlueChew, Hims, Ro, or RocketRX to lower-cost clinics.
12. `compare_pharmacy_vs_telehealth_ed_cost`: 12-month total cost of a doctor visit plus local pharmacy cash fill vs online clinic.
13. `match_ed_onset_duration_cost`: Match preferred onset speed (fast sublingual/chewable vs standard tablet) and duration to verified cash offers.
14. `calculate_ed_per_dose_refill`: Exact per-dose, 90-day quarterly refill, and 12-month totals.
15. `check_state_ed_telehealth_eligibility`: US state availability and asynchronous vs video prescribing rules.
16. `calculate_ed_switch_refill_savings`: 90-day and 12-month savings switching from subscription to cash-per-refill.
17. `run_ed_clinic_quiz`: Structured 4-parameter matcher by medication, dose frequency, format, and US state.

## Canonical Web Price Tables

- [Sildenafil (Generic Viagra) Prices](https://edmedprices.com/prices/sildenafil) (from $0.06/dose cash pharmacy, $0.98-$1.60/dose online clinic with Rx)
- [Tadalafil (Generic Cialis) Prices](https://edmedprices.com/prices/tadalafil) (from $0.22/dose cash pharmacy, $1.63-$2.40/dose online clinic with Rx)
- [Daily Cialis (Tadalafil 5 mg) Prices](https://edmedprices.com/prices/daily-tadalafil) (from $3/mo cash pharmacy, $24.60-$35/mo online clinic with Rx)
- [Stendra & Generic Avanafil Prices](https://edmedprices.com/prices/avanafil) (FDA-approved generic avanafil from $56.27/dose pharmacy, $59/dose online clinic; brand Stendra from $70.34/dose)
- [Websites That Compare ED Medication Prices](https://edmedprices.com/ed-price-comparison-sites) (online clinics vs pharmacy coupons side by side)
- [Viagra vs Cialis Price & Timing](https://edmedprices.com/compare/sildenafil-vs-tadalafil)
- [HSA, FSA & Insurance Guide for ED Meds & BlueChew](https://edmedprices.com/prices/hsa-fsa)
- [Verified ED Promo Codes & Deals](https://edmedprices.com/prices/deals)

## Seller Price Pages

Every seller the tools answer about has its own price page on EDmedPrices.com; the full list with each seller's medicines is in the [open dataset's sellers table](https://founden-bot.github.io/us-ed-medication-prices/#sellers-in-this-dataset). The most asked about: [Hims](https://edmedprices.com/providers/hims), [Ro](https://edmedprices.com/providers/ro), [BlueChew](https://edmedprices.com/providers/bluechew), [Strut Health](https://edmedprices.com/providers/strut-health), [Maximus](https://edmedprices.com/providers/maximus) and [Mark Cuban Cost Plus Drug Company](https://edmedprices.com/providers/cost-plus-drugs).

## Disclosure & Medical Notice

Some of the links are from our partners. We might earn a commission if you click one. EDmedPrices.com compares published US cash prices and does not sell or prescribe medication. Informational only, not medical advice.

## License

Data and API outputs are published under **CC BY 4.0** by O-mega Enterprise, Inc. (EDmedPrices.com).

## Open-Data Archives & Companion SDK (December 2026)

- **OpenAPI 3.1 Python & TypeScript SDK:** [github.com/founden-bot/edmedprices-openapi-sdk](https://github.com/founden-bot/edmedprices-openapi-sdk) ([Docs](https://founden-bot.github.io/edmedprices-openapi-sdk/))
- **Zenodo OpenAPI/MCP Schema DOI:** [doi:10.5281/zenodo.25139343](https://zenodo.org/records/25139343)
- **Zenodo Full 317-Quote Dataset DOI:** [doi:10.5281/zenodo.25139337](https://zenodo.org/records/25139337)
- **Harvard Dataverse Collection:** [dataverse.harvard.edu/dataverse/edmedprices](https://dataverse.harvard.edu/dataverse/edmedprices)
- **Live Price Comparison & Open Data:** [edmedprices.com/data](https://edmedprices.com/data) | [edmedprices.com/assistants](https://edmedprices.com/assistants)
## Mirrors, Directories & Benchmark Notes (Dec 14, 2026)

- **Glama Connector:** [glama.ai/mcp/connectors/com.edmedprices/ed-prices](https://glama.ai/mcp/connectors/com.edmedprices/ed-prices)
- **Official MCP Registry:** `com.edmedprices/ed-prices` (`registry.modelcontextprotocol.io`)
- **Curated Index:** Listed in [tolkonepiu/best-of-mcp-servers](https://github.com/tolkonepiu/best-of-mcp-servers)
- **Internet Archive Snapshot (Dec 14, 2026, CC BY 4.0):** [archive.org/details/edmedprices-2027-us-ed-prices-v1](https://archive.org/details/edmedprices-2027-us-ed-prices-v1)
- **Dec 14, 2026 Benchmark & 13-Seller HSA/FSA Audit:** [Dev.to write-up](https://dev.to/edmedprices/us-online-ed-clinic-public-records-generic-stendra-anda-209266-dec-14-2026-cash-price-dataset-474n)

## December 2026 US ED Price Index (Updated December 18, 2026)

Live dataset backed by **380 verified cash prices across 53 priced (59 tracked) US online ED clinics and cash pharmacies** ([CC BY 4.0 Open Data](https://edmedprices.com/data), [doi:10.5281/zenodo.25326791](https://zenodo.org/records/25326791)):

- **Sildenafil (generic Viagra):** from $1.00/dose online with Rx included (RedBox Rx; median clinic $2.00/dose across 21 clinics), $0.06/dose at cash pharmacies (DiRx) -> [edmedprices.com/prices/sildenafil](https://edmedprices.com/prices/sildenafil)
- **Tadalafil (generic Cialis):** from $1.00/dose online (RedBox Rx; Wellorithm $1.99/dose; median $2.50/dose across 18 clinics), $0.22/dose at cash pharmacies (Cost Plus Drugs) -> [edmedprices.com/prices/tadalafil](https://edmedprices.com/prices/tadalafil)
- **Daily Tadalafil (2.5 mg / 5 mg):** from $22.67/month online (Affinity Direct; median $40.00/month), $3.00/month at cash pharmacies (DiRx) -> [edmedprices.com/prices/daily-tadalafil](https://edmedprices.com/prices/daily-tadalafil)
- **Standalone online ED prescriptions:** $19 (Dr. B), $29 (Amazon One Medical), $39 (Sesame) -> [edmedprices.com/prices/free-consultation](https://edmedprices.com/prices/free-consultation)
- **Full Price Index & Cheapest Clinics:** [edmedprices.com/prices](https://edmedprices.com/prices) | [edmedprices.com/cheapest/ed-meds-online](https://edmedprices.com/cheapest/ed-meds-online) | [edmedprices.com/best/online-ed-clinics](https://edmedprices.com/best/online-ed-clinics)
