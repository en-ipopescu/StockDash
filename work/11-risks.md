# Risks and Dependencies

## Risk Assessment

| Risk | Category | Likelihood | Impact | Mitigation |
|------|----------|------------|--------|------------|
| Finnhub free-tier limits are exceeded as the dashboard grows | Dependencies | Medium | High | Tie refresh cadence to visible card count, keep the initial view small, and cache backend responses centrally. |
| Historical data is incomplete for some symbols | Data Model | Medium | Medium | Render whatever history is available and show a gap or partial-history indication in the detail view. |
| Backend caching or refresh policy is too aggressive | Performance | Medium | High | Use conservative defaults, verify request volume against the free-tier budget, and keep summary payloads small. |
| Product-owned response shapes drift from Finnhub data availability | UX | Low | Medium | Keep backend shaping explicit and treat summary and detail models as stable contracts for the frontend. |
| Provider failures surface raw upstream behavior to users | Security | Low | Medium | Handle provider failures in the backend and return product-owned error states only. |
| The graph becomes hard to read if too much data is shown at once | UX | Low | Medium | Use the selected date range, keep the default presentation focused, and avoid overplotting unsupported metrics. |

## Dependencies

### Blocking (must complete first)
- [ ] None identified.

### Dependent (depends on this task)
- [ ] Future implementation tasks for the dashboard summary and symbol detail view.
- [ ] Future implementation tasks for the backend Finnhub proxy and caching behavior.

### Related (shared context)
- [ ] `stockdash-adr-001-finnhub-backend-proxy`: accepted backend proxy decision.
- [ ] StockDash HLD: architecture and data flow context.
- [ ] StockDash PRD: product requirements for the dashboard slice.

## Validation Against Research

- [x] No conflicts with existing decisions
- [x] Dependencies align with related tasks
- [x] No gaps or stale references

### Conflicts/Gaps Found

| Issue | Description | Resolution |
|-------|-------------|------------|
| None blocking | The current risks are manageable within the planning assumptions. | Proceed with sequencing and scope definition. |
