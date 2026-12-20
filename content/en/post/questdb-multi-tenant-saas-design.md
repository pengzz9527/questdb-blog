---
title: "Multi-Tenant SaaS Design in QuestDB: Isolation with PARTITION BY and SYMBOL"
description: "Designing tenant isolation for a SaaS IoT data platform: compare per-tenant tables, a shared table with a tenant SYMBOL column, and per-tenant schemas in QuestDB. Includes the recommended modeling SQL, gateway-side tenant tagging for writes, forced query filtering as a security invariant, retention-period tradeoffs, and symbol cardinality control."
date: 2026-12-20
lastmod: 2026-12-20
slug: questdb-multi-tenant-saas-design
tags:
  - QuestDB
  - Multi-tenant
  - SaaS
  - PARTITION BY
  - SYMBOL
categories:
  - Core Syntax
toc: true
---

# Multi-Tenant SaaS Design in QuestDB: Isolation with PARTITION BY and SYMBOL

The first architecture decision for a SaaS IoT data platform is not which database you use. It is **how tenants are isolated**, because that choice decides whether the system bends at 10,000 tenants or snaps at 500. QuestDB supports three common patterns, each with a completely different breaking point. Lay all three out before you pick.

## The three patterns and where each breaks

| Pattern | What you do | Comfortable until | Breaks when |
|---|---|---|---|
| A: one table per tenant | `CREATE TABLE iot_acme (...)` | < a few hundred tenants, divergent retention or schemas | cross-tenant reports need hundreds of UNIONs; DDL grows linearly |
| B: shared table + `tenant` column | one big table, `tenant SYMBOL` discriminates | most SaaS products | isolation relies on app discipline; per-tenant retention is impossible |
| C: one schema per tenant | `CREATE SCHEMA tenant_acme`, tables inside | strong isolation, per-tenant backup/ownership | cross-tenant aggregation spans schemas; admin cost grows |

Rule of thumb: **default to B**; the moment you see divergent retention or enterprise customers demanding independent backup/export, move that slice of tenants to A; reserve C for compliance-driven schema-level isolation.

## Recommended modeling for pattern B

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

Three points matter. `tenant` is low-cardinality (total tenants in the thousands at most), so a `SYMBOL` plus index makes per-tenant filters cheap, integer comparisons rather than byte scans. `device` is high-cardinality (total devices across all tenants), so the dictionary grows linearly with the fleet; at a million-scale fleet add `SYMBOL CAP` or move the dimension to `VARCHAR` (see our SYMBOL vs VARCHAR benchmark post). `PARTITION BY DAY` lets retention, migration, and partition drops all operate day-by-day.

## Write path: tag the tenant at the gateway, not in the database

In a multi-tenant SaaS the ingest path is usually device, access gateway or API, your ingest service, QuestDB. The tenant identity is fixed **at the access layer** (an API key maps to a tenant), so the rule is simple: the ingest service stamps `tenant=xxx` on every ILP line, and the database never holds an unowned row.

```
acme.sensor01,device=s01 value=21.4 1766956800000000000
→ the ingest service rewrites it as:
iot,tenant=acme,device=s01 value=21.4 1766956800000000000
```

If you want transport-level isolation (each tenant can only write to its own route), QuestDB's `server.conf` supports per-ILP-route tokens; hand each tenant a dedicated token and route. The exact syntax evolves with releases, so check the security docs for your version.

## Read path: filter injection is a security invariant

In a shared-table design, **"every query must carry a tenant filter" is a security invariant**, not a style preference. In practice: route all queries through one middleware or repository layer that appends `WHERE tenant = ?`; business code is not allowed to write bare whole-table queries. Add one integration test: execute a query with tenant A's credentials and assert that rows belonging to tenant B are exactly zero. That test outperforms any code review.

Typical query shapes:

```sql
-- Latest reading per device, one tenant
SELECT * FROM iot
WHERE tenant = 'acme'
LATEST ON ts BY tenant, device;

-- Hourly rollup for one tenant
SELECT tenant, device,
       hour ts,
       AVG(value) AS avg_v,
       MAX(value) AS max_v
FROM iot
WHERE tenant = 'acme' AND ts >= now() - 30d
SAMPLE BY 1h;
```

## Retention: the limit of global partition drops

`PARTITION BY DAY` plus `DROP PARTITION` (or enterprise TTL) removes **global partitions of the whole table**. Consequences:

- All tenants share one retention (say 90 days): one scheduled job drops old partitions; see our data retention post.
- Retention differs per tier (free tier 30 days, enterprise 7 years): global partition drops cannot express that. That is the signal to move that tenant to pattern A, where each table drops its own partitions.

Do not try row-level TTL on a shared table: QuestDB's deletion unit is the partition, and row-by-row deletes are slow and do not release space.

## Where to go next

- Write throughput: our ILP high-concurrency tuning guide.
- Retention and hot/cold layering: the data retention post.
- Type selection detail: the SYMBOL vs VARCHAR benchmark.

*Modeling and SQL verified on QuestDB latest (Docker); per-route token syntax follows the security docs of your version. QuestDB is a trademark of its owner; this site is an independent technical community, not official.*
