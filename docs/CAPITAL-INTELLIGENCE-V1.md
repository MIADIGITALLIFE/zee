# ZEE Capital Intelligence — V1.0

## Purpose
A research workbench for tracking China's structural transition from property/land-credit dependence toward technology productivity, energy infrastructure, durable cash flows, household demand and industrial capacity rationalization.

## Release boundary
V1.0 is a static GitHub Pages research interface with browser-local record storage and JSON export/import. It does not fetch live market data, connect to a broker, execute trades, or claim real-time monitoring. All indicators begin as "待录入". A user must record source, date, indicator/observation and interpretation.

## Research architecture

### 1. Macro sensors
- Property and household balance sheets: new/second-hand home prices, transaction volume, household medium/long-term loans, land-sale revenue, developer restructuring.
- Manufacturing profit and inventory: PPI, industrial profits, capacity utilization, finished-goods inventory, capex.
- Monetary/fiscal/credit: policy rates, 10-year government yield, aggregate financing, government bond issuance, fiscal expenditure, credit impulse.
- Consumption and employment: household income, employment, retail sales, services consumption, precautionary savings.

### 2. Industry sensors
- AI/semiconductors: hyperscaler capex, equipment orders, contract liabilities, inventory turnover, delivery lead times, gross margin, operating cash flow.
- Power/energy: grid capex plans, UHV approvals, equipment tenders, delivery, receivables.
- Capacity clearance: industry utilization, shutdowns/exits, CR5/CR10, product prices, gross margin, capex discipline and export demand.

### 3. Capital sensors
- Government and policy capital allocation, insurance/social-security equity exposure where disclosed, ETF flows, margin financing, IPO/refinancing/buybacks, bond yields and liquidity conditions.
- Distinguish official disclosures, market estimates and model inference. Do not treat a single daily flow observation as a trend.

### 4. Enterprise quality
For each listed company track revenue growth, gross margin, net profit, operating cash flow, free cash flow, capex, receivables, inventory days, contract liabilities/prepayments, debt maturity and valuation. Compare against peers and the company's own history.

## Signal methodology
Every observation must carry:
- source URL/name;
- publication date and data period;
- unit and calculation method;
- observed value and prior-period comparison;
- status: improving / deteriorating / watch / turning point / insufficient data;
- confidence and counter-evidence.

A turning point requires at least two independent indicators and preferably confirmation across two reporting periods. A price rise alone is not confirmation of a fundamental reversal.

## Portfolio research model
The page displays an illustrative 100-unit allocation baseline: AI/semiconductors/compute 30%, power/advanced manufacturing 20%, durable dividend cash flows 20%, healthcare/consumption 10%, capacity-clearance opportunities 10%, cash 10%. This is a discussion baseline, not a recommendation or a personalized allocation. Rebalance decisions require valuation, earnings revisions, liquidity, correlation, drawdown and investor-specific constraints. Never automate orders.

## Risk controls
- Valuation risk: compare forward valuation with earnings delivery, historical range and peers.
- Inventory risk: interpret inventory alongside orders, revenue, contract liabilities and delivery lead times; inventory growth alone is ambiguous.
- Dividend risk: test payout against recurring free cash flow, leverage, capex and regulatory/policy changes.
- Rate risk: use sustained yield moves and real-rate/term-premium context; do not trigger on a 2–3bp daily fluctuation.
- Geopolitical risk: scenario-test export controls, supply-chain substitution and policy relaxation.
- Capacity risk: require supply withdrawal plus pricing/margin stabilization and demand confirmation.
- Data risk: stale, revised or inconsistent data must be flagged; no silent imputation.

## Roadmap
- V1.0: static dashboard, manual sensor records, local persistence, JSON export/import.
- V1.1: curated public-source ingestion with source timestamps, schema validation and data freshness badges.
- V1.2: monthly macro/industry snapshots, revision history and alert rules.
- V2.0: company-level financial statement ingestion, peer comparison, valuation and cash-flow quality scoring.
- V2.1: scenario analysis and portfolio risk dashboard.

## Governance
The system provides research prompts and risk flags, not personalized financial advice. No brokerage credentials, trading keys, service-role secrets or private API keys may be placed in client-side code or committed to Git. External data integrations must comply with source terms and be auditable.
