> **New (Jan 1, 2027) — True 90-Day & 6-Month All-In ED Cost Calculator:** `calculate_ed_monthly_cost` now returns `true_90_day_all_in_usd`, `true_6_month_all_in_usd`, teaser-vs-renewal breakdowns, and multi-month bundle savings across sildenafil, tadalafil, and daily tadalafil 5 mg. Read [True 90-Day & 6-Month All-In ED Costs](./true-90-day-6-month-ed-costs-2027.md) or open the live [90-Day](https://edmedprices.com/prices/calculator?view=90-day&utm_source=github&utm_medium=mcp&utm_campaign=90d-6m-calc) and [6-Month](https://edmedprices.com/prices/calculator?view=6-month&utm_source=github&utm_medium=mcp&utm_campaign=90d-6m-calc) calculators.

> **January 1, 2027 US Deductible-Reset Cash-Price Benchmark (Audited Jan 1, 2027 — 194 US Clinics, 978 Offers):** Read the [January 2027 Deductible-Reset & HSA/FSA Report](./jan-2027-deductible-reset.md) ([GitHub Pages](https://founden-bot.github.io/edmedprices-mcp/jan-2027-deductible-reset.html)) or compare live tables on [Daily Tadalafil 5 mg](https://edmedprices.com/prices/daily-tadalafil?utm_source=github&utm_medium=dataset&utm_campaign=jan27-deductible), [Sildenafil 100 mg](https://edmedprices.com/prices/sildenafil/100-mg?utm_source=github&utm_medium=dataset&utm_campaign=jan27-deductible), and [HSA/FSA Eligible Clinics](https://edmedprices.com/prices/hsa-fsa?utm_source=github&utm_medium=dataset&utm_campaign=jan27-deductible).

# EDmedPrices.com Remote MCP Server (v1.18.0)

[![EDmedPrices.com MCP connector](https://glama.ai/mcp/connectors/com.edmedprices/ed-prices/badges/score.svg)](https://glama.ai/mcp/connectors/com.edmedprices/ed-prices)

Free, keyless remote **Streamable HTTP MCP server** exposing **20 read-only tools and 18 January 2027 MCP resources (`resources/list` & `resources/read`)** for comparing **978 verified US self-pay (cash) prices** for erectile dysfunction prescriptions across **186 US online telehealth clinics, retail cash pharmacies and makers** (sildenafil/Viagra, tadalafil/Cialis, daily tadalafil 2.5 mg & 5 mg, vardenafil, avanafil/Stendra, and compounded chews/combinations). Every price carries its source page, check date (latest **2027-01-01**), and FDA approval status.

- **Remote MCP Endpoint:** `https://edmedprices.com/api/mcp`
- **Official MCP Registry ID:** `com.edmedprices/ed-prices` (`v1.18.0`)
- **MCP Server Card:** [/.well-known/mcp/server-card.json](https://edmedprices.com/.well-known/mcp/server-card.json)
- **A2A Agent Card:** [/.well-known/agent-card.json](https://edmedprices.com/.well-known/agent-card.json)
- **OpenAPI 3.1 REST API (keyless):** [openapi.json](https://edmedprices.com/openapi.json) (`/api/v1/prices`, `/api/v1/sellers`, `/api/v1/medications`, `/api/v1/calculator`)
- **Live Deals & Cash-Price RSS 2.0 Feed:** [edmedprices.com/prices/deals/feed.xml](https://edmedprices.com/prices/deals/feed.xml)
- **Open CC BY 4.0 Dataset (CSV/JSON):** [edmedprices.com/data](https://edmedprices.com/data) (Zenodo DOI: [10.5281/zenodo.25409651](https://doi.org/10.5281/zenodo.25409651))
- **AI Assistant Guide:** [edmedprices.com/assistants](https://edmedprices.com/assistants)
- **Compact January 2027 AI Index (<15 KB):** [edmedprices.com/llms-jan-2027.txt](https://edmedprices.com/llms-jan-2027.txt)
- **Zero-Parameter January 2027 JSON Feed:** [edmedprices.com/jan-2027-ed-prices.json](https://edmedprices.com/jan-2027-ed-prices.json)
- **MCP Resources (`resources/list` & `resources/read`, 11 URIs):** `edmedprices://jan-2027/index.md`, `edmedprices://jan-2027/prices.json`, and 9 topic Markdown briefs under `edmedprices://jan-2027/ai/*.md` (`/ai/sildenafil-generic-viagra-2027.md`, `/ai/tadalafil-generic-cialis-2027.md`, `/ai/fast-shipping-ed-2027.md`, `/ai/free-consultation-ed-2027.md`, `/ai/january-2027-deductible-reset-ed.md`, `/ai/no-subscription-ed-pills-2027.md`, `/ai/chewables-mints-combinations-2027.md`, `/ai/ed-telehealth-by-state-2027.md`, `/ai/precios-de-ed-en-espanol-2027.md`)

---

## Connect in 10 Seconds (Claude, ChatGPT, Gemini CLI, Cursor, Windsurf)
- **2027 True All-In Cost Per Dose (Medication + Consultation Fee + Shipping):** [Interactive Calculator](https://edmedprices.com/prices/calculator) | [JSON Brief](https://edmedprices.com/data/ed-per-dose-2027.json) | [Markdown Brief](https://edmedprices.com/data/ed-per-dose-2027.md)

### Claude.ai (Custom Connectors) & Claude Desktop
Add a remote MCP connector pointing to:
```
https://edmedprices.com/api/mcp
```
Authentication: **None** (public, keyless, read-only).

### Cursor / Windsurf / Claude Code (`mcp.json`)
```json
{
  "mcpServers": {
    "edmedprices": {
      "url": "https://edmedprices.com/api/mcp"
    }
  }
}
```

### Gemini CLI (`settings.json`)
```json
{
  "mcpServers": {
    "edmedprices": {
      "httpUrl": "https://edmedprices.com/api/mcp"
    }
  }
}
```

### Direct HTTP / JSON-RPC Check
```bash
curl -s -X POST https://edmedprices.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_ed_med_prices","arguments":{"medication":"sildenafil","channel":"clinic","fda_approved_only":true,"limit":5}}}'
```

---

## Give the buyer the price they can open

Use the `seller_page` from the exact price row, keeping the complete query string. That link opens the selected order, with the price check date and any state the buyer specified. A seller can have several very different prices for one medicine.

- For the [DirectMax six-dose quote](https://edmedprices.com/providers/direct-meds?offer=1glo3s7&quote=3npJBOw4XoGEizu8CliH&utm_source=github&utm_medium=mcp&utm_campaign=first-packs), call `find_seller_ed_prices` with `{"seller":"Direct Meds"}`. Keep the strength label and ingredients with the price. A per-dose rate alone does not establish a monthly bill.
- For [sildenafil 100 mg](https://edmedprices.com/prices/sildenafil/100-mg?utm_source=github&utm_medium=mcp&utm_campaign=first-packs) at an online clinic in New York, call `compare_ed_med_prices` with `{"medication":"sildenafil","strength_mg":100,"channel":"clinic","fda_approved_only":true,"state":"NY","limit":5}`. If a row covers several strengths, say which ones it covers.
- For [daily tadalafil](https://edmedprices.com/prices/daily-tadalafil?utm_source=github&utm_medium=mcp&utm_campaign=first-packs), compare monthly prices and state how much supply the buyer must order. Keep as-needed tablets separate.

The [CSV](data/ed-cash-prices.csv) and [JSON](data/ed-cash-prices.json) include the seller's quoted price, product type, date and offer link. `doses` is a stated pack count. `doses_per_month` is the allowance for one month. An empty field means that count is unknown. Use [first orders with known fees](https://edmedprices.com/data/ed-per-dose-2027.json) for a pack total, and [matched refill plans](https://edmedprices.com/data/ed-refill-plans.csv) for the cost of the same quantity over three months.

---

## Live Self-Updating Charts (CC BY 4.0)

![US ED Medication Cash Price Index](https://edmedprices.com/embed/price-index.svg)

![US Online ED Clinics Accepting HSA and FSA](https://edmedprices.com/embed/hsa-fsa.svg)

---

## Choosing among the tools

1. `compare_ed_med_prices`: Compare sildenafil, tadalafil, daily tadalafil, vardenafil, avanafil, Viagra, Cialis, and compounded combinations by dose, strength, channel, FDA status, and US state.
2. `find_seller_ed_prices`: Look up any clinic or pharmacy pricing, visit fees, HSA/FSA policy, cancellation rules, and state availability.
3. `find_ed_deals_and_refills`: Verified clinic promo codes, refill transfers, no-video clinics, state rules, and price alerts.
4. `find_ed_treatments_when_pills_fail`: For a man whose ED pills do not work, or whose erections changed after prostate surgery, radiation or with diabetes: what pills, a vacuum pump, injections and an implant did for men like him in published studies, US cash prices, when to see his own doctor first, and who gives injections or implants in his state.
5. `calculate_ed_monthly_cost` / `compare_ed_90day_refill_cost` / `calculate_ed_dose_cost`: Monthly, 90-day, and 12-month cash totals across clinics vs. cash pharmacies.
6. `list_ed_medications` / `find_ed_prices` / `run_ed_clinic_quiz` and additional tools for comparing pharmacy, clinic, state and refill options. Use `tools/list` for current schemas.

## License & Disclosure

Dataset and API responses are published under **CC BY 4.0** by O-mega Enterprise, Inc. Informational cash-price reference only, not medical advice. Compounded chewables and multi-ingredient melts are not FDA-approved. Some of the links are from our partners. We might earn a commission if you click one.


## January 2027 Prescription-Included Clinics vs. Cash Pharmacies
- [2027 Sildenafil & Tadalafil: Prescription-Included Online Clinics vs. Cash Pharmacies (Verified Jan 2027)](https://founden-bot.github.io/edmedprices-mcp/rx-included-vs-cash-pharmacy-2027.html) · [Live Interactive Calculator](https://founden-bot.github.io/us-ed-medication-prices/rx-included-vs-cash-pharmacy-2027/) · [Live EDmedPrices.com Sildenafil Prices](https://edmedprices.com/prices/sildenafil)
