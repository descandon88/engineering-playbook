**English** | [Español](glossary.es.md)

# Glossary

| Term | Definition |
| --- | --- |
| Action | Operation that executes the plan and returns or writes a result (`collect`, `count`, `show`, `write`) |
| AQE | Adaptive Query Execution: readjusts partitions and joins at runtime |
| Broadcast join | Join that copies the small table to every executor so the large one isn't shuffled |
| Catalyst | Spark SQL optimizer that turns the logical plan into an efficient physical plan |
| Column pruning | Optimization that removes unused columns |
| Data skew | Imbalance where one key holds far more data than the rest |
| Driver | Process that plans the work, coordinates executors and receives results |
| Exchange | Physical-plan operator that represents a shuffle |
| Executor | Process that runs tasks on partitions |
| Lazy evaluation | Spark defers execution until an action needs it |
| Partition | Slice of the data processed by one task |
| Pipelining | Chained execution of several narrow transformations within one stage |
| Shuffle | Redistribution of data across partitions over the network |
| SparkSession | Entry point to Spark; the `spark` object |
| Stage | Set of tasks that run without a shuffle; each shuffle starts a new one |
| Narrow transformation | Each output partition depends on a single input partition; no shuffle |
| Wide transformation | Each output partition receives data from several input partitions; shuffles |
