---
title: "SparkSession and local mode"
domain: spark
type: concept
level: basic
source: "claude"
tags: [sparksession, local, delta, csv]
lang: en
---

**English** | [Español](sparksession-and-local-mode.es.md)

# SparkSession and local mode

`SparkSession` is the entry point to Spark: everything goes through the `spark` object. In Databricks it already exists and is connected to the cluster. Locally you have to create it.

```python
spark = (
    SparkSession.builder.appName("modulo-de-python-pyspark · nivel-0")
    .master("local[*]")
    .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
    .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
    .getOrCreate()
)
```

| Piece | What it does |
| --- | --- |
| `SparkSession.builder` | *Builder* pattern: configurations are chained before the session is created |
| `.appName(...)` | Application name shown in the Spark UI |
| `.master("local[*]")` | Runs Spark on your machine using all cores. Not used in Databricks or on a cluster |
| `spark.sql.extensions` (Delta) | Enables Delta Lake commands such as `MERGE`, `OPTIMIZE` and `DESCRIBE HISTORY` |
| `spark.sql.catalog.spark_catalog` (Delta) | Allows creating and reading `USING DELTA` tables. Requires the `delta-spark` package; Databricks includes it |
| `.getOrCreate()` | Returns the session if it exists, or creates a new one |
| `spark.stop()` | Closes the session and frees resources. Not used in Databricks |

```mermaid
flowchart LR
    CSV[("CSV file")] --> M
    subgraph M["Your machine with local[*]: one JVM process"]
        D["Driver<br/>plans and coordinates"] --> E
        subgraph E["Executor: one thread per core"]
            c1[Core 1]
            c2[Core 2]
            c3[Core 3]
            cn["Core ..."]
        end
    end
```

*With local[*], the driver and executor share a single machine.*

On a real cluster, the driver and executors run on different machines, and shuffles travel over the network between them. Locally everything happens in one process, but the logic of stages and shuffles is the same.

## Reading a CSV

```python
df = spark.read.csv("/workspace/data/taxi_zone_lookup.csv", header=True, inferSchema=True)
```

- `header=True`: the first row defines the column names.
- `inferSchema=True`: Spark reads the data to guess the types. This triggers a read right away, even before any action.
- In production, define the schema by hand: it avoids that extra read and keeps types from changing without notice.

The example file is the New York taxi zone lookup table, with about 265 rows and the columns `LocationID`, `Borough`, `Zone` and `service_zone`.
