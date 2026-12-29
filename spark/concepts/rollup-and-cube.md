---
title: "rollup and cube"
domain: spark
type: concept
level: intermediate
source: "claude"
tags: [aggregations, rollup, cube, grouping]
lang: en
---

**English** | [Español](rollup-and-cube.es.md)

# rollup and cube

`rollup` is a `groupBy` that also computes subtotals and a grand total in the same query. Subtotal and total rows carry `null` in the columns that were summarized.

```mermaid
flowchart LR
    R["Each input row<br/>e.g. Manhattan"] --> X["Expand<br/>one copy per level"]
    X --> c1["Copy with the value<br/>Manhattan"]
    X --> c2["Copy with null<br/>for the grand total"]
    c1 & c2 --> H["HashAggregate<br/>after the shuffle"]
    H --> O["Result<br/>one row per borough<br/>plus one null row = grand total"]
```

*rollup adds a grand-total row with null in the grouped column.*

```python
(
    tj.rollup("pickup_borough")
    .agg(count("*").alias("viajes"))
    .orderBy(col("pickup_borough").asc_nulls_last())
    .show()
)
```

`asc_nulls_last()` sorts alphabetically and puts `null` last, so the grand-total row ends up at the bottom, like the "Total" row of a spreadsheet.

## Levels with several columns

`rollup` follows the column order, from most detailed to most general. `rollup("pickup_borough", "payment_type")` computes:

| Level | Groups by | Example row |
| --- | --- | --- |
| Detail | `pickup_borough`, `payment_type` | Manhattan, card, 40 |
| Subtotal | `pickup_borough` | Manhattan, `null`, 50 |
| Grand total | nothing | `null`, `null`, 100 |

Order matters: `rollup("a", "b")` gives subtotals by `a` but not by `b`.

## rollup vs cube

- **`rollup("a", "b")`:** hierarchical levels (a, b), (a) and total.
- **`cube("a", "b")`:** every combination (a, b), (a), (b) and total. Useful when the columns have no hierarchy.
- In SQL: `GROUP BY ROLLUP(...)` and `GROUP BY CUBE(...)`.

## The ambiguous null and grouping()

If the data already contains `null` in the column, you can't tell "unknown value" from "grand total". `grouping(col)` returns 1 on subtotal or total rows and 0 on detail rows:

```python
from pyspark.sql.functions import grouping

tj.rollup("pickup_borough").agg(
    count("*").alias("viajes"),
    grouping("pickup_borough").alias("es_total")
)
```

## What happens under the hood

`rollup` is wide, like `groupBy`: it shuffles. In `explain()` an `Expand` operator appears before the `HashAggregate`. Spark duplicates each row once per level (one copy with the value and one with `null`) and then groups. With many columns it multiplies the rows before the shuffle.
