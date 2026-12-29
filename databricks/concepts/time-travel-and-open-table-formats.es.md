---
title: "Time travel y formatos de tabla abiertos"
domain: databricks
type: concept
level: intermedio
source: "dataexpert.io (capítulo 4)"
tags: [time-travel, restore, vacuum, iceberg, hudi]
lang: es
---

[English](time-travel-and-open-table-formats.md) | **Español**

# Time travel y formatos de tabla abiertos (capítulo 4)

Fuente: dataexpert.io, capítulo 4, lección [Time Travel and Open Table Formats](https://learn.dataexpert.io/lesson/timetravelandopentableformats-1eb3a?view=read).

El time travel recupera datos solo mientras los archivos eliminados sigan físicamente en disco. Eso depende de la política de limpieza que elijas, no del formato de tabla.

## El incidente

A las 15 h alguien ejecuta `DELETE FROM orders;` sin `WHERE`. A las 17 h el reporte de ingresos devuelve cero filas. Sin embargo, los cuatro archivos Parquet siguen en el almacenamiento: el delete no borró nada del disco.

## La tabla es un log de commits

La lección lo compara con un extracto bancario: el saldo no se guarda solo, es la suma de todas las transacciones. Una tabla Delta funciona igual:

- Los archivos Parquet nunca se editan: cada escritura solo agrega archivos nuevos.
- Cada escritura agrega una entrada JSON a `_delta_log/`.
- Una versión es la lista de archivos que resulta de reproducir el log hasta ese commit.

## Qué hace realmente un DELETE

El `DELETE` crea una versión nueva con entradas **remove** para cada archivo. Al reproducir el log, esas entradas cancelan los add anteriores y la lista queda vacía. Los archivos siguen en disco: quitar un archivo del log no es borrarlo del disco.

```mermaid
flowchart LR
    V0["Versión 0<br/>add archivos 1, 2, 3<br/>tabla: 3 archivos"] --> V1["Versión 1<br/>add archivo 4<br/>tabla: 4 archivos"]
    V1 --> V2["Versión 2: DELETE<br/>remove archivos 1 a 4<br/>tabla: 0 archivos"]
    V2 --> V3["Versión 3: RESTORE<br/>add archivos 1 a 4<br/>tabla: 4 archivos"]
    V2 -.- DISK[("Disco: los archivos 1 a 4 siguen en todas las versiones<br/>hasta que VACUUM borra los removidos hace más de 7 días")]
```

*El DELETE oculta los archivos; RESTORE los vuelve a agregar.*

## Leer vs. arreglar

| Comando | Tipo | Qué hace |
| --- | --- | --- |
| `SELECT * FROM orders VERSION AS OF 1` | Lectura | Reproduce el log hasta la versión 1. No cambia la tabla |
| `SELECT * FROM orders TIMESTAMP AS OF '2024-01-01 14:00:00'` | Lectura | Busca la versión vigente a esa hora |
| `RESTORE TABLE orders TO VERSION AS OF 1` | Escritura | Crea un commit nuevo que vuelve a agregar esos archivos. No copia datos |

Leer una versión vieja no arregla el reporte, igual que mirar el extracto del mes pasado no cambia el saldo de hoy. Solo `RESTORE` corrige la tabla, y lo hace agregando una versión: el delete sigue en el historial.

## La trampa: VACUUM

Todo depende de que los archivos marcados como remove sigan en disco. `VACUUM` los borra definitivamente cuando superan la retención (7 días por defecto). Si el problema se descubre el día 9 y ya corrió un `VACUUM`, fallan tanto `VERSION AS OF` como `RESTORE`. Por eso el time travel no es un backup.

## Delta, Iceberg y Hudi

Los tres formatos abiertos tienen la misma base: archivos Parquet más una capa de metadatos con historial. Cambian la estructura de esos metadatos y la política de limpieza por defecto.

| Formato | Metadatos | Limpieza por defecto | ¿Se recupera un delete el día 9? |
| --- | --- | --- | --- |
| Delta | Log plano `_delta_log/`, un JSON por versión | `VACUUM` borra lo removido hace más de 7 días | Quizás no, si ya corrió `VACUUM` |
| Iceberg | Archivo de metadatos → snapshots → manifests → archivos de datos | Nada se limpia hasta que alguien expira snapshots a mano | Sí, si nadie expiró snapshots |
| Hudi | Timeline con un instant por acción | El cleaner conserva los últimos 10 commits | Depende de cuántas escrituras hubo, no de los días |

La recuperación no depende del nombre del formato sino de su política de limpieza: por tiempo (Delta), manual (Iceberg) o por cantidad de commits (Hudi).

## Idea final

Una tabla en formato abierto es el historial que decidís conservar en archivos comunes. Cada versión vieja ocupa almacenamiento, y la ventana de retención se elige antes de necesitarla: después, los procesos de limpieza pueden haberla cerrado.
