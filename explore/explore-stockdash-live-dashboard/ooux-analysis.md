# OOUX Analysis - StockDash

**Signal:** [StockDash live stock dashboard opportunity](../../signal/signals/20260817-stockdash-live-dashboard.md)
**Status:** Draft

## Object Inventory

- User
- Watchlist
- Symbol
- Briefing card
- Detail view
- Market data point
- Freshness note

## ORCA Table

| Object | Relationships | Calls to Action | Attributes |
|--------|---------------|-----------------|------------|
| User | Owns watchlists, opens detail views | Open card, switch watchlist | Name, preferences |
| Watchlist | Contains symbols | Add symbol, reorder list | Title, symbol count |
| Symbol | Appears in cards and detail | Open detail, compare | Ticker, name, exchange |
| Briefing card | Represents symbol summary | Open detail | Price, change, trend |
| Detail view | Expands symbol | Return, compare, refresh | Graph, range, metrics |
| Market data point | Feeds symbols | Refresh | Price, timestamp, source |
| Freshness note | Explains recency | Inspect source state | Live, cached, delayed |

## Object Map

- User -> Watchlist
- Watchlist -> Symbol
- Symbol -> Briefing card
- Symbol -> Detail view
- Symbol -> Market data point
- Detail view -> Freshness note

## Design Notes

- Keep the object model small and readable.
- Let card-first overview stay dominant.
- Use detail view to expand only the selected symbol.
- Keep freshness visible but subtle.

