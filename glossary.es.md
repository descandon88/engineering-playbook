[English](glossary.md) | **Español**

# Glosario

| Término | Definición |
| --- | --- |
| Acción | Operación que ejecuta el plan y devuelve o escribe un resultado (`collect`, `count`, `show`, `write`) |
| AQE | Adaptive Query Execution: reajusta particiones y joins durante la ejecución |
| Broadcast join | Join que copia la tabla chica a cada executor para no shufflear la grande |
| Catalyst | Optimizador de Spark SQL que transforma el plan lógico en un plan físico eficiente |
| Column pruning | Optimización que elimina las columnas que no se usan |
| Data skew | Desbalance donde una clave concentra muchos más datos que el resto |
| Driver | Proceso que planifica el trabajo, coordina a los executors y recibe resultados |
| Exchange | Operador del plan físico que representa un shuffle |
| Executor | Proceso que ejecuta las tareas sobre las particiones |
| Lazy evaluation | Spark posterga la ejecución hasta que una acción la necesita |
| Partición | Porción de los datos que procesa una tarea |
| Pipelining | Ejecución encadenada de varias transformaciones narrow en un mismo stage |
| Shuffle | Redistribución de datos entre particiones por la red |
| SparkSession | Punto de entrada a Spark; el objeto `spark` |
| Stage | Conjunto de tareas que corren sin shuffle; cada shuffle abre uno nuevo |
| Transformación narrow | Cada partición de salida depende de una sola de entrada; sin shuffle |
| Transformación wide | Cada partición de salida recibe datos de varias de entrada; con shuffle |
