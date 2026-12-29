---
title: "Volumes y gobierno de datos no estructurados"
domain: databricks
type: concept
level: intermedio
source: "dataexpert.io (capítulo 9)"
tags: [unity-catalog, volumes, gobierno, grants, tags, auditoria, datos-no-estructurados]
lang: es
---

[English](volumes-and-unstructured-data-governance.md) | **Español**

# Volumes y gobierno de datos no estructurados (capítulo 9)

Fuente: dataexpert.io, capítulo 9, lección [Volumes and Unstructured Data Governance](https://learn.dataexpert.io/lesson/volumesandunstructureddatagovernance-5872d?view=read).

Los archivos se gobiernan igual que las tablas: un **volume** de Unity Catalog es la puerta, y un permiso siempre abre la habitación entera, nunca un archivo suelto.

## Qué es un volume

Un bucket en la nube lleno de PDFs no puede decirte quién puede leerlos ni quién ya lo hizo. Un volume de Unity Catalog convierte esos archivos en un objeto gobernado, igual que una tabla lo hace con filas.

Un volume vive dentro de un catálogo y un schema, como una tabla, y sus archivos tienen una ruta predecible:

```
/Volumes/<catalogo>/<schema>/<nombre_volume>/...
/Volumes/main/claims/documents        # ej. 40.000 PDFs de reclamos
```

```mermaid
flowchart TB
    CAT["Catálogo: main"] --> SCH["Schema: claims"]
    SCH --> T["Tabla: claims_fields<br/>filas que consultás"]
    SCH --> V1["Volume: documents<br/>archivos que abrís"]
    SCH --> V2["Volume: medical_documents<br/>archivos sensibles, permiso propio, tag PII"]
```

La lección describe un volume como una sala de archivos con tres herramientas: el **grant** (quién tiene llave), el **log de auditoría** (a quién se le entregó una llave) y el **tag** (la etiqueta de la puerta).

## Volumes managed vs. external

En los dos casos los bytes quedan en tu almacenamiento en la nube; nunca se mueven a Unity Catalog. Lo que cambia es quién controla el acceso.

```mermaid
flowchart LR
    subgraph M["Volume managed"]
        U1[Usuario] --> UC1["Unity Catalog<br/>es dueño de la ubicación"] --> S1[(Almacenamiento)]
    end
    subgraph E["Volume external"]
        U2[Usuario] --> UC2["Grant de Unity Catalog<br/>puerta de entrada"] --> S2[(Tu bucket existente)]
        X["Alguien con permisos IAM en la nube"] -.->|ventana trasera que UC no cierra| S2
    end
```

| | Managed | External |
| --- | --- | --- |
| Ubicación | Es de Unity Catalog | Un bucket que ya tenés |
| Control de acceso | Toda lectura pasa por UC | UC controla la puerta; los permisos IAM del bucket siguen vigentes |
| Qué tenés que hacer | Dar permisos en UC | Dar permisos en UC **y** cerrar el bucket con permisos de la nube |

## Grants: todo o nada por volume

La sintaxis es la misma que para tablas. El grupo también necesita `USE CATALOG` y `USE SCHEMA` sobre los padres, o ni siquiera llega a la puerta:

```sql
GRANT USE CATALOG ON CATALOG main TO `analysts`;
GRANT USE SCHEMA ON SCHEMA main.claims TO `analysts`;
GRANT READ VOLUME ON VOLUME main.claims.documents TO `analysts`;
```

**La trampa:** el permiso está en el volume, no en cada archivo. No hay un candado más fino dentro de un volume. Si 1.000 de los 40.000 PDFs son historias clínicas y comparten el volume, `READ VOLUME` les da a los analistas también los archivos médicos.

La solución es **estructural**, no un truco de permisos:

- Mover los archivos sensibles a **su propio volume**, con su propio permiso.
- No dar permisos a nivel schema como atajo: abre todos los volumes que contiene.
- Dar permisos a nivel volume, a propósito, de a una habitación por vez.

## Filas en una tabla, archivos en un volume

Un pipeline típico lee PDFs de un volume y escribe los campos extraídos en una tabla. Los PDFs no se mueven.

```mermaid
flowchart LR
    V["documents<br/>volume de Unity Catalog"] --> P["Pipeline de extracción"] --> T["claims_fields<br/>tabla Delta"]
    T -.->|el lineage apunta a la ruta del volume| V
```

| Qué | Dónde | Por qué |
| --- | --- | --- |
| Filas que consultás (`SELECT ... WHERE ...`) | Tabla | SQL, filtros, agregaciones |
| Archivos que abrís, parseás o le pasás a un modelo | Volume | Las herramientas abren archivos por ruta, y un volume les da una estable |

**Atajo a evitar:** guardar los bytes de los PDFs en una columna binaria de la tabla. Los documentos existirían dos veces, los sensibles detrás de un segundo candado fácil de olvidar, y las herramientas que abren archivos por ruta no pueden abrir un blob dentro de una fila.

## Tags y log de auditoría

Etiquetá el volume sensible para que su clasificación viaje con él:

```sql
ALTER VOLUME main.claims.medical_documents
SET TAGS ('sensitivity' = 'PII');
```

Una búsqueda en todo el catálogo por `sensitivity = PII` encuentra entonces cada volume separado así: gobierno por búsqueda, no por memoria.

Unity Catalog también registra las acciones sobre volumes en la tabla de sistema `system.access.audit`: crear, listar y modificar un volume, y entregar una **credencial temporal** a una herramienta externa (notebooks, endpoints de model serving, apps de terceros). La lección muestra una consulta simplificada; la tabla real guarda el usuario en `user_identity` y los detalles en `request_params` (complemento, no viene de la lección):

```sql
SELECT event_time, user_identity.email, action_name, request_params
FROM system.access.audit
WHERE service_name = 'unityCatalog'
  AND request_params['full_name_arg'] LIKE '%medical_documents%';
```

**Límite del log:** registra a quién se le entregó una llave de la habitación, no qué archivos abrió adentro. No esperes seguimiento de lecturas por archivo en `system.access.audit`.

## Idea final

Diseñá las habitaciones antes de repartir llaves: separá los archivos sensibles en su propio volume, da permisos por volume, etiquetá lo sensible y tené presente que el log de auditoría prueba el acceso a la habitación, no a cada archivo.

## Relacionado

- [Unity Catalog: gobierno de datos e IA](unity-catalog-governing-data-and-ai.es.md) (capítulo 8): el camino catálogo → schema → objeto y los permisos de uso en los que se apoyan los volumes.
