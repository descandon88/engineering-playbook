---
title: "Mixing Python and SQL in notebooks"
domain: databricks
type: concept
level: basic
source: "dataexpert.io"
tags: [notebooks, sql, python, _sqldf]
lang: en
---

**English** | [Español](python-and-sql-in-notebooks.es.md)

# Mixing Python and SQL in notebooks

Source: dataexpert.io, quiz on notebooks with Python and SQL.

A Databricks notebook can switch between Python and SQL cell by cell, but the two languages don't share variables automatically. Data is passed through explicit bridges: `_sqldf` from SQL to Python, and temporary views or parameters from Python to SQL.

## Magic commands

`%sql`, `%python`, `%scala`, `%r` and `%md` at the start of a cell change the language of that cell only, regardless of the notebook's main language.

## From SQL to Python: `_sqldf`

- The result of the last `%sql` cell is available in Python as a DataFrame named `_sqldf`.
- Every new `%sql` cell overwrites it. To keep it: `df_zonas = _sqldf`.
- It only exists on notebook compute (serverless and classic), because it depends on Python and SQL sharing the same Spark session. A SQL warehouse has no Python session, so there is no `_sqldf`.

## From Python to SQL

A Python variable isn't visible inside a SQL cell: if you write `WHERE borough = mi_variable`, SQL reads it as a column and fails. There are two ways to pass it.

A temporary view, to pass a DataFrame:

```python
df.createOrReplaceTempView("viajes_filtrados")
# then, in a %sql cell: SELECT * FROM viajes_filtrados
```

Named parameters, to pass a value:

```python
borough = "Manhattan"
spark.sql("SELECT * FROM zonas WHERE Borough = :b", args={"b": borough})
```

Named parameters are safer than building the text with an f-string: they avoid quoting errors and SQL injection.
