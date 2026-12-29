---
title: "Shuffle"
domain: spark
type: concept
level: intermediate
source: "claude"
tags: [shuffle, partitions, performance]
lang: en
---

**English** | [Español](shuffle.es.md)

# Shuffle

A shuffle redistributes data across partitions (and across machines) so that records that must be processed together end up in the same partition. Grouping, joining and sorting need it, and it is usually the most expensive part of a job.

## Why it exists

Spark splits data into partitions spread across executors. If you want total sales per country and Uruguay's records sit in 10 different partitions, the total can't be computed until they are brought together. The shuffle moves them so each key lands in a single partition.

## How it works

1. **Shuffle write:** each partition splits its records by destination key and writes them to disk.
2. **Transfer:** the data travels over the network to the executor that owns each key.
3. **Shuffle read:** the destination partition reads the blocks it received and continues processing.

Every shuffle marks the boundary between two stages of the execution plan.

```mermaid
flowchart LR
    subgraph Before["Before: mixed partitions"]
        P1["Partition 1<br/>UY AR BR UY"]
        P2["Partition 2<br/>AR BR UY AR"]
        P3["Partition 3<br/>BR UY AR BR"]
    end
    subgraph After["After: grouped by key"]
        A["Partition A<br/>UY UY UY UY"]
        B["Partition B<br/>AR AR AR AR"]
        C["Partition C<br/>BR BR BR BR"]
    end
    P1 & P2 & P3 --> A & B & C
```

*A shuffle gathers all rows of each key into one partition.*

In a `groupBy("country")`, Spark can't sum Uruguay until every UY row is in the same partition. The crossing lines are the expensive part: the more data travels them, the slower the job.

## Why it is expensive

- Disk writes and reads.
- Network transfer between machines.
- Serialization and deserialization of records.
- Risk of **data skew**: if one key holds far more data than the rest, one partition becomes huge and slows down the whole stage.

## How to reduce it

| Technique | What it achieves |
| --- | --- |
| Filter and select columns before a `join` or `groupBy` | Fewer rows and bytes are moved |
| Broadcast join | The small table is copied to every executor and the large one is not shuffled |
| Avoid unnecessary `repartition` or `orderBy` | Removes a full shuffle |
| Tune `spark.sql.shuffle.partitions` (default 200) | Reasonably sized partitions |
| AQE (Adaptive Query Execution) | Adjusts partitions and joins at runtime; on by default in Databricks |

## Related

- Course view (dataexpert.io, chapter 7): [PySpark DataFrames: lazy transformations and actions](pyspark-lazy-transformations-and-actions.md)
