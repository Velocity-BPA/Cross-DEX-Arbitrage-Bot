# Cross-DEX Arbitrage Bot

Cross-venue crypto price and spread monitoring. It compares Uniswap, SushiSwap, 1inch, OKX DEX and Kraken, and reports the spread net of gas, fees and slippage. Paper trading only. Nothing here holds funds or trades.

## Status (December 2026)

**The n8n edition in this repo is retired and is being rebuilt.** An [audit](docs/AUDIT-2026-12.md) found the following:

- A test node that injects an artificial spread sits in the live path.
- Missing prices are replaced with made-up ones.
- 97% of the stored data is synthetic, and the ML threshold was trained on it.
- On the real data collected (Oct 2025), no opportunity was profitable after costs.

The workflows have been inactive since October 2025. The rebuild plan is in [docs/ROADMAP.md](docs/ROADMAP.md): a TypeScript service with Postgres, hosted at cross-dex.velobpa.com.

> [!WARNING]
> An Etherscan API key was committed to this repo in October 2025 and is still in git history. It has been removed from the files and is being rotated. Treat any key you find in history as revoked.

## Repository layout

| Path | Contents |
|---|---|
| `docs/AUDIT-2026-12.md` | What the n8n edition does, what is broken, what to keep |
| `docs/ROADMAP.md` | Direction, target architecture, phases |
| `legacy/n8n-workflows/` | The eight n8n workflow exports (Oct 2025) and their testing guide, with placeholders where keys were |

## The legacy n8n edition

The workflows run on n8n with Airtable as storage.

| Workflow | Trigger |
|---|---|
| Cross-DEX Arbitrage Monitor | Every 5 minutes |
| Portfolio Risk Manager | Every 5 minutes |
| Gas Threshold Optimizer | Every 15 minutes |
| Exchange Performance Analyzer | Every 4 hours |
| Daily Performance Aggregator | Daily, 23:59 |
| ML Threshold | Manual |
| Historical Data Generator for ML Training | Manual. Writes **synthetic** data. |
| Advanced Dashboard | Webhook |

If you import them for study:

1. Remove the "Test Calculate Arbitrage" node, or set its `TEST_MODE` to `false`.
2. Delete the fallback prices in "Parse Uniswap Price" and the 1inch parsers.
3. Don't run the Historical Data Generator against a base you also use for live data.
4. Use n8n credentials for every key. Don't use the `YOUR_…` placeholders in nodes.

The audit lists the other known defects.

## Documentation

Project documentation lives in Notion: [Velocity-BPA — Cross-DEX Arbitrage Bot Suite](https://www.notion.so/Velocity-BPA-Cross-DEX-Arbitrage-Bot-Suite-32b4035692b980f189cefe843421fd69).

## Disclaimer

For research and education only. Nothing here is financial advice. Crypto trading carries risks that include total loss, smart-contract failure, MEV competition and exchange outages. Past or simulated results say nothing about future results.

## License

MIT. See [LICENSE](LICENSE).
