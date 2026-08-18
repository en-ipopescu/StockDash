# Technical Approach

## High-Level Strategy
StockDash will use a React frontend for presentation and interaction, with a .NET backend acting as the product-owned API layer in front of Finnhub. The backend owns data fetching, rate limiting, caching, response shaping, and error handling so the browser only talks to StockDash APIs.

The first slice prioritizes a calm overview and a stronger drill-down path:
- the dashboard shows a compact card grid with only the essentials
- the symbol detail view expands into richer market data and a history graph
- the refresh cadence is tuned to remain inside Finnhub's free tier, using a conservative baseline and automatic throttling as the visible card count grows

## Architecture Decisions

### Backend-proxied Finnhub integration
- **Choice**: The React app will never call Finnhub directly. All Finnhub requests flow through the .NET backend.
- **Rationale**: This keeps credentials server-side, centralizes rate-limit control, and allows the backend to shape product-owned responses.
- **Alternatives Considered**: Direct browser-to-Finnhub calls were rejected because they expose credentials and make refresh control harder.

### Card-first overview with drill-down detail
- **Choice**: The dashboard overview only shows company name, ticker symbol, and icon if available. Rich market data belongs in the symbol detail view.
- **Rationale**: This keeps the first screen calm and scannable while preserving depth for users who want it.
- **Alternatives Considered**: Dense overview cards and table-like dashboards were rejected because they drift toward trading-terminal complexity.

### Refresh budgeting against free tier usage
- **Choice**: Treat the visible card count as the driver for refresh frequency and use a conservative baseline of 15 seconds for an initial 10-card dashboard.
- **Rationale**: Finnhub's free tier budget must accommodate overview refreshes, detail lookups, and retries without immediately forcing a paid plan.
- **Alternatives Considered**: Fixed fast polling was rejected because it is too easy to exceed the free-tier budget.

### Graph-backed detail view
- **Choice**: The detail screen will request history data that supports the selected date range from the beginning of the available history.
- **Rationale**: The graph is part of the value of the drill-down view and should feel complete rather than truncated.
- **Alternatives Considered**: Fixed small chart windows were rejected because they undercut the usefulness of the detail view.

## Component Changes

### React frontend
- [ ] Render the dashboard shell and card grid.
- [ ] Keep the card UI minimal and responsive.
- [ ] Load detail data when a symbol is selected.
- [ ] Render the historical graph and supporting metrics in the detail view.
- [ ] Handle loading, empty, and error states for both summary and detail fetches.

### .NET backend
- [ ] Expose product-owned endpoints for dashboard summary and symbol detail.
- [ ] Proxy Finnhub requests server-side.
- [ ] Apply caching and rate-limit management centrally.
- [ ] Shape summary and detail payloads into frontend-friendly response models.
- [ ] Return consistent error responses for downstream failures and quota pressure.

### Finnhub integration
- [ ] Fetch summary quote data for the dashboard cards.
- [ ] Fetch symbol detail and history data for the drill-down view.
- [ ] Respect free-tier limits using backend-controlled refresh and caching policies.

## Data Model Changes

### Summary card model
- `symbol`: ticker abbreviation
- `name`: company or instrument display name
- `iconUrl`: optional icon or logo URL
- `price`: optional current price for backend use
- `change`: optional price movement for backend use
- `updatedAt`: server timestamp for freshness handling

### Detail model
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

### History point model
- `timestamp`
- `value`

## Integration Points

- The dashboard requests a summary collection from the backend on load and on refresh.
- The backend aggregates and shapes Finnhub responses into the summary model.
- Selecting a symbol triggers a detail request to the backend for the chosen instrument.
- The backend returns the detail payload and historical series needed by the graph.
- Freshness is handled server-side so the UI can display stale-or-current status without knowing Finnhub internals.

## Configuration

- `FINNHUB_API_KEY`: required server-side secret
- `FINNHUB_BASE_URL`: provider base URL
- `SUMMARY_REFRESH_SECONDS`: default to `15`
- `MAX_VISIBLE_CARDS`: baseline planning assumption `10`
- `CACHE_TTL_SECONDS`: backend cache duration for summary data
- `DETAIL_CACHE_TTL_SECONDS`: backend cache duration for symbol detail/history

## Dev Hints

- Keep summary payloads deliberately small.
- Treat cache policy and refresh cadence as product decisions, not accidental implementation details.
- Build loading and error states early so the calm dashboard does not feel broken during provider delays.
- Prefer backend response shaping over leaking Finnhub fields into the frontend.
