---
title: "rollup y cube"
domain: spark
type: concept
level: intermedio
source: "claude"
tags: [agregaciones, rollup, cube, grouping]
lang: es
---

[English](rollup-and-cube.md) | **Español**

# rollup y cube

`rollup` es un `groupBy` que además calcula subtotales y un gran total en la misma consulta. Las filas de subtotal y total llevan `null` en las columnas que se resumieron.

```mermaid
flowchart LR
    R["Cada fila de entrada<br/>ej. Manhattan"] --> X["Expand<br/>una copia por nivel"]
    X --> c1["Copia con el valor<br/>Manhattan"]
    X --> c2["Copia con null<br/>para el gran total"]
    c1 & c2 --> H["HashAggregate<br/>después del shuffle"]
    H --> O["Resultado<br/>una fila por borough<br/>más una fila null = gran total"]
```

*rollup agrega una fila de gran total con null en la columna.*

```python
(
    tj.rollup("pickup_borough")
    .agg(count("*").alias("viajes"))
    .orderBy(col("pickup_borough").asc_nulls_last())
    .show()
)
```

`asc_nulls_last()` ordena alfabéticamente y deja los `null` al final, así la fila del gran total queda abajo, como el "Total" de una planilla.

## Niveles con varias columnas

`rollup` sigue el orden de las columnas, de lo más detallado a lo más general. `rollup("pickup_borough", "payment_type")` calcula:

| Nivel | Agrupa por | Ejemplo de fila |
| --- | --- | --- |
| Detalle | `pickup_borough`, `payment_type` | Manhattan, tarjeta, 40 |
| Subtotal | `pickup_borough` | Manhattan, `null`, 50 |
| Gran total | nada | `null`, `null`, 100 |

El orden importa: `rollup("a", "b")` da subtotales por `a` pero no por `b`.

## rollup vs cube

- **`rollup("a", "b")`:** niveles jerárquicos (a, b), (a) y total.
- **`cube("a", "b")`:** todas las combinaciones (a, b), (a), (b) y total. Sirve cuando las columnas no tienen jerarquía.
- En SQL: `GROUP BY ROLLUP(...)` y `GROUP BY CUBE(...)`.

## El null ambiguo y grouping()

Si los datos ya traen `null` en la columna, no se distingue "valor desconocido" de "gran total". `grouping(col)` devuelve 1 en las filas de subtotal o total y 0 en las de detalle:

```python
from pyspark.sql.functions import grouping

tj.rollup("pickup_borough").agg(
    count("*").alias("viajes"),
    grouping("pickup_borough").alias("es_total")
)
```

## Qué pasa por dentro

`rollup` es wide, como `groupBy`: hace shuffle. En `explain()` aparece un operador `Expand` antes del `HashAggregate`. Spark duplica cada fila una vez por nivel (una copia con el valor y otra con `null`) y después agrupa. Con muchas columnas multiplica las filas antes del shuffle.
