---
title: "Unity Catalog: gobierno de datos e IA"
domain: databricks
type: concept
level: intermedio
source: "dataexpert.io (capítulo 8)"
tags: [unity-catalog, gobierno, grants, privilegios, modelos, seguridad]
lang: es
---

[English](unity-catalog-governing-data-and-ai.md) | **Español**

# Unity Catalog: gobierno de datos e IA (capítulo 8)

Fuente: dataexpert.io, capítulo 8, lección [Unity Catalog: Governing Data and AI](https://learn.dataexpert.io/lesson/unitycataloggoverningdataandai-19283?view=read).

Un permiso sirve solo si todas las demás cerraduras del camino también están abiertas: el catálogo, el schema y el objeto.

## La falla

Un analista ejecuta `SELECT * FROM sales.orders.invoices` y todas las consultas fallan. El permiso `GRANT SELECT ON TABLE sales.orders.invoices TO analysts` existe, así que es real. Lo que falta es el camino hasta él.

## El nombre de tres partes es el camino

Unity Catalog usa una jerarquía de tres niveles, y cada nivel tiene su propia cerradura. La lección lo compara con un edificio:

| Parte del nombre | Nivel | En el edificio |
| --- | --- | --- |
| `sales` | Catálogo | El hall de entrada |
| `orders` | Schema | Un piso |
| `invoices` | Tabla | Una habitación de ese piso |

Cada consulta resuelve el nombre de izquierda a derecha y verifica cada parte por separado. Pasar el chequeo de la tabla no sirve de nada si una puerta anterior nunca se abrió.

```mermaid
flowchart LR
    R["Consulta sobre<br/>sales.orders.invoices"] --> C{"Catálogo sales<br/>¿USE CATALOG?"}
    C -->|no| X1["Bloqueada"]
    C -->|sí| S{"Schema orders<br/>¿USE SCHEMA?"}
    S -->|no| X2["Bloqueada"]
    S -->|sí| T{"Tabla invoices<br/>¿SELECT?"}
    T -->|no| X3["Bloqueada"]
    T -->|sí| OK["La consulta corre"]
```

## Permisos de uso: puertas, no habitaciones

`SELECT` sobre la tabla solo abre la habitación. Dos **permisos de uso** (*usage grants*) abren las puertas del camino:

```sql
GRANT SELECT ON TABLE sales.orders.invoices TO analysts;
GRANT USE SCHEMA ON SCHEMA sales.orders TO analysts;
GRANT USE CATALOG ON CATALOG sales TO analysts;
```

- `USE SCHEMA` y `USE CATALOG` no dan **ningún dato** por sí solos: solo abren el camino.
- Funciona en los dos sentidos. `REVOKE USE CATALOG ON CATALOG sales FROM analysts` cierra **todas** las tablas de `sales` de golpe, digan lo que digan los permisos sobre cada tabla. Una sola puerta cerrada bloquea todo lo que hay detrás.

## Dónde colgar la llave: tabla o schema

Con tres tablas en `orders`, podés dar permisos tabla por tabla o sobre el schema:

| | Tabla por tabla | Sobre el schema |
| --- | --- | --- |
| Permisos hoy | 5 (3 `SELECT` + 2 de uso) | 3 (1 `SELECT ON SCHEMA` + 2 de uso) |
| Se agrega una cuarta tabla | Hay que escribir un permiso nuevo | Se puede leer desde el momento en que existe |
| Riesgo | Repetitivo, pero nada se comparte por sorpresa | Una tabla nueva sensible (ej. emails de clientes) se comparte antes de que alguien la revise |

```mermaid
flowchart TB
    subgraph TBL["Tabla por tabla: SELECT sobre cada tabla"]
        direction TB
        S1["Schema orders"] --> A1["invoices: compartida"]
        S1 --> A2["table2: compartida"]
        S1 --> A3["table3: compartida"]
        S1 --> A4["customer_emails (nueva)<br/>sin permiso aún: no compartida"]
    end
    subgraph SCH["Sobre el schema: SELECT ON SCHEMA orders"]
        direction TB
        S2["Schema orders"] --> B1["invoices: compartida"]
        S2 --> B2["table2: compartida"]
        S2 --> B3["table3: compartida"]
        S2 --> B4["customer_emails (nueva)<br/>compartida automáticamente"]
    end
    classDef safe fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef risk fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    class A4 safe
    class B4 risk
```

*Un permiso a nivel schema también alcanza a las tablas que se crean después, como una tabla nueva con emails de clientes.*

```sql
-- sobre el schema: alcanza a todas las tablas actuales y futuras
GRANT SELECT ON SCHEMA sales.orders TO analysts;
```

Ninguna opción es incorrecta por sí misma. La regla de la lección: **colgá la llave en el nivel donde querés que termine su alcance.** Si las tablas nuevas de ese schema se comparten por defecto o no es una decisión de diseño.

## Más allá de las tablas: modelos y funciones

Las funciones también son habitaciones, y los modelos registrados también: Databricks gobierna un modelo registrado como una función. La regla es la misma:

```sql
GRANT EXECUTE ON FUNCTION sales.orders.model TO analysts;
GRANT USE SCHEMA ON SCHEMA sales.orders TO analysts;
GRANT USE CATALOG ON CATALOG sales TO analysts;
```

Con `EXECUTE` más los dos permisos de uso, los analistas pueden cargar el modelo para inferencia. Databricks recomienda dar `EXECUTE` **de a un modelo por vez**: un permiso a nivel schema les daría en silencio todos los modelos que se agreguen después a ese schema.

Una sola capa de gobierno, con una jerarquía y un estilo de permisos, cubre tanto los datos como los activos de IA. La misma idea se aplica a los archivos: ver [Volumes y gobierno de datos no estructurados](volumes-and-unstructured-data-governance.es.md) (capítulo 9).

## Diagnóstico

Cuando una consulta falla aunque el permiso claramente existe, **recorré el nombre de tres partes**: hall (catálogo), piso (schema), habitación (objeto). Revisá cada cerradura en orden, encontrá la puerta cerrada y abrila con el permiso de uso correspondiente.

## Idea final

Una llave colgada en un nivel alcanza a todo lo que está debajo, incluidas las tablas y modelos que todavía no existen. Por eso elegir el nivel del permiso es una decisión de diseño, no un detalle de último momento.
