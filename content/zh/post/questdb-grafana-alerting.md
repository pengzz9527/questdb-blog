---
title: "QuestDB + Grafana 异常告警：从 SAMPLE BY 聚合到阈值触发的完整链路"
description: "QuestDB + Grafana 告警完整链路：Grafana 用 PostgreSQL 插件连 8812 查 SAMPLE BY 聚合，含 CPU 阈值与 z-score 两条可复制告警 SQL，阈值加 for 时长触发，通知路由到 Slack 邮件并支持静默；附数据源配置、查询去抖与五个常见坑。"
date: 2026-12-27
lastmod: 2026-12-27
slug: questdb-grafana-alerting
tags:
  - QuestDB
  - Grafana
  - 告警
  - 异常检测
  - SAMPLE BY
categories:
  - 实战
toc: true
---

# QuestDB + Grafana 异常告警：从 SAMPLE BY 聚合到阈值触发的完整链路

面板画得再漂亮，没人盯着也白搭。真正要的是：CPU 持续飙高、错误率破线、延迟 p99 突变时，有人被叫起来。QuestDB 本身不带告警引擎——它负责把数据存好、查快，告警这件事天然归 Grafana。这条链路是：Grafana 用 PostgreSQL 插件连 QuestDB 8812，跑一条 `SAMPLE BY` 聚合查询，阈值加 `for` 时长判定，命中就路由到 Slack、邮件或 webhook。

这篇给完整链路：数据源配置、告警查询 SQL、阈值与去抖、用 z-score 基线做「相对异常」，以及通知路由和五个坑。

## 一、架构：告警逻辑在 Grafana，数据在 QuestDB

```
Grafana
  ├─ 数据源（PostgreSQL 插件 → QuestDB 8812）
  ├─ 告警（Alert）：跑 SQL → 取标量 → 阈值 + for 时长 → 状态 OK/Pending/Alerting
  └─ 通知（Notification）：路由到 Slack / 邮件 / PagerDuty / webhook
        │
        ▼  每次评估只查一次
  QuestDB（8812 PG 线协议，数据库 root）
        │  存的是 SAMPLE BY 能扫到的时序数据
```

关键认知：**QuestDB 没有原生告警引擎。** 告警的判定（阈值、持续时长、异常基线）全在 Grafana 侧，Grafana 定期跑一条 SQL 把 QuestDB 当数据源查。好处是路由、升级、静默、渠道管理全在 Grafana 里做，QuestDB 只管存数。坏处是评估状态存在 Grafana 自己的库里，不落在 QuestDB。

## 二、先把数据源接好

Grafana 里加一个 PostgreSQL 数据源（和《Postgres 线协议》一篇的接法一致）：

- Type: PostgreSQL
- Host: `localhost`（或 QuestDB 容器名）
- Port: `8812`
- Database: `root`
- User: `admin`
- Password: `admin`

加完用 Query 框跑一句 `SELECT count(*) FROM ticks` 验证连通。QuestDB 说 PG 线协议，Grafana 的 PG 插件直接连，不需要单独的 QuestDB 插件。

## 三、阈值告警：最基础的一种

做「CPU 均值超 90% 持续 5 分钟」这种硬阈值告警：

```sql
-- 告警查询：最近 5 分钟的 CPU 均值
SELECT avg(load_avg_1m) FROM cpu_raw
WHERE timestamp > now() - INTERVAL 5 MINUTE
SAMPLE BY 1m;
```

Grafana 告警条件：`result > 0.9`，加 `for: 5m`（持续 5 分钟才进 Alerting，避免单点毛刺误报）。`SAMPLE BY 1m` 把 5 分钟内的采样点折成一行一列的标量，Grafana 拿这个标量跟阈值比。

硬阈值简单直接，但对「平时负载就 0.8」的服务，0.9 这条线可能常年误报——这就是要上基线的地方。

## 四、相对异常：用 z-score 基线代替死阈值

死阈值的问题是「正常基线」本身在变。更稳的是跟历史比：最近 5 分钟的值，相对过去 1 小时的均值加几个标准差，超出才算异常。一条 SQL 就能表达：

```sql
-- 最近 5 分钟均值，相对过去 1 小时基线的 z-score
WITH base AS (
    SELECT avg(load_avg_1m) AS mu,
           stddev_samp(load_avg_1m) AS sd
    FROM cpu_raw
    WHERE timestamp > now() - INTERVAL 1 HOUR
      AND timestamp <= now() - INTERVAL 5 MINUTE
),
recent AS (
    SELECT avg(load_avg_1m) AS recent
    FROM cpu_raw
    WHERE timestamp > now() - INTERVAL 5 MINUTE
)
SELECT
    recent.recent,
    (recent.recent - base.mu) / nullif(base.sd, 0) AS z
FROM base, recent;
```

告警条件：`z > 3`（偏离基线 3 个标准差）。这样「正常就高」的服务不会误报，「平时 0.2 突然 0.7」才会响。z-score 这个思路跟《异常检测：z-score》一篇同源，这里把它包成 Grafana 能判定的一条标量。

## 五、通知路由

Grafana 的告警状态机是 `OK → Pending → Alerting → (恢复) OK`，`for` 时长控制 `Pending → Alerting` 的门槛。命中后按通知策略路由：

- **Slack / 邮件 / webhook**：Grafana 的 Contact Points，按 label（比如 `service=payment`）分渠道，支付服务的告警进紧急频道，日志型指标进普通频道。
- **PagerDuty / 电话升级**：on-call 场景接 PagerDuty，分「工作时间 Slack、工作时间外电话」。
- **静默（Silence）**：发布窗口、已知故障期间按标签静默，避免刷屏。

路由、升级、静默这些全在 Grafana 侧管理，QuestDB 不参与——这也是把告警放 Grafana 的价值。

## 六、五个坑

1. **告警查询必须返回标量（一行一列）。** Grafana 的阈值告警拿查询结果跟阈值比，查询得压成单个数。`SAMPLE BY` 或 `avg()` 把它折成一行，别 `GROUP BY` 出一堆行。多行要用逐行判定的场景，走 Grafana 的表格告警，别混用。
2. **`for` 时长别省。** 不加持续时长，单个毛刺采样点就触发 Alerting。时序数据噪声大，`for: 5m` 是去抖的最低配。
3. **查询要有时间上界、要便宜。** 告警是定期跑的，别写「全表扫」的查询。`WHERE timestamp > now() - INTERVAL 5 MINUTE` 这种有界窗口，配合分区裁剪，成本可控。
4. **z-score 的分母会除零。** `stddev_samp` 为 0（历史完全没波动）时 z 无穷大。用 `nullif(base.sd, 0)` 兜底，分母为 0 时不触发，避免「没数据时误报」。
5. **别把告警逻辑塞进 QuestDB。** QuestDB 没有原生告警，硬要在 SQL 里写「超过就……」只会变成一条没人执行的 `SELECT`。判定和路由都在 Grafana，QuestDB 只供数据。

## 七、下一步

- 想看指标面板怎么画、p99 怎么算，看《时序数据压缩与保留策略》和《CDF 分位数》。
- 想做「延迟突增」的具体告警，把第四节的 z-score 套到 `duration_s` 上，条件改 `z > 3`。
- 想接 on-call，把 Grafana 通知策略里的 Contact Point 换成 PagerDuty，按服务标签路由到对应值班组。

面板是给人看的，告警是替人盯的。QuestDB 把数据存得住、查得快，Grafana 把「什么时候该叫人」判定出来——两条各管一段，合起来是一条完整的可观测性链路。
