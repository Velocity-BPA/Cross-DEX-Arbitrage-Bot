# Legacy archive (VEL-736)

Archived 2026-12-19, before the n8n edition was decommissioned (VEL-749).

**Decommissioned 2026-12-24 (VEL-749):** the 21 "[Arbitrage]" workflows were deleted from n8n Cloud, and the Airtable base "Arbitrage Bot" was deleted (moved to Airtable's trash). The archive was checked first: all 21 workflow ids and node counts, and the 13 tables in the manifest. This archive and `legacy/` are now the only copies.

## Where things are

| What | Where |
|---|---|
| All 21 "[Arbitrage]" n8n Cloud workflows, keys redacted | [`legacy/n8n-cloud-export/`](../legacy/n8n-cloud-export/index.md) in this repo, and `n8n/` in the private archive bucket |
| The October 2025 repo copies | [`legacy/n8n-workflows/`](../legacy/n8n-workflows/) (unchanged) |
| Airtable data | Private S3 bucket `cross-dex-archive-<AWS account>` in us-east-1 (SSE-S3, versioned, public access blocked), under `airtable/` |
| Row counts and checksums | `airtable/manifest.json` in the bucket |

## What the Airtable archive holds

The base "Arbitrage Bot" is nearly empty today. On 2026-12-19, Real_Time_Monitor held 20 rows and the other 12 tables held none. The grid-view CSV exports John made on 17 Oct 2025 are the only full copy, so they are the archive of record.

| Folder | Source | Notes |
|---|---|---|
| `airtable/csv-2025-10-17/` | The 13 CSV exports of 17 Oct 2025 | Timestamps are US/Central at minute precision. Includes `Real_Time_Monitor.labelled.csv` with a `data_origin` column |
| `airtable/api-2026-12-19/` | Airtable API dump of 19 Dec 2026, one JSON file per table | Record ids, `createdTime` and field schema. 20 rows in Real_Time_Monitor; every other table is empty |

| Table | Rows (CSV, Oct 2025) |
|---|---|
| Real_Time_Monitor | 2,903 |
| Gas_Tracker | 16 |
| XRPL_Opportunities | 15 |
| Position_Limits | 14 |
| Opportunities | 3 |
| Executed_Trades | 3 |
| Exchange_Performance, Gas_Optimization, Risk_Management, ML_Thresholds | 1 each |
| Daily_Performance, Paper_Portfolio, Paper_Performance | 0 |

## Synthetic and live rows in Real_Time_Monitor

The "Historical Data Generator for ML" workflow wrote back-dated rows into the same table as the live monitor, with nothing to tell them apart.

**Rule (CSV):** a row is `synthetic` when its timestamp falls on :00 or :30. Otherwise it is `live`.

Why it holds:

- The generator wrote exactly two rows, one ETH/USDC and one WBTC/USDC, for each of 1,440 half-hour slots from 15 Sep 2025 19:00 to 15 Oct 2025 18:30 US/Central.
- The live monitor stamped rows with the minute it ran. None of the 23 live rows fell on :00 or :30.

**Rule (API dump):** `synthetic` when `createdTime` is more than an hour after the row's timestamp; the generator inserted its rows in one batch on 16 Oct 2025 at 03:00 UTC. On the 20 rows still in the base, this test and the :00/:30 test agree on every row (13 synthetic, 7 live).

| Slice | Rows | Median spread | Net profit > 0 | "Executed" |
|---|---|---|---|---|
| Synthetic | 2,880 | 0.03% | 39 | 6 |
| Live (15–17 Oct 2025) | 23 | −0.22% | 0 | 0 |

Every live row was skipped, with a net estimate of about −$28 to −$31. This corrects the first audit count (2,818 / 85), which used a looser date rule.

## Rules for using the archive

- Nothing here feeds the new platform's metrics.
- The 23 live rows may be loaded read-only into a `legacy` schema for reference (VEL-743).
- The synthetic rows stay in the archive.
