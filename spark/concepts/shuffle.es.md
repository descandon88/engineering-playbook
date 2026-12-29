---
title: "Shuffle"
domain: spark
type: concept
level: intermedio
source: "claude"
tags: [shuffle, particiones, performance]
lang: es
---

[English](shuffle.md) | **Español**

# Shuffle

Un shuffle es la redistribución de datos entre particiones (y entre máquinas) para que los registros que deben procesarse juntos terminen en la misma partición. Es necesario para agrupar, unir u ordenar, y suele ser la parte más cara de un job.

## Por qué existe

Spark reparte los datos en particiones distribuidas entre executors. Si querés sumar ventas por país y los registros de Uruguay están en 10 particiones distintas, no se puede dar el total hasta juntarlos. El shuffle los mueve para que cada clave quede en una sola partición.

## Cómo funciona

1. **Shuffle write:** cada partición separa sus registros según la clave de destino y los escribe a disco.
2. **Transferencia:** los datos viajan por la red hacia el executor que le corresponde a cada clave.
3. **Shuffle read:** la partición de destino lee los bloques que le llegaron y continúa el procesamiento.

Cada shuffle marca el límite entre dos stages del plan de ejecución.

```mermaid
flowchart LR
    subgraph Antes["Antes: particiones mezcladas"]
        P1["Partición 1<br/>UY AR BR UY"]
        P2["Partición 2<br/>AR BR UY AR"]
        P3["Partición 3<br/>BR UY AR BR"]
    end
    subgraph Despues["Después: agrupadas por clave"]
        A["Partición A<br/>UY UY UY UY"]
        B["Partición B<br/>AR AR AR AR"]
        C["Partición C<br/>BR BR BR BR"]
    end
    P1 & P2 & P3 --> A & B & C
```

*El shuffle junta en una partición todas las filas de cada clave.*

En un `groupBy("pais")`, Spark no puede sumar Uruguay hasta que todas las filas UY están en la misma partición. Las líneas cruzadas son la parte cara: cuantos más datos las recorren, más lento el job.

## Por qué es caro

- Escritura y lectura a disco.
- Transferencia por red entre máquinas.
- Serialización y deserialización de los registros.
- Riesgo de **data skew**: si una clave tiene muchos más datos que el resto, una partición queda enorme y frena todo el stage.

## Cómo reducirlo

| Técnica | Qué logra |
| --- | --- |
| Filtrar y seleccionar columnas antes de un `join` o `groupBy` | Se mueven menos filas y menos bytes |
| Broadcast join | La tabla chica se copia a cada executor y la grande no se shufflea |
| Evitar `repartition` u `orderBy` innecesarios | Se elimina un shuffle completo |
| Ajustar `spark.sql.shuffle.partitions` (por defecto 200) | Particiones de tamaño razonable |
| AQE (Adaptive Query Execution) | Ajusta particiones y joins en tiempo de ejecución; activo por defecto en Databricks |

## Relacionado

- Visión del curso (dataexpert.io, capítulo 7): [DataFrames de PySpark: transformaciones lazy y acciones](pyspark-lazy-transformations-and-actions.es.md)
