---
title: "QuestDB 备份与恢复完整指南：CHECKPOINT 备份、_restore 恢复与 PITR 原理"
description: "QuestDB 备份恢复完整实操：CHECKPOINT CREATE/RELEASE 三步做人工一致快照与拷贝流程，_restore 触发文件首次启动恢复原理，企业版内置增量备份与 PITR 时间点恢复的双次启动机制，加 COPY TO 导出异地副本、3-2-1 保留策略与每月恢复演练清单，覆盖 OSS 与企业版两条路线，命令均可直接跑。"
date: 2026-12-23
lastmod: 2026-12-23
slug: questdb-backup-restore-guide
tags:
  - QuestDB
  - 备份
  - 恢复
  - PITR
  - CHECKPOINT
  - 数据恢复
categories:
  - QuestDB 入门
toc: true
---

# QuestDB 备份与恢复完整指南：CHECKPOINT 备份、_restore 恢复与 PITR 原理

时序数据是「持续产生、不能丢失」的数据：丢了一小时 tick 或指标，没法等它再发生一次。但 QuestDB 的数据不是单个文件——数据根目录（典型为 `/var/lib/questdb`）下每张表一个目录，表内按 `PARTITION BY` 拆成多个分区目录，里面是列文件。备份这件事因此拆成两半：**怎么拿到一致快照**、**出事后怎么从快照回来**。本文把两条路都讲清楚，命令均可直接跑。

## 一、先懂数据布局：为什么不能直接拷目录

QuestDB 用 copy-on-write（COW）结构：写入不原地改旧文件，而是生成列文件的新版本。这给备份带来三个性质：

- **停机拷贝永远一致**：进程停掉后，所有列文件都处于稳定状态，`rsync` 或云盘快照随便做；
- **运行中拷贝没有保证**：正在写的分区可能拷到半截的列文件；
- **磁盘要留余量**：COW 类操作（如 UPDATE）会先建新文件再释放旧文件，峰值占用高于净数据量。

结论：能停机的实例直接冷拷；不能停机的实例用 checkpoint 卡一个一致点。

## 二、人工 checkpoint 备份（OSS 与企业版通用）

官方提供的手动备份是三步流程：

```sql
CHECKPOINT CREATE
```

```bash
# checkpoint 挂起期间，备份数据根目录（二选一）
rsync -a --delete /var/lib/questdb/ /backup/questdb-$(date +%F)/
# 或云盘场景：直接在这个窗口触发 AWS EBS / Azure 磁盘快照
```

```sql
CHECKPOINT RELEASE
```

`CHECKPOINT CREATE` 把进行中的写入落定到一个一致点并挂起，`CHECKPOINT RELEASE` 放行。中间这个窗口就是你的拷贝窗口——云盘上在此窗口触发快照，等价于拿到「热的一致快照」。

### 恢复

1. 确保启动用的 QuestDB 版本与做备份时的版本一致；
2. 把根目录内容恢复到 `/var/lib/questdb/`；
3. 在根目录 touch 一个空文件：

```bash
touch /var/lib/questdb/_restore
```

4. 启动实例。从备份首次启动时，QuestDB 会执行一次恢复程序（数据一致性与重组）。这件事只发生在启动时，且**必须**以 `_restore` 文件作为「用户意图」标记——不创建它，数据库按平常方式启动，不会做任何恢复。恢复完成后删掉 `_restore` 文件，之后正常启动。

## 三、企业版内置增量备份与 PITR

用 QuestDB Enterprise 时，备份可以完全托管：

- **内置增量备份**：配置一次、按日程自动执行，可从任意保留的备份恢复；
- **PITR（point-in-time recovery，时间点恢复）**：比「恢复到某个备份快照」更进一步——在备份之上重放复制的 WAL，滚到任意请求时刻。典型场景是撤销一次误操作的 `DROP TABLE` 或破坏性的 `UPDATE`。

PITR 恢复是**同数据根上的两次顺序启动**，每次一个触发文件，不能同时放：

1. **恢复基座**：在安装根写 `_backup_restore` 文件（`backup.restore.timestamp` 设为目标时刻或更早），启动后 QuestDB 选该时刻之前最近的备份，从对象存储下载重建基座；
2. **前滚**：第二次启动写 `_recover_point_in_time`，从源复制对象存储重放 WAL，到目标时刻即停。之后提交的写全部被留在后面。

注意粒度：PITR 的精度受备份周期约束——基座永远是某个备份，WAL 只从基座前滚，不是任意毫秒级恢复。

## 四、另一条轻量路线：COPY TO 导出做异地副本

没有企业版，也可以用导出做异地/跨区副本：

```sql
-- 全量导出为 Parquet
COPY measurements TO 'exports/measurements.parquet'

-- 只导出近三个月，再走 S3 / rsync 异地
COPY measurements TO 'exports/metrics_2026_12.parquet'
WHERE ts >= '2026-12-01T00:00:00Z'
```

Parquet 列式、压缩率高，任何列式引擎（Hive、Spark、DuckDB、QuestDB 自身）都能读。冷数据可以定期 `COPY TO` 到对象存储，再 `DROP PARTITION` 删本地旧分区——但这是**数据生命周期**，不是备份：本地删掉后就只剩异地那份。

## 五、常见坑位清单

- **版本不匹配**：恢复后启动不兼容的版本会出各种怪错，先确认两边版本一致；
- **`_restore` 忘了建 / 忘删**：它是「从备份首次启动」专用标记，只在恢复那次启动时需要，不是常驻文件；
- **把保留策略当备份**：`PARTITION BY DAY` + 定时 `DROP PARTITION` 是生命周期管理，删掉就是永久删除。删之前确认导出/备份管道已覆盖该时间段；
- **磁盘余量**：COW 类操作重写期间额外占空间，磁盘别吃到 100% 再备份；
- **恢复没演练过**：从没实际 restore 验证过的备份策略约等于没有。建议每月一次全量恢复到测试实例，跑关键查询核对数据。

## 六、建议策略

- **OSS 实例**：每日 checkpoint + 拷贝到异地（云快照或 rsync），保留 7 个日备 + 4 个周备；
- **企业版**：开内置增量备份，保留窗口覆盖 PITR 需求（如 7 天），对象存储为主存；
- **两者通用**：每月一次恢复演练，恢复到测试实例后执行核心查询验证。

## 下一步

想规划容量与分区生命周期，读《QuestDB PARTITION BY 天/月分区完全指南》；用企业版多实例复制的，读《QuestDB 分布式复制》了解读写行为。
