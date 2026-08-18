# Goals and Constraints

## Measurable Goals
- [ ] Deliver a calm, card-first dashboard: the first screen presents a compact grid of stock cards that is readable at a glance on desktop and mobile.
- [ ] Keep overview cards minimal: each card shows only company name, ticker symbol, and icon if available.
- [ ] Provide a useful detail view: opening a symbol reveals richer market information whenever Finnhub makes it available.
- [ ] Support historical charting: the detail graph can render the selected date range starting from the beginning of available history.
- [ ] Stay inside the free tier: the refresh cadence is chosen so the app remains within Finnhub's free usage plan for the first slice.

## Constraints
- **Timeline**: No fixed delivery date has been set for this task.
- **Resources**: Implementation should stay small enough for a first usable slice.
- **Technical**: React frontend and .NET backend; Finnhub must be called server-side, not directly from the browser.
- **Compliance**: No additional compliance notes are in scope for this task.

## Non-Goals
- A full trading terminal or broker workflow: StockDash is intentionally simpler and calmer.
- Dense data on the overview cards: detail belongs in the symbol view.
- Authentication, user portfolios, or account management: not needed for the first slice.
- Compliance-note expansion: explicitly excluded for this task.

## Assumptions
| Assumption | Risk | Validation |
|------------|------|------------|
| A 15-second default refresh interval leaves enough headroom for an initial 10-card dashboard within Finnhub's free plan. | Medium | Confirm against the visible card count and request volume during implementation. |
| Finnhub exposes enough historical data for the selected date range in the detail graph. | Medium | Verify against Finnhub's chart/history endpoints during planning research. |
| Users prefer minimal overview cards and richer drill-down detail. | Low | Validate through the Explore outputs and UI review. |
| Watchlist persistence can be deferred without blocking the first slice. | Low | Revisit during backlog shaping if it becomes a blocker. |
