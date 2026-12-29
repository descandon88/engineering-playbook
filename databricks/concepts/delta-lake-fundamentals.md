---
title: "Delta Lake: fundamentals"
domain: databricks
type: concept
level: basic
source: "dataexpert.io (chapter 3)"
tags: [delta-lake, acid, versions, time-travel]
lang: en
---

**English** | [Español](delta-lake-fundamentals.es.md)

# Delta Lake: fundamentals (chapter 3)

Source: dataexpert.io, chapter 3, lesson [Delta Lake Fundamentals: Your First Delta Table](https://learn.dataexpert.io/lesson/deltalakefundamentalsyourfirstdeltatable-79b02?view=read).

A Delta table's contents are defined by its commit log (`_delta_log`), not by whatever files are in the folder. Atomicity, version history and time travel all follow from that idea.

## What Delta Lake is

Delta Lake isn't a new file format but a storage layer on top of Parquet:

- Rows are stored in ordinary **Parquet** files (a columnar format).
- Next to them, Delta adds a **`_delta_log`** folder that works as a ledger.

The lesson explains it with a warehouse: boxes on a shelf don't count as inventory until the ledger records that they arrived. The Parquet files are the boxes and `_delta_log` is the ledger.

Every write follows two steps:

1. Save the data files.
2. Add a numbered JSON file to the log (`000...000.json`, `000...001.json`, etc.).

One log file equals one commit and one version of the table. Versions start at 0 and increase with every write.

```mermaid
flowchart LR
    subgraph LOC["Location of the orders table"]
        subgraph PQ["Parquet files: the shelf"]
            p1["part-1.parquet"]
            p2["part-2.parquet"]
            p3["part-3.parquet<br/>no commit after a crash: invisible"]
        end
        subgraph LOG["_delta_log: the ledger"]
            v0["000...000.json<br/>version 0"]
            v1["000...001.json<br/>version 1"]
        end
    end
    v0 -->|references| p1
    v1 -->|references| p2
```

*The table is what the _delta_log says, not what is in the folder.*

## Atomicity: the A in ACID

A write either lands completely or not at all. If a job writes 3 of 4 files and the cluster crashes before the commit is added, the table version doesn't advance: readers see exactly the previous version, as if the job never ran. A Parquet folder with no log, by contrast, would show the partial files.

## Creating a Delta table: SQL or Python

Both paths produce the same Parquet files and the same `_delta_log`. Use one or the other, never both for the same write.

```sql
CREATE TABLE orders USING DELTA AS SELECT ...
```

```python
df.write.format("delta").saveAsTable("orders")
spark.read.format("delta").load(location)   # read from its location
```

In Databricks Delta is the default format, so `USING DELTA` can be omitted. The first write is version 0.

## Checking with DESCRIBE EXTENDED

`DESCRIBE EXTENDED orders` shows the columns and, below them, the detailed table information. Two fields matter:

- **Provider:** should say `delta`. If it says `parquet` or `csv`, it is a plain table with no log: no atomic writes and no history.
- **Location:** the folder containing the Parquet files and `_delta_log`.

## Overwrite doesn't delete earlier data

Overwriting the table adds a new version to the log. Readers see the new rows, but the previous version's files stay on disk.

| Command | What it does |
| --- | --- |
| `df.write.format("delta").mode("overwrite").saveAsTable("orders")` | Overwrites from Python: creates version 1 |
| `INSERT OVERWRITE orders SELECT ...` | Overwrites from SQL |
| `DESCRIBE HISTORY orders` | Lists every version, newest first, with timestamp and operation |
| `SELECT * FROM orders VERSION AS OF 0` | Reads the table as it was at version 0 (*time travel*) |

## Limits of time travel

History isn't a backup. `VACUUM` deletes files no longer referenced by any current version once they exceed the retention period (7 days by default). After that, `VERSION AS OF` on those versions fails. What Delta guarantees is correctness at read time: nobody sees a half-written table.
