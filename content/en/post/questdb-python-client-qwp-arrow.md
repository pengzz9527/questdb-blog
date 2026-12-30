---
title: "QuestDB 10 Python Client: Streaming Query Results into Pandas and Polars over QWP"
description: "The QuestDB 10 Python client speaks QWP (QuestDB Wire Protocol) over WebSockets: query results stream back as Arrow record batches, materialize with to_pandas or to_polars, consume big results in batches with iter_pandas, and Polars can read them without pyarrow. Covers connect strings, DataFrame ingestion, in_doubt retry semantics, and five common pitfalls."
date: 2026-12-30
lastmod: 2026-12-30
slug: questdb-python-client-qwp-arrow
tags:
  - QuestDB
  - Python
  - QWP
  - Arrow
  - Polars
categories:
  - Core Syntax
toc: true
---

# QuestDB 10 Python Client: Streaming Query Results into Pandas and Polars over QWP

Python's data plane is pandas and Polars. Before QuestDB 10, moving query results into a DataFrame meant the PostgreSQL wire protocol (psycopg2, row-by-row fetch) or the JSON REST endpoints — slow for wide results, or a memory bill you did not ask for. Since QuestDB 10 the official Python client speaks **QWP** (QuestDB Wire Protocol, a binary protocol over WebSocket): results arrive as **Arrow record batches**, no JSON serialization in between, and Polars can even consume them without installing pyarrow.

Prerequisites: Python 3.10+, QuestDB 10.0+.

```bash
python3 -m pip install -U questdb pandas   # add polars / pyarrow as needed
```

## 1. Connecting

```python
import questdb

db = questdb.connect("ws::addr=localhost:9000;")
# with auth and TLS:
db = questdb.connect("wss::addr=db.example.com:9000;username=admin;password=quest;")
# keyword form also works: questdb.connect(host="localhost", port=9000, tls=False, sender_pool_max=8)
```

The connect string only accepts the `ws::` / `wss::` schemes; the legacy ILP schemes (`http::`, `tcp::`) belong to the old Sender. `connect()` returns a process-level handle: create one per process, share it across threads, and each operation borrows a pooled connection.

## 2. Writing: row and dataframe paths

Events arriving one at a time go through a sender:

```python
from questdb import TimestampNanos

with db.sender() as sender:
    for sym, px, amt in [("ETH-USDT", 2615.54, 0.00044), ("BTC-USDT", 65432.10, 0.00120)]:
        sender.row(
            "trades",
            symbols={"symbol": sym},
            columns={"price": px, "amount": amt},
            at=TimestampNanos.now(),
        )
    sender.flush(wait=True)   # wait for the server's acknowledgement, not just local queuing
```

When the data already lives in a DataFrame, encoding whole columns in one pass is faster — that is `db.dataframe()`:

```python
import pandas as pd

df = pd.DataFrame({
    "symbol": pd.Categorical(["ETH-USDT", "BTC-USDT"]),
    "price": [2615.54, 65432.10],
    "amount": [0.00044, 0.00120],
    "timestamp": pd.to_datetime(["2025-01-01T00:00:00Z", "2025-01-01T00:00:01Z"]),
})

with questdb.connect("ws::addr=localhost:9000;") as db:
    db.dataframe(df, table_name="trades", symbols="symbol", at="timestamp")
```

`symbols=` declares which columns become SYMBOL type; `at=` names the designated timestamp column. Note that naive DataFrame timestamps are interpreted as UTC — do not rely on your machine's zone.

## 3. Reading: Arrow batches are the main event

```python
with db.query(
    "SELECT ts, symbol, price, amount FROM trades WHERE ts > now() - INTERVAL 1h",
    [],
) as result:
    df = result.to_pandas()        # materialize the whole result
```

Bind parameters use `$1`-style placeholders: `db.query("SELECT price FROM trades WHERE symbol = $1", ["AAPL"])`.

For results too big to hold, consume batch by batch so memory stays bounded:

```python
total = 0.0
with db.query("SELECT price, amount FROM trades", []) as result:
    for chunk in result.iter_pandas():
        total += (chunk["price"] * chunk["amount"]).sum()
```

Polars has two routes: `result.to_polars()` (buffers via pyarrow), or the pyarrow-free path — the client implements the Arrow C stream protocol, so `polars.from_arrow(result)` works directly:

```python
import polars as pl

with db.query("SELECT ts, symbol, price FROM trades LIMIT 1000", []) as result:
    out = pl.from_arrow(result)
```

Several queries in a row go through a reader lease: one fixed read connection, strictly sequential execution:

```python
with db.reader() as r:
    a = r.query("SELECT count() FROM t1").to_pandas()
    b = r.query("SELECT count() FROM t2").to_pandas()
```

## 4. Errors and idempotency

Every failure raises `QuestDBError`; dispatch on `e.code`, never on message text:

| Situation | Behavior |
|---|---|
| `flush(wait=True)` sees no progress | raises `FailoverRetry`; the rows are still queued — retry the wait, do not resend |
| mid-stream failover on `iter_*` / `polars.DataFrame(result)` | raises `FailoverWouldDuplicate`; discard partial state and rerun the query |
| one-shot materializers like `to_pandas()` | partial accumulation is transparently discarded and replayed; you get the complete result |
| ingestion failure with `e.in_doubt is True` | the row may already have been delivered — a blind retry can duplicate rows, so keep `DEDUP UPSERT KEYS` on the table |

## 5. Pitfall list

1. **Server version**: QWP requires QuestDB 10 or later. Newer clients against a 9.x server fail at the WebSocket upgrade with a protocol-version error.
2. **`to_pandas()` materializes everything**: do not point it at billion-row results; use `iter_pandas()` and reduce as you go.
3. **SYMBOL columns**: the Arrow form of symbol data is dictionary-encoded; `to_arrow().to_pandas()` wants a recent pyarrow. If you want plain pandas semantics, use the default `to_pandas()`.
4. **Shutdown semantics**: `close()` drains for five seconds best-effort and drops whatever is unconfirmed. Call `flush(wait=True)` before exit; configure `sf_dir` when unacknowledged rows must survive a process restart and replay under the same `sender_id`.
5. **The legacy ILP `Sender`** still ships for compatibility, but new code should live on QWP.

## 6. Next steps

See the official Polars integration page for deep workflows; Rust, Go, .NET, Java, and Ruby all have sibling QWP clients. For cross-language Arrow interop, look at the ADBC bridge. And when you are writing the queries themselves, the site's SQL cheatsheet is a useful bookmark.
