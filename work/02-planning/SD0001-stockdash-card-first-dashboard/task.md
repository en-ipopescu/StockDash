++
[metadata]
task_id = "SD0001"
title   = "StockDash Card-First Dashboard"
status  = "02-planning"

[sources]
epic      = "../../../explore/epics/stockdash-epic-index.md"
documents = [
    "../../../explore/decisions/stockdash-adr-001-finnhub-backend-proxy.md",
    "../../../explore/hlds/stockdash-live-dashboard-hld.md",
    "../../../explore/prds/stockdash-live-dashboard-prd.md",
]

[links]
blocks  = []
related = []
parent  = []
child   = []

[workflow]
defined = "2026-08-17"
planned = "2026-08-18"
implemented = ""

[assignments]
definition     = ""
planning       = "Ionut.Popescu@endava.com"
implementation = ""
++

# Task: StockDash Card-First Dashboard

**Task ID**: SD0001
**Status**: 02-planning
**Phase**: govern
**Date**: 2026-08-18
**Branch**: `plan/SD0001-stockdash-card-first-dashboard`

## Problem Statement

StockDash needs a calm, fast way to check live stock data on the web without turning into a trading-terminal experience. The first slice focuses on a card-first dashboard for quick market visibility and a richer drill-down view for selected symbols, while staying within Finnhub's free-tier usage budget.

## Goals & Acceptance Criteria

### Goals

- Show a compact dashboard of stock cards with minimal summary data.
- Open a symbol detail view with richer market information and a historical graph.
- Keep the refresh cadence inside the planned free-tier budget for Finnhub.
- Preserve a responsive, readable experience on desktop and mobile.

### Acceptance Criteria

- [ ] Dashboard loads compact stock cards with company name, ticker, and icon if available.
- [ ] Selecting a card opens a symbol detail view with richer data and a graph.
- [ ] Refresh behavior stays within the planned Finnhub free-tier budget.
- [ ] The experience remains readable on desktop and mobile.

## Non-Goals

- Building a full trading terminal or broker workflow.
- Showing dense market data on the overview cards.
- Adding authentication or account management for this slice.

## Context & References

### Source Material

- [Signal seed](../../../signal/signals/20260817-stockdash-live-dashboard.md) - Initial opportunity capture
- [Epic index](../../../explore/epics/stockdash-epic-index.md) - Scope for the first three StockDash epics
- [HLD](../../../explore/hlds/stockdash-live-dashboard-hld.md) - System and data-flow context
- [PRD](../../../explore/prds/stockdash-live-dashboard-prd.md) - Product-level requirements
- [ADR 001](../../../explore/decisions/stockdash-adr-001-finnhub-backend-proxy.md) - Backend proxy decision for Finnhub
- [Finnhub pricing](https://finnhub.io/pricing) - Free-tier request budget used for refresh planning

### Related Tasks

- **Blocks**: None identified
- **Related**: StockDash dashboard and data-layer tasks planned after this slice

## Constraints & Dependencies

- Finnhub must be called server-side, not directly from the browser.
- The refresh cadence must stay within the free-tier request budget.
- The frontend and backend should stay aligned on stable summary and detail response shapes.

## Success Metrics

- Users can quickly scan the dashboard and open a useful detail view.
- The app stays responsive and readable on desktop and mobile.
- The request cadence remains compatible with the free-tier budget assumptions.

## Notes

Planning details and technical decisions live in `plan.md`.
