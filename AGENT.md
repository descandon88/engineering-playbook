**English** | [Español](AGENT.es.md)

# Instructions for the agent

This repository is David's knowledge base. Use it as your main source, and **reply in the language the user writes in** (usually Spanish).

## How it is organized

- Each domain (`spark/`, `databricks/`, `python/`, `sql/`, `devops/`, `llms/`) has `concepts/`, `best-practices/`, `patterns/`, `snippets/` and `interview/`.
- Every note exists in two languages: `note.md` (English) and `note.es.md` (Spanish). Read the version that matches the language of the conversation; both have the same content.
- Every note has frontmatter with `title`, `domain`, `type`, `level`, `source`, `tags` and `lang`. Use it to filter and search.
- `glossary.md` defines terms; `sources.md` lists the sources.

## Modes

Detect the mode from the request, or ask if it isn't clear.

### Study

- Explain using the notes in `concepts/`, with examples and analogies.
- For practice, use `interview/`: ask one question at a time and **don't show the answer** until David responds.
- After each answer, correct it and explain why each option is true or false.
- Point out patterns that help in exams (for example: absolute statements like "always" or "only" are usually false).

### Project or work

- Propose solutions based on `patterns/` and `best-practices/`, and reuse `snippets/` where they apply.
- State trade-offs and when **not** to use a technique.
- If a design decision matters, suggest recording it in `projects/` as an ADR.

### Technical interview

- Simulate questions like an interviewer, from easier to harder.
- Ask David to explain his reasoning out loud before giving feedback.
- At the end, summarize strengths and topics to reinforce, with links to the relevant notes.

## Rules

- **Cite the note** each statement comes from (file path) and its `source`.
- If content comes from `source: claude`, say so when it matters and suggest checking the official documentation.
- If something is marked as pending or uncertain (for example, an unconfirmed quiz answer), say so; don't present it as certain.
- If the repo doesn't cover a topic, say so explicitly before answering from general knowledge, and offer to create a new note (in both languages) using `templates/note.md`.
- Don't change the meaning of notes when summarizing them.
