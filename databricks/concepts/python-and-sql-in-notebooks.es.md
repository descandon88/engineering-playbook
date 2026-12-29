---
title: "Mezclar Python y SQL en notebooks"
domain: databricks
type: concept
level: básico
source: "dataexpert.io"
tags: [notebooks, sql, python, _sqldf]
lang: es
---

[English](python-and-sql-in-notebooks.md) | **Español**

# Mezclar Python y SQL en notebooks

Fuente: dataexpert.io, quiz sobre notebooks con Python y SQL.

Un notebook de Databricks puede alternar Python y SQL celda por celda, pero los dos lenguajes no comparten variables automáticamente. Los datos se pasan con puentes explícitos: `_sqldf` de SQL a Python, y vistas temporales o parámetros de Python a SQL.

## Magic commands

`%sql`, `%python`, `%scala`, `%r` y `%md` al inicio de una celda cambian el lenguaje solo de esa celda, sin importar el lenguaje principal del notebook.

## De SQL a Python: `_sqldf`

- El resultado de la última celda `%sql` queda disponible en Python como un DataFrame llamado `_sqldf`.
- Cada celda `%sql` nueva lo pisa. Para conservarlo: `df_zonas = _sqldf`.
- Solo existe en compute de notebooks (serverless y classic), porque depende de que Python y SQL compartan la misma sesión de Spark. En un SQL warehouse no hay sesión de Python, así que no hay `_sqldf`.

## De Python a SQL

Una variable de Python no se ve dentro de una celda SQL: si se escribe `WHERE borough = mi_variable`, SQL la interpreta como una columna y falla. Hay dos formas de pasarla.

Una vista temporal, para pasar un DataFrame:

```python
df.createOrReplaceTempView("viajes_filtrados")
# después, en una celda %sql: SELECT * FROM viajes_filtrados
```

Parámetros con nombre, para pasar un valor:

```python
borough = "Manhattan"
spark.sql("SELECT * FROM zonas WHERE Borough = :b", args={"b": borough})
```

Los parámetros con nombre son más seguros que armar el texto con un f-string: evitan errores de comillas y la inyección de SQL.
