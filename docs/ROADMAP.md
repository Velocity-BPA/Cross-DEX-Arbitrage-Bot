# Roadmap: from n8n prototype to a hosted service

Written 2026-12-19, after the [December 2026 audit](./AUDIT-2026-12.md). Work is tracked in Linear (team Velocity-bpa, project "Cross-DEX Platform").

## Direction

The product becomes **cross-venue price and spread intelligence**, not a bot that promises profits.

- Atomic DEX-to-DEX arbitrage on mainnet is taken by MEV searchers within the block. A 5-minute (or 30-second) poller cannot compete, and the October 2025 live data agrees: zero opportunities were profitable after costs.
- What people will pay for is the measurement: live spreads net of real costs, alerts when the net edge crosses their line, the history, backtests and an API.
- The service never holds funds or trades for anyone. Paper trading stays as a simulation tool.

## Architecture

| Concern | n8n edition | New |
|---|---|---|
| Runtime | n8n Cloud workflows | TypeScript service (Node 22): API, worker, web |
| Storage | Airtable (13 tables) | Postgres 17 + TimescaleDB |
| Quotes | REST polls every 5 min, made-up fallbacks | Simultaneous quotes at fixed notionals, stamped with block and time; a missing quote stays missing |
| Venues | Mainnet only | Mainnet plus Arbitrum and Base, where gas is small enough for spreads to survive |
| Costs | Hard-coded ETH price, fixed fees | Live base fee and ETH price, gas units per route, venue fees, impact at size, CEX taker and withdrawal fees |
| "ML" | Grid search on synthetic data | Measured net-edge distributions and a threshold backtest with a holdout. A model only once there are weeks of real data |
| Integrations | Everything in n8n | Self-hosted n8n (n8n.velobpa.com) for alerts and ops only, outside the core path |
| Hosting | n8n Cloud | Docker Compose on AWS at cross-dex.velobpa.com. The same Compose file is the white-label package |

## Phases

0. **Security and cleanup.** Rotate the leaked keys. Archive the n8n Cloud workflows and the Airtable data, marking synthetic rows.
1. **Foundation.** Repo, stack and host decisions; scaffold; host with TLS, backups and health checks.
2. **Data engine.** Quote ingestion, the cost model, net-edge detection. Regression tests for every audit finding.
3. **Product.** Paper-trading ledger, analytics and backtests, dashboard, alerts.
4. **Commercial.** Accounts, tenancy, billing. A data-licensing and legal review. A decision between hosted SaaS and white-label, based on measured running costs.
5. **Decommission.** Delete the n8n Cloud workflows and archive the Airtable base.

## Rules carried forward

- Never invent a price. A missing quote is reported as missing.
- Synthetic or test data is labelled at the row level and never mixed into metrics.
- Every figure shown to a user traces to stored rows.
- No secrets in code or exports. Use environment variables and secret stores only.
- No claims of returns in the product, the docs or marketing.
