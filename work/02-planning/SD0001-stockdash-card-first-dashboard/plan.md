# Plan: StockDash Card-First Dashboard

## Overview

StockDash is a calm, card-first dashboard for quick live stock visibility on the web. The first slice keeps the overview minimal and readable, then expands into a richer symbol detail view with historical charting for selected instruments.

### Problem Statement

Users need a fast way to check live stock data without the noise and complexity of a full trading platform. StockDash solves that by showing compact summary cards on the first screen and a deeper drill-down view on demand, while staying inside Finnhub's free-tier usage budget.

### Task Definition Reference

- [Problem capture](../../03-problem.md)
- [Goals and constraints](../../04-goals.md)
- [Research findings](../../05-research.md)
- [Technical approach](../../07-technical-approach.md)
- [Pipeline tests](../../08-pipeline-tests.md)
- [Architectural context](../../09-architecture.md)
- [Acceptance criteria](../../10-acceptance-criteria.md)
- [Risks and dependencies](../../11-risks.md)
- [Sequencing and scope](../../12-sequencing.md)

## Related Work

### Accepted Decision

| Decision | Status | Impact |
|----------|--------|--------|
| [ADR 001 - Proxy Finnhub Through the Backend](../../../explore/decisions/stockdash-adr-001-finnhub-backend-proxy.md) | Accepted | The React frontend must not call Finnhub directly; the .NET backend proxies and shapes all provider traffic. |

### Related Documentation

| Document | Relevance |
|----------|-----------|
| [StockDash epic index](../../../explore/epics/stockdash-epic-index.md) | Establishes the dashboard, detail, and data/trust epics. |
| [StockDash HLD](../../../explore/hlds/stockdash-live-dashboard-hld.md) | Describes the frontend, backend, and Finnhub flow. |
| [StockDash PRD](../../../explore/prds/stockdash-live-dashboard-prd.md) | Defines the product slice and scope. |
| [Finnhub pricing](https://finnhub.io/pricing) | Provides the free-tier budget used by refresh planning. |

## Technical Approach

### Architecture Summary

- React owns the page shell, dashboard cards, symbol detail view, and graph rendering.
- .NET owns the product API, Finnhub proxy, caching, rate-limit control, and response shaping.
- Finnhub is only called from the backend.

```mermaid
graph TB
    subgraph "Frontend"
        A[React Dashboard]
        B[Card Grid]
        C[Symbol Detail View]
        D[Chart Renderer]
    end

    subgraph "Backend"
        E[.NET API]
        F[Backend Cache]
        G[Response Shaping]
    end

    subgraph "External"
        H[(Finnhub API)]
    end

    A --> B
    A --> C
    C --> D
    B --> E
    C --> E
    E --> G
    E --> F
    E --> H
```

### Architecture Decisions

#### Backend-proxied Finnhub integration
- **Choice**: The frontend never calls Finnhub directly.
- **Rationale**: Keeps credentials server-side and centralizes rate-limit management.
- **Alternative rejected**: Browser-to-provider calls.

#### Card-first overview with drill-down detail
- **Choice**: Overview cards show only company name, ticker, and icon if available.
- **Rationale**: Keeps the first screen calm and fast to scan.
- **Alternative rejected**: Dense dashboard tables or heavy summary cards.

#### Refresh budgeting against free tier usage
- **Choice**: Use a conservative 15-second baseline refresh for an initial 10-card dashboard and grow the interval as visible cards increase.
- **Rationale**: Protects the free-tier request budget while preserving freshness.
- **Alternative rejected**: Fixed fast polling.

#### Graph-backed detail view
- **Choice**: The detail view requests history that supports the selected date range from the beginning of available history.
- **Rationale**: The detail screen should feel complete, not clipped.
- **Alternative rejected**: Short fixed history windows.

## Component Changes

### React frontend
- Dashboard shell with minimal card grid
- Card click navigation to symbol detail
- Historical graph rendering for selected range
- Loading, empty, and error states
- Responsive behavior for desktop and mobile

### .NET backend
- Product-owned endpoints for summary and detail
- Finnhub proxying and credential handling
- Centralized caching and rate-limit management
- Stable response shaping for the frontend
- Explicit error responses for downstream failures and quota pressure

### Finnhub integration
- Summary quote data for the dashboard
- Symbol detail data for the drill-down view
- Historical series data for charting
- Provider limits respected through backend cadence and cache policy

## Data Model

### Summary Card Model

- `symbol`: ticker abbreviation
- `name`: display name
- `iconUrl`: optional logo or icon URL
- `price`: optional current price
- `change`: optional current movement
- `updatedAt`: server freshness timestamp

### Symbol Detail Model

- `symbol`
- `name`
- `description`
- `exchange`
- `currency`
- `currentPrice`
- `dayChange`
- `dayChangePercent`
- `historyPoints[]`
- `metrics[]`
- `updatedAt`

### History Point Model

- `timestamp`
- `value`

## API Design

### `GET /api/dashboard/summary`

Returns the compact card list for the dashboard.

Example shape:

```json
{
  "updatedAt": "2026-08-18T10:15:00Z",
  "cards": [
    {
      "symbol": "AAPL",
      "name": "Apple Inc.",
      "iconUrl": "https://...",
      "price": 220.15,
      "change": 1.23
    }
  ]
}
```

### `GET /api/symbols/{symbol}`

Returns the drill-down detail payload for one symbol.

Example shape:

```json
{
  "symbol": "AAPL",
  "name": "Apple Inc.",
  "description": "...",
  "exchange": "NASDAQ",
  "currency": "USD",
  "currentPrice": 220.15,
  "dayChange": 1.23,
  "dayChangePercent": 0.56,
  "historyPoints": [
    { "timestamp": "2026-08-18T09:30:00Z", "value": 219.10 }
  ],
  "metrics": [],
  "updatedAt": "2026-08-18T10:15:00Z"
}
```

## Integration Points

- Dashboard load requests the summary endpoint from the backend.
- Card selection requests the symbol detail endpoint from the backend.
- The backend proxies Finnhub responses and shapes them into stable product-owned payloads.
- Backend cache is used to preserve freshness without exceeding the free-tier budget.

## Error Handling

- Provider failures return product-owned error states.
- Unknown symbols return a clear unavailable or not-found state.
- Partial historical data is rendered with the available portion and a visible gap indication.
- Rate-limit pressure is surfaced as a predictable backend response rather than a raw provider failure.

## Configuration

- `FINNHUB_API_KEY`: required server-side secret
- `FINNHUB_BASE_URL`: provider base URL
- `SUMMARY_REFRESH_SECONDS`: default `15`
- `MAX_VISIBLE_CARDS`: planning baseline `10`
- `CACHE_TTL_SECONDS`: summary cache duration
- `DETAIL_CACHE_TTL_SECONDS`: detail/history cache duration

## Test Inventory

### Smoke Tests

- `GET /api/dashboard/summary` returns 200 with a compact product-owned payload.
- `GET /api/symbols/{symbol}` returns 200 with detail data and graph-ready points.

### Fuzz Tests

- Symbol validation covers empty, malformed, unknown, long, and special-character inputs.
- Explicit backend responses cover upstream failures and rate-limit pressure.

### Integration Tests

- Load dashboard, fetch summary cards, open a card, fetch detail, and render the chart.
- Repeat summary requests at the planned cadence and verify the backend stays within the free-tier budget assumptions.

## Risk Assessment

| Risk | Category | Likelihood | Impact | Mitigation |
|------|----------|------------|--------|------------|
| Free-tier request limits are exceeded as the dashboard grows | Dependencies | Medium | High | Tie refresh cadence to visible card count and keep backend caching conservative. |
| Historical data is incomplete for some symbols | Data Model | Medium | Medium | Render available history and indicate gaps. |
| Backend caching or refresh policy is too aggressive | Performance | Medium | High | Keep summary payloads small and verify request volume against the budget. |
| Provider failures leak raw upstream behavior | Security | Low | Medium | Return product-owned errors from the backend only. |

## Sequencing

### Phase 1: Foundation
- Backend summary and detail endpoints
- Finnhub proxy and cache behavior
- Shared response models

### Phase 2: Core Features
- React dashboard shell and card grid
- Symbol detail view and graph renderer
- Loading, empty, and error states

### Phase 3: Integration & Polish
- Refresh cadence tuning and free-tier validation
- Responsive polish across desktop and mobile
- End-to-end summary-to-detail verification

## Acceptance Criteria

- Dashboard loads compact stock cards with company name, ticker, and icon if available.
- Selecting a card opens a symbol detail view with richer data and a graph.
- Refresh behavior stays within the planned Finnhub free-tier budget.
- The experience remains readable on desktop and mobile.
- The React frontend retrieves both summary and detail data through the .NET backend only.
- The backend returns product-owned response shapes rather than raw Finnhub payloads.

## Implementation Notes

- Keep overview payloads deliberately small.
- Treat cache policy and refresh cadence as product decisions.
- Prefer backend response shaping over leaking Finnhub fields into the frontend.
- Make loading and error states first-class so the calm dashboard still feels polished during provider delays.
