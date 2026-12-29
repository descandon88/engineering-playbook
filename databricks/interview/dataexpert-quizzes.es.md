---
title: "Prácticas"
domain: databricks
type: interview
level: básico
source: "dataexpert.io"
tags: [practica, quiz, lakehouse, compute, delta-lake]
lang: es
---

[English](dataexpert-quizzes.md) | **Español**

# Prácticas

Fuente: dataexpert.io, quizzes del curso Mastering Databricks. Preguntas traducidas y resumidas. Intentá responder antes de abrir cada respuesta.

## Lakehouse

**1. ¿Por qué el diseño lakehouse ayuda a que haya un solo total confiable de órdenes?** (varias correctas)

- A. Ya no hay una copia nocturna del lake al warehouse
- B. Todos los jobs leen una sola tabla Delta en vez de copias separadas
- C. Unity Catalog rastrea lineage y accesos de forma central
- D. Bloquea que se guarden órdenes que llegan tarde

<details><summary>Respuesta</summary>

A y B seguro: eliminan la segunda copia de los datos. C está en duda: hace el total verificable, pero no evita copias; falta confirmar con la corrección oficial. D es falsa: descartar datos tardíos daría un total incorrecto.

</details>

**2. ¿Qué cuatro tipos de trabajo corren sobre el mismo motor Spark en el lakehouse?** (varias correctas)

- A. Dashboards de BI
- B. Streaming (conteos en vivo a medida que llegan órdenes)
- C. OLTP transaccional para el front-end de la tienda
- D. ETL
- E. Modelos de machine learning

<details><summary>Respuesta</summary>

A, B, D y E. C es falsa: OLTP necesita respuestas en milisegundos para operaciones chicas; Spark es un motor analítico (OLAP).

</details>

**3. ¿Cuándo alcanzaría un warehouse tradicional solo, sin lakehouse?** (una correcta)

- A. Cuando streaming y batch deben compartir las mismas tablas
- B. Cuando los datos solo alimentan un dashboard estable de las 9 y casi no cambian de forma
- C. Cuando muchos equipos necesitan datos crudos para ciencia de datos y ML
- D. Cuando hay varias fuentes de órdenes como web, app y tienda

<details><summary>Respuesta</summary>

B. Un warehouse alcanza para un caso de BI simple con schema fijo. Las otras opciones describen necesidades del lakehouse.

</details>

## Compute en Databricks

**4. ¿Qué afirmaciones sobre classic compute (la “van”) son verdaderas?** (varias correctas)

- A. Tiene un tipo all-purpose para celdas interactivas y un tipo job para ejecuciones automáticas
- B. Lo creás, configurás y mantenés vos
- C. Nunca necesita configuración tuya
- D. Solo corre consultas SQL y analítica
- E. Sigue cobrando estacionado sin uso hasta que se auto-termina

<details><summary>Respuesta</summary>

A, B y E. C describe a serverless y D al SQL Warehouse: las opciones falsas describen a otro tipo de compute.

</details>

**5. ¿En qué se diferencia serverless (el “taxi”) de classic (la “van”)?** (varias correctas)

- A. Classic compute es solo para consultas SQL
- B. Serverless puede no estar disponible en todos los workspaces
- C. Serverless lo provee y administra Databricks
- D. Serverless siempre requiere configurar el cluster a mano
- E. Classic requiere que manejes la configuración y el ciclo de vida

<details><summary>Respuesta</summary>

B, C y E. B depende de región, plan y habilitación del administrador. Pista: “may not” suele ser verdadera; “always” y “only” suelen ser falsas.

</details>

**6. Configurás auto-terminate en 30 minutos en un cluster classic y te vas a almorzar justo después de una ejecución. ¿Qué pasa?** (una correcta)

- A. El cluster cobra hasta 30 minutos inactivo y después se apaga solo
- B. Sigue encendido y cobrando hasta que lo pares a mano
- C. El notebook y todo su código se borran a los 30 minutos
- D. Deja de cobrar apenas dejás de escribir

<details><summary>Respuesta</summary>

A. El notebook vive en el workspace y no se toca; lo que se pierde es el estado en memoria.

</details>

**7. ¿Qué afirmaciones sobre mezclar Python y SQL en notebooks son verdaderas?** (varias correctas)

- A. Empezar una celda con `%sql` la ejecuta en SQL aunque el notebook sea de Python
- B. El puente `_sqldf` existe solo en serverless y classic, no en SQL warehouses
- C. Las variables de Python se ven directamente en las celdas SQL
- D. En un SQL warehouse igual podés obtener `_sqldf` en Python
- E. El resultado de una celda `%sql` queda en Python como un DataFrame llamado `_sqldf`

<details><summary>Respuesta</summary>

A, B y E. C es falsa: para pasar valores se usan vistas temporales o parámetros como `:b`. D es falsa: un SQL warehouse no tiene sesión de Python.

</details>

## Delta Lake

**8. Sobrescribís una tabla Delta con datos malos. ¿Qué afirmaciones sobre versiones y recuperación son verdaderas?** (varias correctas)

- A. La versión anterior se borra para siempre de inmediato
- B. Podés leer los datos originales consultando una versión anterior
- C. `DESCRIBE HISTORY` muestra la operación original y el overwrite
- D. El overwrite crea una versión nueva en el log de Delta

<details><summary>Respuesta</summary>

B, C y D. Los archivos viejos siguen en disco hasta que `VACUUM` los borre. Para volver atrás: `VERSION AS OF 0` o `RESTORE TABLE`.

</details>

**9. ¿Qué afirmaciones sobre crear y acceder a la misma tabla Delta con SQL y Python son correctas?** (varias correctas)

- A. SQL y Python escriben los mismos archivos Parquet y el mismo log para una tabla
- B. La tabla creada desde SQL y la de Python son distintas si tienen el mismo nombre
- C. `orders` se puede crear desde SQL o Python y el resultado es el mismo tipo de tabla Delta
- D. SQL y Python son dos puertas distintas a la misma tabla

<details><summary>Respuesta</summary>

A, C y D. D es la analogía de la lección (“two doors, same table”): cambia la forma de entrar, no la tabla.

</details>

**10. ¿Qué afirmaciones sobre el historial y VACUUM en Delta Lake son correctas?** (varias correctas)

- A. Se puede consultar una versión anterior mientras sus archivos existan
- B. Cada escritura crea una versión nueva que aparece en `DESCRIBE HISTORY`
- C. El historial es lo mismo que un backup de largo plazo
- D. `VACUUM` borra los archivos que la tabla ya no referencia cuando superan los 7 días de retención por defecto

<details><summary>Respuesta</summary>

A, B y D. El historial dura lo que duren los archivos, y `VACUUM` decide cuánto duran: no es un backup.

</details>