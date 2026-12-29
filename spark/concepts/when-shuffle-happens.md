---
title: "When a shuffle happens"
domain: spark
type: concept
level: intermediate
source: "claude"
tags: [shuffle, exchange, catalyst]
lang: en
---

**English** | [Español](when-shuffle-happens.es.md)

# When a shuffle happens

Shuffles are implicit: there is no `df.shuffle()`. A wide transformation causes one, but the shuffle only happens when an action executes the plan.

```mermaid
flowchart LR
    A["1. groupBy()<br/>only recorded in the plan"] --> B["2. Action: collect()<br/>Catalyst inserts an Exchange"] --> C["3. Execution<br/>shuffle write, network, shuffle read"]
```

*The shuffle is decided at planning time and happens at execution time.*

1. **When you write the transformation** (`groupBy("Borough")`), Spark only records in the logical plan that a grouping is needed. No data moves.
2. **When you call an action**, Catalyst builds the physical plan. It sees that grouping by `Borough` requires all rows of each borough in the same partition, and since they aren't, it inserts an **`Exchange`** operator, the technical name for a shuffle.
3. **During execution**, the `Exchange` separates two stages: the first ends with the *shuffle write* and the next starts with the *shuffle read*.

The only way to request one explicitly is `repartition(n)` or `repartition("col")`. By contrast, `coalesce(n)` reduces partitions without a full shuffle.

## How to confirm it

- **`explain()`:** every `Exchange` in the physical plan is a shuffle.
- **Spark UI** (locally at `http://localhost:4040`; in Databricks, inside the cluster or job): each shuffle separates two stages, with *Shuffle Write* and *Shuffle Read* columns showing how much data moved.

Spark sometimes avoids an expected shuffle, for example by choosing a broadcast join. `explain()` shows what Spark actually decided.
