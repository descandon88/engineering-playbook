---
title: "Python UDFs and when()"
domain: spark
type: best-practice
level: intermediate
source: "claude"
tags: [udf, pandas-udf, when, performance]
lang: en
---

**English** | [Español](udf-vs-native-functions.es.md)

# Python UDFs and when()

A UDF (*User Defined Function*) applies a Python function to each row. It is slow because every row leaves the JVM for a Python process and comes back, and Catalyst can't optimize it. Native functions like `when()` handle most cases without that cost.

```mermaid
flowchart TB
    subgraph W["when(): native expression"]
        direction LR
        a1["Rows in the JVM"] --> a2["CASE WHEN<br/>optimized by Catalyst"] --> a3["Result in the JVM"]
    end
    subgraph U["Python UDF"]
        direction LR
        b1["Rows in the JVM"] -->|serialize| b2["Python worker<br/>row by row, black box"] -->|deserialize| b3["Result in the JVM"]
    end
```

*when() stays in the JVM; a Python UDF makes a round trip.*

## Python UDF

```python
from pyspark.sql.functions import udf, col
from pyspark.sql.types import StringType

@udf(returnType=StringType())
def clasificar_borough(b):
    if b == "Manhattan":
        return "centro"
    elif b in ("Brooklyn", "Queens"):
        return "periferia"
    return "otro"

df.withColumn("zona_tipo", clasificar_borough(col("Borough")))
```

- The return type is required. If the function returns a different type, Spark silently puts `null`.
- The function has to handle null inputs itself.
- In `explain()` it shows up as `BatchEvalPython`.

Three costs make it slow:

1. **Serialization:** each row is converted on the way from the JVM to Python and back.
2. **Row by row:** Python processes one row at a time, with no vectorization.
3. **Black box:** Catalyst can't see its logic, so it can't push filters through it or generate compiled code (*whole-stage codegen*).

## when() / otherwise()

`when` is SQL's `CASE WHEN`: a native expression that runs in the JVM and that Catalyst optimizes.

```python
from pyspark.sql.functions import when, col

df.withColumn(
    "zona_tipo",
    when(col("Borough") == "Manhattan", "centro")
    .when(col("Borough").isin("Brooklyn", "Queens"), "periferia")
    .otherwise("otro")
)
```

- It is evaluated in order, like `if / elif / else`. The first true condition wins.
- Without `.otherwise()`, rows that match no condition become `null`.
- In `explain()` it shows up as a `CASE WHEN` inside a `Project`, with no Python involved.

|  | `when()` | Python UDF |
| --- | --- | --- |
| Where it runs | JVM | Separate Python process |
| Catalyst optimization | Yes | No, it is a black box |
| Speed | Fast | Slow, often several times slower |
| Nulls | Predictable | Handled by the function |
| Use for | Conditions, classifications, rules | Logic impossible with native functions |

## Order of preference

1. Native functions from `pyspark.sql.functions` (`when`, `upper`, `regexp_replace`, `split`, dates).
2. SQL expressions with `expr("...")`.
3. **Pandas UDF** (`@pandas_udf`): processes batches as `pandas.Series` with Apache Arrow, much faster than a regular UDF.
4. Regular UDF, as a last resort.

```python
import pandas as pd
from pyspark.sql.functions import pandas_udf

@pandas_udf("double")
def millas_a_km(millas: pd.Series) -> pd.Series:
    return millas * 1.609
```

This example only shows the syntax: in practice it is solved natively with `col("trip_distance") * 1.609`.

Typical interview question: why would you avoid a UDF? Because of JVM–Python serialization, row-by-row processing, and because Catalyst can't optimize it.
