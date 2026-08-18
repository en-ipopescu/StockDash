# StockDash

A Dava.Flow Context Warehouse for coordinating StockDash, a web app that fetches live stock data from a free API and presents it in a polished dashboard experience.

> Agents: read [AGENTS.md](AGENTS.md) first. It is the authoritative root instruction for this warehouse; skills under `skills/<slug>/SKILL.md` are authoritative within their domain.

## Overview

StockDash is the Dava.Flow Context Warehouse for a calm, card-first live stock dashboard with a .NET backend proxying Finnhub and a React frontend for dashboard and detail views.

## Stack & Entry Points

Frontend: React
Backend: .NET
Data provider: Finnhub
Storage/cache: backend cache, implementation to be finalized with the codebase
Testing/build commands: not yet documented in this warehouse

## Getting Started

1. Open this folder in your IDE and say **`Let's Flow`** (or `/flow` / `$flow`).
2. Read [AGENTS.md](AGENTS.md) for rules, boundaries, and `dft` usage.
3. Browse the phase directories for context: `signal/`, `explore/`, `govern/`, `evolve/`.

## Where Things Live

- `AGENTS.md` — root instruction for humans and agents.
- `.flow/` — Turbine configuration (`config.toml`, `skills.toml`).
- `skills/` — installed Flow Skills; each has a `SKILL.md`.
- `signal/`, `explore/`, `govern/`, `evolve/` — phase-aligned context.
- `work/` — active task workflow (managed by `dft task …`).

## Tooling

Managed by Turbine (`dft`). See **Tooling** in [AGENTS.md](AGENTS.md) for the full command surface and `Taskfile.yml` integration.

## Contributing

- Use `dft task …` to create and move tasks; manage skills with `dft skills …`. Never edit `work/` stages by hand.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/); see **Commits & Branches** in [AGENTS.md](AGENTS.md) for the change-type table.

## License

<!-- Add your license information here.  The below is the default if no other license is available -->
© 2026 Endava (UK) Limited. All rights reserved.
Endava Confidential and Proprietary. May include Endava trade secrets.
Internal reference / reusable material.
Use is restricted to authorised persons on a need-to-know basis for approved Endava or project purposes.
Do not disclose outside authorised recipients except under applicable confidentiality obligations. See the LICENSE.md file in this repository.
