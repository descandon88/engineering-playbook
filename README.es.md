[English](README.md) | **Español**

# engineering-playbook

Base de conocimiento personal de ingeniería: teoría, buenas prácticas, patrones y código reutilizable para estudiar, preparar entrevistas técnicas y resolver problemas en proyectos reales (trabajo, personales y de estudio).

Está pensada para leerse directamente y también como fuente de un agente de IA (ver [`AGENT.md`](AGENT.es.md)).

## Dominios

| Dominio | Estado | Contenido |
| --- | --- | --- |
| [`spark/`](spark/) | En curso | Shuffle, transformaciones, lazy evaluation, planes físicos, joins, UDFs, agregaciones |
| [`databricks/`](databricks/) | En curso | Lakehouse, compute, notebooks, Delta Lake, time travel, prácticas |
| [`python/`](python/) | Pendiente | Buenas prácticas, OOP, testing, patrones de diseño |
| [`sql/`](sql/) | Pendiente | Window functions, CTEs, optimización, modelado |
| [`devops/`](devops/) | Pendiente | Git, CI/CD, Docker, testing de pipelines |
| [`llms/`](llms/) | Pendiente | RAG, prompting, agentes, evaluación |
| [`projects/`](projects/) | Pendiente | Decisiones y aprendizajes de proyectos reales |

Además: [`glossary.md`](glossary.es.md) y [`sources.md`](sources.es.md).

## Estructura de cada dominio

```
<dominio>/
├── concepts/         # teoría: qué es y cómo funciona
├── best-practices/   # cómo hacerlo bien y qué evitar
├── patterns/         # soluciones reutilizables a problemas típicos
├── snippets/         # código listo para copiar
└── interview/        # preguntas y ejercicios de práctica
```

Solo existen las carpetas que ya tienen contenido.

## Convenciones

- **Dos idiomas:** cada nota existe en inglés (`nota.md`, el idioma por defecto) y en español (`nota.es.md`), una al lado de la otra. Cada archivo empieza con un selector de idioma y tiene el campo `lang` en su frontmatter. Al agregar o cambiar una nota, actualizá las dos versiones.
- Un archivo por tema, chico y enfocado. Nombres de archivo en inglés y kebab-case.
- Cada nota empieza con metadatos (frontmatter). Usá la plantilla [`templates/note.md`](templates/note.es.md).
- El campo `source` indica de dónde sale el contenido, para saber qué tan confiable es:
  - `dataexpert.io` (y el capítulo): curso Mastering Databricks.
  - `claude`: explicaciones generadas a partir de ejercicios; conviene contrastarlas con la documentación oficial.
  - `docs`: documentación oficial (Spark, Databricks, Python, etc.).
- Los diagramas se escriben en **Mermaid**: son texto, así que un agente los puede leer, y GitHub los dibuja. Hacé diagramas propios en lugar de usar capturas del material de los cursos.
