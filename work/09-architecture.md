# Architectural Context

## Component Diagram

```mermaid
graph TB
    subgraph "Task Scope"
        A[React Dashboard]
        B[.NET Backend API]
        C[Symbol Detail View]
        D[Card Grid]
        E[Chart Renderer]
    end

    subgraph "Integration Points"
        F[(Finnhub API)]
        G[(Backend Cache)]
    end

    A --> D
    A --> C
    D --> B
    C --> B
    B --> G
    B --> F
    E --> C
    E --> B
    B --> A
```

## Components Involved

- **React Dashboard**: Hosts the overall page, loads summary data, and coordinates navigation into symbol detail.
- **Card Grid**: Renders the minimal stock cards on the dashboard overview.
- **Symbol Detail View**: Shows the richer symbol information and graph-backed drill-down experience.
- **Chart Renderer**: Draws the historical graph using backend-supplied data points.
- **.NET Backend API**: Owns Finnhub access, refresh cadence, caching, and response shaping.

## Integration Points

- **Finnhub API**: External market data source used only by the backend.
- **Backend Cache**: Stores summary and detail payloads long enough to preserve free-tier usage while keeping the UI responsive.

## Test Boundaries

- **Unit Tests**: Mock Finnhub and cache layers; verify backend response shaping, rate-limit behavior, and frontend rendering logic in isolation.
- **Integration Tests**: Exercise dashboard summary fetch, symbol detail fetch, and history graph payloads against the backend API.
- **E2E Tests**: Load the dashboard, open a card, confirm detail data and graph render, and verify the flow uses the product-owned API surface.

## Downstream Impacts

- **Backend caching strategy**: Changes to refresh or cache policy affect both summary freshness and detail retrieval.
- **Graph payload shape**: The chart renderer depends on history points being returned in a stable format.
