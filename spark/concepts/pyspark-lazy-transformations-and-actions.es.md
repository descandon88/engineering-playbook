---
title: "DataFrames de PySpark: transformaciones lazy y acciones"
domain: spark
type: concept
level: básico
source: "dataexpert.io (capítulo 7)"
tags: [pyspark, lazy-evaluation, transformaciones, acciones, shuffle, stages, spark-ui, skew]
lang: es
---

[English](pyspark-lazy-transformations-and-actions.md) | **Español**

# DataFrames de PySpark: transformaciones lazy y acciones (capítulo 7)

Fuente: dataexpert.io, capítulo 7, lección [PySpark DataFrames: Lazy Transformations and Actions](https://learn.dataexpert.io/lesson/pysparkdataframeslazytransformationsandactions-772c3?view=read).

En PySpark, escribir el plan es gratis: solo la acción, y los shuffles que contiene, pagan la cuenta.

## Lazy evaluation: la comanda

Cuatro líneas de PySpark responden al instante y después `.show()` tarda minutos. El código no se volvió lento: simplemente llegó la cuenta.

La lección usa la libreta de un mozo: podés seguir agregando líneas a la comanda, y la cocina no cocina nada hasta que se dispara el pedido. Ejemplo con una tabla `orders` de 1.000 millones de filas en 200 particiones (un "cocinero" por partición):

```python
df  = spark.read.table("orders")
df2 = df.filter(df.country == "US")          # transformación: gratis
df3 = df2.select("customer_id", "amount")    # transformación: gratis
df4 = df3.groupBy("customer_id").count()     # transformación: gratis
df4.show()                                   # acción: dispara la comanda
```

Cada transformación solo agrega una línea al plan; no se lee ninguna fila. La acción ejecuta todo junto. Más detalle en [Lazy evaluation y acciones](lazy-evaluation-and-actions.es.md).

## Narrow vs. wide

Cuando se dispara la comanda, cada línea trabaja, pero no todas mueven datos.

| Tipo | Ejemplos | Qué pasa |
| --- | --- | --- |
| Narrow | `filter`, `select`, `map` | Cada cocinero lee solo su partición; cada fila se resuelve sola. No se mueven datos |
| Wide | `groupBy`, `join` | Todas las filas de una clave tienen que juntarse en el mismo cocinero, así que las particiones intercambian datos: un **shuffle** |

Más detalle en [Transformaciones narrow y wide](narrow-vs-wide-transformations.es.md).

## Por qué el shuffle es caro

Cada partición que envía manda una "bolsa" de datos a cada partición que termina el trabajo. Con 200 particiones de cada lado (el valor por defecto), son hasta 200 × 200 = **40.000 bolsas**. Es un techo: algunas bolsas van vacías y algunos datos quedan locales.

Cada bolsa hace el mismo recorrido:

```mermaid
flowchart LR
    B["Bolsa de filas"] --> S["Serializada a bytes"] --> D["Escrita a disco"] --> N["Enviada por la red"] --> M["Otra máquina"]
```

Las líneas narrow no mueven nada; una sola línea wide puede mover miles de bolsas por disco y red. Spark tiene que terminar todas las bolsas de un shuffle antes de empezar la siguiente ronda: cada ronda es un **stage**, y hay un límite de stage en cada shuffle. Más detalle en [Shuffle](shuffle.es.md).

## Diagnóstico en la Spark UI

```mermaid
flowchart TB
    A["Acción .show()"] --> J["Job"]
    J --> S1["Stage 1: filter, select<br/>narrow"]
    S1 --> E["Exchange<br/>el shuffle"]
    E --> S2["Stage 2: groupBy, count<br/>hasta 200 tasks"]
    S2 --> T["Task más lenta con el mayor shuffle read<br/>señal de skew"]
```

- **Job:** el trabajo que dispara una acción (normalmente un job por acción, a veces algunos más).
- **Stages:** el job se corta justo en el `groupBy`, donde el plan muestra un `Exchange`.
- **Tasks:** el segundo stage arranca con 200 tasks, una por partición de destino; Spark puede fusionar algunas, así que ver menos no es raro. Cada task muestra su tiempo y su **shuffle read** (los bytes que trajo del shuffle).
- **Skew:** una task que tarda mucho más que el resto, con un shuffle read mucho mayor, significa que una clave concentra la mayoría de las filas y un cocinero hace todo el trabajo. Las versiones recientes de Spark pueden dividir un join con skew automáticamente, pero solo a partir de cierto tamaño.

Cuando un job se arrastra, el diagnóstico siempre es el mismo: **buscá el stage que empieza en un exchange y después su task más lenta.**

## Idea final

El plan es gratis de escribir. El costo está en la acción y, sobre todo, en los shuffles que dispara. Para acelerar un job, buscá los exchanges y las tasks con skew, no "líneas lentas" de código.
