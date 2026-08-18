# StockDash Framing

**Signal:** [StockDash live stock dashboard opportunity](../../../signal/signals/20260817-stockdash-live-dashboard.md)
**Created:** 2026-08-17
**Explore Type:** Explore Readiness Check

## Problem Classification

| Dimension | Proposed | Description (Why) |
|-----------|----------|--------------------|
| Definition level | well-defined | The product shape is already clear: a simple, responsive dashboard for live stock prices, indicators, and watchlists. |
| Solution space | narrow | The stack, provider, and desired experience are already anchored, so this is about refining the first useful slice rather than inventing a new direction. |
| Novelty needed | incremental | The goal is to simplify and focus the experience, not to create a new market category. |
| Complexity | complicated | There are a few moving parts, but they are bounded and understandable. |
| User state | informed | The audience, comparator, and intent are already known. |
| Prior context | greenfield | There is no legacy system to constrain the design. |

## Method Routing

| Area | Recommendation | Why |
|------|----------------|-----|
| Primary method | Constraint Flip | The useful creative move is to ask what becomes possible if we simplify or invert the known constraints. |
| Supporting methods | Starbursting, quick analogies | Useful for surfacing non-obvious questions and contrasting StockDash with existing market tools. |
| Pathway | Flexibility to persistence | First widen the lens, then narrow toward practical product directions. |

## Framings Explored

| # | Framing | Type | Abstraction | Description (Why this framing) | Opens which search space? |
|---|---------|------|-------------|-------------------------------|--------------------------|
| 1 | Watchlist-first | Constraint flip | Medium | This framing centers the product on the smallest useful behavior: keeping track of the symbols that matter right now. It matters because it forces us to prioritize utility over feature count. | Simple saved-symbol flows, priority-based dashboard layout |
| 2 | Speed-over-depth | Constraint flip | Medium | This framing treats fast scanning as the main value, which fits the desire for quick market visibility better than deep analysis. It matters because it guides layout and interaction choices toward low friction. | Compact views, lightweight charts, rapid refresh patterns |
| 3 | Personal market briefing | Constraint flip | Medium | This framing turns StockDash into a short, readable market briefing instead of a trading workstation. It matters because it gives the product a clear identity against TradingView and similar tools. | Summary panels, calm dashboard composition, brief market signal cards |

## Selected Framing

**Selected framing:** Personal market briefing

**Why it was chosen:** It best captures the intended user experience: fast, simple, and easy to understand. It also leaves room for a focused first release without drifting into full trading-platform complexity.

## Constraints

### Hard Constraints

- Use Finnhub as the live market data provider
- Keep the experience responsive on desktop and mobile
- Avoid implying investment advice
- Respect data freshness, licensing, and rate-limit constraints

### Soft Constraints

- Keep the first release simple
- Make the dashboard easy to scan
- Stay meaningfully simpler than TradingView
- Preserve room for future expansion

## Success Criteria

- The framing leads to a clear product direction
- The framing supports a narrow, buildable first slice
- The framing differentiates StockDash from a full trading platform
- The framing remains consistent with the Signal and discovery baseline

