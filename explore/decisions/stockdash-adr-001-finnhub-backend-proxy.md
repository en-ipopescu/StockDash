# ADR 001 - Proxy Finnhub Through the Backend

**Status:** Accepted
**Date:** 2026-08-17
**Context:** StockDash needs live market data from Finnhub while keeping the first release simple and safe.

## Decision

The frontend will not call Finnhub directly. The .NET backend will proxy Finnhub requests and return product-owned responses to the React frontend.

## Rationale

- Keeps Finnhub API keys out of the browser
- Allows caching and rate-limit management in one place
- Gives the product a stable response shape
- Makes it easier to add freshness notes and disclosure handling

## Consequences

### Positive

- Better secret handling
- Better control over rate limits
- Simpler frontend integration

### Negative

- Adds backend work
- Requires caching and refresh logic
- Introduces a thin server-side data-shaping layer

## Alternatives Considered

1. Direct client-to-Finnhub calls
2. Backend proxy with optional caching

The direct client approach was rejected because it exposes credentials and makes rate-limit control harder.

