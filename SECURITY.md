# Security

## Reporting

Email john@velobpa.com. Don't open a public issue for a vulnerability or an exposed secret.

## Secrets

- No API keys, tokens, passwords or base IDs in code, workflow exports or docs. Use environment variables or n8n credentials.
- Before committing an n8n export, search it for `apikey`, `Authorization`, `OK-ACCESS`, `SECRET` and `PASSPHRASE`.
- A key that reached git history counts as leaked, even after it is deleted. Rotate it.

## Known incident

October 2025: an Etherscan API key was committed in `Cross-DEX Arbitrage Monitor.json`. On 2026-12-19 it was removed from the files and revoked at Etherscan, and a new key was issued and stored in AWS Secrets Manager. The old key in git history no longer works.

The live n8n Cloud copy of the workflow also held an OKX API key, secret and passphrase, and a 1inch API token. These were never in this repo's files: the committed copy had them blank. On 2026-12-19:

- The OKX exchange API key (read-only) was deleted.
- The 1inch key was regenerated, which revoked the old one.
- Every key in the n8n Cloud workflows was replaced with a `YOUR_*` placeholder.
