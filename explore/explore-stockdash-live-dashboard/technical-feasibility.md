# Technical Feasibility

**Signal:** [StockDash live stock dashboard opportunity](../../signal/signals/20260817-stockdash-live-dashboard.md)
**Status:** Active
**Created:** 2026-08-17

## System Context

- Frontend: React
- Backend: .NET
- Data provider: Finnhub
- Product shape: responsive web dashboard
- Likely integration pattern: backend proxy or service layer to protect API keys and manage rate limits

## Data Realities

- Finnhub offers a free tier and real-time quote endpoints.
- API usage is rate-limited, so the product should avoid wasteful polling.
- A caching or refresh strategy will likely be needed for watchlists and repeated symbols.
- Historical and advanced market data may not be available on the free path for the first slice.

## Technical Constraints

- API key handling must not expose secrets in the client.
- Polling frequency must respect provider limits.
- The UI must remain responsive on desktop and mobile.
- The first release should avoid assuming advanced trading features that are not yet validated.

## Technical Opportunities

- Server-side aggregation can keep the frontend simple.
- Caching can improve perceived speed and reduce provider load.
- Watchlist-focused views can make the product feel useful without replicating a full trading platform.

## Technical Risks and Unknowns

- Whether Finnhub free-tier limits are sufficient for expected usage.
- Whether the chosen live-data endpoints cover the desired UI elements.
- Whether the initial dashboard can stay simple while still feeling differentiated.

## Design Constraints and Guardrails

- Keep the first slice focused on live prices, indicators, and watchlists.
- Prefer clear visual hierarchy over feature density.
- Do not require a complex trading workflow for the first release.
- Design for quick scanning.

## Questions for Engineering

1. What polling and caching strategy best fits Finnhub limits?
2. Should live updates be pushed from the backend or polled by the client?
3. What minimum data set makes the dashboard useful at launch?
4. What state should be stored server-side versus locally?

## Enrichment Log

| Date | Update |
|------|--------|
| 2026-08-17 | Created feasibility baseline for React, .NET, and Finnhub integration |
