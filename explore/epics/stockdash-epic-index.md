# StockDash Epics

**Source:** StockDash Explore outputs
**Date:** 2026-08-17

## Epic Summary

| Epic | Purpose | Primary PRD Coverage |
|------|---------|----------------------|
| Epic 1 - Card-First Dashboard | Build the calm overview surface | Requirements 1, 5, 7, 8 |
| Epic 2 - Symbol Detail Experience | Build the graph-backed detail view | Requirements 2, 3, 8 |
| Epic 3 - Data and Trust Layer | Handle Finnhub, freshness, and safety | Requirements 4, 6, 7, 8 |

## Epic 1 - Card-First Dashboard

**Goal:** Create the first screen users see: compact briefing cards that show live prices and key movement at a glance.

**Why it matters:** This is the core StockDash experience and the main way to keep the product calmer and simpler than TradingView.

**Includes:**

- Dashboard shell
- Watchlist selector
- Briefing card grid
- Market pulse strip

**Done when:**

- The dashboard loads with readable cards
- Cards are compact and useful
- The screen remains calm on desktop and mobile

## Epic 2 - Symbol Detail Experience

**Goal:** Provide the click-through view that expands one symbol into a graph and useful supporting metrics.

**Why it matters:** The dashboard only works if the detail view earns the click and gives users real depth without clutter.

**Includes:**

- Symbol header
- Graph panel
- Metric row
- Return/back behavior

**Done when:**

- Tapping a card opens the correct detail view
- The graph is visible and readable
- The detail page feels informative, not terminal-like

## Epic 3 - Data and Trust Layer

**Goal:** Build the backend integration, freshness handling, and trust cues needed to safely show live market data.

**Why it matters:** Finnhub integration, rate limits, and disclosure handling are the hidden foundation of the product.

**Includes:**

- Finnhub backend proxy
- Caching and refresh strategy
- Freshness/source indicators
- Disclosure note behavior

**Done when:**

- Secrets stay server-side
- Refresh behavior respects provider limits
- Freshness is visible to users
- Data handling stays compliant with the current constraints

## Notes

- These epics are intentionally small and aligned to the first usable slice.
- They should be sufficient for Govern to break into tasks without rethinking the product direction.

