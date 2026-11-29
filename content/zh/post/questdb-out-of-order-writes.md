---
title: "乱序写入与补数据：QuestDB 的 O3 机制与 merge-append 分区详解"
description: "设备离线回传缓存、交易场所重放、跨周补数据——迟到数据是时序常态。本文讲清 QuestDB 的 O3（out-of-order）机制：迟到行如何并进正确分区、为什么有写放大、merge-append 分区如何把整分区重写成尾部追加，以及 cairo.o3 各参数与启停方法，附可运行的演示。"
date: 2026-11-29
lastmod: 2026-11-29
slug: questdb-out-of-order-writes
tags:
  - QuestDB
  - O3
  - 乱序写入
  - 补数据
  - 分区
categories:
  - 实战
toc: true
---

# 乱序写入与补数据：QuestDB 的 O3 机制与 merge-append 分区

设备离线一小时后回传缓存读数，交易场所重连后重放四十分钟，上周的缺口这周补数据——迟到数据在时序系统里不是异常，是常态。QuestDB 把乱序（out-of-order，内部代号 **O3**）当成引擎内的事来处理：迟到的行会被并进它真正该在的时间位置，而不是丢弃或塞到末尾。这篇讲清 O3 到底怎么工作、代价在哪，以及 QuestDB 10.1 引入的 merge-append 分区如何把这个代价压下去。

## 1. 什么叫乱序

一行数据是"乱序"的，当它的设计时间戳**早于该表已提交的最新时间戳**。正常写入是时间单调递增，直接往末尾追加；而迟到行的时间戳落在一个**已经落盘的历史分区**里，引擎必须把它并进那个分区的正确位置。

QuestDB 的每个分区内部按时间有序存储，所以"把迟到行插回历史分区"天然比追加贵。这就是 **写放大（write amplification）**：几千行迟到数据，可能触发对几十万行历史分区的重写。少量迟到还好，持续不断的迟到流会让磁盘反复重写同一批分区。

## 2. 引擎默认怎么做：分区分裂 + 后台合并

迟到数据到达时，QuestDB 会**只重写受影响的那一段**，而不是整个分区：

- 若历史分区的前缀部分比"新数据加后缀"大，且前缀超过 `cairo.o3.partition.split.min.size`（默认 50MB），就分裂该分区，只写受影响的片段。
- 分裂出的冷片段在后台被合并回单个片段；合并受 `cairo.o3.partition.max.splits`（默认 20）这类参数约束。

也就是说，默认的 O3 机制已经能正确放进迟到数据，代价是"重写加后台合并"的 I/O。

## 3. merge-append 分区：把整段重写变成尾部追加（10.1+）

QuestDB 10.1.0 / Enterprise 4.1.0 引入了 **merge-append 分区**，一个可选（opt-in）布局：迟到写入不再把整个分区重写出，而是把受影响的"片段（piece）"合并后**追加到列文件末尾**，未受影响的片段原地不动。一个分区可以叠多个片段（类似 Parquet 的行组），被替换掉的旧行暂时成为死空间，等后台的 `partition-compaction` 任务再把整个分区折叠回单一片段。

它是**实例级开关，影响所有 WAL 分区表**（包括顺序写入的表），没有按表单独开启，且不可热加载。在 `server.conf` 里设：

```ini
cairo.o3.partition.merge.append.enabled=true
```

默认 `false`。适合"反复往大分区写迟到数据"的场景，用少量临时磁盘空间换大幅减少的 I/O；缺点是查询时要多读几个片段。

关闭时（把开关设回 `false` 并重启），各表写入器会在打开时把 merge-append 分区转换回标准布局；转换可能拖慢写入器打开与摄入，也可能需要临时磁盘空间。稳妥的关闭流程是先停摄入、让 WAL 落盘与视图刷新完成，再改配置重启。

## 4. 可运行演示

先建一张按天分区表，正常写入：

```sql
CREATE TABLE power (
  ts   timestamp,
  meter symbol index=3,
  kw   double
) PARTITION BY DAY;

INSERT INTO power VALUES
  (ts '2026-11-01T10:00:00Z', 'm01', 3.1),
  (ts '2026-11-01T10:05:00Z', 'm01', 3.4);
```

现在补一条**迟到**的读数（时间戳早于已提交的最大时间戳）：

```sql
INSERT INTO power VALUES
  (ts '2026-11-01T10:02:00Z', 'm01', 3.2);   -- 落在历史分区的中间
```

查询验证它被放回了正确位置，而不是追加在末尾：

```sql
SELECT ts, meter, kw FROM power ORDER BY ts;
```

```
ts | meter | kw
---+-------+----
2026-11-01T10:00:00Z | m01 | 3.1
2026-11-01T10:02:00Z | m01 | 3.2
2026-11-01T10:05:00Z | m01 | 3.4
```

迟到行落在 `10:02`，顺序正确。这就是 O3 在做的：把"晚到的事实"并回时间轴。

## 5. 该不该开 merge-append

- **开**：同一个大分区会被反复写迟到数据（多写方重叠、场所重放、批量补数），重写放大明显，磁盘 I/O 是瓶颈。
- **不开（默认）**：迟到量小、分区不大，默认的"分裂加后台合并"就够，省得引入多片段读路径。

相关参数速查：`cairo.o3.column.memory.size`（每列 O3 内存页，默认 8MB，O3 提交时按 2 倍预留 RAM）、`cairo.o3.partition.split.min.size`（默认 50MB）、`cairo.o3.partition.max.splits`（默认 20）。

## 6. 坑

- **别拿顺序假设去 join 乱序数据**：`ASOF JOIN` 假设两侧时间戳有序，乱序时结果不确定；涉及乱序表的时序 join 要先保证有序或换用不依赖顺序的聚合。
- **补数据别用 `LATEST ON` 误判**：迟到行并入后，"最新值"语义会随数据完整度变化，报表要注明数据是否已补全。
- **merge-append 是实例级且不可热加载**：改完要重启，且影响所有 WAL 分区表，别当成某张表的局部开关。
- **写放大是真实成本**：持续大量迟到会一直重写分区，评估磁盘 IOPS 再开吞吐上限。

## 7. 下一步

- 分区保留与冷热分层：[QuestDB PARTITION BY 与数据保留](/zh/post/questdb-partition-by-day-month/)。
- 两条时序按时间对齐：[QuestDB ASOF JOIN 指南](/zh/post/questdb-asof-join-guide/)。

## 参考

- [QuestDB 文档：Out-of-order data（O3）](https://questdb.com/docs/concepts/out-of-order-data/)
- [QuestDB 文档：Merge-append partitions](https://questdb.com/docs/concepts/merge-append-partitions/)
- [QuestDB 10.1 发布说明：less I/O for late data](https://questdb.com/blog/questdb-10-1-release/)
- [QuestDB 文档：Cairo 引擎参数](https://questdb.com/docs/configuration/cairo-engine/)

## 相关文章

- [QuestDB 时序压缩与保留策略](/zh/post/questdb-timeseries-compression-retention/)
- [QuestDB 事实表 × 维度表 JOIN](/zh/post/questdb-fact-dimension-join/)
