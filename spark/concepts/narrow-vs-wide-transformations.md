---
title: "Narrow and wide transformations"
domain: spark
type: concept
level: basic
source: "claude"
tags: [transformations, shuffle, stages]
lang: en
---

**English** | [Español](narrow-vs-wide-transformations.es.md)

# Narrow and wide transformations

There are two kinds of transformations, distinguished by which partitions each output partition needs data from. Narrow transformations work on a single partition and don't shuffle. Wide transformations need data from many partitions and do.

- **Narrow:** each output partition depends on a single input partition (one to one). Each row is resolved on its own.
- **Wide:** each output partition receives data from several input partitions (many to many). It requires a shuffle and starts a new stage.

```mermaid
flowchart LR
    subgraph Narrow["Narrow: one to one, no shuffle"]
        direction TB
        n1[P1] --> m1[P1]
        n2[P2] --> m2[P2]
        n3[P3] --> m3[P3]
    end
    subgraph Wide["Wide: many to many, shuffle and new stage"]
        direction TB
        w1[P1] & w2[P2] & w3[P3] --> x1[P1] & x2[P2] & x3[P3]
    end
```

*Wide transformations move data across partitions, which is why they shuffle.*

| Narrow (no shuffle) | Wide (shuffle) |
| --- | --- |
| `filter` / `where` | `groupBy` + `agg` |
| `select`, `withColumn`, `drop` | `join` |
| `withColumnRenamed`, `cast` | `orderBy` / `sort` |
| `union` | `distinct`, `dropDuplicates` |
| `coalesce` (reduces partitions) | `repartition` |
| `sortWithinPartitions` | Window functions with `partitionBy` |

Several consecutive narrow transformations run together in the same stage, one after another on each row. This is called *pipelining*.

## Rule of thumb

Ask yourself: does this operation need to bring together rows that may live in different partitions? If yes, it is wide.

## Special cases

- **`orderBy` without `groupBy` is also wide.** A global order requires comparing rows from every partition. Spark does a range shuffle (`rangepartitioning`): each partition receives a range of values, sorts its own, and the whole result is ordered.
- **`sortWithinPartitions`** sorts only within each partition, with no shuffle. Useful when a global order isn't needed, for example before writing files.
- **`orderBy(...).limit(n)`** is optimized as a top N: each partition takes its best n and only those rows are combined. No full shuffle.
- **`join`** is usually wide, except with a broadcast join or when both tables are already partitioned by the key.

## Transformations vs actions

Actions are not a third kind of transformation. Transformations (`filter`, `groupBy`, etc.) describe the plan and return another DataFrame. Actions (`collect`, `count`, `show`, `take`, `write`) execute it and return a result or write data.

## Related

- Course view (dataexpert.io, chapter 7): [PySpark DataFrames: lazy transformations and actions](pyspark-lazy-transformations-and-actions.md)
