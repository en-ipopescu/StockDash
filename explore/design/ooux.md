# OOUX Map - StockDash

## Object Inventory

- User
- Watchlist
- Symbol
- Briefing card
- Detail view
- Market data point
- Freshness note

## ORCA Summary

| Object | Role | Relationships | CTA |
|--------|------|---------------|-----|
| User | Viewer and sponsor | Watchlists, cards, detail views | Open card |
| Watchlist | Symbol container | Contains symbols | Add / reorder |
| Symbol | Core market item | Card, detail, data points | Open detail |
| Briefing card | Dashboard summary | Symbol summary | Open detail |
| Detail view | Expanded symbol context | Graph, metrics, freshness | Back / refresh |
| Market data point | Data payload | Symbol | Refresh |
| Freshness note | Trust signal | Detail view | Inspect source |

## Mapping Notes

- The dashboard is an object-led interface centered on symbols.
- Briefing cards are the primary interaction object.
- The detail view is a secondary object that expands the selected symbol.
- Freshness notes and market data points support trust and clarity.

