---
title: "QuestDB DML 实战：INSERT、UPDATE、DELETE 与 COPY FROM 数据修正"
description: "QuestDB DML 数据修正完整指南：SQL 写入与 ILP 的分界，INSERT 字符串时间戳写法，COPY FROM Parquet/CSV 批量回填，UPDATE 的 copy-on-write 成本模型与 Parquet 分区限制，DELETE 与 DROP PARTITION 的选择，加数据修正决策流程与修正后校验 SQL。"
date: 2026-12-23
lastmod: 2026-12-23
slug: questdb-dml-insert-update-delete
tags:
  - QuestDB
  - DML
  - UPDATE
  - DELETE
  - COPY FROM
  - 数据修正
categories:
  - 核心语法
toc: true
---

# QuestDB DML 实战：INSERT、UPDATE、DELETE 与 COPY FROM 数据修正

QuestDB 的高吞吐写入基本都走 ILP，但总有一类时刻你需要「修数据」：昨天写错的价格、重复灌入的一行、整段写进错表的数据。SQL 的 `INSERT`/`UPDATE`/`DELETE` 和 `COPY FROM` 就是干这个的，但每种手段的成本模型完全不同。这篇文章先建立「什么时候用什么」的直觉，再逐个给可跑的命令。

## 一、先建立直觉：写入路径各管各的活

| 场景 | 推荐路径 | 原因 |
|---|---|---|
| 持续高吞吐写入（tick、指标） | ILP 行协议 | 吞吐比 SQL 高一到两个数量级 |
| 一次性回填数百万行 | `COPY FROM`（Parquet/CSV） | 批量、无逐行往返 |
| 随手插几行 | `INSERT INTO ... VALUES` | 简单直接 |
| 改已有行的值 | `UPDATE` | COW 重写，注意磁盘 |
| 删几行/删一段 | `DELETE` | 同上 |
| 删整天/整月数据 | `DROP PARTITION` | 物理移除，瞬时、立即回收磁盘 |

核心前提：SQL DML 是「管理面」操作，偶尔修正数据完全没问题；它不适合放进热写入路径，那是 ILP 和 `COPY` 的位置。

## 二、INSERT：两种形态

### 单行或少量行

```sql
INSERT INTO trades (ts, symbol, price, size)
VALUES
  ('2026-12-22T14:30:00.000000000Z', 'AAPL', 214.55, 100),
  ('2026-12-22T14:30:00.000000001Z', 'AAPL', 214.60, 50);
```

两个注意：

- TIMESTAMP 列用**字符串字面量**，`'yyyy-MM-ddTHH:mm:ss[.SSS]SSS'Z'` 形态，QuestDB 解析到纳秒精度；
- `now()` 可以作为时间戳值，但时序场景几乎都应该显式传 ts——整张表的时间语义（分区、迟到、LATEST_BY）都建在 ts 列上，用 `now()` 等于把「写入时刻」和「事件时刻」混为一谈。

### 批量回填

```sql
COPY trades FROM 'backfill/2026-12-22.parquet'
```

CSV 版本：

```sql
COPY trades FROM 'backfill/trades.csv'
WITH (header = true, text_delimiter = ',')
```

`COPY FROM` 会做类型检查；Parquet 按**列名**匹配而非列序，所以「把历史数据源搬进 QuestDB」的自然做法是：先转成 Parquet，再批量 COPY 进来，比任何逐行 SQL 都快一个量级。

## 三、UPDATE：copy-on-write 决定了成本模型

```sql
UPDATE trades
SET price = 214.55
WHERE ts = '2026-12-22T14:30:00.000000000Z' AND symbol = 'AAPL';
```

机制与代价：

- **按列文件粒度重写**：只重写实际变化的列文件——只更新一列就只重写那一列的分区文件，不会碰整行整表；
- **指定时间戳列不可更新**：改 ts 等于改行序、甚至跨分区迁移行，COW 结构不支持。要「改时间」只能 `DELETE` 旧行 + `INSERT` 新行；
- **磁盘有瞬时峰值**：新文件与旧文件并存到旧版本释放为止，容量规划要留余量；
- **新版行为收紧**：带 Parquet/冷存储分区的 WAL 表，`UPDATE` 会在**编译期直接拒绝**（更早的版本是能编译通过、执行时把表挂起），报错为 `cannot update table with parquet partitions [...]`。逃生口 `cairo.sql.all.partition.operations.allowed` 默认 `false`，即维持新行为。

实操习惯：`UPDATE` 用来修「小范围错值」；大范围改值先 `SELECT` 出受影响分区范围再执行，别盲跑全表。

## 四、DELETE：行级删除 vs 分区级删除

```sql
-- 行级：COW 重写，成本模型同 UPDATE
DELETE FROM trades
WHERE ts >= '2026-12-22T00:00:00Z' AND symbol = 'BAD_TICKER';
```

要删一整天的数据，别用 `DELETE`，用分区操作：

```sql
-- 表需 PARTITION BY DAY：物理移除 2026 年 11 月整月
ALTER TABLE trades DROP PARTITION '2026/11'
```

`DROP PARTITION` 是物理移除：瞬时完成、磁盘立即回收；`DELETE` 要重写受影响分区的列文件，量大时慢得多。判断标准一句话：**保留策略用 `DROP PARTITION`，修坏行用 `DELETE`**。中间态还有 `ALTER TABLE ... DETACH PARTITION`：把分区先摘出来（不删），处理完再挂回去。

## 五、数据修正决策流程

1. 改的是「值」→ `UPDATE`（注意磁盘余量与 Parquet/冷分区限制）；
2. 改的是「时间戳」→ `DELETE` 旧行 + `INSERT` 新行；
3. 错的是「整天/整月」→ `DROP PARTITION`（或先 `DETACH PARTITION` 移出去再处理）；
4. 要「补百万行历史」→ `COPY FROM` Parquet/CSV；
5. 持续新数据 → ILP，永远不走 DML。

修完数据顺手做一次核对，防止修正引入新问题：

```sql
SELECT symbol, count(*), min(ts), max(ts), avg(price)
FROM trades
WHERE ts >= '2026-12-22T00:00:00Z'
GROUP BY symbol
ORDER BY symbol;
```

## 六、下一步

分区怎么建才能干净地 `DROP PARTITION`，读《QuestDB PARTITION BY 天/月分区完全指南》；大批量写入怎么调优，读《QuestDB ILP 高并发写入调优》。
