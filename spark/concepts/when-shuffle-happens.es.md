---
title: "Cuándo ocurre un shuffle"
domain: spark
type: concept
level: intermedio
source: "claude"
tags: [shuffle, exchange, catalyst]
lang: es
---

[English](when-shuffle-happens.md) | **Español**

# Cuándo ocurre un shuffle

El shuffle es implícito: no existe un `df.shuffle()`. La transformación wide lo provoca, pero el shuffle recién ocurre cuando una acción ejecuta el plan.

```mermaid
flowchart LR
    A["1. groupBy()<br/>solo se anota en el plan"] --> B["2. Acción: collect()<br/>Catalyst inserta un Exchange"] --> C["3. Ejecución<br/>shuffle write, red, shuffle read"]
```

*El shuffle se decide al planificar y ocurre al ejecutar.*

1. **Al escribir la transformación** (`groupBy("Borough")`), Spark solo anota en el plan lógico que hay que agrupar. No mueve datos.
2. **Al llamar una acción**, Catalyst arma el plan físico. Detecta que para agrupar por `Borough` todas las filas de cada borough deben estar en la misma partición, y como no lo están, inserta un operador **`Exchange`**, el nombre técnico del shuffle.
3. **Durante la ejecución**, el `Exchange` separa dos stages: el anterior termina con el *shuffle write* y el siguiente empieza con el *shuffle read*.

La única forma de pedirlo de forma explícita es `repartition(n)` o `repartition("col")`. En cambio, `coalesce(n)` reduce particiones sin un shuffle completo.

## Cómo confirmarlo

- **`explain()`:** cada `Exchange` del plan físico es un shuffle.
- **Spark UI** (en local, `http://localhost:4040`; en Databricks, dentro del cluster o del job): cada shuffle separa dos stages, con columnas *Shuffle Write* y *Shuffle Read* que muestran cuántos datos se movieron.

Spark a veces evita un shuffle esperado, por ejemplo eligiendo un broadcast join. `explain()` muestra lo que Spark decidió de verdad.
