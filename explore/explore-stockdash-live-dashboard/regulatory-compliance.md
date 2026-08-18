# Regulatory Compliance

**Signal:** [StockDash live stock dashboard opportunity](../../signal/signals/20260817-stockdash-live-dashboard.md)
**Status:** Active
**Created:** 2026-08-17

## Applicable Standards and Policies

- Market-data provider terms and licensing for Finnhub
- Financial-data disclosure expectations
- General privacy obligations if user accounts or saved watchlists are introduced later
- Accessibility baseline for a public-facing dashboard

## Data Handling Rules

- Use Finnhub through the agreed API contract and respect rate limits.
- Do not store more market data than the product needs for the first slice.
- If account features are introduced, define retention and deletion rules before launch.
- Keep any cached market data bounded and purpose-specific.

## Accessibility Requirements

- Dashboard content must be readable on desktop and mobile.
- Charts and key metrics should have text equivalents or clear labels.
- Color should not be the only way to convey a market move or status.

## Copy and Disclosure Requirements

- The product should not imply investment advice.
- If data is delayed, cached, or partial, that should be disclosed clearly.
- If provider terms require attribution or notices, they should be surfaced in the UI or footer.

## Evidence Requirements

- Record the selected provider and its usage limits.
- Keep an audit trail for any future compliance review.
- Capture data-source assumptions before implementation begins.

## Compliance Risk Register

| Risk | Impact | Mitigation |
|------|--------|------------|
| Using market data in a way that violates provider terms | High | Validate Finnhub terms and limit use to approved endpoints |
| Misleading users about real-time data freshness | High | Disclose source, latency, and caching behavior |
| Accessibility gaps in charts and color usage | Medium | Design for labels, contrast, and keyboard-friendly controls |
| Future account features creating privacy obligations | Medium | Define data retention and deletion rules before adding accounts |

## Non-Negotiables List

- Do not present StockDash as investment advice.
- Do not ignore provider usage limits.
- Do not hide data freshness or source limitations.
- Do not ship an inaccessible dashboard.

## Compliance Acceptance Criteria

- Finnhub usage terms are reviewed and recorded.
- Freshness and source disclosures are defined.
- Accessible color and label patterns are specified.
- No prohibited advice language is present in the core UI copy.

## Enrichment Log

| Date | Update |
|------|--------|
| 2026-08-17 | Created compliance baseline for market-data, disclosure, and accessibility concerns |
