---
title: "Lazy evaluation y acciones"
domain: spark
type: concept
level: básico
source: "claude"
tags: [lazy-evaluation, acciones, collect]
lang: es
---

[English](lazy-evaluation-and-actions.md) | **Español**

# Lazy evaluation y acciones

Spark no ejecuta las transformaciones en el momento en que se escriben: arma un plan y lo ejecuta recién cuando una acción lo necesita. Por eso definir transformaciones tarda fracciones de milisegundo y la acción concentra todo el tiempo.

```python
plan = (
    df.filter(col("Borough") != "Unknown")      # narrow
    .withColumn("zona_upper", col("Zone"))      # narrow
    .groupBy("Borough")                          # wide
    .agg(count("*").alias("zonas"))
    .orderBy(col("zonas").desc())                # wide
)
resultado = plan.collect()                       # acción: acá se ejecuta
```

Esperar a la acción le da a Spark el plan completo, y así puede optimizarlo antes de ejecutar: descartar columnas que no se usan, mover filtros cerca de la lectura y decidir dónde hacen falta shuffles.

Ojo con un detalle de este código: `withColumn("zona_upper", col("Zone"))` copia la columna sin cambiarla. Para pasarla a mayúsculas hace falta `upper(col("Zone"))`, importando `upper` de `pyspark.sql.functions`.

## Medir tiempos con `perf_counter()`

`time.perf_counter()` es un cronómetro de alta precisión. Devuelve segundos desde un punto arbitrario, así que solo sirve para restar dos mediciones. Es más preciso que `time.time()` y no se ve afectado si cambia el reloj del sistema.

```python
t0 = time.perf_counter()                    # start
# ... trabajo a medir ...
ms = (time.perf_counter() - t0) * 1000      # stop, en milisegundos
```

Para comparar dos cosas se reinicia el cronómetro con un nuevo `t0` antes de cada una. En el ejercicio, la primera medición (definir el plan) da casi 0 ms y la segunda (`collect()`) da cientos o miles: es la prueba numérica de la lazy evaluation.

## `collect()` y otras acciones

`collect()` hace dos cosas: dispara la ejecución del plan y trae todas las filas del resultado al driver como una lista de Python de objetos `Row`. A partir de ahí el resultado ya no es un DataFrame; se recorre con `for` y `row.asDict()` lo convierte en diccionario.

| Acción | Devuelve | Cuándo usarla |
| --- | --- | --- |
| `collect()` | Todas las filas al driver | Solo con resultados chicos |
| `show(n)` | Imprime n filas (20 por defecto) | Mirar datos rápido |
| `take(n)` | Lista con n filas | Inspeccionar una muestra |
| `count()` | Cantidad de filas | Validar volúmenes |
| `write` | Escribe a archivos o tablas | Guardar resultados grandes |

El riesgo de `collect()` es traer millones de filas a la memoria de una sola máquina: el driver se queda sin memoria y el job falla.

## Relacionado

- Visión del curso (dataexpert.io, capítulo 7): [DataFrames de PySpark: transformaciones lazy y acciones](pyspark-lazy-transformations-and-actions.es.md)
