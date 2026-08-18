# Problem Capture

## Problem Statement
StockDash is solving the gap between complex trading platforms and the need for a calm, fast way to check live stock data on the web.

Current state:
- There is no shipped StockDash experience yet.
- Users do not have a simple dashboard for quick market visibility.
- The dashboard data strategy still needs to stay inside Finnhub's free-tier usage plan.

Desired state:
- A responsive React dashboard that shows compact stock cards with only the essentials: company name, ticker abbreviation, and icon if available.
- A symbol detail view that can surface richer market data whenever it is available.
- A graph that can show the selected date range from the beginning of the available history.

Business driver:
- The product should give users fast access to market information without the noise of a full trading terminal.
- The refresh cadence must be chosen so the app stays within Finnhub's free tier rather than forcing a paid plan too early.

Refresh-rate calculation:
- Finnhub's official free plan limit is 60 API calls per minute. https://finnhub.io/pricing
- If the overview shows one live data request per card, the hard ceiling for a full refresh is `60 / card_count` refreshes per minute.
- For an initial 10-card dashboard, that means a minimum interval of 10 seconds to stay within the free tier.
- To leave headroom for retries, detail-view requests, and other background calls, the recommended default is a 15-second dashboard refresh for an initial 10-card grid, with the interval increased automatically if the visible symbol count grows.

## Stakeholders
- Sponsor / product owner: defines the product direction and approves scope.
- End users: people who want a quick, readable view of the stock market.
- Engineering team: builds the React frontend and .NET backend.
- Finnhub / provider integration: source of live market data and rate-limit constraints.

## Affected Components
- [ ] Manager
- [x] Server
- [x] App
- [x] Cross-cutting

## Initial Questions
- [ ] What exact symbol count will the first dashboard screen support by default?
- [ ] Which detail-view metrics should be prioritized first when data is available?
- [ ] How should the backend adapt the refresh interval if the visible card count changes?
- [ ] Which historical range should be the default graph start point when the user opens a symbol?

## Existing Context
- [Signal seed: 20260817-stockdash-live-dashboard](../signal/signals/20260817-stockdash-live-dashboard.md)
- [Epic index: stockdash-epic-index](../explore/epics/stockdash-epic-index.md)
- [HLD: stockdash-live-dashboard-hld](../explore/hlds/stockdash-live-dashboard-hld.md)
- [PRD: stockdash-live-dashboard-prd](../explore/prds/stockdash-live-dashboard-prd.md)
- [Finnhub pricing](https://finnhub.io/pricing)
