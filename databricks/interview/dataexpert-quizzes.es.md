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

## Spark SQL y cómo se ejecutan las consultas (capítulo 6)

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

Preguntas del quiz:

**21. ¿Por qué reescribir la consulta SQL lenta como código de DataFrame no la hizo más rápida?** (una correcta)

- A. Porque el código de DataFrame desactiva todas las optimizaciones de Catalyst
- B. Porque Spark solo puede optimizar consultas escritas en SQL
- C. Porque tanto SQL como el código de DataFrame se convierten en el mismo plan lógico
- D. Porque Spark ejecuta el texto SQL directamente y el código de DataFrame de forma indirecta

<details><summary>Respuesta</summary>

C. Ninguno se ejecuta directamente: los dos se convierten en el mismo plan lógico, y Catalyst lo optimiza sin importar la API. Lo que bloquea a Catalyst es el código opaco, como una UDF, no los DataFrames.

</details>

**22. ¿Cuál es el rol principal del plan lógico en el procesamiento de consultas de Spark?** (una correcta)

- A. Controlar qué nodo worker ejecuta cada tarea
- B. Elegir la estrategia exacta de join y la cantidad de shuffles
- C. Describir qué resultado querés sin especificar cómo calcularlo
- D. Parsear el texto SQL en tokens y nodos de sintaxis

<details><summary>Respuesta</summary>

C. El plan lógico es el "qué". B es tarea del plan físico (el "cómo"), D ocurre antes (el parseo) y A ocurre en la ejecución.

</details>

**23. ¿Cuáles son responsabilidades de la SparkSession y el catálogo cuando se envía una consulta?** (varias correctas)

- A. Parsear el texto SQL en un árbol de pasos
- B. Verificar que las tablas y columnas referenciadas existan
- C. Unir SQL, la API de DataFrame y el acceso al catálogo en un solo punto de entrada
- D. Elegir entre broadcast join y sort-merge join

<details><summary>Respuesta</summary>

A, B y C. D se decide después, en el plan físico, según los tamaños estimados.

</details>

**24. ¿Cómo afecta al rendimiento empujar un filtro simple de columna (no una UDF de Python) hasta el lector de archivos?** (una correcta)

- A. Desactiva las optimizaciones de column pruning
- B. Obliga a Spark a leer todas las filas antes de filtrar
- C. Permite que el lector de archivos descarte filas temprano y se lean menos datos
- D. Convierte un inner join en un outer join

<details><summary>Respuesta</summary>

C. B describe el caso de la UDF de Python. El pushdown reduce filas y el pruning reduce columnas; se complementan.

</details>

**25. ¿Por qué un filtro escrito como UDF de Python puede impedir ciertas optimizaciones de Catalyst sobre la tabla customers?** (una correcta)

- A. Porque las UDF de Python convierten los inner joins en cross joins
- B. Porque las UDF de Python siempre fuerzan un broadcast join
- C. Porque las UDF de Python podan automáticamente las columnas no usadas
- D. Porque Catalyst no puede traducir una UDF de Python a un filtro que el lector de archivos entienda

<details><summary>Respuesta</summary>

D. Una UDF es una caja negra: no se puede bajar debajo del join ni pasar al lector, así que se leen todas las filas completas.

</details>

**26. Según la lección, ¿qué afirmaciones sobre broadcast join y sort-merge join son verdaderas?** (varias correctas)

- A. Se prefiere broadcast cuando la tabla chica está por debajo de un umbral (unos 10 MB por defecto)
- B. Los sort-merge joins nunca necesitan shuffles si las tablas no están ordenadas
- C. Los sort-merge joins suelen implicar dos shuffles, uno por cada lado del join
- D. Los broadcast joins copian la tabla chica a cada executor y la grande no se mueve

<details><summary>Respuesta</summary>

A, C y D. B está al revés: justamente porque las tablas no están ordenadas, hay que shufflear y ordenar los dos lados.

</details>

**27. ¿Qué podés aprender llamando a `explain("extended")` sobre un DataFrame o una consulta SQL?** (varias correctas)

- A. Si el plan físico eligió broadcast join o sort-merge join
- B. El plan lógico que Catalyst optimizó a partir de tu código
- C. La forma exacta del plan físico final después de que terminó la ejecución adaptativa, incluso antes de correr la consulta
- D. Dónde ocurren los exchanges (shuffles) en el plan físico

<details><summary>Respuesta</summary>

A, B y D. C es imposible: AQE ajusta el plan durante la ejecución, así que antes de correr solo ves el plan inicial (`isFinalPlan=false`).

</details>

## DataFrames de PySpark: transformaciones lazy y acciones (capítulo 7)

Preguntas de las secciones "Check yourself" de la lección.

**28. Escribís `df.filter(...).select(...).groupBy(...).count()` y las cuatro líneas responden al instante sin mostrar nada. ¿Qué hizo Spark hasta ahora?** (una correcta)

- A. Ejecutó filter y select, pero dejó en cola groupBy y count
- B. Ya ejecutó las cuatro operaciones, solo que sin imprimir resultados
- C. Registró un plan; todavía no leyó ni procesó ninguna fila
- D. Arrancó un job en segundo plano que va a terminar antes de que llames a `show()`

<details><summary>Respuesta</summary>

C. Las transformaciones solo agregan líneas al plan. No se ejecuta nada hasta que una acción lo dispara.

</details>

**29. ¿Cuál de estas operaciones NO necesita mover datos entre particiones?** (una correcta)

- A. `groupBy("customer_id").count()`
- B. Un join por `customer_id`
- C. `select("customer_id", "amount")`
- D. Un join combinado con un groupBy

<details><summary>Respuesta</summary>

C. `select` es narrow: cada partición trabaja con sus propias filas. Los joins y el groupBy son wide y hacen shuffle.

</details>

**30. En la Spark UI, una task del stage posterior al shuffle tarda 10 veces más que las otras 199 y tiene un shuffle read mucho mayor. ¿Qué indica, lo más probable?** (una correcta)

- A. Una falla de hardware en ese executor
- B. Data skew: una clave concentra una parte desproporcionada de las filas
- C. La lista de tasks está incompleta y Spark fusionó tasks mal
- D. Variación normal: los tiempos de las tasks no dicen nada por sí solos

<details><summary>Respuesta</summary>

B. Un shuffle read mucho mayor en una sola task significa que una clave concentra los datos, así que un "cocinero" hace la mayor parte del trabajo.

</details>

Preguntas del quiz (las preguntas 4 y 5 del quiz todavía no están registradas):

**31. Según la analogía de la lección, ¿por qué el código de DataFrame parece rápido hasta que llamás a `show()`?** (una correcta)

- A. Porque el cluster está inactivo hasta que `show()` lo despierta
- B. Porque las transformaciones son lazy y solo planifican el trabajo sin tocar los datos
- C. Porque `show()` primero compila el código de PySpark a Python
- D. Porque Spark cachea todos los datos automáticamente antes de `show()`

<details><summary>Respuesta</summary>

B. Las transformaciones solo agregan renglones a la comanda; la acción la dispara. D está al revés: antes de la acción no se leyó ninguna fila, y el caché nunca es automático.

</details>

**32. ¿Qué líneas del ejemplo son transformaciones (no acciones)?** (varias correctas)

- A. Mostrar los resultados
- B. Filtrar por un país
- C. Agrupar por cliente y contar
- D. Seleccionar dos columnas

<details><summary>Respuesta</summary>

B, C y D. `show` es la acción. Ojo: `groupBy(...).count()` es una transformación (devuelve un DataFrame), pero `df.count()` solo es una acción (devuelve un número).

</details>

**33. ¿Qué describe mejor una transformación narrow según la explicación de la lección?** (una correcta)

- A. Una transformación que siempre termina más rápido que las wide
- B. Una transformación donde cada partición se procesa de forma independiente, sin mover filas
- C. Una transformación que lee solo un subconjunto de particiones del disco
- D. Una transformación que reduce la cantidad de particiones

<details><summary>Respuesta</summary>

B. Narrow significa que no hay intercambio de datos entre particiones; `filter` y `select` igual leen todas las filas. C describe el partition pruning y D describe `coalesce`.

</details>

**34. En la Spark UI, ¿cómo aparece un shuffle y cómo se relacionan los stages con él?** (varias correctas)

- A. El groupBy del ejemplo es justo donde el job se divide en stages
- B. Los stages solo los crean las acciones, no los shuffles
- C. Cada stage termina en un shuffle y uno nuevo empieza después
- D. Un shuffle aparece como un "exchange" en el plan y divide el job en stages

<details><summary>Respuesta</summary>

A, C y D. Una acción crea un job; los shuffles cortan el job en stages; cada stage se divide en tasks, una por partición.

</details>

**35. ¿Qué síntoma en la Spark UI indica skew durante un paso wide como un join?** (una correcta)

- A. Todas las tasks duran lo mismo y leen tamaños parecidos del shuffle
- B. Una task tarda mucho más que las otras y tiene un shuffle read mucho mayor
- C. El stage no tiene shuffle read
- D. La cantidad de tasks siempre es exactamente 200

<details><summary>Respuesta</summary>

B. Una clave concentra las filas, así que una task hace la mayor parte del trabajo y el stage espera por ella.

</details>

## Unity Catalog: gobierno de datos e IA (capítulo 8)

Preguntas de las secciones "Check yourself" de la lección.

**36. Existe `GRANT SELECT ON TABLE sales.orders.invoices TO analysts`, pero las consultas siguen fallando. Después ejecutás `REVOKE USE CATALOG ON CATALOG sales FROM analysts`. ¿Qué pasa con el permiso SELECT sobre invoices?** (una correcta)

- A. Empieza a funcionar enseguida, porque USE CATALOG no tiene relación con SELECT
- B. Deja de importar: los analistas ya no llegan a ninguna tabla de sales, incluida invoices, más allá del permiso SELECT
- C. Solo afecta a las tablas nuevas creadas después del revoke
- D. Se convierte automáticamente en un permiso a nivel schema

<details><summary>Respuesta</summary>

B. Cada consulta tiene que pasar todas las puertas; una sola puerta cerrada en el camino bloquea todo lo que hay detrás.

</details>

**37. El schema `orders` tiene 3 tablas y los analistas tienen SELECT a nivel schema. Un compañero agrega una 4.ª tabla con emails de clientes. Sin hacer nada más, ¿qué pasa con el acceso de los analistas a esa tabla?** (una correcta)

- A. Nada: necesitan un permiso SELECT explícito sobre la tabla nueva
- B. La pueden leer enseguida, porque el permiso a nivel schema alcanza a todas sus tablas, incluidas las nuevas
- C. El acceso queda bloqueado hasta que el dueño del catálogo vuelva a aprobar el schema
- D. Depende de si también se revocó USE CATALOG

<details><summary>Respuesta</summary>

B. Es el costo de los permisos a nivel schema: menos permisos, pero las tablas nuevas se comparten por defecto.

</details>

**38. ¿Por qué Databricks recomienda dar EXECUTE de a un modelo por vez en lugar de a nivel schema?** (una correcta)

- A. EXECUTE no se puede dar a nivel schema
- B. Un EXECUTE a nivel schema daría automáticamente acceso a todos los modelos que se agreguen después a ese schema
- C. La inferencia de modelos necesita una jerarquía de catálogo distinta a la de las tablas
- D. Los permisos por modelo son más rápidos al consultar

<details><summary>Respuesta</summary>

B. Es la misma lógica que con las tablas: una llave colgada en el schema alcanza a modelos que todavía no existen.

</details>

Preguntas del quiz:

**39. En el escenario del lunes a las 9, ¿por qué fallaban las consultas de los analistas si tenían SELECT sobre `sales.orders.invoices`?** (una correcta)

- A. Unity Catalog no permite que grupos como analysts consulten tablas
- B. También necesitaban USE CATALOG sobre el catálogo sales y USE SCHEMA sobre el schema orders
- C. El SELECT sobre la tabla vence automáticamente el lunes a las 9
- D. SELECT tiene que darse a nivel catálogo, no a nivel tabla

<details><summary>Respuesta</summary>

B. La llave de la habitación era real, pero las puertas del hall y del piso estaban cerradas. Dar permisos a grupos es la práctica recomendada.

</details>

**40. ¿Qué permisos hacen falta para que el grupo analysts pueda consultar `sales.orders.invoices`?** (varias correctas)

- A. USE SCHEMA sobre todos los schemas de todos los catálogos
- B. SELECT sobre la tabla invoices
- C. EXECUTE sobre la tabla invoices
- D. USE CATALOG sobre el catálogo sales
- E. USE SCHEMA sobre el schema orders

<details><summary>Respuesta</summary>

B, D y E. A rompe el mínimo privilegio; C es el permiso de funciones y modelos, no de tablas.

</details>

**41. ¿Qué pasa si revocás USE CATALOG sobre el catálogo sales al grupo analysts?** (una correcta)

- A. Solo la tabla invoices queda inaccesible; las demás no cambian
- B. Todas las tablas de sales quedan inaccesibles para los analistas, sin importar los SELECT a nivel tabla
- C. Pierden el SELECT sobre invoices pero pueden seguir consultando las demás tablas de sales
- D. No cambia nada, porque USE CATALOG no afecta el acceso si ya hay SELECT

<details><summary>Respuesta</summary>

B. Una sola puerta cerrada bloquea todo lo que hay detrás. En la práctica sirve para cortar rápido el acceso de un grupo.

</details>

**42. ¿Cuál es una diferencia clave entre dar SELECT tabla por tabla y darlo sobre el schema?** (una correcta)

- A. El SELECT a nivel schema aplica a una tabla por vez
- B. El SELECT a nivel tabla también da USE CATALOG y USE SCHEMA sobre los padres
- C. El SELECT a nivel tabla se propaga automáticamente al nivel schema
- D. Un SELECT a nivel schema se aplica automáticamente a todas las tablas actuales y futuras de ese schema

<details><summary>Respuesta</summary>

D. Los permisos se heredan hacia abajo, nunca hacia arriba, y alcanzan a objetos que todavía no existen.

</details>

**43. ¿Qué afirmaciones describen el trade-off entre permisos amplios y estrechos?** (varias correctas)

- A. Los estrechos requieren más permisos repetidos, pero reducen el riesgo de compartir tablas nuevas sin querer
- B. Ninguno es correcto o incorrecto en sí; depende de si las tablas nuevas se deben compartir por defecto
- C. Los amplios son más fáciles de manejar, pero pueden exponer tablas nuevas que no querías compartir
- D. Los amplios disparan un proceso de revisión antes de aplicarse a tablas nuevas
- E. Los estrechos se convierten en amplios cuando se agregan tablas nuevas

<details><summary>Respuesta</summary>

A, B y C: las dos caras del trade-off más la conclusión. No hay revisión automática, y los permisos nunca cambian de nivel solos.

</details>

**44. Según la transcripción, ¿qué tipos de objetos gobierna Unity Catalog con el mismo modelo de puertas y llaves que las tablas?** (varias correctas)

- A. Schemas
- B. Modelos registrados
- C. Catálogos
- D. Dashboards
- E. Funciones

<details><summary>Respuesta</summary>

A confirmar. "Modelos registrados + funciones" salió incorrecta, así que lo más probable es A, B, C y E (todo menos dashboards): catálogos y schemas son las puertas del mismo modelo, y funciones y modelos son habitaciones como las tablas. Los dashboards viven en el workspace, no en Unity Catalog.

</details>

**45. Según la lección, ¿cómo conviene dar EXECUTE sobre modelos y funciones, y por qué?** (una correcta)

- A. Dar EXECUTE sobre cada función o modelo por separado, para no exponer sin querer los que se agreguen después
- B. Dar EXECUTE a nivel catálogo para que el mismo permiso sirva en todos los schemas
- C. No usar EXECUTE; alcanza con SELECT para modelos y funciones
- D. Dar EXECUTE a nivel schema para que todos los modelos actuales y futuros estén siempre disponibles

<details><summary>Respuesta</summary>

A. D presenta el riesgo como si fuera una ventaja; SELECT es para tablas.

</details>

## Volumes y gobierno de datos no estructurados (capítulo 9)

Preguntas de las secciones "Check yourself" de la lección.

**46. Un volume de reclamos tiene 40.000 PDFs, 1.000 de ellos historias clínicas. Los analistas necesitan los otros 39.000. ¿Qué hacés?** (una correcta)

- A. Dar READ VOLUME sobre todo el volume, porque 39.000 de 40.000 archivos se pueden compartir
- B. Dar USE SCHEMA a los analistas para que naveguen lo que necesiten
- C. Mover los 1.000 PDFs médicos a otro volume y dar READ VOLUME solo sobre el volume que no los incluye
- D. Agregar un filtro por fila al permiso del volume para que solo vean archivos no médicos

<details><summary>Respuesta</summary>

C. Un permiso sobre un volume cubre todos sus archivos; no hay un candado más fino. La solución es estructural: volumes separados. D no existe para volumes.

</details>

**47. Un compañero propone guardar los bytes de los PDFs en una columna binaria de la tabla claims_fields para tener todo en un lugar. ¿Cuál es el problema?** (una correcta)

- A. Las columnas binarias no se pueden consultar con SELECT
- B. Los documentos pasan a existir dos veces, los sensibles quedan detrás de un segundo candado fácil de olvidar, y las herramientas que abren archivos no pueden leer una fila por ruta
- C. Las tablas Delta no admiten datos binarios
- D. Rompería el lineage entre la tabla y el volume

<details><summary>Respuesta</summary>

B. Las filas que consultás van en una tabla; los archivos que abrís van en un volume.

</details>

**48. Una revisión de seguridad pide saber cuáles de los 1.000 PDFs médicos abrió anoche la herramienta de un proveedor tras recibir una credencial temporal. ¿Qué te puede decir `system.access.audit`?** (una correcta)

- A. Los nombres exactos de los archivos que abrió dentro del volume
- B. Solo que se le entregó al proveedor una credencial temporal para el volume médico, no qué archivos leyó
- C. Nada, porque el acceso de herramientas externas no se registra
- D. El historial de consultas por fila de cada reclamo accedido

<details><summary>Respuesta</summary>

B. El log de auditoría es a nivel volume: prueba a quién se le entregó una llave, no qué archivos se abrieron.

</details>

Preguntas del quiz (por ahora solo están registradas la 1 y la 2):

**49. ¿Cuál es el propósito principal de un volume de Unity Catalog para archivos no estructurados como PDFs?** (una correcta)

- A. Mueve físicamente todos los archivos al almacenamiento administrado por Unity Catalog
- B. Funciona como una puerta gobernada hacia los archivos, que controla el acceso y la visibilidad a través de Unity Catalog
- C. Convierte los archivos no estructurados en filas de una tabla para consultarlos con SQL
- D. Clasifica automáticamente cada archivo por nivel de sensibilidad sin usar tags

<details><summary>Respuesta</summary>

B. Los bytes nunca se mueven a Unity Catalog; extraer filas es trabajo de un pipeline; la clasificación sale de los tags que ponés vos.

</details>

**50. ¿Qué afirmaciones describen correctamente los volumes managed y external?** (varias correctas)

- A. En un volume external, cualquiera con permisos directos sobre el bucket puede saltarse los permisos de Unity Catalog, salvo que cierres esa "ventana trasera"
- B. Un volume external apunta a un bucket existente que sigue necesitando sus propios controles de acceso en la nube
- C. En un volume managed, el bucket queda totalmente oculto y no se puede acceder por ningún otro camino
- D. Un volume managed envía cada lectura a través de Unity Catalog y deja los bytes en tu almacenamiento en la nube

<details><summary>Respuesta</summary>

A, B y D. C es una afirmación absoluta que la lección no hace: los bytes siguen en tu almacenamiento en la nube.

</details>

## Arquitectura medallion: bronze, silver, gold (capítulo 10)

Preguntas de las secciones "Check yourself" de la lección.

**51. Llega un evento de orden con un timestamp mal formado. ¿Qué debería hacer el paso de ingesta a bronze?** (una correcta)

- A. Descartarlo enseguida para que no corrompa las tablas siguientes
- B. Insertarlo en bronze sin modificar, exactamente como llegó
- C. Corregir el timestamp antes de guardarlo y después escribirlo en bronze
- D. Retenerlo en memoria hasta que silver lo pueda validar

<details><summary>Respuesta</summary>

B. Bronze guarda todo tal como llegó; rechazar una fila acá la pierde para siempre. Corregirla es trabajo de silver.

</details>

**52. Una regla de deduplicación de silver descartó por error 1.200 filas válidas durante una semana. ¿Cuál es la solución?** (una correcta)

- A. Volver a cargar a mano las filas faltantes en silver desde el reporte de finanzas
- B. Reprocesar la semana afectada desde bronze con la regla de silver corregida
- C. Agregar las filas faltantes directamente en la tabla gold
- D. Reconstruir bronze a partir de los totales de la tabla gold

<details><summary>Respuesta</summary>

B. Cada capa se reconstruye desde la anterior; bronze todavía tiene todos los eventos de esa semana.

</details>

**53. Tenés una tabla gold diaria de ingresos por región. Ahora detección de fraude necesita las órdenes en segundos. ¿Qué conviene hacer?** (una correcta)

- A. Hacer que la tabla gold existente se actualice cada pocos segundos
- B. Crear una tabla gold aparte, alimentada desde silver a medida que llegan las órdenes
- C. Que detección de fraude consulte silver directamente y se saltee gold
- D. Agregar una columna de marca de fraude a la tabla bronze

<details><summary>Respuesta</summary>

B. Una necesidad nueva con su propio ritmo se gana su propia tabla gold. Bronze nunca se modifica.

</details>

Preguntas del quiz (por ahora solo está registrada la 6):

**54. ¿Por qué un equipo agregaría tablas extra, como una de cuarentena o una gold para fraude, además de las tres capas básicas?** (varias correctas)

- A. Porque las expectations de Delta Live Tables pueden mover automáticamente las filas en cuarentena a bronze
- B. Porque el patrón medallion exige estrictamente más de tres capas
- C. Porque algunos casos (como el chequeo de fraude) tienen necesidades de tiempo o comportamiento que las tablas gold existentes no cubren
- D. Porque cada paso agregado tiene un trabajo propio que las tablas existentes no pueden hacer

<details><summary>Respuesta</summary>

C y D. Las expectations pueden advertir, descartar o fallar, pero no mover filas; tres capas es lo común, no una regla.

</details>
