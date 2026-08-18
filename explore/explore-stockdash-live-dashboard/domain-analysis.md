# Domain Analysis

**Signal:** [StockDash live stock dashboard opportunity](../../../signal/signals/20260817-stockdash-live-dashboard.md)
**Created:** 2026-08-17
**Status:** Active

## Domain Glossary

| Term | Definition |
|------|------------|
| StockDash | The product being explored: a simple live stock dashboard |
| Watchlist | A curated set of stock symbols a user wants to monitor |
| Symbol | A stock ticker or market identifier shown in the app |
| Live price | The current market price shown for a symbol |
| Market indicator | Supporting information such as movement, change, or trend |
| Detail view | The deeper screen that opens after a user selects a card |
| Briefing card | A compact dashboard card showing the minimum useful market summary |

## Domain Model

| Entity | Relationships | Notes |
|--------|---------------|-------|
| User | Owns watchlists, opens cards, inspects details | Includes casual watchers, active investors, and the sponsor user |
| Watchlist | Contains symbols | Primary collection for the first slice |
| Symbol | Appears on briefing cards and detail views | Core domain object |
| Briefing Card | Represents one symbol or pinned market item | Dashboard surface object |
| Detail View | Expands a selected symbol | Shows graph and richer metrics |
| Market Data Point | Attached to a symbol | Returned from Finnhub and shaped by the backend |

### Lifecycle States

| Entity | States |
|--------|--------|
| Watchlist | Empty -> Populated -> Updated |
| Briefing Card | Hidden -> Displayed -> Selected |
| Detail View | Closed -> Opened -> Refreshed |
| Market Data Point | Fetched -> Cached -> Expired |

## Domain Rules

- A briefing card must stay compact enough to support fast scanning.
- A detail view may show more information, but it must not become a full trading terminal.
- Market data should be displayed with freshness awareness.
- Watchlists are the primary organizing mechanism for the first slice.
- Any data source terms or disclosure requirements must be reflected in the product.

## User Roles and Responsibilities

| Role | Responsibility | Permissions |
|------|----------------|-------------|
| Casual market watcher | Scan the dashboard for a quick read | View cards and detail views |
| Active retail investor | Compare symbols and inspect detail | View cards, detail views, and watchlists |
| Sponsor user | Sets product direction and validates scope | Approves product decisions |
| Product owner | Shapes requirements and tradeoffs | Defines priority and scope |
| Lead engineer | Validates implementation feasibility | Advises on technical constraints |

## Current State

- The product is greenfield.
- The first slice is intentionally small.
- The current design pattern is card-first overview with detail drill-down.
- Finnhub is the selected data provider.

## Domain Risks and Unknowns

- Whether watchlists alone are enough to organize the product
- Whether users will find the brief card summaries useful enough
- How much market context should live in the card versus the detail view
- Whether provider terms will force changes to the visible data or freshness language

## Domain Model Summary

The core domain is simple: users watch symbols, briefing cards summarize symbols, and detail views expand those summaries. The important design tension is keeping the overview compact while making the detail view rich enough to be genuinely useful.

## Enrichment Log

| Date | Update |
|------|--------|
| 2026-08-17 | Created domain analysis baseline for StockDash |

