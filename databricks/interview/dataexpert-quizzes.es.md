---
title: "Prácticas"
domain: databricks
type: interview
level: básico
source: "dataexpert.io"
tags: [practica, quiz, lakehouse, compute, delta-lake, time-travel]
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
## Time travel y formatos de tabla abiertos (capítulo 4)

**11. En el escenario del DELETE de las 15 h, ¿por qué la tabla orders aparece vacía si los archivos Parquet siguen existiendo?** (una correcta)

- A. El sistema de almacenamiento oculta los archivos al ejecutar un DELETE y los vuelve invisibles para todas las consultas
- B. El log de Delta marca los cuatro archivos como removidos en la última versión, así que quedan fuera del snapshot de la tabla
- C. El DELETE sobrescribe físicamente cada archivo Parquet con un archivo vacío
- D. Una consulta siempre ignora los archivos de más de una hora

<details><summary>Respuesta</summary>

B. El DELETE escribe entradas "remove" en el log; los archivos siguen en disco. El almacenamiento no sabe nada de tablas, y los Parquet nunca se editan.

</details>

**12. ¿Qué representa una "versión" de una tabla Delta?** (una correcta)

- A. La suma de los tamaños de la tabla en todos sus estados históricos
- B. Solo los archivos nuevos agregados en la última escritura
- C. Un snapshot: la lista de archivos de datos que formaban la tabla en un commit
- D. Una copia física completa de todos los Parquet en otra carpeta

<details><summary>Respuesta</summary>

C. Una versión sale de reproducir el log hasta un commit. Todas las versiones comparten los mismos archivos Parquet; no se copia nada, por eso el time travel es barato.

</details>

**13. ¿Qué afirmaciones sobre usar time travel en una tabla Delta son verdaderas?** (varias correctas)

- A. `SELECT * FROM orders VERSION AS OF 1` reproduce el log solo hasta la versión 1
- B. `SELECT * FROM orders VERSION AS OF 1` devuelve el estado actual de la tabla a la versión 1
- C. `RESTORE TABLE orders TO VERSION AS OF 1` escribe un commit nuevo que vuelve a agregar los archivos correspondientes
- D. Después de un RESTORE, los estados de las versiones 1 y 2 siguen disponibles en el historial

<details><summary>Respuesta</summary>

A, C y D. B es falsa: leer una versión vieja no cambia nada. D es verdadera porque RESTORE agrega una versión (3); el DELETE (2) queda en el historial.

</details>

**14. ¿Por qué la lección dice que el time travel "no es un backup"?** (una correcta)

- A. Porque el time travel comprime automáticamente los datos viejos en un único archivo de backup
- B. Porque las versiones históricas dependen de archivos viejos que el mantenimiento, como VACUUM, puede borrar físicamente
- C. Porque necesita un cluster de backup aparte para funcionar
- D. Porque solo permite leer la última versión de la tabla

<details><summary>Respuesta</summary>

B. Cuando VACUUM borra los archivos, `VERSION AS OF` y `RESTORE` fallan. D es lo opuesto al propósito del time travel.

</details>

**15. ¿Cuál es el rol de VACUUM en Delta y cómo afecta su comportamiento por defecto al time travel?** (una correcta)

- A. VACUUM reescribe los Parquet para achicarlos y así extiende la ventana de time travel
- B. VACUUM borra los archivos removidos, pero por defecto respeta los removidos en los últimos 7 días, lo que limita el time travel
- C. VACUUM archiva todos los archivos históricos para siempre, así el time travel siempre funciona
- D. VACUUM solo actualiza el log de Delta y nunca toca los archivos de datos

<details><summary>Respuesta</summary>

B. A confunde VACUUM con OPTIMIZE (que compacta archivos). Resumen: DELETE toca el log, OPTIMIZE reescribe archivos y VACUUM borra archivos.

</details>

**16. Según la lección, ¿cómo se comparan Iceberg y Hudi con Delta en estructura y limpieza?** (varias correctas)

- A. En Iceberg no se limpia nada hasta que alguien expira los snapshots viejos de forma explícita
- B. Los tres suelen usar archivos Parquet con una capa de metadatos al lado
- C. Delta usa un log plano de commits, Iceberg archivos de metadatos y manifests, y Hudi un timeline de instants
- D. En Hudi, el cleaner conserva los últimos 10 commits por defecto, lo que puede borrar archivos antes que Iceberg

<details><summary>Respuesta</summary>

Las cuatro. La limpieza es por tiempo en Delta, manual en Iceberg y por cantidad de commits en Hudi.

</details>

**17. ¿Qué afirmaciones sobre qué es realmente una "tabla" en estos formatos abiertos son verdaderas?** (varias correctas)

- A. Elegís la ventana de time travel sabiendo que guardar archivos viejos cuesta almacenamiento
- B. Una tabla es solo el conjunto actual de archivos Parquet en una carpeta; el historial no forma parte del modelo
- C. Una tabla es el historial que conservás, en archivos comunes más una capa de metadatos o log
- D. Cada versión vieja corresponde a archivos concretos que tienen que seguir en disco para que funcione el time travel

<details><summary>Respuesta</summary>

A, C y D. B es la idea que el capítulo desmiente desde el principio.

</details>

## Spark SQL y cómo se ejecutan las consultas (capítulo 5)

Preguntas de las secciones "Check yourself" de la lección.

**18. Reescribís una consulta SQL lenta como código de DataFrame equivalente. ¿Va a correr más rápido?** (una correcta)

- A. Sí, el código de DataFrame siempre compila a un plan más liviano
- B. No, los dos compilan al mismo plan lógico, así que el tiempo no cambia
- C. Sí, porque el código de DataFrame se salta la búsqueda en el catálogo
- D. Solo si además agregás `.cache()` al DataFrame

<details><summary>Respuesta</summary>

B. Spark ejecuta el plan del optimizador, no tu texto. Las dos APIs pasan por la SparkSession y el catálogo y producen el mismo plan lógico.

</details>

**19. Reemplazás un filtro simple `WHERE country = 'DE'` por una UDF de Python que hace el mismo chequeo. ¿Qué pasa con el rendimiento?** (una correcta)

- A. Nada cambia: Catalyst trata igual las UDF y los filtros simples
- B. Mejora, porque las UDF corren más cerca de los datos
- C. Empeora: el filtro ya no se puede bajar por debajo del join ni pasar al lector de archivos
- D. Mejora, porque los filtros de Python corren antes de la búsqueda en el catálogo

<details><summary>Respuesta</summary>

C. Catalyst no puede leer Python arbitrario, así que no se aplican el predicate pushdown ni el pushdown al lector, y se leen todas las filas completas.

</details>

**20. El plan físico muestra un sort-merge join con un exchange en cada lado, aunque una tabla pesa solo 6 MB. ¿Cuál es la explicación más probable?** (una correcta)

- A. Por defecto siempre se elige sort-merge join antes que broadcast join
- B. La estimación de tamaño de esa tabla era errónea al planificar, así que Spark no hizo broadcast
- C. La tabla tiene muy pocas columnas para hacer broadcast
- D. AQE desactivó el broadcast para tablas de menos de 10 MB

<details><summary>Respuesta</summary>

B. El plan físico se elige con tamaños estimados (estadísticas). Una estimación errónea pierde el broadcast; AQE todavía puede corregirlo en ejecución con los tamaños reales.

</details>
