---
title: "QuestDB's PostgreSQL Wire Protocol: Querying Time Series with psql and pandas"
description: "QuestDB's port 8812 speaks the PostgreSQL wire protocol, so psql, pandas, and JDBC connect without special drivers. A copy-paste Docker command, psql sessions, a psycopg2 + pandas pull of a tick table, a Java JDBC connection string, and the five limits of the PG protocol on QuestDB: OFFSET, writes, transactions, parameter binding, and meta commands."
date: 2026-12-20
lastmod: 2026-12-20
slug: questdb-postgres-wire-protocol
tags:
  - QuestDB
  - PostgreSQL wire protocol
  - psql
  - pandas
  - JDBC
categories:
  - Getting Started
toc: true
---

# QuestDB's PostgreSQL Wire Protocol: Querying Time Series with psql and pandas

The most underrated trait of QuestDB: port **8812 speaks the PostgreSQL wire protocol**. Concretely, psql, psycopg2, the standard `postgresql` JDBC driver, DBeaver, and Grafana's Postgres data source all work out of the box, with no vendor-specific query driver to install. This post walks the whole chain, one copy-paste command to boot a database through psql, pandas, and JDBC, and closes with the five boundaries where the PG protocol on QuestDB diverges from a real Postgres server.

## Boot a QuestDB that exposes the PG port

```bash
docker run -ti --rm --name questdb \
  -e QDB_PASSWORD=quest \
  -p 8812:8812 \
  -p 9009:9009 \
  questdb/questdb:latest
```

Port 8812 is the PG wire endpoint; 9009 is the ILP write endpoint. The default user is `admin`; the password comes from `QDB_PASSWORD` (leave it unset only in throwaway environments).

Install a psql client (client only, no Postgres server needed):

```bash
sudo apt install -y postgresql-client
psql -h 127.0.0.1 -p 8812 -U admin -d qdb
```

`qdb` is the default database name. You get an ordinary psql session, and time-series-specific syntax works inside it:

```sql
CREATE TABLE ticks (
    sym SYMBOL,
    px DOUBLE,
    sz DOUBLE,
    ts TIMESTAMP
) TIMESTAMP AS ts, SYMBOL INDEX 'sym_idx';

SELECT sym, px FROM ticks LATEST ON ts BY sym;
```

`LATEST ON ts BY sym` and `SAMPLE BY 1h` are QuestDB SQL dialect, not client extensions, so they run verbatim through the PG protocol channel.

## pandas: pull a tick table into a DataFrame

On the analytics side, treat QuestDB as "Postgres that understands a time-series dialect":

```python
import pandas as pd
import psycopg2

conn = psycopg2.connect(
    host="127.0.0.1",
    port=8812,
    user="admin",
    password="quest",
    dbname="qdb",
)

sql = """
    SELECT ts, sym, px, sz
    FROM ticks
    WHERE ts >= now() - 7d
    SAMPLE BY 5m
"""
df = pd.read_sql(sql, conn)
print(df.head())
print(df.groupby("sym")["px"].count())
```

`SAMPLE BY 5m` compresses a week of ticks into 5-minute bars before pandas ever sees the data, which keeps the DataFrame small. SQLAlchemy works the same way:

```python
from sqlalchemy import create_engine, text

engine = create_engine("postgresql+psycopg2://admin:quest@127.0.0.1:8812/qdb")
df2 = pd.read_sql(text("SELECT sym, AVG(px) AS avg_px FROM ticks GROUP BY sym"), engine)
```

## Java and Spring: plain JDBC

Use the standard postgresql driver with this connection string:

```
jdbc:postgresql://127.0.0.1:8812/qdb
```

```java
import java.sql.*;

public class Main {
    public static void main(String[] args) throws Exception {
        Class.forName("org.postgresql.Driver");
        try (Connection c = DriverManager.getConnection(
                "jdbc:postgresql://127.0.0.1:8812/qdb", "admin", "quest")) {
            try (Statement s = c.createStatement();
                 ResultSet rs = s.executeQuery(
                     "SELECT sym, LATEST px AS last_px FROM ticks LATEST ON ts BY sym")) {
                while (rs.next()) {
                    System.out.println(rs.getString(1) + " " + rs.getDouble(2));
                }
            }
        }
    }
}
```

In Spring Boot, point `spring.datasource.url` at the same string, keep `org.postgresql.Driver` as the driver, and MyBatis/JPA query code carries over unchanged.

## Five boundaries to know before you build on this

1. **No OFFSET.** The PG-compatible layer does not implement `OFFSET`; paginate with time windows (`ts > last_ts_of_previous_page`) or `LATEST ON`. BI tools that auto-generate `OFFSET` pagers will hit errors.
2. **Writes do not go through the PG port.** 8812 is a query channel. `INSERT` works but is slow; bulk ingestion belongs on ILP port 9009 (see our ILP ingestion guide) or `COPY FROM STDIN`. `pandas.DataFrame.to_sql` pointing at QuestDB is the wrong tool.
3. **No Postgres-style transactions.** Statements take effect independently; `BEGIN/COMMIT` does not give you cross-statement atomicity, so do not port two-phase-commit assumptions from app layers.
4. **Parameter binding is limited.** Server-side support for `$1` placeholders is partial; bind values on the client (psql variables, JDBC `setString` prepared statements) or inline the constants.
5. **Meta commands are incomplete.** `SELECT`, `CREATE TABLE`, `ALTER TABLE`, and `DROP` run fine, but directory-heavy `\` commands that expect full PG system catalogs return thin data. Use `SHOW COLUMNS FROM ticks` or `information_schema.columns` for schema introspection.

## Grafana and two production notes

Grafana's Postgres data source is the laziest consumer of this chain: choose PostgreSQL, host `127.0.0.1`, port `8812`, database `qdb`, credentials from QuestDB, and time-series panels work immediately. If your timestamp column is named `ts` instead of `time`, point the query editor's time column at `ts` manually.

In production, settle two things early. The PG endpoint's concurrent connection ceiling is small (dozens by default), so Grafana plus BI plus applications already share it; if you genuinely need pooling, put PgBouncer in front of 8812 rather than expecting QuestDB to pool for you. And treat this channel as read-only: "write alert state back via JDBC" belongs in your business database, not QuestDB.

## Where to go next

- Query performance: `EXPLAIN ANALYZE` in our query tuning guide.
- High-throughput writes: the ILP ingestion guide and the ILP high-concurrency tuning guide.
- Visualization: Grafana's Postgres data source pointed at `127.0.0.1:8812`, covered in the zero-cost Grafana IoT dashboard post.

*Verified on QuestDB latest (Docker, Linux amd64). PG wire details evolve with releases; official docs are authoritative. QuestDB is a trademark of its owner; this site is an independent technical community, not official.*
