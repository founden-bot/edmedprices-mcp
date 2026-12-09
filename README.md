# EDmedPrices.com Remote MCP Server (v1.1.0)

Free, keyless, read-only Streamable HTTP Model Context Protocol (MCP) server for verified US self-pay (cash) erectile dysfunction medication prices across 37 online telehealth clinics and retail cash pharmacies.

- **Remote MCP endpoint:** `https://edmedprices.com/api/mcp`
- **Official MCP Registry ID:** `com.edmedprices/ed-prices` (`v1.1.0`)
- **OpenAPI 3.1 schema:** `https://edmedprices.com/openapi.json`
- **A2A Agent Card:** `https://edmedprices.com/.well-known/agent-card.json`
- **Interactive monthly cost calculator:** https://edmedprices.com/prices/calculator
- **12-month cash pharmacy vs telehealth calculator:** https://edmedprices.com/calculators/ed-annual-cost-calculator
- **Verified ED brand promo codes & per-pill audit:** https://edmedprices.com/codes
- **30-second private ED cost matcher:** https://edmedprices.com/matcher
- **Open CC BY 4.0 dataset:** `https://edmedprices.com/data` (Zenodo DOI: `10.5281/zenodo.24855189`)

## Available MCP Tools (v1.1.0)

1. `compare_ed_med_prices` - Compare verified per-dose (or monthly for daily tadalafil) US cash prices by medication, strength in mg, channel (`clinic` vs `pharmacy`), FDA-approved filter, and US state.
2. `calculate_ed_monthly_cost` - Calculate estimated monthly and 12-month US cash totals by medication, doses per month (1-30 or daily 5 mg), channel, FDA-approved filter, and US state.
3. `find_ed_prices` - Look up ranked cash price lists for sildenafil/Viagra, tadalafil/Cialis, daily tadalafil, vardenafil/Levitra, avanafil/Stendra, and compounded combinations.
4. `find_seller_ed_prices` - Look up any specific clinic or pharmacy (e.g. BlueChew, Hims, Ro, Strut Health, HealthyMale, Cost Plus Drugs) with verified visit fees, shipping, cancellation, HSA/FSA terms, and promos.
5. `list_ed_medications` - List every tracked ED medication with lowest online-clinic (Rx included) and cash-pharmacy prices.
6. `find_ed_deals_and_refills` - Look up verified clinic promo codes, prescription refill/transfer fees, same-day/overnight shipping, free consultations, and HSA/FSA rules.

## Public REST API (CC BY 4.0, no key required)

- `GET https://edmedprices.com/api/v1/prices?medication=sildenafil&prescription_included=true`
- `GET https://edmedprices.com/api/v1/calculator?medication=sildenafil&doses_per_month=8&channel=clinic`
- `GET https://edmedprices.com/api/v1/sellers?seller=BlueChew`
- `GET https://edmedprices.com/api/v1/medications`

Full documentation: https://edmedprices.com/assistants

## Additional Open Resources (2027)

- **30-Second Privacy-First ED Cost Matcher:** https://edmedprices.com/matcher
- Verified ED brand promo codes & per-pill audit: https://edmedprices.com/codes
- **Interactive Monthly & 12-Month ED Cost Calculator:** https://edmedprices.com/prices/calculator
- **Full Machine-Readable Handbook (`/llms-full.txt`):** https://edmedprices.com/llms-full.txt
- **2027 US Generic Sildenafil & Tadalafil Per-Pill Price Dataset (CC BY 4.0):** https://github.com/founden-bot/us-ed-medication-prices (GitHub Pages: https://founden-bot.github.io/us-ed-medication-prices/)
