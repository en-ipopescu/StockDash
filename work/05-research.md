# Research Findings

## Search Terms
- Finnhub
- proxy
- cache
- refresh
- graph

## Decision Inventory

| Decision ID | Status | Key Requirement | Link |
|-------------|--------|-----------------|------|
| stockdash-adr-001-finnhub-backend-proxy | Accepted | The React frontend must not call Finnhub directly; the .NET backend proxies Finnhub and returns product-owned responses. | [ADR 001](../explore/decisions/stockdash-adr-001-finnhub-backend-proxy.md) |

## Related Tasks

| Task ID | Status | Relationship | Link |
|---------|--------|--------------|------|
| SD0001 | 02-planning | Current planning task for the StockDash card-first dashboard slice. | [Task](./02-planning/SD0001-stockdash-card-first-dashboard/task.md) |

## Documentation References

| Document | Relevance | Link |
|----------|-----------|------|
| StockDash epic index | Confirms the dashboard, detail view, and data/trust layers as the first three epics. | [epic index](../explore/epics/stockdash-epic-index.md) |
| StockDash HLD | Defines the React frontend, .NET backend, and Finnhub data flow. | [HLD](../explore/hlds/stockdash-live-dashboard-hld.md) |
| StockDash PRD | Gives the product-level requirement set for the first slice. | [PRD](../explore/prds/stockdash-live-dashboard-prd.md) |
| Finnhub pricing | Confirms the free-tier request budget used by the refresh calculation. | [pricing](https://finnhub.io/pricing) |

## Conflicts and Gaps

| Conflict/Gap | Description | Resolution |
|--------------|-------------|------------|
| Cache refresh policy | The ADR requires backend proxying and implies caching, but it does not define cache TTLs or refresh strategy. | Resolve during planning with implementation details that preserve free-tier usage. |
| History depth | The problem capture requires the graph to support the selected date range from the beginning of available history, but the exact data endpoint and range behavior still need confirmation. | Verify supported Finnhub history/chart endpoints during refinement. |
| Card count | The refresh budget depends on the number of visible cards, which is not fixed yet. | Treat the initial 10-card assumption as a planning baseline and revisit if the slice expands. |
