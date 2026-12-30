---
title: "Arquitectura medallion: bronze, silver, gold"
domain: databricks
type: pattern
level: básico
source: "dataexpert.io (capítulo 10)"
tags: [medallion, bronze, silver, gold, pipelines, calidad-de-datos, cuarentena, replay]
lang: es
---

[English](medallion-architecture.md) | **Español**

# Arquitectura medallion: bronze, silver, gold (capítulo 10)

Fuente: dataexpert.io, capítulo 10, lección [Medallion Architecture: Bronze, Silver, Gold](https://learn.dataexpert.io/lesson/medallionarchitecturebronzesilvergold-25527?view=read).

Guardá cada fila cruda intacta en bronze: es lo único que permite recuperarse de cualquier error posterior.

## El modelo mental: una caja de tickets

Nunca escribís sobre los tickets. Los pasás a un libro contable y sumás el libro para el reporte. Si el libro está mal, lo volvés a pasar desde la caja.

El patrón medallion ordena los datos en tres capas según qué tan refinados están. Cada capa se puede reconstruir desde la anterior, salvo bronze, que no tiene nada antes. Por esa asimetría bronze tiene que quedar intacta.

| Capa | En la analogía | Pregunta que responde | ¿Se puede reconstruir? |
| --- | --- | --- | --- |
| Bronze | La caja de tickets | ¿Qué llegó? | No: es la fuente de verdad |
| Silver | El libro contable | ¿Está bien? | Sí, desde bronze |
| Gold | El total del reporte | ¿Para qué sirve? | Sí, desde silver |

## El ejemplo de la lección

Una tienda online envía 40.000 eventos de órdenes por día:

```mermaid
flowchart LR
    SRC["Eventos de órdenes<br/>40.000 por día"] --> B["Bronze<br/>los 40.000, sin modificar<br/>con duplicados y filas rotas"]
    B --> CL["Limpieza silver<br/>chequeo de schema + deduplicación"]
    CL -->|"1.200 duplicados descartados"| X["Descartados"]
    CL -->|"300 filas sin customer ID"| Q["Tabla de cuarentena"]
    CL --> S["Silver<br/>38.500 filas limpias"]
    S --> G1["Gold: ingresos por región por día<br/>12 filas por día"]
    S --> G2["Gold: ingresos por producto<br/>otra pregunta, otra tabla gold"]
```

## Bronze: ¿qué llegó?

- Guarda los datos crudos, sin validar, **exactamente como llegaron**: duplicados, campos faltantes, formatos raros, todo.
- Una fila con una fecha rota entra igual: rechazarla acá la pierde para siempre, porque no hay una capa anterior de donde recuperarla.
- Conserva todo el historial, para poder reprocesar y auditar después.
- El costo: guarda todo, indefinidamente, y es la única capa que no se puede reconstruir.

## Silver: ¿está bien?

- Valida el schema y elimina duplicados.
- Una **expectation** de Delta Live Tables puede advertir, descartar o fallar ante una fila mala, pero no puede moverla. Apartar filas en una **tabla de cuarentena** es un paso que escribís vos: una decisión de diseño, no una función incluida.
- "Correcto" depende de reglas que alguien escribió, y las reglas pueden estar mal.

**La falla de la lección:** una regla de deduplicación demasiado estricta descartó órdenes reales durante una semana. La solución no es un proyecto de recuperación: corregís la regla y **reprocesás esa semana desde bronze**, que todavía tiene los ~280.000 eventos.

```mermaid
flowchart LR
    B["Bronze<br/>todavía tiene la semana completa"] -->|replay| R["Regla silver corregida"] --> S["Silver reconstruida"] --> G["Gold reconstruida"]
```

## Gold: ¿para qué sirve?

- Tiene la forma de **una pregunta**. Finanzas quiere ingresos por región por día: 12 filas por día en lugar de recorrer todos los eventos.
- Una pregunta nueva significa una **tabla gold nueva** a partir de la misma silver; no se toca bronze ni silver.
- Tres capas es un patrón común, no una obligación: tener varias tablas gold para distintas necesidades es normal.

## Cuándo agregar una capa o tabla

La prueba no es "¿tengo bronze, silver y gold?". Es **si cada paso hace un trabajo que ningún otro puede hacer**.

- **Detección de fraude** necesita las órdenes en segundos; una tabla gold diaria no le sirve. Recibe su propia tabla gold, alimentada desde silver a medida que llegan las órdenes.
- La **tabla de cuarentena** se ganó su lugar de la misma forma: ninguna expectation podía guardar esas 300 filas.

## Idea final

Nunca escribas sobre los tickets. Mientras bronze conserve los datos originales, cualquier capa posterior se puede volver a armar. Ver también [Lakehouse: una sola fuente de verdad](../concepts/lakehouse-single-source-of-truth.es.md).
