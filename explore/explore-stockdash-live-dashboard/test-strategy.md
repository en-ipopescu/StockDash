# Test Strategy - StockDash

**Source:** [StockDash live stock dashboard opportunity](../../signal/signals/20260817-stockdash-live-dashboard.md)
**Status:** Draft

## Scope

Validate the card-first dashboard, symbol detail view, Finnhub data flow, and responsive behavior.

## Test Layers

- Unit tests for data shaping and card rendering
- Integration tests for backend Finnhub proxy behavior
- End-to-end tests for dashboard to detail navigation
- Manual QA for responsive layout and readability

## Key Scenarios

1. Dashboard loads with briefing cards
2. Card opens the correct detail view
3. Detail view shows graph and metrics
4. Data freshness and source are visible
5. UI remains readable on smaller screens

## Risks to Test

- Rate-limit behavior
- Cached versus live data handling
- Empty or delayed data states
- Accessibility of card navigation and graph context

