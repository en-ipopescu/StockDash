# StockDash Domain Model

**Source:** [StockDash live stock dashboard opportunity](../signal/signals/20260817-stockdash-live-dashboard.md)
**Status:** Locked

## Glossary

| Term | Definition |
|------|------------|
| StockDash | Simple live stock dashboard product |
| Watchlist | Curated set of stock symbols a user wants to monitor |
| Symbol | Stock ticker or market identifier |
| Briefing card | Compact summary card for a symbol or market item |
| Detail view | Expanded symbol view with graph and richer metrics |
| Live price | Current market price shown for a symbol |
| Market indicator | Supporting metric such as movement or change |

## Model

| Entity | Relationships | Notes |
|--------|---------------|-------|
| User | Owns watchlists, opens cards, inspects details | Includes sponsor user and market watchers |
| Watchlist | Contains symbols | Primary organizing structure |
| Symbol | Appears in cards and detail views | Core business object |
| Briefing card | Summarizes a symbol or market item | Dashboard surface |
| Detail view | Expands a selected symbol | Graph plus metrics |
| Market data point | Attached to symbol | Retrieved from Finnhub |

## Rules

- Briefing cards stay compact.
- Detail views may be richer but must stay simple.
- Market data should show freshness context.
- Watchlists are the primary first-slice organizer.
- No investment advice language in core product surfaces.

## Lifecycle

| Entity | States |
|--------|--------|
| Watchlist | Empty -> Populated -> Updated |
| Briefing card | Hidden -> Displayed -> Selected |
| Detail view | Closed -> Opened -> Refreshed |
| Market data point | Fetched -> Cached -> Expired |

## Summary

The domain is intentionally small: a user watches symbols, cards summarize them, and the detail view explains movement with a graph and supporting data.

