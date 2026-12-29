---
title: "Transformaciones narrow y wide"
domain: spark
type: concept
level: básico
source: "claude"
tags: [transformaciones, shuffle, stages]
lang: es
---

[English](narrow-vs-wide-transformations.md) | **Español**

# Transformaciones narrow y wide

Hay dos tipos de transformaciones, y se distinguen por de qué particiones necesita datos cada partición del resultado. Las narrow trabajan sobre una sola partición y no hacen shuffle. Las wide necesitan datos de muchas particiones y sí lo hacen.

- **Narrow (estrecha):** cada partición de salida depende de una sola partición de entrada (relación 1 a 1). Cada fila se resuelve sola.
- **Wide (ancha):** cada partición de salida recibe datos de varias particiones de entrada (muchos a muchos). Requiere shuffle y abre un stage nuevo.

```mermaid
flowchart LR
    subgraph Narrow["Narrow: 1 a 1, sin shuffle"]
        direction TB
        n1[P1] --> m1[P1]
        n2[P2] --> m2[P2]
        n3[P3] --> m3[P3]
    end
    subgraph Wide["Wide: muchos a muchos, shuffle y nuevo stage"]
        direction TB
        w1[P1] & w2[P2] & w3[P3] --> x1[P1] & x2[P2] & x3[P3]
    end
```

*Las wide cruzan datos entre particiones y por eso hacen shuffle.*

| Narrow (sin shuffle) | Wide (con shuffle) |
| --- | --- |
| `filter` / `where` | `groupBy` + `agg` |
| `select`, `withColumn`, `drop` | `join` |
| `withColumnRenamed`, `cast` | `orderBy` / `sort` |
| `union` | `distinct`, `dropDuplicates` |
| `coalesce` (reduce particiones) | `repartition` |
| `sortWithinPartitions` | Window functions con `partitionBy` |

Varias narrow seguidas se ejecutan juntas en el mismo stage, una detrás de otra sobre cada fila. Esto se llama *pipelining*.

## Regla para reconocerlas

Preguntate: ¿esta operación necesita juntar filas que pueden estar en particiones distintas? Si la respuesta es sí, es wide.

## Casos especiales

- **`orderBy` sin `groupBy` también es wide.** Un orden global obliga a comparar filas de todas las particiones. Spark hace un shuffle por rangos (`rangepartitioning`): cada partición recibe un rango de valores, ordena lo suyo y el conjunto queda ordenado.
- **`sortWithinPartitions`** ordena solo dentro de cada partición, sin shuffle. Sirve cuando no hace falta un orden global, por ejemplo antes de escribir archivos.
- **`orderBy(...).limit(n)`** se optimiza como un top N: cada partición saca sus n mejores y solo esas filas se juntan. No hay shuffle completo.
- **`join`** normalmente es wide, salvo con broadcast join o cuando ambas tablas ya están particionadas por la clave.

## Transformaciones vs acciones

Las acciones no son un tercer tipo de transformación. Las transformaciones (`filter`, `groupBy`, etc.) describen el plan y devuelven otro DataFrame. Las acciones (`collect`, `count`, `show`, `take`, `write`) lo ejecutan y devuelven un resultado o escriben datos.

## Relacionado

- Visión del curso (dataexpert.io, capítulo 7): [DataFrames de PySpark: transformaciones lazy y acciones](pyspark-lazy-transformations-and-actions.es.md)
