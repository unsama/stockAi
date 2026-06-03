# PSX Market Dashboard – Change Log & History

This document chronicles the development roadmap, version upgrades, and features implemented during the creation of the Pakistan Stock Exchange (PSX) Market Dashboard.

## [1.2.0] – 2026-06-03
### Added
- Integrated Chapter 7: **Buy/Sell Verdict** in `psx_investment.html` to provide clear, actionable investment advice (Buy, Hold, Sell, expected direction, target prices, entry, and stop loss).
- Added pre-generated Chapter 7 content to all 10 company analysis reports in the `analysis/` directory (e.g., `analysis/ogdc.md`, `analysis/hbl.md`, etc.) to support offline caching.
- Integrated the provided Gemini API key (`AIzaSyAck48zPfesEIt3guCyk1Gd4JwihiMA6yE`) as the default system key.
- Created project status files `MEMORY.md` and `LOG.md`.
- Documented system capabilities in `INVESTMENT_ANALYSIS.md`.

### Fixed
- Fixed a JavaScript SyntaxError in the static fallback function (extra closing brace on line 664) that was crashing page execution and preventing the company dropdown and default reports from loading.

### Modified
- Linked header navigation across all three pages (`psx.html`, `psx_dividends.html`, `psx_investment.html`).
- Refactored chapter regex rendering in `psx_investment.html` to support up to 7 chapters.

---

## [1.1.0] – 2026-06-03
### Added
- Implemented client-side **Dividends Calendar** (`psx_dividends.html`) with interactive tabs for years and payment status filter tags.
- Created predictive analysis function estimating future dividend payout patterns using 3-year trailing metrics.

### Modified
- Resolved empty upcoming dividend announcements using fallback estimations.

---

## [1.0.0] – 2026-06-02
### Added
- Initial setup of **PSX Market Dashboard** (`psx.html`).
- Integrated Chart.js showing KSE-100 historical trends.
- Integrated OpenBB API queries for quotes, profiles, and historical data.
- Built live clock (Asia/Karachi) and moving ticker tape.
