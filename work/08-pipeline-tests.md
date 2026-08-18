# Pipeline Test Requirements

## Smoke Tests

| Endpoint | Method | Scenario | Expected |
|----------|--------|----------|----------|
| `/api/dashboard/summary` | GET | Return the current card list with names, symbols, and freshness metadata | 200 OK with a compact product-owned payload |
| `/api/symbols/{symbol}` | GET | Return enriched detail for a selected symbol, including history series for the chosen range | 200 OK with a detail payload and graph-ready points |

## Fuzz Tests

- **Reference Data**: Valid and invalid stock symbols, empty strings, unusually long symbols, and symbols with special characters.
- **Excluded Endpoints**: None identified at planning time.
- **Special Config**: Verify explicit handling for malformed input, unknown symbols, upstream failures, and rate-limit pressure responses.

## Integration Tests

| Scenario | Steps | Test Data | Expected |
|----------|-------|-----------|----------|
| Dashboard to detail flow | Load the dashboard, fetch the summary cards, open one card, fetch detail payload, render chart | At least one valid symbol with sufficient history | Summary loads, detail loads, graph renders, and the selected range is honored |
| Refresh budget behavior | Repeatedly request summary data at the planned cadence | Initial 10-card baseline | Backend remains within the free-tier budget assumptions and returns stable freshness metadata |
