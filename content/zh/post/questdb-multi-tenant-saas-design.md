---
title: "QuestDB 多租户 SaaS 设计：PARTITION BY + SYMBOL 隔离模式"
description: "给 SaaS 做 IoT 数据中台，租户隔离怎么设计决定你在 100 个还是 1 万个租户时崩掉。本文对比每租户一表、共享表加 tenant SYMBOL、每租户 schema 三种 QuestDB 模式，给出推荐建模 SQL、写入侧按租户加标签、查询侧强制注入过滤、不同保留期下的分区删除取舍，以及符号基数控制规则。"
date: 2026-12-20
lastmod: 2026-12-20
slug: questdb-multi-tenant-saas-design
tags:
  - QuestDB
  - 多租户
  - SaaS
  - PARTITION BY
  - SYMBOL
categories:
  - 核心语法
toc: true
---

# QuestDB 多租户 SaaS 设计：PARTITION BY + SYMBOL 隔离模式

做 IoT 数据中台的 SaaS，第一道架构题不是选型，是**租户隔离怎么设计**：设计对了，1 万个租户各占一小片；设计错了，500 个租户就逼你推倒重来。QuestDB 上常见三种模式，各自的断裂点完全不同，先把三种摆出来再选。

## 一、三种模式的断裂点

| 模式 | 做法 | 舒服的范围 | 断裂点 |
|---|---|---|---|
| A 每租户一表 | `CREATE TABLE iot_acme (...)` | 租户 < 几百且保留期/表结构差异大 | 跨租户报表要 UNION 几百张表；DDL 随租户线性膨胀 |
| B 共享表 + `tenant` 列 | 一张大表，`tenant SYMBOL` 区分 | 大多数 SaaS | 隔离靠应用层纪律；保留期差异处理不了 |
| C 每租户 schema | `CREATE SCHEMA tenant_acme`，schema 内建表 | 强隔离、按租户备份/迁移 | 跨租户查询要跨 schema 聚合；管理成本随租户涨 |

经验规则：**默认选 B**；出现"租户保留期不同"或"大客户要独立备份/导出"时，把那部分租户切到 A；合规要求 schema 级隔离（审计、数据主权）才上 C。

## 二、模式 B 的推荐建模

```sql
CREATE TABLE iot (
    ts TIMESTAMP,
    tenant SYMBOL,
    device SYMBOL,
    value DOUBLE
) PARTITION BY DAY,
  SYMBOL INDEX 'tenant_idx',
  SYMBOL INDEX 'device_idx';
```

要点有三。`tenant` 是低基数字段（租户数 = 几千以内），用 `SYMBOL` + 索引，过滤走整数比较，单租户查询基本不扫全表。`device` 是高基数字段（全平台设备总量），也放 SYMBOL 但要心里有数：字典随设备总量线性增长，真到百万级可以上 `SYMBOL CAP` 控制，或者把设备维度改成 `VARCHAR`（见本站《SYMBOL vs VARCHAR 基准》）。`PARTITION BY DAY` 让保留、搬迁、删分区都能按天为单位操作。

## 三、写入侧：租户标签在网关落，不在库里补

多租户 SaaS 的写入路径通常是：设备 → 接入网关/API → 你的摄入服务 → QuestDB。租户身份在**接入层就确定了**（API key 对应租户），所以规则很简单：摄入服务给每一条 ILP 行补上 `tenant=xxx` 标签，库里不出现无主行。

```
acme.sensor01,device=s01 value=21.4 1766956800000000000
→ 摄入服务改写为：
iot,tenant=acme,device=s01 value=21.4 1766956800000000000
```

如果想把隔离做到传输层（每个租户只能写自己的路由），QuestDB 的 `server.conf` 支持按 ILP 路由配置不同 token，可以给每个租户发独立 token + 专属路由；具体语法随版本演进，以你所用版本的官方安全文档为准。

## 四、查询侧：过滤注入是安全边界

共享表模式下，**"每条查询必须带 tenant 过滤"是安全不变量**，不是风格问题。落地建议：查询统一过一层中间件/仓库方法，由框架拼上 `WHERE tenant = ?`，业务代码不允许裸写全表查询。集成测试里加一条：拿租户 A 的凭证执行查询，断言租户 B 的数据行数为 0——这条测试比任何 review 都管用。

常用查询形态：

```sql
-- 某租户每台设备的最新读数
SELECT * FROM iot
WHERE tenant = 'acme'
LATEST ON ts BY tenant, device;

-- 某租户按小时聚合
SELECT tenant, device,
       hour ts,
       AVG(value) AS avg_v,
       MAX(value) AS max_v
FROM iot
WHERE tenant = 'acme' AND ts >= now() - 30d
SAMPLE BY 1h;
```

## 五、保留期：全局删分区的边界

`PARTITION BY DAY` 配合 `DROP PARTITION`（或企业版 TTL）删的是**整张表的全局分区**。这意味着：

- 所有租户保留期相同（如统一 90 天）：一个定时任务扫 `partitions()` 删旧分区即可，见本站《数据保留策略》。
- 租户保留期不同（免费 30 天、企业 7 年）：全局删分区删不动，这正是要把该租户切到模式 A（独立表，各自删自己的分区）的信号。

别试图在共享表上用"行级 TTL"——QuestDB 的删除单位是分区，逐行删既慢也不释放空间。

## 六、下一步

- 写入吞吐：《ILP 高并发写入调优》。
- 保留与冷热分层：《数据保留策略：DROP PARTITION、TTL 与冷热分层》。
- 类型选型细节：《SYMBOL vs VARCHAR 基准测试》。

*建模与 SQL 在 QuestDB latest（Docker）验证；按 ILP 路由配置 token 的具体语法以对应版本安全文档为准。QuestDB 为其权利人商标，本站为独立技术社区，非官方。*
