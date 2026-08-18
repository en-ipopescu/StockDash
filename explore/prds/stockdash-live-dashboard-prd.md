# PRD - StockDash Live Dashboard

**Status:** Draft  
**Source:** [StockDash live stock dashboard opportunity](../signal/signals/20260817-stockdash-live-dashboard.md)  
**Explore Type:** Explore Readiness Check  
**Priority:** High  
**Stakeholder appetite:** High

## Problem Statement

StockDash is a simple, responsive web dashboard for people who want quick access to live stock prices, key indicators, and watchlists. The product is intentionally lighter than a full trading platform, with a calm first screen and richer symbol detail available on demand.

## Goals

- Give users fast market visibility
- Keep the dashboard easy to scan
- Make card-to-detail navigation feel natural and quick
- Stay meaningfully simpler than TradingView

## Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| First-glance comprehension | Users can identify the main market state from the dashboard quickly | Usability review / task completion |
| Card-to-detail navigation | Users can open a symbol detail from the dashboard in one action | Interaction testing |
| Responsive usability | Layout remains usable on desktop and mobile | Responsive QA checks |
| Simplicity vs comparator | The first slice stays clearly simpler than TradingView | Qualitative review |

## Target Users

- Casual market watchers who want quick market visibility
- Active retail investors who want fast access to symbols and movement
- The sponsor/user who wants to look up market data fast

## Requirements

| # | Requirement | Acceptance Criteria | Priority |
|---|-------------|---------------------|----------|
| 1 | Show briefing cards on the dashboard | Dashboard loads with compact market cards | High |
| 2 | Open detail from a card | Card tap/click opens the symbol detail view | High |
| 3 | Show a graph in detail | Detail view includes a readable chart | High |
| 4 | Use Finnhub as the data source | Backend retrieves live market data from Finnhub | High |
| 5 | Support desktop and mobile | Layout adapts without breaking readability | High |
| 6 | Keep provider secrets server-side | No Finnhub secrets are exposed in the client | High |
| 7 | Respect rate limits | Refresh logic avoids wasteful polling | High |
| 8 | Show freshness context | Users can tell whether data is live, cached, or delayed | Medium |

## Constraints

- React frontend
- .NET backend
- Finnhub market data provider
- Responsive web app
- No investment-advice positioning
- Provider terms, rate limits, and disclosures must be respected

## Out of Scope

- Order execution
- Portfolio accounting
- Advanced professional charting parity
- Trading terminal workflows

## Technical Notes

- Proxy Finnhub through the backend to protect secrets.
- Use caching or refresh logic to avoid rate-limit issues.
- Keep the summary cards small and useful.
- Put richer market context in the detail view.

## Quality Definition

- The first screen is readable at a glance
- The detail view feels useful, not cluttered
- Data freshness and source are visible
- Accessibility basics are covered

## Open Questions

- Which metrics belong on cards versus the detail view?
- How much market context should live on the overview screen?
- What refresh interval is acceptable for the first release?
- Is guest access enough, or do we need accounts later?

## Assumptions

- Users want a lighter dashboard more than a richer trading platform
- Watchlist cards are the right first surface
- Finnhub plus basic caching is enough for the first slice
- No third-party sponsor is required

## Links

- [Context](../explore-stockdash-live-dashboard/context.md)
- [Market Research](../explore-stockdash-live-dashboard/market-research.md)
- [Technical Feasibility](../explore-stockdash-live-dashboard/technical-feasibility.md)
- [Regulatory Compliance](../explore-stockdash-live-dashboard/regulatory-compliance.md)
- [Refined Concepts](../explore-stockdash-live-dashboard/ideation/stockdash-live-dashboard-refined-concepts.md)

