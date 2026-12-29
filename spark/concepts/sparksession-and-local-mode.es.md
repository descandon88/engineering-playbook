---
title: "SparkSession y modo local"
domain: spark
type: concept
level: básico
source: "claude"
tags: [sparksession, local, delta, csv]
lang: es
---

[English](sparksession-and-local-mode.md) | **Español**

# SparkSession y modo local

`SparkSession` es la puerta de entrada a Spark: todo se hace a través del objeto `spark`. En Databricks ya viene creado y conectado al cluster. En local hay que crearlo.

```python
spark = (
    SparkSession.builder.appName("modulo-de-python-pyspark · nivel-0")
    .master("local[*]")
    .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
    .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
    .getOrCreate()
)
```

| Pieza | Qué hace |
| --- | --- |
| `SparkSession.builder` | Patrón *builder*: se encadenan configuraciones antes de crear la sesión |
| `.appName(...)` | Nombre de la aplicación en la Spark UI |
| `.master("local[*]")` | Corre Spark en tu máquina usando todos los cores. No se usa en Databricks ni en un cluster |
| `spark.sql.extensions` (Delta) | Habilita comandos de Delta Lake como `MERGE`, `OPTIMIZE` y `DESCRIBE HISTORY` |
| `spark.sql.catalog.spark_catalog` (Delta) | Permite crear y leer tablas `USING DELTA`. Requiere el paquete `delta-spark`; en Databricks ya viene incluido |
| `.getOrCreate()` | Devuelve la sesión si ya existe, o crea una nueva |
| `spark.stop()` | Cierra la sesión y libera recursos. En Databricks no se usa |

```mermaid
flowchart LR
    CSV[("Archivo CSV")] --> M
    subgraph M["Tu máquina con local[*]: un solo proceso JVM"]
        D["Driver<br/>planifica y coordina"] --> E
        subgraph E["Executor: un hilo por core"]
            c1[Core 1]
            c2[Core 2]
            c3[Core 3]
            cn["Core ..."]
        end
    end
```

*Con local[*] driver y executor comparten una sola máquina.*

En un cluster real, el driver y los executors están en máquinas distintas, y el shuffle viaja por la red entre ellas. En local todo ocurre en un solo proceso, pero la lógica de stages y shuffles es la misma.

## Leer un CSV

```python
df = spark.read.csv("/workspace/data/taxi_zone_lookup.csv", header=True, inferSchema=True)
```

- `header=True`: la primera fila define los nombres de columna.
- `inferSchema=True`: Spark lee los datos para adivinar los tipos. Dispara una lectura en ese momento, aunque todavía no haya ninguna acción.
- En producción conviene definir el schema a mano: evita esa lectura extra y que los tipos cambien sin aviso.

El archivo de ejemplo es la tabla de zonas de taxis de Nueva York, con unas 265 filas y las columnas `LocationID`, `Borough`, `Zone` y `service_zone`.
