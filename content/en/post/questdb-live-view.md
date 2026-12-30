---
title: "QuestDB LIVE VIEW: Incrementally Maintained Aggregates Without Re-Computing Windows"
description: "QuestDB 10 adds LIVE VIEW, which incrementally maintains window-function queries over a WAL table and refreshes on every base commit. This post unpacks FLUSH EVERY, IN MEMORY, and START FROM, gives a rolling VWAP and a New-York-session stats example, and lists the query shapes rejected at creation plus the operations commands."
date: 2026-12-30
lastmod: 2026-12-30
slug: questdb-live-view
tags:
  - QuestDB
  - LIVE VIEW
  - Window Functions
  - Time-Series Aggregation
  - VWAP
categories:
  - In Practice
toc: true
---

# QuestDB LIVE VIEW: Incrementally Maintained Aggregates Without Re-Computing Windows

A live trading dashboard wants a 300-trade moving average and a rolling one-hour VWAP per symbol. The usual options both fall short:

- **window functions computed per query**: every `SELECT` replays the 300-row window. Fine ad hoc, painful under dashboard concurrency;
- **scheduled rollups** (`SAMPLE BY` into a bucket table): the bucket granularity is too coarse for per-trade updates.

QuestDB 10 adds a third object: the **LIVE VIEW**. It incrementally maintains a window-function query over a single WAL table — each commit on the base table refreshes the view — and you query the view exactly like a regular table. (It is currently beta; the supported SQL surface is deliberately narrow, and the limits are listed below.)

## 1. The syntax skeleton

```sql
CREATE LIVE VIEW trades_ma
FLUSH EVERY 1s
IN MEMORY 5s
PARTITION BY HOUR
START FROM NOW
AS
SELECT timestamp, symbol, price,
  avg(price) OVER (
    PARTITION BY symbol ORDER BY timestamp ROWS 300 PRECEDING
  ) AS moving_avg
FROM trades;
```

What the four pieces do:

| Clause | Meaning |
|---|---|
| `FLUSH EVERY 1s` (required) | how often computed rows are persisted to disk; it governs durability and crash-recovery time, not read freshness — a plain SELECT always sees the freshest computed rows. Minimum 100ms; default cap 60 minutes |
| `IN MEMORY 5s` | keeps the most recent 5 seconds of output in RAM for fresh reads; older data is served from disk. Must be at least `FLUSH EVERY` |
| `PARTITION BY HOUR` | partitioning of the view's disk tier; inherits the base table's scheme when omitted |
| `START FROM NOW / BEGINNING / '2026-04-01T00:00:00Z'` (required) | inclusive event-time boundary. `BEGINNING` runs a **resumable initial seed** over existing history, then keeps up with new commits |

The base table is a plain one:

```sql
CREATE TABLE trades (
  symbol SYMBOL,
  side SYMBOL,
  price DOUBLE,
  amount DOUBLE,
  timestamp TIMESTAMP
) TIMESTAMP(timestamp) PARTITION BY DAY;
```

## 2. Two shapes worth copying

**Rolling one-hour VWAP of buys** (a time-based `RANGE` frame plus a filter — sells neither appear in the view nor contribute to the window):

```sql
CREATE LIVE VIEW trades_buy_vwap_1h
FLUSH EVERY 1s
START FROM NOW
AS
SELECT
  timestamp, symbol, price,
  sum(price * amount) OVER w / sum(amount) OVER w AS vwap_1h
FROM trades
WHERE side = 'buy'
WINDOW w AS (
  PARTITION BY symbol ORDER BY timestamp RANGE '1' HOUR PRECEDING
);
```

**Session statistics from the New York open**: `ANCHOR DAILY '09:30' 'America/New_York'` resets the window at 09:30 Eastern every trading day (daylight-saving included) — trade sequence, session volume, EMA, VWEMA, and price change all restart at the open, and `lag` returns NULL on the first trade of each session. A bounded 20-trade SMA runs alongside without resetting:

```sql
CREATE LIVE VIEW trades_ny_session
FLUSH EVERY 1s
START FROM NOW
AS
SELECT
  timestamp, symbol, price,
  row_number() OVER s AS trade_seq,
  sum(amount) OVER s AS session_volume,
  avg(price, 'period', 20) OVER s AS ema20,
  avg(price, 'period', 20, amount) OVER s AS vwema20,
  price - lag(price) OVER s AS price_change,
  avg(price) OVER (PARTITION BY symbol ORDER BY timestamp ROWS 19 PRECEDING) AS sma20
FROM trades
WINDOW s AS (
  PARTITION BY symbol ORDER BY timestamp ANCHOR DAILY '09:30' 'America/New_York'
);
```

The anchor also accepts any deterministic expression: `ANCHOR EXPRESSION timestamp_floor('1h', timestamp)` resets every hour. Anchored windows must be **named** windows (not inline `OVER (...)`), partition directly by base-table columns, be referenced by at least one window function, and at most one anchored window is allowed per view.

## 3. Querying, operations, metadata

The view is just a table:

```sql
SELECT timestamp, symbol, vwap_1h
FROM trades_buy_vwap_1h
WHERE timestamp > now() - INTERVAL 1h;
```

Health checks and switches:

```sql
SELECT view_name, base_table_name, view_status, lag_seqtxn FROM live_views();

ALTER LIVE VIEW trades_ma SUSPEND WAL;   -- pause WAL refresh (troubleshooting/maintenance)
ALTER LIVE VIEW trades_ma RESUME WAL;    -- resume
DROP LIVE VIEW trades_ma;
```

`lag_seqtxn` is the commit sequence number the view lags the base table by; 0 means caught up, and `wal_tables()` lists views whose WAL apply is suspended.

## 4. What gets rejected at creation time

LIVE VIEW validates the whole query at `CREATE` time — a strength (no half-broken view, no deferred errors) and a constraint:

- a single WAL base table only; no JOINs, subqueries, CTEs, or regular views, and it cannot read another live view;
- the designated timestamp must be selected as a plain column under its own name — no aliasing, no computed value, no filtering on it in `WHERE`;
- at least one incrementally maintainable window function; frames that start at `UNBOUNDED PRECEDING` (or no frame clause) must be anchored;
- `PARTITION BY` keys cannot be VARCHAR/UUID/DECIMAL/BINARY/arrays — cast VARCHAR keys with `::symbol`;
- ranking functions (`row_number`, `rank`, `dense_rank`) are only allowed on anchored windows; `lead()` is unsupported, use `lag()`;
- `SAMPLE BY`, `GROUP BY`, `LATEST ON`, `DISTINCT`, `LIMIT`, non-deterministic functions (`now()` and friends), and bind variables are all rejected.

## 5. Pitfall list

1. **Write amplification**: smaller `FLUSH EVERY` means more frequent persistence; with a single-SYMBOL partition key every base commit is written separately (it enables cheap late-row repairs). If write throughput matters more than repairs, set `cairo.live.view.checkpoint.repair.sparse.publication.enabled` to `false` before creating the view.
2. **Beta surface**: multi-pass functions such as `percent_rank`, `cume_dist`, and `ntile` are not supported yet — keep them out.
3. **`START FROM NOW`** resolves the engine clock once, at creation time. It is not "from now on, forever fresh".
4. **Division of labor with rollups**: LIVE VIEW owns per-row windows (MA/VWAP/EMA); `SAMPLE BY` rollups own coarse buckets. They do not compete — a dashboard can use both.

## 6. Next steps

See this site's out-of-order writes post for how late rows fold into windows; keep coarse downsampling in `SAMPLE BY` rollups; server-side memory and refresh-worker settings live in the official live-views configuration page.
