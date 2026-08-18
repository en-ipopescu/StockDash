# Acceptance Criteria

## Epic Link
Addresses Epic 1 - Card-First Dashboard

## Happy Path Criteria
- [ ] AC1: The dashboard loads a grid of stock cards showing company name, ticker symbol, and icon if available.
- [ ] AC2: The dashboard overview remains readable and compact on both desktop and mobile viewports.
- [ ] AC3: Selecting a stock card opens a symbol detail view for that stock.
- [ ] AC4: The symbol detail view displays richer market information when Finnhub data is available.
- [ ] AC5: The symbol detail view renders a historical graph for the selected date range from the beginning of available history.

## Error Handling Criteria
- [ ] AC6: When the backend cannot reach Finnhub, the dashboard surfaces a product-owned error state instead of exposing provider details.
- [ ] AC7: When a symbol lookup fails or is unknown, the detail view shows a clear not-found or unavailable state.

## Edge Case Criteria
- [ ] AC8: If the visible card count changes, the dashboard refresh cadence still keeps the app within the planned Finnhub free-tier budget.
- [ ] AC9: If historical data is unavailable for part of the requested range, the detail view still renders the available portion and indicates the gap.

## Integration Criteria
- [ ] AC10: The React frontend retrieves both summary and detail data through the .NET backend only.
- [ ] AC11: The backend returns product-owned response shapes for summary cards and symbol details rather than raw Finnhub payloads.
