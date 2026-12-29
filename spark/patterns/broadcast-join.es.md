---
title: "Broadcast join"
domain: spark
type: pattern
level: intermedio
source: "claude"
tags: [joins, broadcast, performance, py4j]
lang: es
---

[English](broadcast-join.md) | **Español**

# Broadcast join

Un broadcast join es un `join` sin shuffle de la tabla grande: Spark copia la tabla chica entera a cada executor y cada uno hace el join con su partición local. Es la técnica clave para unir una tabla de hechos grande con una dimensión chica.

## El problema que resuelve

En un join normal (*sort-merge join*) Spark hace shuffle de las dos tablas para alinear las claves. Unir 500 millones de viajes con 265 zonas obligaría a mover los 500 millones por la red solo para emparejarlos con 265 filas.

## Cómo funciona

1. Spark junta la tabla chica en el driver.
2. Envía una copia completa a cada executor (*broadcast*).
3. Cada executor une su partición de la tabla grande con su copia local. La tabla grande no se mueve.

```mermaid
flowchart TB
    Z["Tabla chica: zonas<br/>265 filas, juntadas en el driver"]
    Z -->|copia| E1
    Z -->|copia| E2
    Z -->|copia| E3
    subgraph E1["Executor 1"]
        t1["Viajes: partición 1"]
        z1["Copia de zonas"]
    end
    subgraph E2["Executor 2"]
        t2["Viajes: partición 2"]
        z2["Copia de zonas"]
    end
    subgraph E3["Executor 3"]
        t3["Viajes: partición 3"]
        z3["Copia de zonas"]
    end
```

*Solo viaja la tabla chica: los viajes no se mueven.*

|  | Sort-merge join | Broadcast join |
| --- | --- | --- |
| Operador en `explain()` | `SortMergeJoin` | `BroadcastHashJoin` |
| Shuffles | Dos `Exchange hashpartitioning`, uno por tabla | Un `BroadcastExchange` de la tabla chica |
| Sirve para | Dos tablas grandes | Una tabla grande y una chica |

## Cómo se activa

- **Automático:** cuando Spark estima que una tabla pesa menos que `spark.sql.autoBroadcastJoinThreshold` (10 MB por defecto). Con AQE también puede pasar a broadcast durante la ejecución si una tabla queda chica, por ejemplo después de un filtro.
- **Forzado con un hint**, cuando sabés que la tabla es chica:

```python
from pyspark.sql.functions import broadcast

viajes.join(broadcast(zonas), viajes.PULocationID == zonas.LocationID)
```

## Límites

- La tabla difundida se guarda entera en la memoria de cada executor y antes pasa por el driver. Si pesa varios GB puede causar errores de memoria (*OutOfMemory*).
- Solo se puede difundir un lado según el tipo de join: en un `left join`, la tabla de la derecha. En un `full outer join` no aplica.

Regla práctica: tabla de hechos grande + tabla de dimensión chica = broadcast. Por ejemplo viajes con zonas, ventas con productos o eventos con países.

## Shuffle vs broadcast

Ambos mueven datos entre executors, pero el shuffle reparte (cada fila va a un solo destino según su clave) y el broadcast copia (cada fila de la tabla chica va a todos los executors).

|  | Shuffle | Broadcast |
| --- | --- | --- |
| Qué hace | Redistribuye filas por clave | Copia una tabla completa a cada executor |
| Destino de cada fila | Un solo executor | Todos los executors |
| Qué se mueve | Todo lo que entra a la operación, a veces de ambas tablas | Solo la tabla chica |
| Por dónde pasa | De executor a executor, con escritura a disco | Del driver a los executors, en memoria |
| Costo | Crece con el volumen total de datos | Crece con el tamaño de la tabla chica × cantidad de executors |
| Se usa en | `groupBy`, `join`, `orderBy`, `distinct`, `repartition` | Solo joins (y *broadcast variables*) |
| En `explain()` | `Exchange hashpartitioning` / `rangepartitioning` | `BroadcastExchange` + `BroadcastHashJoin` |

El broadcast reemplaza al shuffle solo en los joins. Un `groupBy` o un `orderBy` siempre necesitan shuffle, porque juntan filas de una misma tabla repartidas en varias particiones.

## Verificar desde código qué join eligió Spark

El plan físico se puede leer como texto y buscar el operador de join, en vez de revisar `explain()` a ojo.

```python
normal = trips.join(zones, trips.PULocationID == zones.LocationID)
plan_normal = normal._jdf.queryExecution().executedPlan().toString()
print("usa BroadcastHashJoin:", "BroadcastHashJoin" in plan_normal)
print("usa SortMergeJoin    :", "SortMergeJoin" in plan_normal)
```

| Parte | Qué es |
| --- | --- |
| `_jdf` | El objeto Java real detrás del DataFrame de PySpark, accedido vía Py4J. Es API interna |
| `queryExecution()` | Objeto de Catalyst con todas las etapas del plan: lógico, analizado, optimizado y físico |
| `executedPlan()` | Plan físico final, el mismo que muestra `explain()` |
| `toString()` | Convierte el plan en texto para buscar dentro |

Con `zones` de unos KB, el join sin hint sale como `BroadcastHashJoin`: Spark lo decide solo porque la tabla está por debajo de `spark.sql.autoBroadcastJoinThreshold`. Con `spark.conf.set("spark.sql.autoBroadcastJoinThreshold", -1)` el broadcast automático se desactiva y el mismo join pasa a `SortMergeJoin`.

- Antes de una acción, con AQE el plan es el inicial (`AdaptiveSparkPlan isFinalPlan=false`). AQE puede cambiar el join durante la ejecución.
- Con Spark Connect (Databricks serverless o clusters compartidos) no existe `_jdf`. Ahí se usa `explain()`.

## Qué es `_jdf`

`_jdf` no transforma el DataFrame: es un atributo (sin paréntesis) que guarda la referencia al objeto Java real. Spark corre en la JVM, y PySpark es una capa fina que le pasa las órdenes.

```mermaid
flowchart LR
    subgraph PY["Proceso Python"]
        DF["trips: DataFrame de PySpark<br/>_jdf = referencia al objeto Java<br/>sin datos ni plan propios"]
    end
    subgraph JVM["JVM: el Spark real"]
        DS["Dataset[Row]<br/>plan, Catalyst, queryExecution()"]
    end
    DF -->|Py4J| DS
```

*El DataFrame de Python solo guarda una referencia; el trabajo lo hace la JVM.*

- **Objeto real:** un `Dataset[Row]` en la JVM. En Scala, `DataFrame` es otro nombre para `Dataset[Row]`. Ahí viven el plan, Catalyst y `queryExecution()`.
- **DataFrame de Python:** un control remoto que guarda la dirección de ese objeto en `_jdf`.
- **Py4J:** el puente que deja a Python llamar métodos de objetos Java.

PySpark usa `_jdf` en cada operación. Simplificado, así está implementado `filter`:

```python
def filter(self, condition):
    jdf = self._jdf.filter(condition._jc)    # la JVM hace el filter
    return DataFrame(jdf, self.sparkSession)  # se envuelve en un DataFrame Python nuevo
```

`normal._jdf.queryExecution()` usa ese mismo acceso para llamar un método Java que PySpark no expone en su API pública. El guion bajo indica que es interno: puede cambiar entre versiones y no existe con Spark Connect, donde Python habla con un servidor remoto en vez de una JVM local.
