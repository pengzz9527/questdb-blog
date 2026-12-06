---
title: "QuestDB LATEST BY 完全指南：每个 SYMBOL 只返回最新一行读数"
description: "QuestDB LATEST BY 语法完全指南：一条查询取回每个 SYMBOL 的最新一行，替代 GROUP BY 加 MAX(ts) 再回连的三件套写法。本文含可运行建表、ILP 灌数、LATEST BY 用法、历史快照、性能原理、与 GROUP BY 的对比、常见坑，外加 Grafana 当前状态面板接法。"
date: 2026-12-06
lastmod: 2026-12-06
slug: questdb-latest-by-guide
tags:
  - QuestDB
  - LATEST BY
  - 核心语法
  - 时序数据库
  - 查询
categories:
  - 核心语法
toc: true
---

# QuestDB LATEST BY 完全指南：每个 SYMBOL 只返回最新一行读数

你有 1 万台设备，想一次性拿到"每台设备此刻的最新读数"。朴素做法是 `GROUP BY` 出每个设备的 `MAX(ts)`，再回连原表取那一行——三步、绕一圈、还慢。QuestDB 给这类需求做了个专用语法 `LATEST BY`：一条查询直接返回每个分组值的最新一行。这篇把它讲透，附可运行代码。

## 1. 它是干什么的

`LATEST BY` 按某列的每个不同取值，返回该取值下 `ts` 最大的那一整行。等价于"每组取最后一行"，但比手写 `GROUP BY` + join 干净得多，也是 QuestDB 专门为时序"最新状态"场景准备的。

语法很直白：

```sql
SELECT *
FROM sensor
LATEST BY device_id;
```

每个 `device_id` 只出一行，就是它时间戳最大的那条记录。

## 2. 端到端示例

建表、灌数、查：

```sql
CREATE TABLE sensor (
    ts TIMESTAMP DEFAULT now(),
    device_id SYMBOL,
    temperature DOUBLE,
    location VARCHAR
);
```

```bash
# ILP 写入，同一设备多个时间点
echo 'sensor,device_id=s-01 temperature=20.1 location=lab-1 1729823990000000000
sensor,device_id=s-01 temperature=20.5 location=lab-1 1729824000000000000
sensor,device_id=s-02 temperature=19.8 location=lab-2 1729823995000000000
sensor,device_id=s-02 temperature=21.0 location=lab-2 1729824001000000000' \
  | curl -T - http://localhost:9009/
```

```sql
-- 每个设备只留最新一行
SELECT * FROM sensor LATEST BY device_id;
```

结果就是 s-01 取 `ts=...000` 那行（20.5），s-02 取 `ts=...001` 那行（21.0）。

## 3. 加过滤条件

`LATEST BY` 支持 `WHERE`，先筛时间窗再取每组最新：

```sql
-- 只看今天，每个设备取当天最新读数
SELECT *
FROM sensor
WHERE ts >= today_at(0)
LATEST BY device_id;
```

## 4. 历史快照

把 `LATEST BY` 和 `WHERE ts < ?` 组合，可以取"某个时刻之前"的快照——每组在该时刻下的最新一行：

```sql
-- 今天上午 10 点之前，每台设备的最新读数
SELECT *
FROM sensor
WHERE ts < today_at(10)
LATEST BY device_id;
```

这在"时间点回滚 / 复盘当时状态"的场景特别好用：能原样复现那一刻每个设备的读数。

## 5. 和 GROUP BY 三件套的对比

不用 `LATEST BY` 时，你得这么写：

```sql
-- 笨办法：先求每组最大 ts，再回连
SELECT s.*
FROM sensor s
JOIN (
    SELECT device_id, MAX(ts) AS max_ts
    FROM sensor
    GROUP BY device_id
) m ON s.device_id = m.device_id AND s.ts = m.max_ts;
```

三处差别：

| | `LATEST BY` | GROUP BY + JOIN |
|---|---|---|
| 写法 | 一行 | 子查询 + 回连 |
| 语义 | 每组最后一行，直给 | 自己拼，容易写错 |
| 性能 | 引擎原生支持 | 多一次连接 |

## 6. 为什么 LATEST BY 快

QuestDB 按 `ts` 排序、按分区组织数据。"每组最新值"本质上只需要看每个分区里每组靠后的少数行，不需要扫描全表再排序。对"当前值 / 最后一值"这类查询，它比扫全历史再 join 便宜得多。这也是它比手写三件套快的原因。

## 7. 接 Grafana 做当前状态面板

把上面那条 `LATEST BY` 查询丢进 Grafana 的 QuestDB 数据源，配成表格或状态面板，就得到一张"所有设备此刻读数"的实时状态屏。配合 `WHERE ts >= now() - 5m` 只取近 5 分钟，还能过滤掉早就掉线的设备。

## 8. 什么时候该用聚合而不是 LATEST BY

`LATEST BY` 取的是每组"最后一行"的整行数据。如果你要的是跨多行的统计——每组的最大值、最小值、平均值、计数——那还是 `GROUP BY` 加聚合函数，不是 `LATEST BY`。一句话：`LATEST BY` 解决"取最新状态"，`GROUP BY` 解决"做统计"，别拿它俩互相替代。

## 9. 三个坑

1. **BY 列不能有 NULL**：`LATEST BY` 按列分组，NULL 值会被排除在外。
2. **同一 `ts` 有并列最大值时**：该组可能多出一行，需要时再补 `ORDER BY` 或加唯一列。
3. **`LATEST BY` 不能再套 `GROUP BY`**：它本身就是按 BY 值分组取最新，和 `GROUP BY` 聚合是两码事，别混用。

## 下一步

`LATEST BY` 配合 Grafana 做"当前状态"面板非常好用。下一篇讲把 QuestDB 当日志库，用 ILP 存应用日志并按级别、按服务聚合。
