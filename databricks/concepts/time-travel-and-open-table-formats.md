---
title: "Time travel and open table formats"
domain: databricks
type: concept
level: intermediate
source: "dataexpert.io (chapter 4)"
tags: [time-travel, restore, vacuum, iceberg, hudi]
lang: en
---

**English** | [Español](time-travel-and-open-table-formats.es.md)

# Time travel and open table formats (chapter 4)

Source: dataexpert.io, chapter 4, lesson [Time Travel and Open Table Formats](https://learn.dataexpert.io/lesson/timetravelandopentableformats-1eb3a?view=read).

Time travel recovers data only while the removed files still physically exist on disk. That depends on the cleanup policy you choose, not on the table format.

## The incident

At 3 p.m. someone runs `DELETE FROM orders;` with no `WHERE`. At 5 p.m. the revenue report returns zero rows. Yet the four Parquet files are still in storage: the delete erased nothing from disk.

## The table is a commit log

The lesson compares it to a bank statement: the balance isn't stored by itself, it is the sum of every transaction. A Delta table works the same way:

- Parquet files are never edited: every write only adds new files.
- Every write appends a JSON entry to `_delta_log/`.
- A version is the list of files that results from replaying the log up to that commit.

## What a DELETE really does

The `DELETE` creates a new version with **remove** entries for each file. When the log is replayed, those entries cancel the earlier adds and the list ends up empty. The files remain on disk: removing a file from the log isn't deleting it from disk.

```mermaid
flowchart LR
    V0["Version 0<br/>add files 1, 2, 3<br/>table: 3 files"] --> V1["Version 1<br/>add file 4<br/>table: 4 files"]
    V1 --> V2["Version 2: DELETE<br/>remove files 1 to 4<br/>table: 0 files"]
    V2 --> V3["Version 3: RESTORE<br/>add files 1 to 4<br/>table: 4 files"]
    V2 -.- DISK[("Disk: files 1 to 4 remain in every version<br/>until VACUUM deletes those removed over 7 days ago")]
```

*DELETE hides the files; RESTORE adds them back.*

## Reading vs. fixing

| Command | Type | What it does |
| --- | --- | --- |
| `SELECT * FROM orders VERSION AS OF 1` | Read | Replays the log up to version 1. Doesn't change the table |
| `SELECT * FROM orders TIMESTAMP AS OF '2024-01-01 14:00:00'` | Read | Finds the version current at that time |
| `RESTORE TABLE orders TO VERSION AS OF 1` | Write | Creates a new commit that adds those files back. Copies no data |

Reading an old version doesn't fix the report, just as looking at last month's statement doesn't change today's balance. Only `RESTORE` fixes the table, and it does so by adding a version: the delete stays in the history.

## The catch: VACUUM

Everything depends on the files marked as removed still being on disk. `VACUUM` deletes them for good once they exceed the retention period (7 days by default). If the problem is discovered on day 9 and a `VACUUM` has already run, both `VERSION AS OF` and `RESTORE` fail. That's why time travel isn't a backup.

## Delta, Iceberg and Hudi

All three open formats share the same base: Parquet files plus a metadata layer with history. What differs is the structure of that metadata and the default cleanup policy.

| Format | Metadata | Default cleanup | Can a delete be recovered on day 9? |
| --- | --- | --- | --- |
| Delta | Flat log `_delta_log/`, one JSON per version | `VACUUM` deletes files removed more than 7 days ago | Maybe not, if `VACUUM` already ran |
| Iceberg | Metadata file → snapshots → manifests → data files | Nothing is cleaned until someone expires snapshots manually | Yes, if nobody expired snapshots |
| Hudi | Timeline with one instant per action | The cleaner keeps the last 10 commits | Depends on how many writes happened, not on days |

Recoverability doesn't depend on the format's name but on its cleanup policy: time-based (Delta), manual (Iceberg) or commit-count-based (Hudi).

## Takeaway

A table in an open format is the history you decide to keep in plain files. Every old version takes up storage, and the retention window is chosen before you need it: afterwards, cleanup processes may already have closed it.
