# Explore Bundle: StockDash live stock dashboard opportunity

## Overview

StockDash will be explored as a simpler, responsive web dashboard for live stock prices, key indicators, and watchlists. This Explore phase will validate the product shape, user needs, technical feasibility, and compliance constraints so Govern can later plan implementation with fewer unknowns.

## Header

| Field | Value |
|-------|-------|
| Status | Active |
| Created | 2026-08-17 |
| Explore Type | Explore Readiness Check (FL 2 · ERC 5 · D/C 2) |
| Steering Team | User - Sponsor / Product Owner; Architect - TBD; Lead Engineer - TBD |

## Signal Reference

| Field | Value |
|-------|-------|
| Signal Title | StockDash live stock dashboard opportunity |
| Signal Path | `signal/signals/20260817-stockdash-live-dashboard.md` |
| Problem Statement | StockDash is an opportunity to build a live stock dashboard for people who want fast access to market data. |
| Hypothesis | A responsive stock dashboard could make market information easier and quicker to monitor for users. |
| Constraints | Finnhub is the chosen provider; licensing/regulatory obligations still need validation; implementation scope remains open. |

## Explore Type Determination

| Criteria | Fast Lane | Explore Readiness Check | Diverge/Converge |
|----------|-----------|--------------------------|------------------|
| Scope Clarity | Clear, well-defined | Partially defined | Ambiguous, needs exploration |
| Technical Risk | Low, proven tech | Medium, some unknowns | High, novel/complex |
| Stakeholder Alignment | Aligned, consensus | Some gaps | Divergent views |
| Capability Complexity | Simple, 1-2 areas | Moderate, 3-4 areas | Complex, 5+ areas |
| Hypothesis Needed | No | Optional | Yes, critical |

**Recommended Type**: Explore Readiness Check  
**Rationale**: StockDash has a clear user-facing shape and a viable live-data anchor, but it still needs structured validation of user needs, regulatory constraints, and first-slice implementation scope before a larger Explore path would be justified.

## Capability Areas in Scope

| Capability Area | In Scope | Description |
|------------------|----------|-------------|
| UX / UI | Yes | Responsive dashboard surfaces for live prices, indicators, and watchlists |
| Backend Services | Yes | Server-side API orchestration, provider integration, and data shaping |
| Data Layer | Yes | Market data retrieval, normalization, and caching/persistence decisions |
| Integrations | Yes | Finnhub integration and any supporting market-data or auth services |
| Infrastructure | Partial | Hosting, deployment, scaling, and operational shape still need validation |
| Security / Compliance | Partial | Financial-data handling, licensing, and disclosure concerns need review |

## Planned Activities

| Code | Activity | Recommended | Rationale |
|------|----------|-------------|-----------|
| A1 | Context Documentation | Yes | Baseline context for the product and stakeholders |
| A2 | Market Research | Yes | Validate the simplified-dashboard market thesis |
| A3 | Domain Analysis | No | Domain is understandable without deep formal modeling at this stage |
| A4 | Regulatory Compliance | Yes | Financial data and market-disclosure constraints may apply |
| A5 | Technical Feasibility | Yes | Finnhub and the intended stack need implementation validation |
| A6 | Personas | Yes | Audience needs differ between traders and casual monitors |
| A7 | Journey Mapping | No | Useful later if the UX broadens; not essential for this readiness check |
| A8 | Hypothesis | No | The current signal already carries the main validation hypothesis |
| A9 | Architecture Analysis | Yes | Needed to confirm a thin, maintainable first slice |
| A10 | Wireframing | Yes | The dashboard experience is central to product value |
| A11 | PRD Generation | Yes | Required output for Govern handoff |

**Selected Activities**: A1, A2, A4, A5, A6, A9, A10, A11

**Excluded Activities**: A3 Domain Analysis, A7 Journey Mapping, A8 Hypothesis

## Selected Activity Plan

| Code | Activity | Owner | Dependencies | Output | What it closes |
|------|----------|-------|--------------|--------|----------------|
| A1 | Context Documentation | Product Owner | None | context.md | Baseline project context and scope |
| A2 | Market Research | Product Owner | A1 | market-research.md | Demand, comparator, and positioning questions |
| A4 | Regulatory Compliance | Lead Engineer + Compliance Reviewer | A1 | compliance-notes.md | Data/licensing/regulatory unknowns |
| A5 | Technical Feasibility | Lead Engineer | A1, A4 | feasibility-notes.md | Provider, stack, and delivery risks |
| A6 | Personas | Product Owner + UX | A1, A2 | personas.md | User segments and core needs |
| A9 | Architecture Analysis | Architect + Lead Engineer | A5 | architecture-context.md | First-slice architecture and integration shape |
| A10 | Wireframing | UX | A1, A6 | wireframes.md | Dashboard layout and interaction expectations |
| A11 | PRD Generation | Product Owner + Architect | A1, A2, A4, A5, A6, A9, A10 | stockdash-prd.md | Govern-ready product definition |

## Open Questions

### Framing & Constraints
- What should the first dashboard slice include beyond live prices, indicators, and watchlists? - resolves in: A1, A10, A11
- Do we want guest access, or will watchlists require user accounts? - resolves in: A1, A5, A9

### Market & Positioning
- Which user segment is primary at launch: active traders or casual market watchers? - resolves in: A2, A6
- What differentiates StockDash enough from TradingView for the initial release? - resolves in: A2, A10, A11

### Strategic Alignment
- What outcome would make this project feel worth continuing after discovery? - resolves in: A2, A11

### Readiness & Feasibility
- Can Finnhub satisfy the first-slice data needs within free-tier or acceptable usage limits? - resolves in: A5, A9
- Are any disclosures, licensing terms, or rate limits likely to constrain the UX? - resolves in: A4, A5

## Active Assumptions

| Code | Assumption | Risk if wrong | Validate in |
|------|------------|---------------|-------------|
| AS-1 | There is real demand for a simpler live market dashboard | The product may be nice but not needed | A2, A6 |
| AS-2 | A cleaner, lighter experience will be compelling against TradingView | The product could lack a clear reason to exist | A2, A10, A11 |
| AS-3 | Finnhub can support the initial live market experience | The first slice may be blocked or degraded | A5, A9 |
| AS-4 | Compliance and licensing can be handled without changing the core concept | The UX or scope may need rework | A4, A5 |
| AS-5 | A lightweight first release can still feel useful without full trading features | The scope may be too small to matter | A1, A10, A11 |

## Risks

| Code | Risk | Impact | Likelihood | Mitigation |
|------|------|--------|-----------|------------|
| R1 | Finnhub free-tier limits may constrain the live experience | High | Medium | A5, A9 |
| R2 | Regulatory/licensing constraints may force scope changes | High | Medium | A4, A5 |
| R3 | The dashboard may feel too minimal compared with competitor expectations | Medium | Medium | A2, A6, A10 |
| R4 | The first slice may overfit to one use case and miss broader user needs | Medium | Medium | A2, A6, A11 |

## Expected Outputs

- Context document for StockDash
- Market research notes
- Compliance notes
- Technical feasibility notes
- Personas
- Architecture context
- Wireframes
- PRD for StockDash

## Constraints

| Type | Constraint |
|------|------------|
| Budget | To be determined during Explore |
| Resources | User is acting as sponsor / product owner; architect and lead engineer are TBD |
| Technical | .NET backend, React frontend, Finnhub market data integration |
| Compliance | Financial data licensing, disclosure, and usage limits require validation |

## Checkpoints

| Milestone | Criteria |
|-----------|---------|
| Phase 1 complete | Context, market, and feasibility questions documented |
| Phase 2 midpoint | Persona, compliance, and architecture direction validated |
| Phase 2 complete | First-slice product shape and technical boundaries agreed |
| Final milestone | PRD ready for Govern handoff |

## Document History

| Date | Change |
|------|--------|
| 2026-08-17 | Initial Explore Bundle created from the StockDash Signal |
