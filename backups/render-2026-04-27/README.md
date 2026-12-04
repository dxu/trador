# Render PostgreSQL Backup (2026-04-27)

Snapshot exported from the Render PostgreSQL 18.3 `trador` database before taking the Render deployment down.

## Contents

- `trador.dump` — Full `pg_dump -Fc` archive (all 12 tables and schema).
- `csv/historical_ohlcv.csv` — 49,980 OHLCV candles across 10 Kraken `/USD` pairs (`ADA`, `ATOM`, `AVAX`, `BTC`, `DOGE`, `DOT`, `ETH`, `LINK`, `SOL`, `XRP`), zero duplicate timestamps:
  - `1d`: 822 candles per coin (`2024-01-26` to `2026-04-26` UTC)
  - `1h`: 2,160 candles per coin (`2026-01-27` to `2026-04-26` UTC)
  - `5m`: 2,016 candles per coin (`2026-04-20` to `2026-04-27` UTC)
- `csv/data_ingestion_config.csv` — 30 feed configuration rows.
- `csv/bot_logs.csv` (8 rows), `csv/strategies.csv` (3 rows), `csv/bot_config.csv` (1 row) — Legacy tables from earlier versions.

## Restoring into PostgreSQL

```bash
createdb trador
pg_restore --no-owner --no-privileges -d trador backups/render-2026-04-27/trador.dump
```
