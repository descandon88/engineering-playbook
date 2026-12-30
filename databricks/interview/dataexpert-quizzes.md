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

## Spark SQL and how queries run (chapter 6)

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

Quiz questions:

**21. Why did rewriting the slow SQL query as DataFrame code not make it any faster?** (single choice)

- A. Because DataFrame code disables all Catalyst optimizations
- B. Because Spark can only optimize queries written in SQL
- C. Because both SQL and DataFrame code are turned into the same logical plan
- D. Because Spark executes SQL text directly but DataFrame code indirectly

<details><summary>Answer</summary>

C. Neither is run directly: both become the same logical plan, and Catalyst optimizes it regardless of the API. What blocks Catalyst is opaque code such as a UDF, not DataFrames.

</details>

**22. What is the main role of the logical plan in Spark's query processing?** (single choice)

- A. To control which worker node runs which task
- B. To choose the exact join strategy and number of shuffles
- C. To describe what result you want without specifying how to compute it
- D. To parse SQL text into tokens and syntax nodes

<details><summary>Answer</summary>

C. The logical plan is the "what". B is the physical plan's job (the "how"), D happens before it (parsing) and A happens at execution.

</details>

**23. Which are responsibilities of the SparkSession and catalog when a query is submitted?** (select all that apply)

- A. Parsing SQL text into a tree of steps
- B. Checking whether referenced tables and columns exist
- C. Combining SQL, the DataFrame API and catalog access in one entry point
- D. Choosing between broadcast join and sort-merge join

<details><summary>Answer</summary>

A, B and C. D is decided later, by the physical plan, based on estimated sizes.

</details>

**24. How does pushing a simple column filter (not a Python UDF) down to the file reader affect performance?** (single choice)

- A. It disables column pruning optimizations
- B. It forces Spark to read all rows before filtering
- C. It allows the file reader to drop rows early, reducing data read
- D. It changes an inner join into an outer join

<details><summary>Answer</summary>

C. B describes the Python UDF case. Pushdown reduces rows and pruning reduces columns; they complement each other.

</details>

**25. Why can a filter expressed as a Python UDF prevent certain Catalyst optimizations on the customers table?** (single choice)

- A. Because Python UDFs convert inner joins into cross joins
- B. Because Python UDFs always force a broadcast join
- C. Because Python UDFs automatically prune unused columns
- D. Because Catalyst cannot express a Python UDF as a filter the file reader understands

<details><summary>Answer</summary>

D. A UDF is a black box: it can't be pushed below the join or into the reader, so every row is read in full.

</details>

**26. Which statements about broadcast joins and sort-merge joins are true according to the lesson?** (select all that apply)

- A. Broadcast joins are preferred when the smaller table is under a size threshold (about 10 MB by default)
- B. Sort-merge joins never require shuffles if tables are unsorted
- C. Sort-merge joins typically involve two shuffles, one for each side of the join
- D. Broadcast joins copy a small table to every executor so the big table does not move

<details><summary>Answer</summary>

A, C and D. B is backwards: unsorted tables are exactly why both sides are shuffled and sorted.

</details>

**27. What can you learn by calling `explain("extended")` on a DataFrame or SQL query?** (select all that apply)

- A. Whether the physical plan chose a broadcast join or a sort-merge join
- B. The logical plan that Catalyst optimized from your code
- C. The exact final physical plan shape after adaptive execution has finished, even before running the query
- D. Where exchanges (shuffles) occur in the physical plan

<details><summary>Answer</summary>

A, B and D. C is impossible: AQE adjusts the plan during execution, so before running you only see the initial plan (`isFinalPlan=false`).

</details>

## PySpark DataFrames: lazy transformations and actions (chapter 7)

Questions from the lesson's "Check yourself" sections.

**28. You write `df.filter(...).select(...).groupBy(...).count()` and the four lines return instantly with no output. What has Spark actually done so far?** (single choice)

- A. Executed filter and select, but queued groupBy and count
- B. Executed all four operations already, just without printing results
- C. Recorded a plan; no rows have been read or processed yet
- D. Started a background job that will finish before `show()` is called

<details><summary>Answer</summary>

C. Transformations only add lines to the plan. Nothing runs until an action fires it.

</details>

**29. Which of these operations will NOT require data to move between partitions?** (single choice)

- A. `groupBy("customer_id").count()`
- B. A join on `customer_id`
- C. `select("customer_id", "amount")`
- D. A join combined with a groupBy

<details><summary>Answer</summary>

C. `select` is narrow: each partition works on its own rows. Joins and groupBy are wide and shuffle.

</details>

**30. In the Spark UI, one task in the post-shuffle stage runs 10x longer than the other 199 and shows a much larger shuffle read. What does this most likely indicate?** (single choice)

- A. A hardware failure on that executor
- B. Data skew: one key holds a disproportionate share of the rows
- C. The task list is incomplete and Spark merged tasks incorrectly
- D. Normal variance: task times aren't informative on their own

<details><summary>Answer</summary>

B. A much larger shuffle read on one task means one key concentrates the data, so one "cook" does most of the work.

</details>

Quiz questions (questions 4 and 5 of the quiz are not recorded yet):

**31. In the lesson's analogy, why does the DataFrame code seem fast until you call `show()`?** (single choice)

- A. Because the cluster is idle until `show()` wakes it up
- B. Because transformations are lazy and only plan the work without touching data
- C. Because `show()` compiles the PySpark code into Python first
- D. Because Spark caches all data automatically before `show()`

<details><summary>Answer</summary>

B. Transformations only add lines to the ticket; the action fires it. D is backwards: before the action no row has been read, and caching is never automatic.

</details>

**32. Which lines in the example are transformations (not actions)?** (select all that apply)

- A. Show the results
- B. Filter to one country
- C. Group by customer and count
- D. Select two columns

<details><summary>Answer</summary>

B, C and D. `show` is the action. Note: `groupBy(...).count()` is a transformation (returns a DataFrame), but `df.count()` alone is an action (returns a number).

</details>

**33. What best describes a narrow transformation in the lesson's explanation?** (single choice)

- A. A transformation that always completes faster than wide transformations
- B. A transformation where each partition can be processed independently without moving rows
- C. A transformation that reads only a subset of partitions from disk
- D. A transformation that reduces the number of partitions

<details><summary>Answer</summary>

B. Narrow means no data exchange between partitions; `filter` and `select` still read every row. C describes partition pruning and D describes `coalesce`.

</details>

**34. In the Spark UI, how does a shuffle show up and how are stages related to it?** (select all that apply)

- A. The groupBy in the example is exactly where the job splits into stages
- B. Stages are only created by actions, not by shuffles
- C. Each stage ends at a shuffle, and a new stage starts after it
- D. A shuffle appears as an "exchange" in the plan and splits the job into stages

<details><summary>Answer</summary>

A, C and D. An action creates a job; shuffles split the job into stages; each stage is split into tasks, one per partition.

</details>

**35. What symptom in the Spark UI indicates skew during a wide step like a join?** (single choice)

- A. All tasks are equally long with similar shuffle read sizes
- B. One task is much longer than the others and has a much larger shuffle read
- C. The stage has no shuffle read at all
- D. The number of tasks is always exactly 200

<details><summary>Answer</summary>

B. One key concentrates the rows, so one task does most of the work and the stage waits for it.

</details>

## Unity Catalog: governing data and AI (chapter 8)

Questions from the lesson's "Check yourself" sections.

**36. `GRANT SELECT ON TABLE sales.orders.invoices TO analysts` exists, but queries still fail. You then run `REVOKE USE CATALOG ON CATALOG sales FROM analysts`. What happens to the SELECT grant on invoices?** (single choice)

- A. It starts working immediately, since USE CATALOG is unrelated to SELECT
- B. It becomes irrelevant: analysts can no longer reach any table in sales, including invoices, regardless of the SELECT grant
- C. It only affects new tables created after the revoke
- D. It upgrades automatically to a schema-level grant

<details><summary>Answer</summary>

B. Every request must pass every door; one shut door on the path blocks everything below it.

</details>

**37. Schema `orders` has 3 tables and analysts have a schema-level SELECT grant. A teammate adds a 4th table with customer emails. With no further action, what happens to analysts' access to it?** (single choice)

- A. Nothing: they need an explicit new SELECT grant on the new table
- B. They can read it immediately, because the schema-level grant reaches every table in it, including new ones
- C. Access is blocked until the catalog owner re-approves the schema
- D. It depends on whether USE CATALOG was also revoked

<details><summary>Answer</summary>

B. That is the trade-off of schema-level grants: fewer grants, but new tables are shared by default.

</details>

**38. Why does Databricks recommend granting EXECUTE one model at a time instead of at the schema level?** (single choice)

- A. EXECUTE grants are not supported at the schema level at all
- B. A schema-level EXECUTE grant would automatically hand over access to every future model added to that schema
- C. Model inference requires a different catalog hierarchy than tables
- D. Per-model grants run faster at query time

<details><summary>Answer</summary>

B. Same logic as narrow table grants: a key hung at the schema reaches models that don't exist yet.

</details>

Quiz questions:

**39. In the Monday 9 a.m. failure scenario, why did the analysts' queries fail even though they had SELECT on `sales.orders.invoices`?** (single choice)

- A. Unity Catalog does not allow groups like analysts to query tables
- B. They also needed USE CATALOG on the sales catalog and USE SCHEMA on the orders schema
- C. The SELECT grant on the table automatically expires on Monday at 9
- D. SELECT must be granted at the catalog level, not the table level

<details><summary>Answer</summary>

B. The room's key was real, but the lobby and floor doors were shut. Granting to groups is the recommended practice.

</details>

**40. Which grants are required so the analysts group can query `sales.orders.invoices`?** (select all that apply)

- A. USE SCHEMA on all schemas in all catalogs
- B. SELECT on table invoices
- C. EXECUTE on table invoices
- D. USE CATALOG on catalog sales
- E. USE SCHEMA on schema orders

<details><summary>Answer</summary>

B, D and E. A breaks least privilege; C is the privilege for functions and models, not tables.

</details>

**41. What happens if you revoke USE CATALOG on the catalog sales from the analysts group?** (single choice)

- A. Only the invoices table becomes inaccessible; other tables are unaffected
- B. All tables in sales become inaccessible to analysts, regardless of table-level SELECT grants
- C. Analysts lose SELECT on invoices but can still query other tables in sales
- D. Nothing changes, because USE CATALOG doesn't affect access once SELECT is granted

<details><summary>Answer</summary>

B. One shut door blocks everything below it. Useful in practice to cut a group's access quickly.

</details>

**42. What is a key difference between granting SELECT on each table vs. on the schema?** (single choice)

- A. Schema-level SELECT grants only apply to one table at a time
- B. Table-level SELECT grants also give USE CATALOG and USE SCHEMA on the parents
- C. Table-level SELECT grants automatically propagate to the schema level
- D. A schema-level SELECT grant automatically applies to all current and future tables in that schema

<details><summary>Answer</summary>

D. Grants are inherited downwards, never upwards, and they reach objects that don't exist yet.

</details>

**43. Which statements describe the trade-offs between broad and narrow grants?** (select all that apply)

- A. Narrow grants require more repeated grants but reduce the risk of unintentionally sharing new tables
- B. Neither is inherently right or wrong; the choice depends on whether new tables should be shared by default
- C. Broad grants are cheaper to manage but may expose new tables you did not intend to share
- D. Broad grants automatically trigger a review process before applying to new tables
- E. Narrow grants automatically upgrade to broad grants when new tables are added

<details><summary>Answer</summary>

A, B and C: the two sides of the trade-off plus the conclusion. No review happens automatically, and grants never change level on their own.

</details>

**44. According to the transcript, which types of objects are governed by Unity Catalog with the same doors-and-keys model as tables?** (select all that apply)

- A. Schemas
- B. Registered models
- C. Catalogs
- D. Dashboards
- E. Functions

<details><summary>Answer</summary>

To be confirmed. "Registered models + functions" was marked incorrect, so the expected answer is most likely A, B, C and E (everything except dashboards): catalogs and schemas are the doors of the same model, and functions and models are rooms like tables. Dashboards live in the workspace, not in Unity Catalog.

</details>

**45. According to the lesson, how should you grant EXECUTE on models and functions, and why?** (single choice)

- A. Grant EXECUTE on each function or model individually to avoid unintentionally exposing future ones
- B. Grant EXECUTE at the catalog level so the same permission works across all schemas
- C. Do not use EXECUTE; SELECT is sufficient for models and functions
- D. Grant EXECUTE at the schema level so all current and future models are always usable

<details><summary>Answer</summary>

A. D presents the risk as if it were an advantage; SELECT is for tables.

</details>

## Volumes and unstructured data governance (chapter 9)

Questions from the lesson's "Check yourself" sections.

**46. A claims volume has 40,000 PDFs, 1,000 of them medical records. Analysts need the other 39,000. What should you do?** (single choice)

- A. Grant READ VOLUME on the whole volume, since 39,000 of 40,000 files are fine to share
- B. Grant USE SCHEMA to analysts so they can browse everything they need
- C. Move the 1,000 medical PDFs into a separate volume and grant READ VOLUME only on the volume that excludes them
- D. Add a row-level filter to the volume grant so analysts only see non-medical files

<details><summary>Answer</summary>

C. A volume grant covers every file inside it; there is no finer lock. The fix is structural: separate volumes. D doesn't exist for volumes.

</details>

**47. A teammate proposes storing the raw PDF bytes in a binary column of the claims_fields table so everything lives in one place. What's the problem?** (single choice)

- A. Binary columns can't be queried with SELECT at all
- B. The documents now exist twice, the sensitive ones sit behind a second, easy-to-forget lock, and file-opening tools can't read a row by path
- C. Delta tables don't support binary data types
- D. It would break lineage between the table and the volume

<details><summary>Answer</summary>

B. Rows you query go in a table; files you open go in a volume.

</details>

**48. A security review asks which of the 1,000 medical PDFs a vendor's tool opened last night after receiving a temporary credential. What can `system.access.audit` tell you?** (single choice)

- A. The exact filenames the vendor's tool opened inside the volume
- B. Only that a temporary credential to the medical volume was issued to the vendor, not which files were read
- C. Nothing, since external tool access isn't logged
- D. The row-level query history for every claim accessed

<details><summary>Answer</summary>

B. The audit log is volume-level: it proves who was handed a key, not which files were opened.

</details>

Quiz questions (only questions 1 and 2 recorded so far):

**49. What is the main purpose of a Unity Catalog volume for unstructured files like PDFs?** (single choice)

- A. It physically moves all files into Unity Catalog-managed storage
- B. It acts as a governed doorway to files, controlling access and visibility through Unity Catalog
- C. It converts unstructured files into table rows for SQL querying
- D. It automatically classifies every file by sensitivity level without tags

<details><summary>Answer</summary>

B. Bytes never move into Unity Catalog; extracting rows is a pipeline's job; classification comes from tags you set.

</details>

**50. Which statements correctly describe managed and external volumes?** (select all that apply)

- A. For an external volume, anyone with direct cloud permissions on the bucket can bypass the volume's Unity Catalog grants unless you close that "back window"
- B. An external volume points at an existing bucket that still needs its own cloud-level access controls
- C. In a managed volume, the underlying cloud bucket is fully hidden and cannot be accessed by any other path
- D. A managed volume routes every read through Unity Catalog while leaving bytes in your cloud storage

<details><summary>Answer</summary>

A, B and D. C is an absolute claim the lesson doesn't make: the bytes stay in your cloud storage.

</details>

## Medallion architecture: bronze, silver, gold (chapter 10)

Questions from the lesson's "Check yourself" sections.

**51. A new order event has a malformed timestamp. What should the bronze ingestion step do with it?** (single choice)

- A. Drop it immediately so it doesn't corrupt downstream tables
- B. Insert it into bronze unmodified, exactly as it arrived
- C. Fix the timestamp before storing it, then write it to bronze
- D. Hold it in memory until silver can validate it

<details><summary>Answer</summary>

B. Bronze keeps everything as it arrived; refusing a row here loses it for good. Fixing it is silver's job.

</details>

**52. A silver deduplication rule wrongly dropped 1,200 valid rows for a week. What's the fix?** (single choice)

- A. Manually re-enter the missing rows into silver from the finance report
- B. Replay the affected week from bronze through the corrected silver rule
- C. Add the missing rows directly to the gold table
- D. Rebuild bronze from the gold table's totals

<details><summary>Answer</summary>

B. Each layer is rebuilt from the one before it; bronze still holds every event of that week.

</details>

**53. You have a daily revenue-by-region gold table. Fraud detection now needs order data within seconds. What's the right move?** (single choice)

- A. Make the existing gold table refresh every few seconds instead of daily
- B. Build a separate gold table fed from silver as orders land
- C. Have fraud detection query silver directly and skip gold entirely
- D. Add a fraud flag column to the bronze table

<details><summary>Answer</summary>

B. A new need with its own clock earns its own gold table. Never modify bronze.

</details>

Quiz questions (only question 6 recorded so far):

**54. Why might a team add extra tables like a quarantine table or a fraud-check gold table beyond the basic three layers?** (select all that apply)

- A. Because Delta Live Tables expectations can automatically move quarantined rows into bronze
- B. Because the medallion pattern strictly requires more than three layers
- C. Because some use cases (like fraud checks) have timing or behavior needs not met by existing gold tables
- D. Because each added step has a distinct job that existing tables cannot fulfill

<details><summary>Answer</summary>

C and D. Expectations can warn, drop or fail, but not move rows; three layers is common, not a rule.

</details>
