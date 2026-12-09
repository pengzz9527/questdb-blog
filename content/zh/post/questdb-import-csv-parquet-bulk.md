---
title: "CSV 与 Parquet 历史数据批量导入 QuestDB 实战"
description: "QuestDB 批量导入历史数据实战：COPY FROM 走 CSV 通道、read_parquet 加 INSERT INTO 走 Parquet 通道，含 Docker 卷挂载配置、分区并行导入原理、时间戳格式与 ON ERROR 模式、导入后行数与时间范围校验，以及 COPY 默认关闭、非空表限制等常见坑。"
date: 2026-12-09
lastmod: 2026-12-09
slug: questdb-import-csv-parquet-bulk
tags:
  - QuestDB
  - CSV 导入
  - Parquet
  - 入门
  - 数据迁移
categories:
  - 入门
toc: true
---

# CSV 与 Parquet 历史数据批量导入 QuestDB 实战

手里有五年 tick 或者三年传感器数据，躺在 CSV 和 Parquet 文件里，现在要搬进 QuestDB。一行行走 ILP 写？写几亿行写到天荒地老。QuestDB 给批量导入留了两条高速通道：CSV 走 `COPY FROM`，Parquet 走 `read_parquet` 加 `INSERT INTO`。这篇把两条通道从配置到校验走一遍。

## 1. 两条通道各管什么

- **`COPY FROM`（CSV）**：面向大文件的并行导入。目标表按 `PARTITION BY` 分区时，导入按分区粒度并行；分区切得越细，并行度越高，速度越快。前提是目标分区表必须为空。
- **`read_parquet`（Parquet）**：把 Parquet 文件当外部表直接查（不需要导入就能跑 `SAMPLE BY`），或者配合 `INSERT INTO` 落进 QuestDB 的表。

两条通道都受同一个安全限制：文件必须放在 QuestDB 配置的导入目录里（默认是根目录下的 `import/`，可用 `cairo.sql.copy.root` 改），不允许路径穿越。

## 2. Docker 环境把文件放进去

`COPY` 默认是**关闭**的（安全考虑），先开：

```bash
docker run -d --name questdb \
  -p 9009:9009 -p 8812:8812 -p 9000:9000 \
  -v questdb:/root/questdb/rudb \
  -e QDB_CAIRO_SQL_COPY_ENABLED=true \
  -e QDB_CAIRO_SQL_COPY_ROOT=/root/questdb/rudb/import \
  questdb/questdb:latest
```

把 CSV 放进挂载卷的 `import` 目录：

```bash
mkdir -p $(docker volume inspect questdb | grep Mountpoint | cut -d'"' -f4)/import
cp trades_2024.csv trades_2025.csv $(...)/import/
```

Docker 里 `COPY` 读的是容器内路径，所以卷挂载是绕不开的一步。

## 3. CSV 通道：COPY FROM

数据源是带表头的 CSV，时间列叫 `timestamp`、格式 `yyyy-MM-ddTHH:mm:ss.SSSUUUZ`。目标表**预先建好**（建表要点见《QuestDB 建表与数据建模》），然后：

```sql
CREATE TABLE trades (
    ts TIMESTAMP,
    symbol SYMBOL,
    side SYMBOL,
    price DOUBLE,
    qty DOUBLE
) PARTITION BY MONTH;

COPY trades FROM 'trades_2024.csv'
WITH HEADER true
   TIMESTAMP 'ts'
   FORMAT 'yyyy-MM-ddTHH:mm:ss.SSSUUUZ'
   ON ERROR SKIP_ROW;
```

逐条说明：

- `TIMESTAMP 'ts'`：指定哪个列是时间戳；
- `FORMAT`：时间列不是默认 ISO 格式时必须显式给；
- `ON ERROR`：坏行处理三选一——`SKIP_ROW` 跳行、`SKIP_COLUMN` 跳列取默认值、`ABORT` 整次导入回滚；
- 并行度由分区粒度决定：`MONTH` 分区意味着一年 12 个并行任务，`DAY` 是 365 个。数据跨得越开，切 `DAY`。

同一张表换文件接着导（2025 年数据）：

```sql
COPY trades FROM 'trades_2025.csv'
WITH HEADER true TIMESTAMP 'ts' ON ERROR SKIP_ROW;
```

分区表允许乱序行——导入过程中按分区排序落盘，不用预先 `sort` 文件。

## 4. Parquet 通道：read_parquet + INSERT

文件是 Parquet（Spark、Pandas、ClickHouse 导出的常见形态），不用转换，直接读：

```sql
-- 不导入，直接查外部文件
SELECT symbol, count() AS n
FROM read_parquet('orders.parquet')
GROUP BY symbol;

-- 落进 QuestDB 表
INSERT INTO trades
SELECT ts, symbol, side, price, qty
FROM read_parquet('trades.parquet');
```

两个注意点：

1. **列序要对齐**，`INSERT INTO` 按列名或列序匹配，Parquet 里的列名和表列名对不上时要显式列出来（如上例）。
2. 目标表已存在时，写入按表自己的 designated timestamp 走，直接按列灌即可，不用额外指定。

Parquet 的另一半价值是**导出**：`COPY ... TO` 能把表或查询结果写成 Parquet，配合 `PARTITION BY` 做冷热分层：

```sql
COPY trades TO 'cold/trades'
WITH FORMAT PARQUET PARTITION_BY MONTH COMPRESSION_CODEC ZSTD;
```

## 5. 导入后校验三步

别信"导完了"，验一遍：

```sql
-- 行数
SELECT count() FROM trades;

-- 时间范围对得上文件
SELECT min(ts), max(ts) FROM trades;

-- 按分区看分布（哪个月漏了、哪个月多了）
SELECT date_month(ts) AS m, count() FROM trades SAMPLE BY 1m;
```

行数对不上就用 `sys.text_import_log` 查被跳过的坏行（`ON ERROR SKIP_ROW` 会记日志，默认保留 3 天）。

## 6. 常见坑

1. **`COPY` 默认关闭**，不开会报 "COPY is disabled"。Docker 用 `QDB_CAIRO_SQL_COPY_ENABLED=true`，裸机改 `server.conf`。
2. **分区表只能写空表**。往非空分区表 `COPY FROM` 会直接拒绝；要追加数据用 `INSERT INTO` 或 ILP。
3. **导入目录别和 `db`、`conf` 目录重叠**——配置错了，导入过程可能动到别的文件。
4. **CSV 时间戳格式猜错整列变 NULL**。显式写 `FORMAT`，导入后 `count(ts)` 验一下非空。
5. 一次一个文件，没有内部队列；多文件就循环跑 `COPY`，按月份切文件最省心。

## 下一步

- 建表与分区设计：《[QuestDB 建表与数据建模入门](/zh/post/questdb-table-design-modeling/)》
- 导完想控存储：《[QuestDB 时序压缩与保留策略](/zh/post/questdb-timeseries-compression-retention/)》
- 实时侧继续用 ILP 灌增量：《[QuestDB ILP 行协议摄入完全指南](/zh/post/questdb-ilp-ingestion-guide/)》

## 参考

- [QuestDB 文档：COPY 关键字（导入/导出）](https://questdb.com/docs/query/sql/copy/)
- [QuestDB 文档：CSV 导入指南](https://questdb.com/docs/connect/compatibility/import-csv)
- [QuestDB 文档：Parquet 函数（read_parquet）](https://questdb.com/docs/query/functions/parquet/)
- [QuestDB 文档：COPY 配置项](https://questdb.com/docs/configuration/copy-settings/)
