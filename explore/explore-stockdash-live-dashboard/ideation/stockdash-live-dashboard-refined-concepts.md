# Ideation Refined Concepts: StockDash live stock dashboard opportunity

## Session Summary

- **Signal**: [StockDash live stock dashboard opportunity](../../../signal/signals/20260817-stockdash-live-dashboard.md)
- **Problem**: A simple, responsive web dashboard for quick stock-market visibility
- **Framing used**: Personal market briefing
- **Methods used**: Constraint flip, transform-oriented stimulation
- **Total ideas generated**: 33
- **Clusters formed**: 4
- **Candidates evaluated**: 3
- **Concepts refined**: 2
- **Loops completed**: 0
- **Fixation interventions**: 3

## Discovery Evidence Used

- **Context baseline**: StockDash is intentionally simpler than TradingView, with a first slice focused on live prices, indicators, and watchlists.
- **Market research**: There is room for a lighter-weight stock dashboard aimed at users who want fast access without trading-platform complexity.
- **Technical feasibility**: React frontend, .NET backend, and Finnhub integration can support a responsive dashboard if rate limits and caching are handled carefully.
- **Regulatory compliance**: Stock data freshness, provider terms, disclosure language, and accessibility must be handled explicitly.
- **Personas**: Casual market watchers and active retail investors both want fast market visibility, while the personal user wants quick lookup.

## Refined Concepts

### Concept 1: Watchlist Briefing Cards

#### Description

StockDash opens with a calm grid of cards, each card representing a watched symbol or a pinned market item. The card shows the minimum useful summary: price, change, and a small trend signal. Users can scan multiple symbols quickly without dealing with the weight of a full trading platform.

Clicking a card opens a detail view for that symbol. The detail experience is intentionally richer than the dashboard, showing a graph, more complete market metrics, and enough context to answer “what is happening now?” without making the main screen noisy.

This concept is the clearest expression of the requested interaction model: generic cards on the dashboard, with depth available on demand.

#### Mechanism

- Dashboard surface: card grid for watchlist symbols
- Interaction: tap or click a card to open detail view
- Detail surface: graph plus supporting metrics
- Layout principle: overview first, detail second

#### Value Proposition

- Casual market watchers get a fast, readable overview
- Active investors get quick symbol comparisons without losing depth
- The personal user gets a simple way to check market data fast

#### Key Differentiator

The product is calmer and less feature-dense than TradingView, while still giving a real chart-backed detail experience when the user wants it.

#### Constraints Addressed

- **Hard constraints met**: Finnhub data source, responsive UI, non-advice positioning, rate-limit awareness
- **Soft constraints met**: simple first release, easy scanning, simpler than TradingView
- **Constraints NOT met**: full trading features, advanced charting parity, portfolio accounting

### Concept 2: Drill-Down Symbol Detail

#### Description

The dashboard is the starting point, but the symbol detail view is where the app proves its usefulness. A tapped card opens a focused panel or page that combines the graph with price, movement, range, and other key metrics. The point is not to mimic a trading terminal; it is to give users the deeper context they expect after seeing a summary card.

This concept keeps the overview light while making sure the product still feels substantial when a user wants to know more. It also provides the natural place for any trust note, data source disclosure, or freshness indicator.

#### Mechanism

- Dashboard summary cards route into a symbol detail experience
- Detail view prioritizes graph, movement, and metric context
- Supporting trust and disclosure information sits close to the data

#### Value Proposition

- Users get the “why” behind a movement, not just the headline number
- The product remains useful even for users who check only one or two symbols
- The UI stays clear because depth is isolated away from the overview surface

#### Key Differentiator

Instead of compressing everything into one dashboard, StockDash separates scanning from inspection, which keeps the first screen clean and the deeper screen genuinely useful.

#### Constraints Addressed

- **Hard constraints met**: responsive design, disclosure needs, provider-term visibility, accessibility
- **Soft constraints met**: calm experience, quick scanning, simpler than a trading platform
- **Constraints NOT met**: advanced comparative analysis, full terminal-style workflows

## Risk and Assumption Analysis

### Concept 1: Watchlist Briefing Cards

| Risk | Likelihood | Impact | Mitigation | Discovery Source |
|------|------------|--------|------------|------------------|
| Cards feel too thin or decorative | Medium | High | Keep the summary metrics genuinely useful and pair them with strong detail views | context.md, market-research.md |
| The watchlist-first model is not compelling enough | Medium | High | Validate with the casual watcher persona and personal user use case | personas-stockdash.md |
| Too much information gets crammed into each card | Medium | Medium | Limit each card to a small, consistent metric set | technical-feasibility.md |

### Concept 2: Drill-Down Symbol Detail

| Risk | Likelihood | Impact | Mitigation | Discovery Source |
|------|------------|--------|------------|------------------|
| Detail view drifts toward a trading terminal | Medium | High | Keep the detail layout focused on symbol context, not full platform features | market-research.md, context.md |
| The graph becomes the only interesting part | Medium | Medium | Pair the graph with movement metrics and short contextual cues | technical-feasibility.md |
| Compliance/disclosure text interrupts the experience | Low | Medium | Keep disclosures small, consistent, and near the data source note | regulatory-compliance.md |

## Assumptions

| Assumption | Status | Consequence if wrong | Validation Method |
|------------|--------|----------------------|-------------------|
| Users want a lighter dashboard more than a richer trading platform | Untested | The product could under-deliver on expected value | Market validation during Explore |
| Watchlist cards are the right first surface | Partially validated | The dashboard may not feel immediately useful | Prototype review with the personas in mind |
| The detail view can remain simple while still being informative | Untested | The product could become cluttered | Wireframe review and feasibility check |
| Finnhub data plus basic caching is enough for the first slice | Partially validated | The experience may lag or feel incomplete | Technical feasibility follow-up |

## Next Steps

1. Validate the first screen layout with simple card sketches.
2. Prove that the symbol detail view can show useful data without becoming noisy.
3. Confirm which metrics belong on the card versus the detail view.
4. Carry the selected direction into Solution Design as the primary UX path.

## Concept Comparison

| Dimension | Concept 1 | Concept 2 |
|-----------|-----------|-----------|
| Impact | High | High |
| Feasibility | High | Medium |
| Novelty | Medium | Medium |
| Risk | Medium | Medium |
| Time to validate | Short | Short |
| Key assumption | Cards are enough to make the first screen useful | Detail view can remain simple without turning into a terminal |

## Steering Team Decision

- **Selected for pursuit**: Watchlist Briefing Cards + Drill-Down Symbol Detail
- **Rationale**: Together they match the user's requested interaction model and preserve the product's calm, simple identity.
- **Immediate next step**: Use the paired concepts to seed Solution Design, especially dashboard layout and detail-view behavior.

## Solution Design Seeding

- **Experience design direction**: Card-first dashboard with click-through symbol detail
- **Architecture implications**: A backend that can serve summary cards and richer symbol detail efficiently
- **Risk areas**: Card density, detail-view clutter, provider-rate limits, disclosure handling
- **User flow implications**: Dashboard scan -> card open -> graph and detail inspection
- **Open questions for Solution Design**: Which metrics belong on the card, which belong in detail, and how much context is enough?
- **Discovery outputs**: context.md, market-research.md, technical-feasibility.md, regulatory-compliance.md, personas-stockdash.md

## Connection to Step 4 (Solution Design)

| Ideation Output | Solution Design Input |
|----------------|----------------------|
| Selected concepts | Direction for experience design |
| Problem classification | Enriches architecture decisions |
| Assumptions from concepts | Added to risk register |
| Technical exploration areas | Focuses HLD and ADR creation |
| Risk analysis from concepts | Seeds risk register |
| Concept mechanisms | Informs user flows and wireframes |
| Constraints analysis | Feeds into feasibility assessment |
| Discovery outputs | Inform Solution Design decisions |

**Ideation also enriches Discovery artifacts retroactively:**
- `context.md` - Assumptions Catalogue updated with concept assumptions
- `discovery.md` - Ideation artifact paths added as enrichment log entry

