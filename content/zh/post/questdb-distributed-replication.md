---
title: "QuestDB 复制与分布式：WAL 对象存储复制、主从切换与读扩展"
description: "单机 QuestDB 快，但生产要扛节点故障、扛读压力。QuestDB Enterprise 的复制方案是 WAL 流到对象存储、副本节点拉取：一个主、N 个从，角色运行时可切换，主节点性能零影响。本文把 replication.role、对象存储配置、SWITCH ROLE 的重启坑与参考表不复制的例外一次讲清。"
date: 2026-12-02
lastmod: 2026-12-02
slug: questdb-distributed-replication
tags:
  - QuestDB
  - 复制
  - 分布式
  - 高可用
  - 读扩展
categories:
  - 实战
toc: true
---

# QuestDB 复制与分布式：WAL 对象存储复制、主从切换与读扩展

单机 QuestDB 写入快、查询快，但生产环境会提三个问题：节点挂了怎么办？查询压力涨了怎么办？历史数据要回放到任意时间点怎么办？QuestDB 的高可用是两层结构，**服务端复制**让集群扛住丢节点（Enterprise 功能，本文主角），**客户端韧性**让你的应用在故障切换期间不掉数据。两层配合才是一条完整的 HA 链路。

## 1. 架构：主写 WAL → 对象存储 → 副本拉取

```
主节点(primary)  ──上传 WAL 段──▶  对象存储(S3/Azure/GCS/NFS)  ──副本轮询下载──▶  副本节点 1..N
```

主节点把写入先落到本地 WAL（Write Ahead Log），再把压缩后的 WAL 段上传到对象存储；每个副本节点定期轮询、下载并回放这些段，保持数据热备。这个"经对象存储中转"的解耦带来几个实用性质：

- **副本可加可减**，主节点完全无感知、无性能影响——官方明确副本不影响主节点性能。
- **副本可以跨地域**放，就近读。
- **对象存储同时是恢复介质**：任意时间点的 WAL 段都在上面，可做 PITR（point-in-time recovery）。
- 支持的对象存储：AWS S3、Azure Blob、GCS、NFS 已可用，HDFS 在规划中。

**主从切换是运行时完成的**：`SWITCH ROLE` 一条 SQL 就能把某个副本就地提升为主，两个节点都不用重启。热备策略下，恢复就是提一个副本；冷备策略下，用最近快照加 WAL 段重建一个新主，慢但省资源。

## 2. 最小配置

每个节点在 `server.conf` 里设两个关键项：

```properties
# 主节点
replication.role=primary
replication.object.store=s3::bucket=questdb-wal;region=ap-northeast-1;access_key=...;secret_key=...
```

```properties
# 副本节点
replication.role=replica
replication.object.store=<同一对象存储的凭据串>
replication.replica.poll.interval=1000   # 毫秒，默认 1s
```

`replication.object.store` 是 `scheme::key1=value;key2=value` 形式的连接串。格式、各 provider 的完整键位看官方的 Replication 配置页。

## 3. 运行时切换与那个必踩的重启坑

`SWITCH ROLE` 在 Enterprise 3.3.3+ 支持运行时切换角色，**它只改运行态，不改 server.conf**。官方文档在这里放了一个 danger 级别的提示，值得原样记下来：

- 降级（主 → 副本）的节点如果带着 `replication.role=primary` 重启，会在同一个对象存储上变成**第二个主**，数据开始分叉；
- 升级（副本 → 主）的节点如果带着 `replication.role=replica` 重启，会**静默自我降级**，你以为有主，其实没了。

所以流程是：`SWITCH ROLE` 之后，**两个节点的 server.conf 都要改成新角色，再允许任一节点重启**。计划内迁移（把主迁到另一台机器）官方给的是 `primary-catchup-uploads` 这个一次性模式：节点以主启动、把挂起的交易全部上传完就退出，再切配置重启。

## 4. 哪些表会被复制：例外清单

复制只作用于 **WAL 启用的表**——即有指定时间戳且做了分区的表，这覆盖了绝大多数时序场景。两类例外要自己处理：

1. **无时间戳的参考表（维表、配置表）** 不自动复制。要么在每个实例上各灌一份，要么用存储策略把它们挂到别处。
2. `replication.disabled.tables` 可以把个别表摘出复制（逗号分隔，reloadable，不用重启），摘出的表留在本地：主不上传、副本不下载。

审计侧的细节：`sys.view_audit` 的表定义与存储策略会复制，但行不复制——每个节点记自己的读；`sys.acl_audit_log`（Enterprise 4.2.1+）则连定义带行都复制。副本在被创建该表之前提升，会用自己的 `acl.audit.storage.policy` 建表，所以升级前每个节点都要把这个属性配好。

## 5. 客户端那一层：failover + store-and-forward

服务端复制解决"集群扛得住丢节点"，客户端特性解决"你的应用跟着主走"：

- **Client failover**：客户端配一组 host，连接断了就沿列表走，主换了它自己跟上。
- **Store-and-forward**：未确认的写缓冲在本地，主节点宕机期间生产者不丢数据，恢复后补传。

这两个能力对所有原生客户端可用，不依赖 Enterprise。

## 6. 复制集群里的存储策略与冷存储

存储策略（`TO PARQUET` / `DROP LOCAL` 的 TTL）的定义存在 WAL 支撑的系统表里，**策略本身走 WAL 管道复制到每个节点**；但**执行是每个节点独立的**——Parquet 文件本地生成、本地调度，主和副本可能在不同时刻处于不同状态（主已转 Parquet、副本还没到检查周期），这是暂时的，各节点检查任务跑完后集群收敛。

冷存储（cold storage）更讲究：整个集群指定一个 **manager** 实例负责上传分区、写清单、跑远端垃圾回收，其余节点是 **refresher**，只读镜像。manager 角色独立于主/从，四种组合都合法——把 manager 放到副本上，上传与 GC 的活儿就从主节点挪开了。

## 7. 选型与容量速记

- 对象存储是整个复制链路的中转与恢复介质，**NFS 适合测试环境**，生产用云对象存储（S3/Azure/GCS）。注意 4.2.1+ 起，S3 兼容存储必须在 `PutObject` 上支持或忽略 `If-Match`/`If-None-Match` 头，否则主节点起不来。
- 调优旋钮集中在 `cairo.wal.segment.rollover.size`（默认 2MiB）、`replication.primary.compression.level`（zstd 1–22，默认 1）、`replication.primary.sequencer.part.txn.count`（默认 5000，网络窄时调小）、副本轮询间隔。
- 想多主（多个节点写同一张表）是 QuestDB 博客里讨论过的形态，属于更进阶的企业部署，生产前读《The Inner Workings of Distributed Databases》那篇博客再动。
- 运维模式可选自管，也可以 QuestDB 团队代管（BYOC，基础设施还是你的，CloudFormation/Lighthouse 可审计）。

## 下一步

- 副本提升失败（refused switch）的排查：failover 文档里有专门一节。
- 客户端 failover 与 store-and-forward 的参数在各自的概念页。
- 把 `sys.metrics` 接进 Grafana，复制延迟（主上传 vs 副本应用）直接上图。
