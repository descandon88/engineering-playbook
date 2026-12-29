---
title: "Spark SQL y cómo se ejecutan las consultas"
domain: spark
type: concept
level: intermedio
source: "dataexpert.io (capítulo 6)"
tags: [spark-sql, catalyst, plan-logico, plan-fisico, explain, aqe]
lang: es
---

[English](spark-sql-and-how-queries-run.md) | **Español**

# Spark SQL y cómo se ejecutan las consultas (capítulo 6)

Fuente: dataexpert.io, capítulo 6, lección [Spark SQL and How Queries Run](https://learn.dataexpert.io/lesson/sparksqlandhowqueriesrun-a2154?view=read).

Spark nunca ejecuta tu texto SQL ni tu código de DataFrame: ejecuta el plan que el optimizador arma a partir de él. Por eso una consulta lenta se arregla leyendo el plan, no reescribiendo la sintaxis.

## El modelo mental: un restaurante

La lección usa un restaurante. SQL y las llamadas de DataFrame son dos formas de darle al mozo el mismo pedido. La cocina no cocina el papelito, cocina un plan armado a partir del pedido.

Por eso reescribir una consulta SQL lenta como código de DataFrame no la acelera: las dos compilan al mismo plan.

## Del texto a la ejecución

```mermaid
flowchart LR
    A[SQL] --> C[SparkSession]
    B[API de DataFrame] --> C
    C -->|parsea + resuelve nombres en el catálogo| D[Plan lógico]
    D -->|reglas de Catalyst| E[Plan lógico optimizado]
    E -->|estimaciones de tamaño| F[Plan físico]
    F -->|AQE revisa tamaños reales| G[Ejecución]
```

1. **SparkSession y catálogo.** Sin importar la API, la consulta llega a la `SparkSession`. Spark parsea el texto en un árbol de pasos y resuelve cada nombre contra el **catálogo**, que lista las tablas y columnas conocidas (¿existe `customers`? ¿tiene una columna `country`?).
2. **Plan lógico.** El árbol resuelto describe **qué** querés, no cómo. SQL y DataFrame producen el mismo árbol, así que elegir una API es una cuestión estética, no de rendimiento.
3. **Catalyst.** Un conjunto de reglas de reescritura optimiza el plan lógico.
4. **Plan físico.** Spark elige **cómo** ejecutarlo, sobre todo la estrategia de join, según tamaños estimados.

## Qué hace Catalyst

Consulta de ejemplo: órdenes unidas con clientes, filtradas por un país, con totales por día.

```mermaid
flowchart TB
    subgraph Antes["Antes de Catalyst"]
        O1[leer orders] --> J1[join]
        C1[leer customers] --> J1
        J1 --> F1["filtro country = 'DE'"]
        F1 --> A1[totales por día]
    end
    subgraph Despues["Después de Catalyst"]
        O2[leer orders] --> J2[join]
        C2["leer customers<br/>filtro empujado al lector<br/>solo columnas necesarias"] --> J2
        J2 --> A2[totales por día]
    end
```

- **Predicate pushdown:** el filtro de país solo usa columnas de `customers`, así que en un inner join Catalyst lo baja por debajo del join. Solo los clientes de ese país llegan al join.
- **Column pruning:** las columnas que la consulta no usa no se leen.
- **Pushdown al lector de archivos:** un filtro simple se le puede pasar al lector de archivos, que descarta las filas que no cumplen antes de cargarlas en memoria.

**El caso que falla:** reemplazá `country = 'DE'` por una UDF de Python que haga el mismo chequeo. Catalyst no puede traducir Python arbitrario, así que ninguna de estas reglas se aplica y se leen todas las filas de clientes completas antes de que corra la UDF. Catalyst solo optimiza operaciones declarativas que puede inspeccionar; cualquier cosa opaca lo bloquea, en cualquier API. Ver [UDF vs funciones nativas](../best-practices/udf-vs-native-functions.es.md).

## El plan físico depende de estimaciones de tamaño

| Caso | Estrategia | Shuffles |
| --- | --- | --- |
| Una tabla es chica (menos de 10 MB por defecto) | **Broadcast join**: la tabla chica se copia a cada executor | 0 para la tabla grande |
| Las dos tablas son grandes | **Sort-merge join**: las dos tablas se shufflean y ordenan por la clave | 2, uno por tabla |

Cada shuffle aparece en el plan como un `Exchange` y separa dos stages.

**La trampa:** Spark juzga el tamaño por sus estadísticas, no midiendo los datos de verdad. Si la estimación dice "grande" para una tabla que es chica, pierde el broadcast y el join pasa a ser dos shuffles caros. Estadísticas erróneas, no código erróneo, pueden ser el costo real. Ver [Broadcast join](../patterns/broadcast-join.es.md).

## Verificar qué se ejecutó de verdad

No adivines qué eligió Spark: preguntale.

```python
df.explain("extended")   # imprime también los planes lógicos
```

```sql
EXPLAIN EXTENDED
SELECT c.country, o.day, SUM(o.total)
FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE c.country = 'DE'
GROUP BY c.country, o.day
```

- Leé el plan físico **de abajo hacia arriba**: primero los scans, después cualquier `Exchange` y después el join.
- Un **broadcast join** significa que el lado chico se copió a todos lados.
- Un **sort-merge join** con un `Exchange` debajo de cada lado significa que se shufflearon las dos tablas.
- **AQE** (activo por defecto) revisa los tamaños reales durante la ejecución y puede cambiar un sort-merge join por un broadcast join. El plan impreso antes de ejecutar no garantiza ser el que se ejecutó: corré la consulta antes de confiar en él.

Más detalle en [Cómo leer un plan físico con explain()](reading-physical-plans.es.md).

## Idea final

Ante una consulta lenta, no reescribas el papelito. Abrí el plan, mirá qué cambió Catalyst y qué estrategia eligió Spark, y arreglá la causa real: una UDF opaca, un filtro que no se puede empujar o estadísticas erróneas.
