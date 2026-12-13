---
title: "QuestDB REST / HTTP API: Query Time Series Without a Client via curl and Python"
description: "Want to pull time-series results from a browser, a script, or a backend without opening a SQL client or installing a driver? QuestDB ships a REST/HTTP API: run SQL on port 9000 and get JSON back, upload CSV via /imp, with basic auth and fmt=json. Full curl and Python wiring examples, JSON structure, auth, and five integration gotchas."
date: 2026-12-13
lastmod: 2026-12-13
slug: questdb-rest-http-api
tags:
  - QuestDB
  - REST API
  - HTTP
  - Python
  - Data Ingestion
categories:
  - Practical
toc: true
---

# QuestDB REST / HTTP API: Query Time Series Without a Client via curl and Python

The usual way to consume time-series data is: engineers watch a Grafana dashboard, but sometimes you want to grab results from a script, a backend endpoint, or even a browser address bar. Opening a SQL client for that is awkward. QuestDB ships a REST / HTTP API on port 9000 (HTTP): you send SQL, it returns JSON; you upload a CSV, it ingests it for you. The whole path works with plain `curl` and a standard HTTP client — no database driver to install.

## 1. What entrypoints exist

The main HTTP entrypoints:

| Entrypoint | Method | Purpose |
|---|---|---|
| `/api/v1/sql/execute?query=...` | GET | Run a SQL statement, return a JSON result set |
| `/exec` | POST | Run a SQL statement and return results (historical alias, same usage) |
| `/imp` | POST | Upload a CSV to import data |

Responses default to a human-readable table shape; add `fmt=json` to get structured JSON you can parse in code.

## 2. Query with curl

The basic query — GET, with the SQL in a URL-encoded `query` parameter:

```bash
curl -G \
  --data-urlencode "query=SELECT timestamp, price FROM trades LIMIT 2;" \
  --data-urlencode "count=true" \
  http://localhost:9000/api/v1/sql/execute
```

On HTTP 200 the body looks like this:

```json
{
  "query": "SELECT timestamp, price FROM trades LIMIT 2;",
  "columns": [
    { "name": "timestamp", "type": "TIMESTAMP" },
    { "name": "price", "type": "DOUBLE" }
  ],
  "timestamp": 0,
  "dataset": [
    ["2024-01-01T00:00:00.000000Z", 142.5],
    ["2024-01-01T00:00:01.000000Z", 142.75]
  ],
  "count": 2
}
```

`columns` carries names and types, `dataset` is a two-dimensional array (rows × columns), `count` is the row count. To get timing, add `timings=true` and the response gains `timings: { compiler, count, execute }`.

With auth enabled, just add basic auth:

```bash
curl -G --data-urlencode "query=SELECT 1;" \
  -u "my_user:my_password" \
  http://localhost:9000/api/v1/sql/execute
```

## 3. Ingest CSV with /imp

Prefer not to write ILP? Drop a CSV table straight in:

```bash
curl -F data=@weather.csv \
  'http://localhost:9000/imp?overwrite=true&name=new_table&timestamp=ts&partitionBy=MONTH'
```

When uploading programmatically, parse the response as JSON by adding `fmt=json`:

```json
{
  "status": "OK",
  "location": "new_table",
  "rowsRejected": 0,
  "rowsImported": 3,
  "header": false,
  "columns": [
    { "name": "col1", "type": "SYMBOL", "size": 4, "errors": 0 },
    { "name": "col2", "type": "DOUBLE", "size": 8, "errors": 0 }
  ]
}
```

If `rowsRejected` is non-zero, look at which column has `errors` in `columns` — it is usually a timestamp-format or type mismatch.

## 4. Integrate from Python

For backend scripts, one `requests` call does it:

```python
import requests

host = "http://questdb-host:9000"
sql  = ("SELECT symbol, count() AS cnt FROM trades "
        "WHERE ts > now() - INTERVAL '1h' LATEST ON ts PARTITION BY symbol")

r = requests.get(f"{host}/api/v1/sql/execute", params={"query": sql})
r.raise_for_status()
for row in r.json()["dataset"]:
    print(row)
```

Long SQL, or SQL with newlines and non-ASCII, is safer over POST:

```python
import requests

host = "http://questdb-host:9000"
sql  = "SELECT count() FROM trades WHERE ts > now() - INTERVAL '1h'"

r = requests.post(f"{host}/exec", params={"query": sql}, auth=("my_user", "my_password"))
rows = r.json()["dataset"]
```

## 5. Picking one of three data channels

QuestDB actually gives you three paths in and out: REST/HTTP, ILP, and the PostgreSQL wire protocol. Choosing the wrong channel is the most common performance mistake.

| Channel | Port | Good for | Not good for |
|---|---|---|---|
| REST/HTTP | 9000 | ad-hoc queries, scripts, small CSV imports | high-throughput real-time writes |
| ILP | 9009 | high-throughput streaming / batch writes | read queries |
| PG wire | 8812 | psql, Grafana, ORM, complex SQL | bulk loading |

Three rules:

1. **Writes go over ILP; reads go over PG or REST.** ILP is a pure write channel (Line Protocol) with no query capability. The moment you think "write time-series data," the first reflex should be 9009, not 9000.
2. **REST is the light-read channel.** One-shot calls from a script or backend are fine over REST; for frequent interactive exploration, use Grafana or psql over the PG wire — do not loop REST.
3. **CSV import is a one-shot migration tool.** `/imp` fits bulk historical loads; real-time streams always go over ILP. Do not POST CSVs in a loop.

With these three, "which port to hit" stops being a guess.

## 6. Five integration gotchas

1. **GET puts the SQL in the URL, which has a length limit.** Long queries, or big `SAMPLE BY` templates, should go over POST — do not force them through `--data-urlencode`.
2. **There is no auth by default; isolation is the network.** In production, enable basic auth and keep port 9000 inside your VPC/security group; never expose it to the public internet.
3. **REST is for reads, not for high-volume writes.** High-throughput ingestion goes through ILP (9009); `/imp` is only for one-shot bulk CSV loads, not real-time streams.
4. **`/imp` timestamp format must match the schema.** A non-zero `rowsRejected` is usually a timestamp-pattern or type mismatch — verify the format with `toTimestamp` first.
5. **`fmt=json` is what makes it parseable.** The default response is human-oriented; remember to add this parameter in scripts, otherwise you end up splitting table text.

## 7. Next steps

The REST API solves "light queries + light imports." For interactive exploration, install the official QuestDB driver in Grafana and write SQL in the browser (see *Zero-cost: QuestDB + Grafana for an IoT sensor dashboard*). For programmatic high-speed writes, use ILP or the Python client (see *QuestDB Python Client in Practice*). To understand slow queries, use `EXPLAIN` (see *QuestDB Query Tuning*). The three paths each cover a segment; together they form the full "write → query → visualize" chain.
