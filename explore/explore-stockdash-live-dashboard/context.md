# Context Baseline

**Signal:** [StockDash live stock dashboard opportunity](../../signal/signals/20260817-stockdash-live-dashboard.md)
**Status:** Active
**Created:** 2026-08-17

## Problem Reframe

StockDash is a product opportunity to deliver a simple, responsive web dashboard for people who want quick access to live stock prices, key indicators, and watchlists. The core problem is that many market-facing tools are either too complex for casual users or too limited behind paywalls, while the intended experience for StockDash is fast, readable, and easy to use. `[ASSUMPTION]`

## Scope and Boundaries

### In Scope

- Live stock price display
- Key market indicators
- Watchlists
- Responsive web dashboard experience
- Finnhub market data integration
- Basic settings or preferences if needed for the first slice

### Out of Scope for Now

- Full trading platform behavior
- Order execution
- Advanced professional charting parity
- Portfolio accounting
- Advice, recommendations, or automated trading

## Stakeholder Map and RACI

| Stakeholder | Role | R | A | C | I |
|-------------|------|---|---|---|---|
| User | Sponsor and product owner for StockDash |  | X |  |  |
| Prospective users | Retail investors and market watchers |  |  | X | X |
| Product owner | Shapes product direction and scope | X |  |  |  |
| Architect | Validates technical shape and integration boundaries | X |  |  |  |
| Lead Engineer | Validates feasibility and implementation guardrails | X |  |  |  |
| Compliance / legal reviewer | Reviews financial-data and disclosure constraints |  |  | X | X |

## Governance Framework

- The user approves product direction and scope decisions.
- Product definition decisions are made in Explore, with evidence from market and feasibility work.
- Technical feasibility decisions are owned by the Architect and Lead Engineer.
- Compliance concerns are reviewed before implementation scope is finalized.
- Scope changes that affect the first slice should be reflected back into the Signal and PRD.

## Assumptions Catalogue

| Assumption | Open Question | Risk if Wrong | Owner |
|------------|---------------|---------------|-------|
| There is genuine demand for a simpler live stock dashboard | Do users actually want a lightweight alternative to TradingView? | The product may lack pull | User / Product owner |
| Finnhub can support the first release | Can the free tier and quote APIs cover the intended usage? | Delivery scope may need redesign | Lead Engineer |
| The simpler scope will still feel valuable | Is live prices + indicators + watchlists enough? | The product may feel too thin | User / Product owner |
| Regulatory and licensing constraints are manageable | Are there disclosures or data terms that change the UX? | UI or data access may be blocked | Compliance reviewer |
| No third-party sponsor is required | Is self-sponsorship enough to proceed? | Prioritization may stall later | User |

## Gaps Catalogue

| Gap | Why it matters | Closes in |
|-----|----------------|----------|
| Exact first-slice feature list | Prevents scope drift | A1, A10, A11 |
| User segment priority | Shapes UX and messaging | A2, A6 |
| Compliance constraints | Prevents rework and legal risk | A4 |
| Finnhub usage limits and integration pattern | Affects data freshness and architecture | A5, A9 |
| Visual hierarchy and dashboard layout | Affects usability and perceived simplicity | A10 |

## Context Summary

StockDash is a user-sponsored opportunity to build a lightweight market dashboard for live visibility into stocks. The product has a clear comparator in TradingView but is intentionally simpler, and the primary validation work now is to confirm the first useful slice, technical fit, and regulatory boundaries before any implementation planning.

## Enrichment Log

| Date | Update |
|------|--------|
| 2026-08-17 | Created baseline context from the StockDash Signal and Explore Bundle |
