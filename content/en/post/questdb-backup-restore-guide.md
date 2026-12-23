---
title: "QuestDB Backup & Restore Complete Guide: CHECKPOINT Backups, _restore, and PITR Mechanics"
description: "A complete QuestDB backup & restore guide: CHECKPOINT CREATE/RELEASE for a consistent snapshot on a live instance, the _restore trigger-file restore flow, Enterprise built-in incremental backup and PITR mechanics, plus COPY TO offsite copies and a pitfall checklist for both OSS and Enterprise paths."
date: 2026-12-23
lastmod: 2026-12-23
slug: questdb-backup-restore-guide
tags:
  - QuestDB
  - Backup
  - Restore
  - PITR
  - CHECKPOINT
  - Data Recovery
categories:
  - Getting Started
toc: true
---

# QuestDB Backup & Restore Complete Guide: CHECKPOINT Backups, _restore, and PITR Mechanics

Time-series data is the kind you cannot afford to lose: ticks and metrics stream in continuously, and an hour of missing data will not come back. But QuestDB's data is not one file you can copy. Under the data root (typically `/var/lib/questdb`), every table lives in its own directory, split into partition directories by `PARTITION BY`, filled with columnar files. So backup work has two halves: **how to take a consistent snapshot**, and **how to come back from it after a failure**. This guide covers both, with runnable commands throughout.

## 1. Understand the layout: why a live directory copy is risky

QuestDB uses copy-on-write (COW): writes don't mutate old files in place — new versions of column files are created instead. That gives you three practical properties:

- **A stopped copy is always consistent.** Once the process is down, every column file is in a stable state; `rsync` or a cloud-disk snapshot is safe.
- **A running copy is not guaranteed.** A partition mid-write may hand you a half-written file.
- **Budget extra disk.** COW operations such as UPDATE create new files before old ones are released, so peak usage exceeds the net data size.

Rule of thumb: if you can stop the instance, do a cold copy; if you can't, pin a consistent point with a checkpoint.

## 2. Manual checkpoint backup (OSS and Enterprise)

The official manual backup is a three-step flow:

```sql
CHECKPOINT CREATE
```

```bash
# While the checkpoint is held, copy the data root (pick one)
rsync -a --delete /var/lib/questdb/ /backup/questdb-$(date +%F)/
# Or on a cloud volume: trigger an AWS EBS / Azure disk snapshot in this window
```

```sql
CHECKPOINT RELEASE
```

`CHECKPOINT CREATE` settles in-flight writes at a consistent point and holds them; `CHECKPOINT RELEASE` lets them resume. The window in between is your copy window — on a cloud volume, taking a snapshot inside it gives you a hot, consistent snapshot.

### Restoring

1. Make sure the QuestDB version you start matches the version that produced the backup;
2. Restore the root directory contents back to `/var/lib/questdb/`;
3. Touch an empty trigger file in the root:

```bash
touch /var/lib/questdb/_restore
```

4. Start the instance. The first boot from a backup runs a restore procedure (consistency check and reorganization). It happens at startup only, and **requires** the `_restore` file as an explicit signal of intent — without it, the database starts normally and nothing is restored. Once the procedure completes, delete the file and start as usual afterwards.

## 3. Enterprise built-in incremental backup and PITR

With QuestDB Enterprise, backup can be fully managed:

- **Built-in incremental backup**: configure once, run on a schedule, restore from any retained backup;
- **PITR (point-in-time recovery)**: goes further than "restore to a snapshot" — it replays replicated WAL on top of a backup and rolls forward to any requested instant. The classic use is undoing an accidental `DROP TABLE` or a destructive `UPDATE`.

PITR recovery is **two sequential boots on the same data root**, one trigger file per boot, never both at once:

1. **Restore the base**: write a `_backup_restore` file in the install root (set `backup.restore.timestamp` at or before your target). On boot, QuestDB picks the newest backup at or before that instant and rebuilds the base from the object store.
2. **Roll forward**: boot a second time with `_recover_point_in_time`. It replays WAL from the source replication object store and stops at your target; everything committed afterwards is left behind.

Mind the granularity: PITR is bounded by your backup cadence — the base is always a backup snapshot, and WAL only rolls forward from there. It is not millisecond-precise.

## 4. A lightweight alternative: COPY TO as an offsite copy

Without Enterprise, exports give you offsite or cross-region copies:

```sql
-- Export the whole table to Parquet
COPY measurements TO 'exports/measurements.parquet'

-- Export only the last quarter, then ship it to S3 / rsync offsite
COPY measurements TO 'exports/metrics_2026_12.parquet'
WHERE ts >= '2026-12-01T00:00:00Z'
```

Parquet is compressed columnar data readable by any columnar engine (Hive, Spark, DuckDB, QuestDB itself). A common lifecycle pattern: periodically `COPY TO` object storage for old months, then `DROP PARTITION` to free local disk. Note that is **lifecycle management, not a backup** — once dropped locally, only the offsite copy remains.

## 5. Pitfall checklist

- **Version mismatch**: starting an incompatible version after a restore produces confusing failures. Confirm both sides match first.
- **Forgetting `_restore`** (or leaving it in place): it is the first-boot-from-backup marker only, not a permanent file.
- **Confusing retention with backup**: `PARTITION BY DAY` plus scheduled `DROP PARTITION` is lifecycle management, and the deletion is permanent. Verify your export/backup pipeline covers the range before dropping.
- **No disk headroom**: COW rewrites need space; don't let the volume hit 100% before you back up.
- **Untested restore procedures**: a backup strategy you have never restored with is about the same as none. Run a full restore into a test instance monthly and check your critical queries.

## 6. Suggested policy

- **OSS instance**: daily checkpoint plus offsite copy (cloud snapshot or rsync); keep 7 daily and 4 weekly backups.
- **Enterprise**: enable the built-in incremental backup, retain 7+ days to cover your PITR window, with object storage as primary.
- **Both**: monthly restore drill into a test instance, verify with core queries.

## Next steps

For capacity planning and partition lifecycle, see the `PARTITION BY` day/month guide. Running Enterprise replication across instances? See the distributed replication article for read/write behavior.
