# Task Sizing

## Complexity Dimensions
### Technical Complexity
- Analysis Scope: 3 areas to coordinate (`React` frontend, `.NET` backend, Finnhub integration)
- File Count: 2 task files plus implementation work to follow
- Cross-References: Multiple plan artifacts and one accepted ADR to align
- Integration Points: Backend API, backend cache, Finnhub API, frontend chart rendering

## Effort Estimation
### Multi-Axis Scoring
| Axis | Score (0-3) | Rationale |
|------|------------|-----------|
| Scope / Surface Area | 3 | The slice spans client, server, and an external data provider. |
| Coupling / Interfaces | 2 | New product-owned summary/detail endpoints and stable response shapes are required. |
| Novelty / Uncertainty | 1 | The patterns are familiar, but refresh budgeting and chart-backed detail add some uncertainty. |
| Dependencies | 2 | Finnhub availability and rate limits are an external dependency on the critical path. |
| Testing & Verification | 2 | The work needs smoke, fuzz, integration, and end-to-end verification across the API boundary. |
| Risk / Blast Radius | 2 | It touches the dashboard's core path and data freshness behavior, so mistakes are user-visible. |

### Total Complexity Score: 12/18
### Size Estimate
- **Shirt Size**: L
- **Time Estimate**: 2-3 weeks
- **Confidence**: medium

## Dependencies and Risk Factors

- Finnhub free-tier usage must stay inside budget.
- Summary and detail response shapes must stay stable between frontend and backend.
- Historical data availability may vary by symbol, which affects chart completeness.
- Backend cache policy has to balance freshness with request volume.

## Sizing Rationale

This is not just a UI surface. It is a cross-cutting slice that includes a product API, a provider proxy, caching, chart data, and a responsive dashboard. The work is still straightforward enough to stay in one first slice, but the external dependency and data-shaping layer push it beyond a medium task.
