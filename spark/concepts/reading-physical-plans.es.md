---
title: "Cómo leer un plan físico con explain()"
domain: spark
type: concept
level: intermedio
source: "claude"
tags: [explain, catalyst, plan-fisico]
lang: es
---

[English](reading-physical-plans.md) | **Español**

# Cómo leer un plan físico con explain()

`plan.explain(mode="formatted")` muestra lo que Spark realmente va a ejecutar después de optimizar. Cada `Exchange` es un shuffle y separa dos stages. El plan se lee de abajo hacia arriba.

> **Diagrama:** Dos shuffles cortan la consulta en tres stages. _Pendiente de redibujar en Mermaid._

| Operador | Qué indica |
| --- | --- |
| `Scan csv` + `ReadSchema` | Columnas que realmente se leen. Si solo aparece `Borough`, Catalyst descartó las demás (*column pruning*) |
| `Filter` | El filtro, con un `isnotnull(...)` que Spark agrega solo |
| `HashAggregate` (partial) | Cada partición cuenta lo suyo antes del shuffle, así viajan pocos datos |
| `Exchange hashpartitioning(col, 200)` | Shuffle por clave, típico de `groupBy` y `join` |
| `HashAggregate` (final) | Combina los conteos parciales después del shuffle |
| `Exchange rangepartitioning(...)` | Shuffle por rangos, típico de `orderBy` |
| `Sort` | Orden dentro de cada partición después del reparto por rangos |
| `AdaptiveSparkPlan` | AQE activo: puede juntar las 200 particiones en pocas si hay pocos datos |

El 200 es el valor por defecto de `spark.sql.shuffle.partitions`.

## Qué hace Catalyst antes de ejecutar

- **Column pruning:** elimina las columnas que no se usan, como `zona_upper` en el ejemplo.
- **Predicate pushdown:** mueve los filtros lo más cerca posible de la lectura.
- **Agregación en dos fases:** parcial antes del shuffle y final después.

Ejercicio para verlo: cambiar `col("Zone")` por `upper(col("Zone"))`, agregar `"zona_upper"` al `groupBy` y volver a correr `explain()`. La columna pasa a aparecer en el `ReadSchema` y en el `Exchange`.
