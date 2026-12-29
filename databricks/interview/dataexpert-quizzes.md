---
title: "Practice"
domain: databricks
type: interview
level: basic
source: "dataexpert.io"
tags: [practice, quiz, lakehouse, compute, delta-lake, time-travel]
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

## Time travel and open table formats (chapter 4)

**11. In the 3 p.m. DELETE scenario, why does the orders table look empty even though the Parquet files still exist?** (single choice)

- A. The storage system hides the files when a DELETE runs, making them invisible to all queries
- B. The Delta log marks all four data files as removed in the latest version, so they are excluded from the table snapshot
- C. The DELETE physically overwrites each Parquet file with an empty file
- D. A query always ignores files older than the most recent hour

<details><summary>Answer</summary>

B. The DELETE writes "remove" entries to the log; the files stay on disk. The storage knows nothing about tables, and Parquet files are never edited.

</details>

**12. What does a "version" of a Delta table represent?** (single choice)

- A. The sum of all table sizes across all historical states
- B. Only the new files added in the most recent write
- C. A snapshot: the list of data files that counted as the table at one commit
- D. A full physical copy of all Parquet files in a separate folder

<details><summary>Answer</summary>

C. A version results from replaying the log up to a commit. All versions share the same Parquet files; nothing is copied, which is why time travel is cheap.

</details>

**13. Which statements about using time travel on a Delta table are true?** (select all that apply)

- A. `SELECT * FROM orders VERSION AS OF 1` replays the log only up to version 1
- B. `SELECT * FROM orders VERSION AS OF 1` changes the current table state back to version 1
- C. `RESTORE TABLE orders TO VERSION AS OF 1` writes a new commit that adds back the appropriate files
- D. Both the version 1 and version 2 states remain available in history after a RESTORE

<details><summary>Answer</summary>

A, C and D. B is false: reading an old version changes nothing. D is true because RESTORE adds a version (3); the DELETE (2) stays in the history.

</details>

**14. Why does the lesson describe time travel as "not a backup"?** (single choice)

- A. Because time travel automatically compresses old data into a single backup file
- B. Because historical versions depend on old data files that maintenance like VACUUM can physically delete
- C. Because it requires a separate backup cluster to work
- D. Because it only supports reading the latest version of the table

<details><summary>Answer</summary>

B. Once VACUUM deletes the files, `VERSION AS OF` and `RESTORE` fail. D is the opposite of time travel's purpose.

</details>

**15. What is the role of VACUUM in Delta, and how does its default behavior affect time travel?** (single choice)

- A. VACUUM rewrites Parquet files to shrink them and therefore extends the time travel window
- B. VACUUM deletes removed files but by default spares those removed in the last 7 days, limiting how long you can time travel
- C. VACUUM archives all historical files indefinitely, so time travel always works
- D. VACUUM only updates the Delta log and never touches data files

<details><summary>Answer</summary>

B. A confuses VACUUM with OPTIMIZE (which compacts files). Summary: DELETE touches the log, OPTIMIZE rewrites files, VACUUM deletes files.

</details>

**16. How do Iceberg and Hudi compare to Delta in table structure and cleanup behavior, according to the lesson?** (select all that apply)

- A. On Iceberg, nothing is cleaned until someone explicitly expires old snapshots
- B. All three typically use Parquet data files with an additional metadata layer beside them
- C. Delta uses a flat log of commits, Iceberg uses metadata files and manifests, and Hudi uses a timeline of instants
- D. On Hudi, the cleaner keeps the last 10 commits by default, which can remove old files sooner than Iceberg

<details><summary>Answer</summary>

All four. Cleanup is time-based in Delta, manual in Iceberg and commit-count-based in Hudi.

</details>

**17. Which statements about what a "table" really is in these open table formats are true?** (select all that apply)

- A. You choose the time travel window knowing that keeping old files has a storage cost
- B. A table is just the current set of Parquet files in a folder; history is not part of the model
- C. A table is the history you keep, represented in plain files plus a metadata or log layer
- D. Every old version corresponds to specific data files that must remain on disk for time travel to work

<details><summary>Answer</summary>

A, C and D. B is the idea the chapter refutes from the start.

</details>

## Spark SQL and how queries run (chapter 5)

Questions from the lesson's "Check yourself" sections.

**18. You rewrite a slow SQL query as equivalent DataFrame code. Will it run faster?** (single choice)

- A. Yes, DataFrame code always compiles to a leaner plan
- B. No, both compile to the same logical plan, so runtime is unchanged
- C. Yes, because DataFrame code skips the catalog lookup
- D. Only if you also add `.cache()` to the DataFrame

<details><summary>Answer</summary>

B. Spark runs the optimizer's plan, not your text. Both APIs go through the SparkSession and the catalog and produce the same logical plan.

</details>

**19. You replace a plain `WHERE country = 'DE'` filter with a Python UDF that does the same check. What happens to performance?** (single choice)

- A. No change: Catalyst treats UDFs and plain filters the same way
- B. It gets faster because UDFs run closer to the data
- C. It gets worse: the filter can no longer be pushed below the join or into the file reader
- D. It gets faster because Python filters run before the catalog lookup

<details><summary>Answer</summary>

C. Catalyst can't read arbitrary Python, so predicate pushdown and file-reader pushdown don't fire and every row is read in full.

</details>

**20. The physical plan shows a sort-merge join with an exchange on both sides, even though one table is only 6 MB. What is the most likely explanation?** (single choice)

- A. Sort-merge joins are always chosen over broadcast joins by default
- B. Spark's size estimate for that table was wrong at planning time, so it skipped the broadcast
- C. The table has too few columns to broadcast
- D. AQE disabled broadcasting for tables under 10 MB

<details><summary>Answer</summary>

B. The physical plan is chosen from estimated sizes (statistics). A wrong estimate loses the broadcast; AQE may still fix it at runtime with real sizes.

</details>
