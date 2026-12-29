**English** | [Español](README.es.md)

# engineering-playbook

A personal engineering knowledge base: theory, best practices, patterns and reusable code for studying, preparing technical interviews and solving problems in real projects (work, personal and study).

It is meant to be read directly and also used as the source for an AI agent (see [`AGENT.md`](AGENT.md)).

## Domains

| Domain | Status | Contents |
| --- | --- | --- |
| [`spark/`](spark/) | In progress | Shuffle, transformations, lazy evaluation, physical plans, joins, UDFs, aggregations |
| [`databricks/`](databricks/) | In progress | Lakehouse, compute, notebooks, Delta Lake, time travel, practice |
| [`python/`](python/) | Planned | Best practices, OOP, testing, design patterns |
| [`sql/`](sql/) | Planned | Window functions, CTEs, optimization, modeling |
| [`devops/`](devops/) | Planned | Git, CI/CD, Docker, pipeline testing |
| [`llms/`](llms/) | Planned | RAG, prompting, agents, evaluation |
| [`projects/`](projects/) | Planned | Decisions and lessons from real projects |

Also: [`glossary.md`](glossary.md) and [`sources.md`](sources.md).

## Structure of each domain

```
<domain>/
├── concepts/         # theory: what it is and how it works
├── best-practices/   # how to do it well and what to avoid
├── patterns/         # reusable solutions to common problems
├── snippets/         # copy-ready code
└── interview/        # practice questions and exercises
```

Only folders that already have content exist.

## Conventions

- **Two languages:** every note exists in English (`note.md`, the default) and Spanish (`note.es.md`), side by side. Each file starts with a language switch and has a `lang` field in its frontmatter. When you add or change a note, update both versions.
- One file per topic, small and focused. File names in English and kebab-case.
- Every note starts with metadata (frontmatter). Use the template [`templates/note.md`](templates/note.md).
- The `source` field says where the content comes from, so you know how much to trust it:
  - `dataexpert.io` (and the chapter): the Mastering Databricks course.
  - `claude`: explanations generated from exercises; check them against the official documentation.
  - `docs`: official documentation (Spark, Databricks, Python, etc.).
- Diagrams are written in **Mermaid**: they are plain text, so an agent can read them, and GitHub renders them. Draw your own diagrams instead of using screenshots of course material.
