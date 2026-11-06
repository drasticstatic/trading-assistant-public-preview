# The desk database: `logs/db/perps.sqlite`

*The Perps desk's copy of the ARB desk's `docs/DATABASE.md` pattern (Nov 6, 2026). Read that page for the long form; this one says only what differs and how the two desks read each other.*

## What it is, and what it is not
- A SQLite file built by `scripts/db-load.py` from the raw JSONL logs (`logs/fortuna/raw/`, one file per day, SOP-PERPS-005), the two frozen monthly files, and the terminal's curated `state.json` (its `checkins`, `ledger`, `armed` and `positions` lists, reloaded whole whenever the file changes).
- **Git-ignored, never committed, rebuildable** (`--rebuild`). The JSONL is the source of truth; the raw folder is its own private repository.
- **Read-only to every pass and page.** Only the loader writes it. Nothing here places, changes or cancels anything.
- No secrets, no account IDs (the state lists carry the terminal's short keys: `comp`, `elite5k`, `select1k`).

## Commands
```sh
python3 -I scripts/db-load.py            # incremental
python3 -I scripts/db-load.py --check    # rows against lines; exit 1 on a mismatch
python3 -I scripts/db-load.py --stats
python3 -I scripts/db-load.py --rebuild  # fresh file; the old one becomes perps.sqlite.prev
```
Exit codes as the ARB loader: 0 ok, 1 mismatch, 2 nothing to read, 3 time limit, 75 another load holds the lock.

## Tables
Every table: `id, src, line, ts, day, <columns>, json, UNIQUE(src, line)`, indexed on `day` and `ts`.

| Table | Source | Columns worth querying |
|---|---|---|
| `listener_events` | `listener-events_*.jsonl` | `kind, feed, level, setup, text` (+ index on `feed, day`) |
| `perps_signals` | `perps-signals_*.jsonl` (+ the frozen Oct file) | `n_markets, n_alerts, n_armed, news_window` |
| `mfp_exec` | `mfp-exec_*.jsonl` (+ the frozen Oct file) | `kind, account, market, side, size, price, stop, tp, realized_pnl, fees, r, risk_usd, grade, order_id, position_id, idempotency_key, reason` |
| `scan` | `scan_*.jsonl` (optional) | `n_markets` |
| `macro_events` | `macro-events_*.jsonl` (FortunaMarketNews) | `event, country, impact, actual, forecast, previous, source, url, kind` |
| `checkins`, `ledger`, `armed`, `positions` | `state.json#<key>` | the public-safe shape the terminal shows |
| view `orders` | `mfp_exec` | one row per order idea: intent → fill → close, joined by `idempotency_key` |

## Three questions, ready to paste
```sql
-- every order idea with its outcome
SELECT intent_day, account, market, side, grade, risk_usd, fill_price, exit_price, r, realized_pnl, close_reason FROM orders ORDER BY intent_ts;
-- what woke the desk this week, by kind and feed
SELECT day, kind, feed, count(*) FROM listener_events WHERE day >= date('now', '-7 days') GROUP BY 1, 2, 3 ORDER BY 1, 4 DESC;
-- the no-trade record: armed setups that expired or voided
SELECT day, setup, feed, side, grade, status, note FROM armed WHERE status IN ('expired', 'void') ORDER BY day;
```

## Reading the ARB desk's database (and it reading ours)
No shared database yet: each desk keeps its own SQLite with the same conventions so one Postgres schema takes both later (ARB `ops-arbitrage/ROADMAP.md` stage 2). Until then, read-only cross-reads:
```sql
ATTACH DATABASE '/Users/christopherwilson/dappu/trading-bot_arbitrage_DAPPUv3_hardhat_UNI-CAKE/logs/db/arb.sqlite' AS arb;
SELECT day, count(*) FROM arb.opportunities GROUP BY day ORDER BY day DESC LIMIT 7;
```
Open with `sqlite3 'file:logs/db/perps.sqlite?mode=ro'` so a pass can never write by accident.

## Backup
Rebuildable, so the file itself needs no backup; the raw JSONL does. The fleet's backup procedure (ARB SOP-ARB-012, stage 2) covers it when it lands; this desk does not invent a second one.
