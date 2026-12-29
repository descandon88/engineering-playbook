---
title: "Broadcast join"
domain: spark
type: pattern
level: intermediate
source: "claude"
tags: [joins, broadcast, performance, py4j]
lang: en
---

**English** | [Español](broadcast-join.es.md)

# Broadcast join

A broadcast join is a `join` with no shuffle of the large table: Spark copies the whole small table to every executor, and each one joins it with its local partition. It is the key technique for joining a large fact table with a small dimension.

## The problem it solves

In a regular join (*sort-merge join*) Spark shuffles both tables to line up the keys. Joining 500 million trips with 265 zones would mean moving all 500 million over the network just to pair them with 265 rows.

## How it works

1. Spark collects the small table on the driver.
2. It sends a full copy to every executor (*broadcast*).
3. Each executor joins its partition of the large table with its local copy. The large table doesn't move.

```mermaid
flowchart TB
    Z["Small table: zones<br/>265 rows, collected on the driver"]
    Z -->|copy| E1
    Z -->|copy| E2
    Z -->|copy| E3
    subgraph E1["Executor 1"]
        t1["Trips: partition 1"]
        z1["Copy of zones"]
    end
    subgraph E2["Executor 2"]
        t2["Trips: partition 2"]
        z2["Copy of zones"]
    end
    subgraph E3["Executor 3"]
        t3["Trips: partition 3"]
        z3["Copy of zones"]
    end
```

*Only the small table travels; the trips stay put.*

|  | Sort-merge join | Broadcast join |
| --- | --- | --- |
| Operator in `explain()` | `SortMergeJoin` | `BroadcastHashJoin` |
| Shuffles | Two `Exchange hashpartitioning`, one per table | One `BroadcastExchange` of the small table |
| Good for | Two large tables | One large table and one small table |

## How it is triggered

- **Automatically:** when Spark estimates a table is smaller than `spark.sql.autoBroadcastJoinThreshold` (10 MB by default). With AQE it can also switch to broadcast at runtime if a table turns out small, for example after a filter.
- **Forced with a hint**, when you know the table is small:

```python
from pyspark.sql.functions import broadcast

viajes.join(broadcast(zonas), viajes.PULocationID == zonas.LocationID)
```

## Limits

- The broadcast table is kept whole in every executor's memory and goes through the driver first. If it weighs several GB it can cause *OutOfMemory* errors.
- Only one side can be broadcast, depending on the join type: in a `left join`, the right table. It doesn't apply to a `full outer join`.

Rule of thumb: large fact table + small dimension table = broadcast. For example trips with zones, sales with products or events with countries.

## Shuffle vs broadcast

Both move data between executors, but a shuffle distributes (each row goes to a single destination based on its key) while a broadcast copies (each row of the small table goes to every executor).

|  | Shuffle | Broadcast |
| --- | --- | --- |
| What it does | Redistributes rows by key | Copies a whole table to every executor |
| Destination of each row | A single executor | Every executor |
| What moves | Everything entering the operation, sometimes from both tables | Only the small table |
| Path | Executor to executor, with disk writes | Driver to executors, in memory |
| Cost | Grows with total data volume | Grows with small-table size × number of executors |
| Used in | `groupBy`, `join`, `orderBy`, `distinct`, `repartition` | Joins only (and *broadcast variables*) |
| In `explain()` | `Exchange hashpartitioning` / `rangepartitioning` | `BroadcastExchange` + `BroadcastHashJoin` |

Broadcast replaces the shuffle only in joins. A `groupBy` or an `orderBy` always needs a shuffle, because it gathers rows of the same table spread across partitions.

## Checking in code which join Spark chose

You can read the physical plan as text and look for the join operator, instead of scanning `explain()` by eye.

```python
normal = trips.join(zones, trips.PULocationID == zones.LocationID)
plan_normal = normal._jdf.queryExecution().executedPlan().toString()
print("usa BroadcastHashJoin:", "BroadcastHashJoin" in plan_normal)
print("usa SortMergeJoin    :", "SortMergeJoin" in plan_normal)
```

| Part | What it is |
| --- | --- |
| `_jdf` | The real Java object behind the PySpark DataFrame, accessed through Py4J. Internal API |
| `queryExecution()` | Catalyst object holding every stage of the plan: logical, analyzed, optimized and physical |
| `executedPlan()` | Final physical plan, the same one `explain()` shows |
| `toString()` | Turns the plan into text you can search |

With a `zones` table of a few KB, the join without a hint comes out as `BroadcastHashJoin`: Spark decides on its own because the table is below `spark.sql.autoBroadcastJoinThreshold`. With `spark.conf.set("spark.sql.autoBroadcastJoinThreshold", -1)` automatic broadcast is disabled and the same join becomes a `SortMergeJoin`.

- Before an action, with AQE the plan is the initial one (`AdaptiveSparkPlan isFinalPlan=false`). AQE may change the join at runtime.
- With Spark Connect (Databricks serverless or shared clusters) `_jdf` doesn't exist. Use `explain()` there.

## What `_jdf` is

`_jdf` doesn't transform the DataFrame: it is an attribute (no parentheses) holding the reference to the real Java object. Spark runs in the JVM, and PySpark is a thin layer that passes commands to it.

```mermaid
flowchart LR
    subgraph PY["Python process"]
        DF["trips: PySpark DataFrame<br/>_jdf = reference to the Java object<br/>no data or plan of its own"]
    end
    subgraph JVM["JVM: the real Spark"]
        DS["Dataset[Row]<br/>plan, Catalyst, queryExecution()"]
    end
    DF -->|Py4J| DS
```

*The Python DataFrame only holds a reference; the JVM does the work.*

- **Real object:** a `Dataset[Row]` in the JVM. In Scala, `DataFrame` is another name for `Dataset[Row]`. The plan, Catalyst and `queryExecution()` live there.
- **Python DataFrame:** a remote control that stores that object's address in `_jdf`.
- **Py4J:** the bridge that lets Python call methods on Java objects.

PySpark uses `_jdf` in every operation. Simplified, this is how `filter` is implemented:

```python
def filter(self, condition):
    jdf = self._jdf.filter(condition._jc)    # the JVM does the filter
    return DataFrame(jdf, self.sparkSession)  # wrapped in a new Python DataFrame
```

`normal._jdf.queryExecution()` uses that same access to call a Java method PySpark doesn't expose in its public API. The underscore marks it as internal: it can change between versions and doesn't exist with Spark Connect, where Python talks to a remote server instead of a local JVM.
