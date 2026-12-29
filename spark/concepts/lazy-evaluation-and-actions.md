---
title: "Lazy evaluation and actions"
domain: spark
type: concept
level: basic
source: "claude"
tags: [lazy-evaluation, actions, collect]
lang: en
---

**English** | [Español](lazy-evaluation-and-actions.es.md)

# Lazy evaluation and actions

Spark doesn't run transformations when you write them: it builds a plan and only executes it when an action needs it. That's why defining transformations takes a fraction of a millisecond and the action takes all the time.

```python
plan = (
    df.filter(col("Borough") != "Unknown")      # narrow
    .withColumn("zona_upper", col("Zone"))      # narrow
    .groupBy("Borough")                          # wide
    .agg(count("*").alias("zonas"))
    .orderBy(col("zonas").desc())                # wide
)
resultado = plan.collect()                       # action: this is where it runs
```

Waiting for the action gives Spark the complete plan, so it can optimize before running: drop unused columns, move filters close to the read and decide where shuffles are needed.

Watch out for one detail in this code: `withColumn("zona_upper", col("Zone"))` copies the column unchanged. To uppercase it you need `upper(col("Zone"))`, importing `upper` from `pyspark.sql.functions`.

## Measuring time with `perf_counter()`

`time.perf_counter()` is a high-precision stopwatch. It returns seconds from an arbitrary point, so it is only useful for subtracting two readings. It is more precise than `time.time()` and isn't affected if the system clock changes.

```python
t0 = time.perf_counter()                    # start
# ... work to measure ...
ms = (time.perf_counter() - t0) * 1000      # stop, in milliseconds
```

To compare two things, reset the stopwatch with a new `t0` before each one. In the exercise, the first reading (defining the plan) is almost 0 ms and the second (`collect()`) is hundreds or thousands: numeric proof of lazy evaluation.

## `collect()` and other actions

`collect()` does two things: it triggers plan execution and brings every result row to the driver as a Python list of `Row` objects. From then on the result is no longer a DataFrame; you loop over it with `for`, and `row.asDict()` turns a row into a dictionary.

| Action | Returns | When to use it |
| --- | --- | --- |
| `collect()` | All rows to the driver | Only with small results |
| `show(n)` | Prints n rows (20 by default) | Quick look at data |
| `take(n)` | List with n rows | Inspect a sample |
| `count()` | Number of rows | Validate volumes |
| `write` | Writes to files or tables | Save large results |

The risk of `collect()` is pulling millions of rows into a single machine's memory: the driver runs out of memory and the job fails.

## Related

- Course view (dataexpert.io, chapter 7): [PySpark DataFrames: lazy transformations and actions](pyspark-lazy-transformations-and-actions.md)
