# HLD - StockDash

**Source:** [StockDash live stock dashboard opportunity](../signal/signals/20260817-stockdash-live-dashboard.md)
**Domain:** StockDash
**Explore Type:** Explore Readiness Check
**Status:** Draft

## Overview

StockDash is a new React and .NET web application that presents live stock market information in a calm, card-first dashboard. The first release focuses on briefing cards, symbol detail views, and a small set of live market metrics backed by Finnhub.

## Architecture Goals

- Keep the dashboard simple and fast to scan
- Keep Finnhub secrets server-side
- Support card-first overview plus drill-down detail
- Avoid trading-terminal complexity
- Keep the first slice responsive on desktop and mobile

## System Context

| Layer | Responsibility | Notes |
|------|----------------|-------|
| React frontend | Render dashboard cards and detail views | Responsive UI, client interaction |
| .NET backend | Serve product-owned APIs | Proxy Finnhub, shape responses, manage caching |
| Finnhub | Market data provider | Live quotes and supporting market data |

## Core Bounded Contexts

| Context | Responsibility |
|---------|----------------|
| Market Data | Retrieve and normalize Finnhub data |
| Dashboard Presentation | Show briefing cards and detail navigation |
| Watchlist Organization | Manage symbols shown in the first slice |
| Trust and Freshness | Surface data source and recency notes |

## Key Decisions

1. The frontend will not call Finnhub directly.
2. The backend will proxy Finnhub and hide API credentials.
3. The first screen will be a card grid, not a dense table.
4. Symbol detail will carry the richer graph and metrics.
5. Freshness and source context will be displayed to users.

## Data Flow

1. User opens dashboard.
2. React frontend requests summary cards from .NET backend.
3. Backend requests live market data from Finnhub.
4. Backend optionally caches or refreshes data according to rate limits.
5. Frontend renders cards.
6. User opens a card.
7. Frontend requests detail payload for that symbol.
8. Backend returns graph-ready and metric-ready data.

## Constraints

- No provider secrets in the browser
- Respect Finnhub rate limits
- Keep the dashboard readable and calm
- Keep the product simpler than a full trading platform
- Maintain accessibility basics

## Risks

- Finnhub limits may force slower refresh or caching
- Detail views may become cluttered if too many metrics are added
- Card density may undercut readability if the overview tries to show too much

## Open Questions

- What refresh interval is acceptable?
- Which metrics belong in summary cards versus detail views?
- How much historical data is needed for the first graph?

## Next Step

Move into test strategy and DevOps strategy, then prepare backlog shaping for Govern.

