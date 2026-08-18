# Architecture Context

**Signal:** [StockDash live stock dashboard opportunity](../../signal/signals/20260817-stockdash-live-dashboard.md)
**Status:** Active
**Created:** 2026-08-17

## Architecture Landscape

StockDash is a new web application rather than an inherited legacy system. The current architecture context is therefore a thin-product baseline:

- React frontend
- .NET backend
- Finnhub integration for market data
- Responsive dashboard UI

## Architecture Drivers

| Driver | Importance | Notes |
|--------|------------|-------|
| Fast market visibility | High | The product value depends on quick scanability |
| Rate-limit aware data access | High | Finnhub usage must stay within limits |
| Simple user experience | High | The product should stay lighter than TradingView |
| Safe secret handling | High | API keys must stay off the client |
| Responsive display | High | Web dashboard must work well on common devices |

## Bounded Contexts

| Context | Responsibility | Notes |
|---------|----------------|-------|
| Market Data | Fetch and normalize provider data | Finnhub-facing integration |
| Dashboard View | Present live prices, indicators, and watchlists | Frontend rendering and interaction |
| User Preferences | Optional future context | Not required for the first slice |

## Integration Shape

- The backend should likely proxy Finnhub requests.
- A small service layer can shape provider data into dashboard-friendly models.
- The frontend should consume product-owned endpoints rather than call Finnhub directly.

## Architecture Notes

- This is a first-slice architecture, not a full enterprise platform.
- Keep the integration boundary narrow.
- Prefer a design that can be expanded later without reworking the dashboard experience.

## Enrichment Log

| Date | Update |
|------|--------|
| 2026-08-17 | Captured initial architecture context for a new React + .NET dashboard backed by Finnhub |
