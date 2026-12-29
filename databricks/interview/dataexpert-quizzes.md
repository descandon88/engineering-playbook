---
title: "Practice"
domain: databricks
type: interview
level: basic
source: "dataexpert.io"
tags: [practice, quiz, lakehouse, compute, delta-lake]
lang: en
---

**English** | [Español](dataexpert-quizzes.es.md)

# Practice

Source: dataexpert.io, quizzes from the Mastering Databricks course. Questions summarized. Try to answer before opening each answer.

## Lakehouse

**1. Why does the lakehouse design help ensure there is only one trusted orders total?** (select all that apply)

- A. There is no longer a nightly copy from lake to warehouse
- B. All jobs read from a single Delta table instead of separate copies
- C. Unity Catalog tracks lineage and access centrally
- D. It blocks late-arriving orders from being stored

<details><summary>Answer</summary>

A and B for sure: they remove the second copy of the data. C is uncertain: it makes the total verifiable but doesn't prevent copies; the official answer still needs to be confirmed. D is false: dropping late data would produce a wrong total.

</details>

**2. Which four types of work run on the same Spark engine in the lakehouse?** (select all that apply)

- A. BI dashboards
- B. Streaming (live counts as orders arrive)
- C. Transactional OLTP for the shop's front end
- D. ETL
- E. Machine learning models

<details><summary>Answer</summary>

A, B, D and E. C is false: OLTP needs millisecond responses for small operations; Spark is an analytical (OLAP) engine.

</details>

**3. When might a traditional warehouse alone be enough, without a lakehouse?** (single choice)

- A. When streaming and batch workloads must share the same tables
- B. When data only feeds a single stable 9 a.m. dashboard and rarely changes shape
- C. When many teams need raw data for data science and ML
- D. When there are multiple order sources like website, app and store

<details><summary>Answer</summary>

B. A warehouse is enough for a simple BI case with a fixed schema. The other options describe lakehouse needs.

</details>

## Compute in Databricks

**4. Which statements about classic compute (the "van") are true?** (select all that apply)

- A. It has an all-purpose kind for interactive cells and a job kind for automated runs
- B. You create, set up and look after it yourself
- C. It never needs any configuration from you
- D. It only runs SQL queries and analytics
- E. It keeps billing while parked idle until it auto-terminates

<details><summary>Answer</summary>

A, B and E. C describes serverless and D the SQL Warehouse: the false options describe another compute type.

</details>

**5. How does serverless (the "taxi") differ from classic (the "van")?** (select all that apply)

- A. Classic compute is only for SQL queries
- B. Serverless may not be available in every workspace
- C. Serverless is provided and managed by Databricks
- D. Serverless always requires manual cluster setup
- E. Classic requires you to manage setup and lifecycle yourself

<details><summary>Answer</summary>

B, C and E. B depends on region, plan and admin enablement. Tip: "may not" is usually true; "always" and "only" are usually false.

</details>

**6. You set auto-terminate to 30 minutes on a classic cluster and go to lunch right after a run. What happens?** (single choice)

- A. The cluster bills for up to 30 idle minutes, then shuts itself off
- B. It keeps running and billing until you stop it manually
- C. The notebook and all its code are deleted after 30 minutes
- D. It stops billing as soon as you stop typing

<details><summary>Answer</summary>

A. The notebook lives in the workspace and is untouched; what is lost is the in-memory state.

</details>

**7. Which statements about mixing Python and SQL in notebooks are true?** (select all that apply)

- A. Starting a cell with `%sql` runs it in SQL even if the notebook's main language is Python
- B. The `_sqldf` bridge exists only on serverless and classic compute, not on SQL warehouses
- C. Plain Python variables are directly visible inside SQL cells
- D. On a SQL warehouse you can still get `_sqldf` in Python
- E. The result of a `%sql` cell is available in Python as a DataFrame named `_sqldf`

<details><summary>Answer</summary>

A, B and E. C is false: values are passed with temporary views or parameters like `:b`. D is false: a SQL warehouse has no Python session.

</details>

## Delta Lake

**8. You overwrite a Delta table with bad data. Which statements about versions and recovery are true?** (select all that apply)

- A. The previous version is permanently deleted immediately
- B. You can read the original data by querying an earlier version
- C. `DESCRIBE HISTORY` shows both the original and the overwrite operations
- D. The overwrite creates a new version in the Delta log

<details><summary>Answer</summary>

B, C and D. Old files stay on disk until `VACUUM` removes them. To go back: `VERSION AS OF 0` or `RESTORE TABLE`.

</details>

**9. Which statements about creating and accessing the same Delta table via SQL and Python are accurate?** (select all that apply)

- A. SQL and Python write the same Parquet files and Delta log for a given table
- B. The table created from SQL and the one from Python are different if they use the same name
- C. `orders` can be created from SQL or Python and the result is the same kind of Delta table
- D. SQL and Python are two different doors into the same table

<details><summary>Answer</summary>

A, C and D. D is the lesson's analogy ("two doors, same table"): the way in changes, not the table.

</details>

**10. Which statements about history and VACUUM in Delta Lake are correct?** (select all that apply)

- A. You can query an older version as long as its files still exist
- B. Every write creates a new version that appears in `DESCRIBE HISTORY`
- C. History is the same thing as a long-term backup
- D. `VACUUM` deletes data files the table no longer references once they are older than the 7-day default retention

<details><summary>Answer</summary>

A, B and D. History lasts as long as the files do, and `VACUUM` decides how long that is: it isn't a backup.

</details>
