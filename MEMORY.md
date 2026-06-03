# PSX Market Dashboard – Memory & Project State

This file tracks the current state, architectural decisions, technical specifications, and future requirements of the PSX Investment Dashboard project.

## 1. System Architecture

```mermaid
graph TD
    A[Frontend Dashboard - HTML5 / Vanilla CSS] -->|REST Calls| B[OpenBB Platform Backend - FastAPI]
    A -->|Direct Client API Calls| C[Google Gemini AI API]
    B -->|yfinance / Local Cache| D[Yahoo Finance / Local Database]
    C -->|Real-time Analysis| A
```

*   **Frontend**: Multi-page responsive web dashboard styled with high-fidelity "Dark Enterprise" CSS theme.
    -   `psx.html`: Market index tracking, Watchlist, Top movers, and Sector pie charts (Chart.js).
    -   `psx_dividends.html`: Year-by-year, month-by-month payment ledger with client-side historical prediction engine.
    -   `psx_investment.html`: Research portal containing interactive 7-stage reports.
*   **Backend REST API**: OpenBB Platform REST API served locally at `http://localhost:8000/api/v1`.
*   **AI Integration**: Direct browser-to-Gemini API execution utilizing Gemini 2.5 Flash for high performance.
*   **Pre-generated Analysis**: Stored in markdown files inside `/analysis/` to enable lightning-fast static reads (Cached Mode) when no API key is set or when fast navigation is desired.

## 2. Technical Stack & State

*   **API Version**: OpenBB Platform REST API (v1).
*   **Target Port**: Local server running on port `8080` (static pages), backend running on port `8000`.
*   **Active Stocks Listing**:
    -   `OGDC.KA` (Oil & Gas Dev Co)
    -   `HBL.KA` (Habib Bank Ltd)
    -   `MCB.KA` (MCB Bank Ltd)
    -   `PSO.KA` (Pakistan State Oil)
    -   `LUCK.KA` (Lucky Cement)
    -   `UBL.KA` (United Bank Ltd)
    -   `ENGRO.KA` (Engro Corporation)
    -   `PPL.KA` (Pakistan Petroleum Ltd)
    -   `MEBL.KA` (Meezan Bank Ltd)
    -   `SYS.KA` (Systems Limited)

## 3. Configuration Profiles

*   **Default AI Key**: Pre-seeded in client localStorage: `AIzaSyAck48zPfesEIt3guCyk1Gd4JwihiMA6yE`.
*   **API Endpoint Mappings**:
    -   Profile metadata: `/equity/profile?symbol={symbol}&provider=yfinance`
    -   Historical Prices: `/equity/price/historical?symbol={symbol}&provider=yfinance`
    -   Quotes: `/equity/price/quote?symbol={symbol}&provider=yfinance`
    -   Dividends Calendar: `/equity/fundamental/dividends`

## 4. Key Design Decisions

1.  **Direct Browser AI Execution**: Bypasses the need for a secondary backend node. Directly prompts Google Gemini via JavaScript `fetch`.
2.  **Hybrid Analysis Delivery**:
    -   *Cached Analysis*: Instantly fetches markdown files from `analysis/{symbol}.md` and segments them by header titles using regex.
    -   *Live AI Mode*: Ingests raw data from OpenBB API and queries Gemini to create custom context-aware reports.
3.  **Unified Navigation**: Navigation bar consistently styled and integrated across all dashboards.
