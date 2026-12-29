---
title: "Reading a physical plan with explain()"
domain: spark
type: concept
level: intermediate
source: "claude"
tags: [explain, catalyst, physical-plan]
lang: en
---

**English** | [Español](reading-physical-plans.es.md)

# Reading a physical plan with explain()

`plan.explain(mode="formatted")` shows what Spark will actually run after optimizing. Each `Exchange` is a shuffle and separates two stages. Read the plan from bottom to top.

```mermaid
flowchart TB
    S1["Stage 1<br/>Scan csv, Filter, partial HashAggregate"] --> E1["Exchange: shuffle for groupBy<br/>hashpartitioning(Borough, 200)"]
    E1 --> S2["Stage 2<br/>final HashAggregate by Borough"]
    S2 --> E2["Exchange: shuffle for orderBy<br/>rangepartitioning(zonas DESC, 200)"]
    E2 --> S3["Stage 3<br/>Sort descending"]
    S3 --> DR["Driver: collect()<br/>receives a list of Row"]
```

*Two shuffles split the query into three stages.*

| Operator | What it tells you |
| --- | --- |
| `Scan csv` + `ReadSchema` | Columns actually read. If only `Borough` appears, Catalyst dropped the rest (*column pruning*) |
| `Filter` | The filter, plus an `isnotnull(...)` that Spark adds on its own |
| `HashAggregate` (partial) | Each partition counts its own data before the shuffle, so little data travels |
| `Exchange hashpartitioning(col, 200)` | Shuffle by key, typical of `groupBy` and `join` |
| `HashAggregate` (final) | Combines the partial counts after the shuffle |
| `Exchange rangepartitioning(...)` | Range shuffle, typical of `orderBy` |
| `Sort` | Sorting within each partition after the range split |
| `AdaptiveSparkPlan` | AQE is on: it can merge the 200 partitions into a few if there is little data |

200 is the default value of `spark.sql.shuffle.partitions`.

## What Catalyst does before running

- **Column pruning:** removes unused columns, like `zona_upper` in the example.
- **Predicate pushdown:** moves filters as close to the read as possible.
- **Two-phase aggregation:** partial before the shuffle and final after it.

Exercise to see it: change `col("Zone")` to `upper(col("Zone"))`, add `"zona_upper"` to the `groupBy` and run `explain()` again. The column now shows up in the `ReadSchema` and in the `Exchange`.
