---
title: "Delta Lake: fundamentos"
domain: databricks
type: concept
level: básico
source: "dataexpert.io (capítulo 3)"
tags: [delta-lake, acid, versiones, time-travel]
lang: es
---

[English](delta-lake-fundamentals.md) | **Español**

# Delta Lake: fundamentos (capítulo 3)

Fuente: dataexpert.io, capítulo 3, lección [Delta Lake Fundamentals: Your First Delta Table](https://learn.dataexpert.io/lesson/deltalakefundamentalsyourfirstdeltatable-79b02?view=read).

El contenido de una tabla Delta lo define su registro de commits (`_delta_log`), no los archivos que haya en la carpeta. De esa idea salen la atomicidad, el historial de versiones y el time travel.

## Qué es Delta Lake

Delta Lake no es un formato de archivo nuevo, sino una capa de almacenamiento sobre Parquet:

- Las filas se guardan en archivos **Parquet** comunes (formato columnar).
- Al lado, Delta agrega una carpeta **`_delta_log`** que funciona como libro de registro.

La lección lo explica con un depósito: las cajas en un estante no cuentan como inventario hasta que el libro registra que llegaron. Los archivos Parquet son las cajas y `_delta_log` es el libro.

Cada escritura sigue dos pasos:

1. Guarda los archivos de datos.
2. Agrega un archivo JSON numerado al log (`000...000.json`, `000...001.json`, etc.).

Un archivo del log equivale a un commit y a una versión de la tabla. Las versiones empiezan en 0 y suben con cada escritura.

```mermaid
flowchart LR
    subgraph LOC["Location de la tabla orders"]
        subgraph PQ["Archivos Parquet: el estante"]
            p1["parte-1.parquet"]
            p2["parte-2.parquet"]
            p3["parte-3.parquet<br/>sin commit tras un crash: invisible"]
        end
        subgraph LOG["_delta_log: el libro"]
            v0["000...000.json<br/>versión 0"]
            v1["000...001.json<br/>versión 1"]
        end
    end
    v0 -->|referencia| p1
    v1 -->|referencia| p2
```

*La tabla es lo que dice el _delta_log, no lo que hay en la carpeta.*

## Atomicidad: la A de ACID

Una escritura entra completa o no entra. Si un job escribe 3 de 4 archivos y el cluster se cae antes de agregar el commit, la versión de la tabla no avanza: los lectores ven exactamente la versión anterior, como si el job nunca hubiera corrido. Una carpeta de Parquet sin log, en cambio, mostraría los archivos parciales.

## Crear una tabla Delta: SQL o Python

Los dos caminos producen los mismos archivos Parquet y el mismo `_delta_log`. Se usa uno u otro, nunca ambos para la misma escritura.

```sql
CREATE TABLE orders USING DELTA AS SELECT ...
```

```python
df.write.format("delta").saveAsTable("orders")
spark.read.format("delta").load(location)   # leer desde su ubicación
```

En Databricks Delta es el formato por defecto, así que `USING DELTA` se puede omitir. La primera escritura es la versión 0.

## Verificar con DESCRIBE EXTENDED

`DESCRIBE EXTENDED orders` muestra las columnas y, debajo, la información detallada de la tabla. Dos campos importan:

- **Provider:** debe decir `delta`. Si dice `parquet` o `csv`, es una tabla común sin log: no hay escrituras atómicas ni historial.
- **Location:** la carpeta que contiene los archivos Parquet y `_delta_log`.

## Overwrite no borra los datos anteriores

Sobrescribir la tabla agrega una versión nueva al log. Los lectores ven las filas nuevas, pero los archivos de la versión anterior siguen en disco.

| Comando | Qué hace |
| --- | --- |
| `df.write.format("delta").mode("overwrite").saveAsTable("orders")` | Sobrescribe desde Python: crea la versión 1 |
| `INSERT OVERWRITE orders SELECT ...` | Sobrescribe desde SQL |
| `DESCRIBE HISTORY orders` | Lista cada versión, la más nueva primero, con fecha y operación |
| `SELECT * FROM orders VERSION AS OF 0` | Lee la tabla como estaba en la versión 0 (*time travel*) |

## Límites del time travel

El historial no es un backup. `VACUUM` borra los archivos que ya no referencia ninguna versión actual y que superan el período de retención (7 días por defecto). Después de eso, `VERSION AS OF` sobre esas versiones falla. Lo que Delta garantiza es corrección al leer: nadie ve una tabla escrita a medias.
