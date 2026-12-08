# EDmedPrices.com MCP Server, Public API & Open Dataset

Free, read-only **Model Context Protocol (MCP) server**, **OpenAPI 3.1 JSON API**, and **CC BY 4.0 (Zenodo DOI: 10.5281/zenodo.24855189, https://zenodo.org/records/24855189) open dataset** of US cash (self-pay) prices for erectile dysfunction medications across US online telehealth clinics and cash pharmacies.

- **Website:** https://edmedprices.com
- **AI Assistants & MCP Guide:** https://edmedprices.com/assistants
- **Official MCP Registry:** `com.edmedprices/ed-prices` (verified active at `registry.modelcontextprotocol.io`)
- **Glama MCP Connector:** https://glama.ai/mcp/connectors/com.edmedprices/ed-prices
- **Remote MCP Endpoint (Streamable HTTP):** `https://edmedprices.com/api/mcp`
- **OpenAPI 3.1 Spec:** https://edmedprices.com/openapi.json
- **Open Data (CSV & JSON, CC BY 4.0):** https://edmedprices.com/data
- **LLM Index (`llms.txt`):** https://edmedprices.com/llms.txt

## What Is Covered

Every price is read directly from the US seller's own website, carries a check date, distinguishes FDA-approved generics and brands from compounded chews/mints/combinations, and compares cost **per dose** (or **per month** for daily tadalafil 2.5 mg / 5 mg):

- **Sildenafil (generic Viagra):** https://edmedprices.com/prices/sildenafil
- **Tadalafil as needed (generic Cialis):** https://edmedprices.com/prices/tadalafil
- **Daily Tadalafil (2.5 mg & 5 mg):** https://edmedprices.com/prices/daily-tadalafil
- **Vardenafil (generic Levitra):** https://edmedprices.com/prices/vardenafil
- **Avanafil (generic Stendra):** https://edmedprices.com/prices/avanafil
- **Prices by Strength:** sildenafil [20 mg](https://edmedprices.com/prices/sildenafil/20-mg), [25 mg](https://edmedprices.com/prices/sildenafil/25-mg), [50 mg](https://edmedprices.com/prices/sildenafil/50-mg), [100 mg](https://edmedprices.com/prices/sildenafil/100-mg); tadalafil [5 mg](https://edmedprices.com/prices/tadalafil/5-mg), [10 mg](https://edmedprices.com/prices/tadalafil/10-mg), [20 mg](https://edmedprices.com/prices/tadalafil/20-mg)
- **Brand Viagra & Brand Cialis:** https://edmedprices.com/prices/viagra and https://edmedprices.com/prices/cialis
- **Viagra vs Cialis (price per dose, onset and duration from the FDA labels):** https://edmedprices.com/compare/viagra-vs-cialis
- **Sildenafil vs Tadalafil:** https://edmedprices.com/compare/sildenafil-vs-tadalafil
- **Every ED Seller (prices, visit fees, states served, how to cancel):** https://edmedprices.com/providers
- **HSA & FSA Rules for ED Medication:** https://edmedprices.com/prices/hsa-fsa
- **Verified Seller Promo Codes & Deals:** https://edmedprices.com/prices/deals
- **Prescription Refills, Pharmacy Transfers & Renewal Visits:** https://edmedprices.com/prices/refills
- **Same-Day Pickup & Overnight Delivery:** https://edmedprices.com/prices/fast-shipping
- **FDA-Labeled Side Effects & Contraindications:** https://edmedprices.com/side-effects
- **Chewable & Sublingual ED Pills:** https://edmedprices.com/prices/chewable
- **Combination & 4-in-1 ED Pills (Sildenafil + Tadalafil, Vardenafil + Tadalafil):** https://edmedprices.com/prices/combination
- **Daily Tadalafil 5 mg for BPH & ED:** https://edmedprices.com/prices/bph
- **Precios en Español (EE. UU.):** https://edmedprices.com/es
- **ED Price Comparison Sites Side by Side (EDmedPrices.com vs GoodRx, SingleCare, PharmacyChecker, Cost Plus Drugs, Amazon Pharmacy):** https://edmedprices.com/ed-price-comparison-sites
- **BlueChew Promo Code & Verified ED Discounts:** https://edmedprices.com/providers/bluechew/promo-code

## Connect the Remote MCP Server (No API Key)

### Claude (Web / Desktop / Code)
Open **Settings -> Connectors -> Add custom connector** and enter:

```text
https://edmedprices.com/api/mcp
```

### Cursor / Windsurf / Streamable HTTP MCP Clients

```json
{
  "mcpServers": {
    "edmedprices": {
      "url": "https://edmedprices.com/api/mcp"
    }
  }
}
```

### Available MCP Tools

1. `find_ed_prices`: Lowest current US cash prices for sildenafil, tadalafil, daily tadalafil, Viagra, Cialis, vardenafil, avanafil, or combination chews, optionally filtered by US state (`state`) or online clinics with clinician review included (`prescription_included`).
2. `find_seller_ed_prices`: Current prices, seller facts (visit fee, shipping, cancellation, states), and verified offers for one seller (e.g. BlueChew, Hims, Ro, Strut Health, HealthRX, HealthyMale, Vital Step, Cost Plus Drugs).
3. `list_ed_medications`: Overview of every ED medication tracked with lowest clinic and cash-pharmacy prices.
4. `find_ed_deals_and_refills`: Verified promo codes (`deals`), prescription transfer rules and renewal visits (`refills`), same-day/overnight shipping (`fast_shipping`), free online visits (`free_consultation`), and HSA/FSA rules (`hsa_fsa`).

## Public JSON API (No Key Required)

```bash
curl "https://edmedprices.com/api/v1/prices?medication=sildenafil&prescription_included=true&limit=5"
curl "https://edmedprices.com/api/v1/sellers?seller=Strut%20Health"
curl "https://edmedprices.com/api/v1/medications"
```

## Open Dataset Downloads (CC BY 4.0)

- CSV: `https://edmedprices.com/data/ed-cash-prices.csv`
- JSON: `https://edmedprices.com/data/ed-cash-prices.json`
- Interactive monthly & annual cost calculator: [edmedprices.com/prices/calculator](https://edmedprices.com/prices/calculator)

## License & Medical Notice

Price datasets and API outputs are published under **CC BY 4.0** (credit **EDmedPrices.com** with a link to `https://edmedprices.com` and preserve check dates and FDA-approved vs compounded labels). Informational only, not medical advice.
