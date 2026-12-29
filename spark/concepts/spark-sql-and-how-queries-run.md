---
title: "Spark SQL and how queries run"
domain: spark
type: concept
level: intermediate
source: "dataexpert.io (chapter 5)"
tags: [spark-sql, catalyst, logical-plan, physical-plan, explain, aqe]
lang: en
---

**English** | [Español](spark-sql-and-how-queries-run.es.md)

# Spark SQL and how queries run (chapter 5)

Source: dataexpert.io, chapter 5, lesson [Spark SQL and How Queries Run](https://learn.dataexpert.io/lesson/sparksqlandhowqueriesrun-a2154?view=read).

Spark never runs your SQL or DataFrame text: it runs the plan the optimizer builds from it. That's why a slow query is fixed by reading the plan, not by rewriting the syntax.

## The mental model: a restaurant

The lesson uses a restaurant. SQL and DataFrame calls are two ways of handing the waiter the same order. The kitchen doesn't cook the paper slip, it cooks a plan built from the order.

So rewriting a slow SQL query as DataFrame code doesn't make it faster: both compile to the same plan.

## From text to execution

```mermaid
flowchart LR
    A[SQL] --> C[SparkSession]
    B[DataFrame API] --> C
    C -->|parse + resolve names in the catalog| D[Logical plan]
    D -->|Catalyst rules| E[Optimized logical plan]
    E -->|size estimates| F[Physical plan]
    F -->|AQE rechecks real sizes| G[Execution]
```

1. **SparkSession and catalog.** Whatever the API, the query lands on the `SparkSession`. Spark parses the text into a tree of steps and resolves every name against the **catalog**, which lists the known tables and columns (does `customers` exist? does it have a `country` column?).
2. **Logical plan.** The resolved tree describes **what** you want, not how. SQL and DataFrame produce the same tree, so the choice of API is cosmetic, not a performance lever.
3. **Catalyst.** A set of rewrite rules optimizes the logical plan.
4. **Physical plan.** Spark chooses **how** to run it, mainly the join strategy, based on estimated sizes.

## What Catalyst does

Example query: orders joined to customers, filtered to one country, totals per day.

```mermaid
flowchart TB
    subgraph Before["Before Catalyst"]
        O1[read orders] --> J1[join]
        C1[read customers] --> J1
        J1 --> F1["filter country = 'DE'"]
        F1 --> A1[totals per day]
    end
    subgraph After["After Catalyst"]
        O2[read orders] --> J2[join]
        C2["read customers<br/>filter pushed to reader<br/>only needed columns"] --> J2
        J2 --> A2[totals per day]
    end
```

- **Predicate pushdown:** the country filter only touches `customers` columns, so in an inner join Catalyst moves it below the join. Only that country's customers reach the join.
- **Column pruning:** columns the query never uses are not read.
- **Pushdown to the file reader:** a plain filter can be handed to the file reader, which drops non-matching rows before they are loaded into memory.

**The failure case:** replace `country = 'DE'` with a Python UDF that does the same check. Catalyst can't translate arbitrary Python, so none of these rules fire, and every customer row is read in full before the UDF runs. Catalyst only optimizes declarative operations it can inspect; anything opaque blocks it, in any API. See [UDFs vs native functions](../best-practices/udf-vs-native-functions.md).

## The physical plan depends on size estimates

| Case | Strategy | Shuffles |
| --- | --- | --- |
| One table is small (under 10 MB by default) | **Broadcast join**: the small table is copied to every executor | 0 for the large table |
| Both tables are large | **Sort-merge join**: both tables are shuffled and sorted by the key | 2, one per table |

Each shuffle shows up in the plan as an `Exchange` and separates two stages.

**The catch:** Spark judges size by its statistics, not by actually measuring the data. If the estimate says "large" for a table that is small, it loses the broadcast and the join becomes two expensive shuffles. Wrong statistics, not wrong code, can be the real cost. See [Broadcast join](../patterns/broadcast-join.md).

## Checking what actually ran

Don't guess what Spark chose: ask it.

```python
df.explain("extended")   # also prints the logical plans
```

```sql
EXPLAIN EXTENDED
SELECT c.country, o.day, SUM(o.total)
FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE c.country = 'DE'
GROUP BY c.country, o.day
```

- Read the physical plan **bottom-up**: scans first, then any `Exchange`, then the join.
- A **broadcast join** means the small side was copied everywhere.
- A **sort-merge join** with an `Exchange` under each side means both tables were shuffled.
- **AQE** (on by default) rechecks real sizes during execution and can switch a sort-merge join to a broadcast join. The plan printed before running isn't guaranteed to be the one that executed: run the query before trusting it.

More detail in [Reading a physical plan with explain()](reading-physical-plans.md).

## Takeaway

For a slow query, don't rewrite the slip. Open the plan, see what Catalyst changed and which strategy Spark chose, and fix the real cause: an opaque UDF, a filter that can't be pushed down, or wrong statistics.
