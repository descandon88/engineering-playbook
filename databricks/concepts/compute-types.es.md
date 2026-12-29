---
title: "Tipos de compute en Databricks"
domain: databricks
type: concept
level: básico
source: "dataexpert.io"
tags: [compute, serverless, clusters, sql-warehouse]
lang: es
---

[English](compute-types.md) | **Español**

# Tipos de compute en Databricks

Fuente: dataexpert.io, lección y quiz sobre compute (serverless, classic y SQL warehouse).

Un notebook necesita un recurso de cómputo para ejecutarse, y Databricks ofrece tres. La analogía del curso: serverless es un taxi, classic compute es una van que manejás vos y el SQL Warehouse es un bus solo para SQL.

|  | Serverless (taxi) | Classic compute (van) | SQL Warehouse (bus) |
| --- | --- | --- | --- |
| Quién lo administra | Databricks | Vos: lo creás, configurás y mantenés | Databricks (serverless) o vos (pro/classic) |
| Configuración | Ninguna | Tamaño de nodos, workers, runtime, librerías | Tamaño del warehouse |
| Lenguajes y cargas | Python y SQL en notebooks y jobs | Python, Scala, SQL, R: ETL, ML, todo | Solo consultas SQL y BI |
| Costo en reposo | No cobra sin uso | Cobra mientras esté encendido, hasta el auto-termination | Se apaga solo tras inactividad |
| Arranque | Segundos | Minutos | Segundos (serverless) |

## Variantes de classic compute

- **All-purpose cluster:** para trabajo interactivo en notebooks. Se puede compartir entre usuarios.
- **Job cluster:** se crea para un job programado y se apaga al terminar. Es más barato para cargas automáticas.
- **Auto-termination:** apaga el cluster tras un tiempo sin uso (por ejemplo, 30 minutos) para no pagar mientras está parado.

## Cómo funciona el auto-termination

Con auto-termination en 30 minutos, el cluster cobra hasta 30 minutos de inactividad y después se apaga solo. El reloj arranca cuando termina la última ejecución.

| Qué pasa al terminarse | Detalle |
| --- | --- |
| Se apagan las máquinas | Deja de cobrar |
| El notebook se conserva | Vive en el workspace, no en el cluster |
| La configuración del cluster se conserva | Se puede volver a encender |
| Se pierde el estado en memoria | Variables, DataFrames cacheados y la sesión: hay que re-ejecutar las celdas |

Sin auto-termination, el cluster sigue encendido y cobrando hasta que alguien lo apague a mano.

## Disponibilidad de serverless

Serverless puede no estar disponible en todos los workspaces: depende de la región de la nube, del plan contratado y de que un administrador lo habilite. Donde no está, solo aparece classic compute.

## Quién suele usar cada uno

- **Ingenieros de datos:** classic (job clusters para pipelines) o serverless.
- **Analistas:** SQL Warehouse para consultas y dashboards.
- **Ingenieros de ML:** classic compute, por el control sobre librerías y hardware (por ejemplo, GPUs).

Si un notebook no corre, lo primero es revisar a qué compute está conectado: define qué se puede ejecutar y cuánto cuesta.

Trucos para preguntas de examen: las afirmaciones absolutas (“always”, “never”, “only”) suelen ser falsas, y “may not” suele ser verdadera. Además, las opciones falsas sobre un tipo de compute suelen describir a otro. “Sin configuración” es serverless y “solo SQL” es SQL Warehouse.
