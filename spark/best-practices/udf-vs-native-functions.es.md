---
title: "UDF de Python y when()"
domain: spark
type: best-practice
level: intermedio
source: "claude"
tags: [udf, pandas-udf, when, performance]
lang: es
---

[English](udf-vs-native-functions.md) | **Español**

# UDF de Python y when()

Una UDF (*User Defined Function*) aplica una función de Python a cada fila. Es lenta porque cada fila sale de la JVM hacia un proceso Python y vuelve, y Catalyst no puede optimizarla. Las funciones nativas como `when()` resuelven la mayoría de los casos sin ese costo.

```mermaid
flowchart TB
    subgraph W["when(): expresión nativa"]
        direction LR
        a1["Filas en la JVM"] --> a2["CASE WHEN<br/>optimizado por Catalyst"] --> a3["Resultado en la JVM"]
    end
    subgraph U["UDF de Python"]
        direction LR
        b1["Filas en la JVM"] -->|serializa| b2["Python worker<br/>fila por fila, caja negra"] -->|deserializa| b3["Resultado en la JVM"]
    end
```

*when() se queda en la JVM; una UDF de Python va y vuelve.*

## UDF de Python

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

- El tipo de retorno es obligatorio. Si la función devuelve otro tipo, Spark pone `null` sin dar error.
- Los nulos de entrada los tiene que manejar la función.
- En `explain()` aparece como `BatchEvalPython`.

Tres costos la hacen lenta:

1. **Serialización:** cada fila se convierte al pasar de la JVM a Python y al volver.
2. **Fila por fila:** Python procesa de a una fila, sin vectorizar.
3. **Caja negra:** Catalyst no ve su lógica, así que no puede empujar filtros a través de ella ni generar código compilado (*whole-stage codegen*).

## when() / otherwise()

`when` es el `CASE WHEN` de SQL: una expresión nativa que corre en la JVM y Catalyst optimiza.

```python
from pyspark.sql.functions import when, col

df.withColumn(
    "zona_tipo",
    when(col("Borough") == "Manhattan", "centro")
    .when(col("Borough").isin("Brooklyn", "Queens"), "periferia")
    .otherwise("otro")
)
```

- Se evalúa en orden, como `if / elif / else`. La primera condición verdadera gana.
- Sin `.otherwise()`, las filas que no cumplen ninguna condición quedan en `null`.
- En `explain()` aparece como un `CASE WHEN` dentro de un `Project`, sin Python.

|  | `when()` | UDF de Python |
| --- | --- | --- |
| Dónde corre | JVM | Proceso Python aparte |
| Optimización de Catalyst | Sí | No, es una caja negra |
| Velocidad | Rápida | Lenta, a menudo varias veces más |
| Nulos | Predecibles | Los maneja la función |
| Uso | Condiciones, clasificaciones, reglas | Lógica imposible con funciones nativas |

## Orden de preferencia

1. Funciones nativas de `pyspark.sql.functions` (`when`, `upper`, `regexp_replace`, `split`, fechas).
2. Expresiones SQL con `expr("...")`.
3. **Pandas UDF** (`@pandas_udf`): procesa lotes como `pandas.Series` con Apache Arrow, mucho más rápida que una UDF común.
4. UDF común, como último recurso.

```python
import pandas as pd
from pyspark.sql.functions import pandas_udf

@pandas_udf("double")
def millas_a_km(millas: pd.Series) -> pd.Series:
    return millas * 1.609
```

Este ejemplo solo muestra la sintaxis: en la práctica se resuelve nativo con `col("trip_distance") * 1.609`.

Pregunta típica de entrevista: ¿por qué evitarías una UDF? Por la serialización entre JVM y Python, el procesamiento fila por fila y porque Catalyst no puede optimizarla.
