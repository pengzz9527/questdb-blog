---
title: "QuestDB PostgreSQL Wire Protocol：用 psql 和 pandas 直连时序库"
description: "QuestDB 的 8812 端口说的是 PostgreSQL 线协议，psql、pandas、JDBC 不用装专用驱动就能直连。本文给出可复制的 Docker 启动命令，演示 psql 查询、pandas 拉取 tick 表、JDBC 连接串，外加 OFFSET、写通道、事务、参数绑定、元命令五个坑。"
date: 2026-12-20
lastmod: 2026-12-20
slug: questdb-postgres-wire-protocol
tags:
  - QuestDB
  - PostgreSQL 线协议
  - psql
  - pandas
  - JDBC
categories:
  - 入门
toc: true
---

# QuestDB PostgreSQL Wire Protocol：用 psql 和 pandas 直连时序库

选 QuestDB 最被低估的一点：它的 8812 端口说的是 **PostgreSQL 线协议**（PostgreSQL wire protocol）。意思是——psql、psycopg2、JDBC 的 postgresql 驱动、DBeaver、Grafana 的 Postgres 数据源，全部拿来就能用，不用装任何专用查询驱动。本文把"一条命令起库 → psql 查询 → pandas 拉数 → JDBC 连接"整条链路走通，最后列清这个协议在 QuestDB 上踩得到的五个坑。

## 一、先起一个带 PG 端口的 QuestDB

```bash
docker run -ti --rm --name questdb \
  -e QDB_PASSWORD=quest \
  -p 8812:8812 \
  -p 9009:9009 \
  questdb/questdb:latest
```

8812 是 PG 线协议端口，9009 是 ILP 写入端口。默认用户名 `admin`，密码由 `QDB_PASSWORD` 指定（不设则允许空密码，生产别这么干）。

装一个 psql 客户端（只装客户端，不需要装 Postgres 服务端）：

```bash
sudo apt install -y postgresql-client
psql -h 127.0.0.1 -p 8812 -U admin -d qdb
```

`-d qdb` 是默认库名。连上之后就是一个普通 psql 会话：

```sql
CREATE TABLE ticks (
    sym SYMBOL,
    px DOUBLE,
    sz DOUBLE,
    ts TIMESTAMP
) TIMESTAMP AS ts, SYMBOL INDEX 'sym_idx';

SELECT sym, px FROM ticks LATEST ON ts BY sym;
```

时序特有写法 `LATEST ON ts BY sym`、`SAMPLE BY 1h` 在 psql 里直接可用——它们是 QuestDB 的 SQL 方言，不是扩展命令，走的就是 PG 协议通道。

## 二、pandas：把 tick 表拉成 DataFrame

分析侧用 pandas 时，QuestDB 就当作"会时序方言的 Postgres"：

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

`SAMPLE BY 5m` 把 7 天逐笔成交压成 5 分钟粒度，再丢给 pandas 做截面统计，内存友好。SQLAlchemy 同样通用：

```python
from sqlalchemy import create_engine, text

engine = create_engine("postgresql+psycopg2://admin:quest@127.0.0.1:8812/qdb")
df2 = pd.read_sql(text("SELECT sym, AVG(px) AS avg_px FROM ticks GROUP BY sym"), engine)
```

## 三、Java / Spring 侧走 JDBC

JDBC 用标准 postgresql 驱动，连接串如下：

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

Spring Boot 里把 `spring.datasource.url` 换成上面这条、驱动用 `org.postgresql.Driver` 即可，MyBatis/JPA 的查询侧全部照常用。

## 四、五个坑，提前知道不返工

1. **没有 OFFSET。** QuestDB 的 PG 兼容层不支持 `OFFSET`，分页只能用时间窗（`ts > 上页最大 ts`）或 `LATEST ON`。BI 工具里那些自动加 `OFFSET` 的"下一页"会直接报错。
2. **写不走 PG 协议。** 8812 是查询通道，`INSERT` 可用但吞吐极低，批量写入请走 9009 的 ILP（见本站《ILP 摄入完全指南》），或者 SQL 里的 `COPY FROM STDIN`。pandas 的 `to_sql` 写 QuestDB 是错误姿势。
3. **没有 Postgres 事务。** 每条语句独立生效，`BEGIN/COMMIT` 没有跨语句原子性语义，别把应用层的两阶段提交假设带进来。
4. **参数绑定很弱。** 服务端对 `$1` 占位符支持有限，稳妥做法是客户端拼接（psql 变量、JDBC `setString` 预编译）或把常量写死在 SQL 里。
5. **目录元命令不全。** `SELECT`、`CREATE TABLE`、`ALTER TABLE`、`DROP` 都能跑；但 `\du`、`\l` 这类依赖 PG 系统目录的深度查询命令会缺数据。看表结构用 `SHOW COLUMNS FROM ticks` 或 `information_schema.columns` 更稳。

## 五、Grafana 与生产环境两点补充

Grafana 的 Postgres 数据源是这条链路里最省事的一个消费端：类型选 PostgreSQL，主机 `127.0.0.1`、端口 `8812`、库名 `qdb`、用户名密码填 QuestDB 的，保存后直接能画时序面板。注意 Grafana 默认用 `time` 字段识别时间轴，建表时把时间列命名为 `ts` 的话，在查询编辑器里手动把时间列指到 `ts` 即可。

生产环境还有两点要提前定下来。第一，PG 端口的并发连接上限很小（默认量级在几十以内），BI 工具 + Grafana + 应用各占一些连接，压力不大；真上了连接池（如 PgBouncer），放在 8812 前面加一层，不要指望 QuestDB 自己池化。第二，这条链路只读，任何"用 JDBC 更新库存/回写告警状态"的想法都要挪到业务库里做，QuestDB 只当查询出口，职责单一才稳。

## 六、下一步

- 查询性能：`EXPLAIN ANALYZE` 看执行计划，见《QuestDB 查询调优》。
- 写入高吞吐：《QuestDB ILP 摄入完全指南》《ILP 高并发写入调优》。
- 可视化：Grafana 的 Postgres 数据源直接填 `127.0.0.1:8812`，库名 `qdb`，见《Grafana 零成本 IoT 仪表板》。

*本文在 QuestDB latest（Docker，Linux amd64）验证。PG 线协议细节随版本演进，以官方文档为准。QuestDB 为其权利人商标，本站为独立技术社区，非官方。*
