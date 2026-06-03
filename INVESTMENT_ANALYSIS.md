# PSX AI Investment Analysis

## Overview
An AI-powered investment analysis dashboard for Pakistan Stock Exchange (PSX/KSE-100) companies, combining real-time financial data from the OpenBB API with structured AI analysis via Google Gemini.

## Features

### Data Sources
- **OpenBB Platform** (`localhost:8000`) — Real price history, company profile, dividends, market data
- **Google Gemini AI** — Structured analysis across 6 frameworks

### Analysis Modules

| # | Module | Description |
|---|--------|-------------|
| 1 | **Full Stock Breakdown** | Business model, revenue drivers, competitive position, financial performance, key risks |
| 2 | **Financial Statement Deep Dive** | Income, balance sheet, cash flow trends, red flags |
| 3 | **Valuation Assessment** | Undervalued / Fairly valued / Overvalued analysis with reasoning |
| 4 | **Industry & Competitive Analysis** | Competitors, market trends, growth drivers, long-term threats |
| 5 | **Risk Scenario Mapping** | Downside risks — economic, industry, management, financial |
| 6 | **Technical Structure Evaluation** | Price trend, support/resistance, momentum, breakout levels |
| 7 | **Buy/Sell Verdict** | Actionable recommendation (Buy/Hold/Sell) with expected trend (Up/Down), target prices, entry zone, and exit targets |

## Setup

### AI Key
- Obtain a free Google Gemini API key from: https://aistudio.google.com/app/apikey
- Enter the key in the "AI Settings" section of the page
- Key is stored in `localStorage` — never sent anywhere except Google's API

### Running
1. Ensure OpenBB server is running: `uvicorn openbb_core.api.rest_api:app --port 8000`
2. Ensure HTTP server is running: `python -m http.server 8080`
3. Open: `http://localhost:8080/psx_investment.html`

## Supported Companies (KSE-100)

| Symbol | Name | Sector |
|--------|------|--------|
| OGDC | Oil & Gas Dev. Co. | Energy |
| HBL | Habib Bank Ltd | Banking |
| MCB | MCB Bank Ltd | Banking |
| PSO | Pakistan State Oil | Energy |
| LUCK | Lucky Cement | Cement |
| UBL | United Bank Ltd | Banking |
| ENGRO | Engro Corporation | Fertilizer |
| PPL | Pakistan Petroleum | Energy |
| MEBL | Meezan Bank Ltd | Banking |
| SYS | Systems Limited | Technology |
| BAFL | Bank Alfalah Ltd | Banking |
| HUBC | Hub Power Co. | Energy |
| POL | Pakistan Oilfields | Energy |
| NML | Nishat Mills | Textile |
| FCCL | Fauji Cement | Cement |
| MARI | Mari Petroleum | Energy |
| NBP | National Bank of Pakistan | Banking |
| BAHL | Bank Al Habib | Banking |
| KEL | K-Electric | Utilities |
| ILP | International Leasing | Finance |

## Prompt Templates

The AI is given structured prompts enriched with real market data:
- Current price, 52-week high/low
- Market cap, shares outstanding
- 1-year price performance
- Historical dividend yield
- Sector classification

## File Structure
```
bb/
├── psx.html              # Main market dashboard
├── psx_dividends.html    # Dividend calendar
├── psx_investment.html   # AI Investment analysis
└── INVESTMENT_ANALYSIS.md # This file
```
