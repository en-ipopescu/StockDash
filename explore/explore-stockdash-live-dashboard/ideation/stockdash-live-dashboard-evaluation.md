# StockDash Evaluation

**Signal:** [StockDash live stock dashboard opportunity](../../../signal/signals/20260817-stockdash-live-dashboard.md)
**Framing:** Personal market briefing
**Date:** 2026-08-17

## Evaluation Criteria

| Criterion | What It Measures | Weight | Discovery Source |
|-----------|-------------------|--------|------------------|
| Impact | User value if this works | High | context.md, personas-stockdash.md |
| Feasibility | How hard it is to build | High | technical-feasibility.md |
| Novelty | How different it is from existing tools | Medium | market-research.md |
| Risk | Downside if it fails | Medium | context.md, regulatory-compliance.md |
| Alignment | Fit with the chosen framing and constraints | High | context.md, framing artifact |
| Persona Fit | Fit with validated users | High | personas-stockdash.md |
| Regulatory | Compliance fit | Pass/fail | regulatory-compliance.md |

## Batch Evaluation

### Batch 1: Core Dashboard Direction

| Candidate | Cluster | Impact | Feasibility | Novelty | Risk | Alignment | Persona Fit | Regulatory | Notes |
|-----------|---------|--------|-------------|---------|------|-----------|-------------|------------|-------|
| Card-first overview | 1 | H | H | M | L | H | H | Pass | Best match for the requested first screen |
| Drill-down detail | 2 | H | M | M | M | H | H | Pass | Gives the cards a useful destination |
| Market rhythm | 3 | M | M | M | M | H | M | Pass | Improves freshness and repeat usage but is not the core product |
| Trust/context | 4 | M | H | L | L | H | M | Pass | Important support layer, but not a primary concept |

## Bias Checks

- Anti-anchoring: pass. The first generated idea did not automatically win because the shortlist depends on the combination of overview and detail.
- Anti-fixation: pass. The shortlist spans overview, detail, and freshness rather than one repeated mechanic.
- Anti-availability: pass. The strongest ideas are not just the most familiar trading patterns.
- Sycophancy guard: pass. The shortlist follows the user-confirmed card-plus-detail direction, but does not collapse into only one screen pattern.

## Devil's Advocate

### Card-first overview

- Strongest objection: a card-based first screen can become too minimal and feel thin if it does not surface enough useful movement.
- Failure scenario: the dashboard looks nice but users open it once and do not feel compelled to return.
- Hostile stakeholder: an experienced trader who wants immediate depth and may dismiss the surface as too shallow.

### Drill-down detail

- Strongest objection: a detail view can quietly become the main product and pull complexity back in.
- Failure scenario: the app starts feeling like a full trading interface instead of a simple briefing tool.
- Hostile stakeholder: the sponsor, if the detail view starts to slow the first screen down.

### Market rhythm

- Strongest objection: freshness features can create technical and visual noise without adding enough core value.
- Failure scenario: the app becomes busy with state changes, refresh behavior, and move highlighting.
- Hostile stakeholder: a casual user who wants calm, predictable scanning instead of live motion everywhere.

### Trust/context

- Strongest objection: compliance and disclosure cues can be necessary but invisible to users unless handled carefully.
- Failure scenario: the product becomes polite but forgettable.
- Hostile stakeholder: the user, if the trust layer starts to dominate the interface.

## Shortlist

| Rank | Candidate | Why it makes the cut |
|------|-----------|----------------------|
| 1 | Card-first overview | Best expression of the requested first screen and strongest alignment with the framing |
| 2 | Drill-down detail | Essential complement that makes the cards useful rather than decorative |
| 3 | Market rhythm | Adds the “live” feeling that keeps the product from becoming static |

## Next Step

Refine the three shortlisted directions into concrete product concepts:

- Card-first overview
- Drill-down detail
- Market rhythm

## Enrichment Log

| Date | Update |
|------|--------|
| 2026-08-17 | Evaluated four ideation clusters and shortlisted three directions for refinement |

