# EDmedPrices.com Remote MCP Server (v1.17.0)

[![EDmedPrices.com MCP connector](https://glama.ai/mcp/connectors/com.edmedprices/ed-prices/badges/score.svg)](https://glama.ai/mcp/connectors/com.edmedprices/ed-prices)

Free, keyless remote **Streamable HTTP MCP server** exposing **19 read-only tools and 11 January 2027 MCP resources (`resources/list` & `resources/read`)** for comparing **902 verified US self-pay (cash) prices** for erectile dysfunction prescriptions across **186 US online telehealth clinics, retail cash pharmacies and makers** (sildenafil/Viagra, tadalafil/Cialis, daily tadalafil 2.5 mg & 5 mg, vardenafil, avanafil/Stendra, and compounded chews/combinations). Every price carries its source page, check date (latest **2026-12-27**), and FDA approval status.

- **Remote MCP Endpoint:** `https://edmedprices.com/api/mcp`
- **Official MCP Registry ID:** `com.edmedprices/ed-prices` (`v1.17.0`)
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

## January 2027 Verified US ED Cash-Price Snapshot (Audited Dec 24, 2026)

| Question / Category | Cash Pharmacy (Own Rx) | Online Clinic (Rx Included) | Live Comparison Page |
|---|---|---|---|
| **Generic Sildenafil (Viagra)** | From **$0.23/dose** (Pill Pals) | From **$1 per 20 mg tablet** (RedBox Rx) or **$1.50/dose** (RocketRX; clinic median **$3.95/dose**) | [edmedprices.com/prices/sildenafil](https://edmedprices.com/prices/sildenafil?utm_source=github&utm_medium=mcp-readme&utm_campaign=jan2027) |
| **Generic Tadalafil (Cialis)** | From **$0.23/dose** (Pill Pals) | From **$1.63/dose** (Surna Health; clinic median **$3.75/dose**) | [edmedprices.com/prices/tadalafil](https://edmedprices.com/prices/tadalafil?utm_source=github&utm_medium=mcp-readme&utm_campaign=jan2027) |
| **Daily Tadalafil (2.5 / 5 mg)** | From **$11.08/mo** (Cost Plus Drugs, shipping included) | From **$22.67/mo** (Affinity Direct; clinic median **$47.00/mo**) | [edmedprices.com/prices/daily-tadalafil](https://edmedprices.com/prices/daily-tadalafil?utm_source=github&utm_medium=mcp-readme&utm_campaign=jan2027) |
| **Free Online Consultations** | N/A (requires own Rx) | **$0 separate visit fee** at most bundled clinics; $15-$39 standalone e-Rx | [edmedprices.com/prices/free-consultation](https://edmedprices.com/prices/free-consultation?utm_source=github&utm_medium=mcp-readme&utm_campaign=jan2027) |
| **No-Subscription Buying** | Single fills from $0.23/dose | One-time clinic packs (HealthyMale, MangoRx, Defy Medical, HealthRX) | [edmedprices.com/prices/no-subscription](https://edmedprices.com/prices/no-subscription?utm_source=github&utm_medium=mcp-readme&utm_campaign=jan2027) |
| **HSA & FSA Eligible Sellers** | Cost Plus Drugs, Amazon, Costco | **29 verified US sellers** accept HSA/FSA cards or itemized receipts | [edmedprices.com/prices/hsa-fsa](https://edmedprices.com/prices/hsa-fsa?utm_source=github&utm_medium=mcp-readme&utm_campaign=jan2027) |
| **Popular Clinics Compared** | BlueChew vs. Hims vs. Ro vs. RedBox Rx | Side-by-side generic vs. compounded, visit fees & public records | [edmedprices.com/best/online-ed-clinics](https://edmedprices.com/best/online-ed-clinics?utm_source=github&utm_medium=mcp-readme&utm_campaign=jan2027) |

---

## Live Self-Updating Charts (CC BY 4.0)

![US ED Medication Cash Price Index](https://edmedprices.com/embed/price-index.svg)

![US Online ED Clinics Accepting HSA and FSA](https://edmedprices.com/embed/hsa-fsa.svg)

---

## Available MCP Tools (18 Read-Only Tools)

1. `compare_ed_med_prices`: Compare sildenafil, tadalafil, daily tadalafil, vardenafil, avanafil, Viagra, Cialis, and compounded combinations by dose, strength, channel, FDA status, and US state.
2. `find_seller_ed_prices`: Look up any clinic or pharmacy pricing, visit fees, HSA/FSA policy, cancellation rules, and state availability.
3. `find_ed_deals_and_refills`: Verified clinic promo codes, refill transfers, no-video clinics, state rules, and price alerts.
4. `find_ed_treatments_when_pills_fail`: For a man whose ED pills do not work, or whose erections changed after prostate surgery, radiation or with diabetes: what pills, a vacuum pump, injections and an implant did for men like him in published studies, US cash prices, when to see his own doctor first, and who gives injections or implants in his state.
5. `calculate_ed_monthly_cost` / `compare_ed_90day_refill_cost` / `calculate_ed_dose_cost`: Monthly, 90-day, and 12-month cash totals across clinics vs. cash pharmacies.
6. `list_ed_medications` / `find_ed_prices` / `run_ed_clinic_quiz` + 8 specialized cost and state-eligibility calculators.

## License & Disclosure

Dataset and API responses are published under **CC BY 4.0** by O-mega Enterprise, Inc. Informational cash-price reference only, not medical advice. Compounded chewables and multi-ingredient melts are not FDA-approved. Some links on EDmedPrices.com are from partners and may earn a commission.
