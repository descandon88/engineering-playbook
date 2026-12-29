---
title: "PySpark DataFrames: lazy transformations and actions"
domain: spark
type: concept
level: basic
source: "dataexpert.io (chapter 7)"
tags: [pyspark, lazy-evaluation, transformations, actions, shuffle, stages, spark-ui, skew]
lang: en
---

**English** | [Español](pyspark-lazy-transformations-and-actions.es.md)

# PySpark DataFrames: lazy transformations and actions (chapter 7)

Source: dataexpert.io, chapter 7, lesson [PySpark DataFrames: Lazy Transformations and Actions](https://learn.dataexpert.io/lesson/pysparkdataframeslazytransformationsandactions-772c3?view=read).

In PySpark, writing the plan is free: only the action, and the shuffles inside it, pay the bill.

## Lazy evaluation: the order ticket

Four lines of PySpark return instantly and then `.show()` takes minutes. The code didn't get slow; the bill just arrived.

The lesson uses a waiter's order pad: you can keep adding lines to the ticket, and the kitchen cooks nothing until the ticket is fired. Example with an `orders` table of 1 billion rows in 200 partitions (one "cook" per partition):

```python
df  = spark.read.table("orders")
df2 = df.filter(df.country == "US")          # transformation: free
df3 = df2.select("customer_id", "amount")    # transformation: free
df4 = df3.groupBy("customer_id").count()     # transformation: free
df4.show()                                   # action: fires the ticket
```

Each transformation only adds a line to the plan; no row is read. The action runs everything at once. More detail in [Lazy evaluation and actions](lazy-evaluation-and-actions.md).

## Narrow vs. wide

Once the ticket fires, every line does work, but not every line moves data.

| Type | Examples | What happens |
| --- | --- | --- |
| Narrow | `filter`, `select`, `map` | Each cook reads only its own partition; every row is judged on its own. No data moves |
| Wide | `groupBy`, `join` | All rows of a key must meet at the same cook, so partitions exchange data: a **shuffle** |

More detail in [Narrow and wide transformations](narrow-vs-wide-transformations.md).

## Why the shuffle is expensive

Each sending partition sends a "bag" of data to every partition that finishes the work. With 200 partitions on each side (the default), that is up to 200 × 200 = **40,000 bags**. It is a ceiling: some bags are empty and some data stays local.

Every bag goes through the same path:

```mermaid
flowchart LR
    B["Bag of rows"] --> S["Serialized to bytes"] --> D["Written to disk"] --> N["Sent over the network"] --> M["Another machine"]
```

Narrow lines move nothing; one wide line can move thousands of bags through disk and network. Spark must finish every bag of a shuffle before the next round starts: each round is a **stage**, and there is a stage boundary at every shuffle. More detail in [Shuffle](shuffle.md).

## Diagnosis in the Spark UI

```mermaid
flowchart TB
    A[".show() action"] --> J["Job"]
    J --> S1["Stage 1: filter, select<br/>narrow"]
    S1 --> E["Exchange<br/>the shuffle"]
    E --> S2["Stage 2: groupBy, count<br/>up to 200 tasks"]
    S2 --> T["Slowest task with the largest shuffle read<br/>skew signal"]
```

- **Job:** the work started by one action (usually one job per action, sometimes a few).
- **Stages:** the job splits exactly at the `groupBy`, where the plan shows an `Exchange`.
- **Tasks:** the second stage starts with 200 tasks, one per finishing partition; Spark may merge some, so fewer tasks is not a surprise. Each task shows its run time and its **shuffle read** (bytes pulled from the shuffle).
- **Skew:** one task that runs far longer than the rest, with a far larger shuffle read, means one key holds most of the rows and one cook does all the work. Recent Spark versions can split a skewed join automatically, but only past a size threshold.

When a job crawls, the diagnosis is always the same: **find the stage that starts at an exchange, then find its slowest task.**

## Takeaway

The plan is free to write. The cost lives in the action and, above all, in the shuffles it triggers. To speed up a job, look for the exchanges and the skewed tasks, not for "slow lines" of code.
