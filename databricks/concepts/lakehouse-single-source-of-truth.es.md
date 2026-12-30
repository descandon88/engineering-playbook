---
title: "Lakehouse: una sola fuente de verdad"
domain: databricks
type: concept
level: básico
source: "dataexpert.io"
tags: [lakehouse, warehouse, delta, unity-catalog]
lang: es
---

[English](lakehouse-single-source-of-truth.md) | **Español**

# Lakehouse: una sola fuente de verdad

Fuente: dataexpert.io, quiz de la lección sobre lakehouse.

El lakehouse garantiza un único total confiable porque elimina las copias: todos los procesos leen la misma tabla Delta, en vez de un data lake y un warehouse sincronizados con una copia nocturna.

## El problema de la arquitectura de dos niveles

En el esquema clásico, los datos llegan al data lake y una copia nocturna los lleva al warehouse para BI. Quedan dos copias de la misma tabla. Si la copia falla, se atrasa o aplica otra lógica, el reporte de BI y el modelo de ML pueden dar totales distintos para el mismo día.

```mermaid
flowchart LR
    subgraph Two["Antes: dos copias, dos totales posibles"]
        direction TB
        L["Data lake<br/>copia 1 de orders"] -->|copia nocturna| WH["Warehouse<br/>copia 2 de orders"]
    end
    subgraph LH["Lakehouse: una copia, un total"]
        direction TB
        BI[BI] --> T["Tabla Delta orders<br/>única copia"]
        ML[ML] --> T
        REP[Reportes] --> T
    end
```

*Una sola copia de los datos da un solo total.*

## Cómo lo resuelve el lakehouse

- **Sin copia nocturna:** no hay una segunda versión de los datos que se desincronice.
- **Una sola tabla Delta:** BI, ML y reportes leen la misma tabla. Las transacciones ACID de Delta permiten que sirva para todos con lecturas consistentes.

## Qué complementa o no forma parte del diseño

- **Unity Catalog (complementa):** centraliza permisos y lineage, así el total es verificable y gobernado. Por sí solo no evita que existan dos copias con números distintos. En preguntas de examen puede contar como correcta si el foco es “confiable”, o como distractor si el foco es “uno solo”.
- **Bloquear datos tardíos (no forma parte):** Delta los incorpora con `MERGE` o escrituras incrementales. Descartarlos daría un total incorrecto.

Regla para preguntas de examen: “un solo total” se responde con “una sola copia de los datos” (Delta Lake, sin copias nocturnas). El gobierno central (Unity Catalog) lo hace verificable, pero no es lo que elimina las copias.

## Qué cargas corren sobre el mismo motor Spark

El lakehouse ejecuta cuatro tipos de trabajo analítico sobre el mismo motor Spark y las mismas tablas Delta:

| Carga | Qué hace |
| --- | --- |
| ETL | Lee, limpia, transforma y escribe datos; mueve bronze → silver → gold |
| Streaming | Procesa eventos a medida que llegan (Structured Streaming) |
| BI | Consultas y dashboards sobre las tablas |
| Machine learning | Entrena y aplica modelos sobre los mismos datos |

**OLTP no entra.** OLTP (*Online Transaction Processing*) atiende el front-end de una aplicación: miles de lecturas y escrituras chicas por segundo con respuesta en milisegundos. Spark es un motor OLAP (analítico): procesa grandes volúmenes, y lanzar un job tarda segundos. La aplicación usa una base transaccional (PostgreSQL, MySQL) y sus datos entran al lakehouse por ETL o streaming.

## Cuándo alcanza un warehouse tradicional

Un warehouse solo alcanza cuando los datos son estructurados, el schema casi no cambia y el único uso es BI, por ejemplo un dashboard estable que se actualiza cada mañana. Ahí un lakehouse suma complejidad sin aportar mucho.

| Necesidad | Warehouse | Lakehouse |
| --- | --- | --- |
| Un dashboard estable con schema fijo | Alcanza | También sirve, con más complejidad |
| Streaming y batch sobre las mismas tablas | Limitado: cargas en lote | Sí, con Delta Lake |
| Datos crudos o semiestructurados para ciencia de datos y ML | Débil | Sí |
| Integrar muchas fuentes (web, app, tienda) | Requiere ETL externo y copias | Sí, con ETL o streaming sobre una copia |

Regla: warehouse = un caso de BI simple y estable. Lakehouse = varios tipos de datos, varias cargas y varios equipos sobre una sola copia.

## Relacionado

- [Arquitectura medallion: bronze, silver, gold](../patterns/medallion-architecture.es.md) (capítulo 10): cómo el ETL organiza los datos en capas sobre el lakehouse.
