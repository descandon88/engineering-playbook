---
title: "Compute types in Databricks"
domain: databricks
type: concept
level: basic
source: "dataexpert.io"
tags: [compute, serverless, clusters, sql-warehouse]
lang: en
---

**English** | [Español](compute-types.es.md)

# Compute types in Databricks

Source: dataexpert.io, lesson and quiz on compute (serverless, classic and SQL warehouse).

A notebook needs a compute resource to run, and Databricks offers three. The course analogy: serverless is a taxi, classic compute is a van you drive yourself, and the SQL Warehouse is a bus for SQL only.

|  | Serverless (taxi) | Classic compute (van) | SQL Warehouse (bus) |
| --- | --- | --- | --- |
| Managed by | Databricks | You: you create, configure and maintain it | Databricks (serverless) or you (pro/classic) |
| Configuration | None | Node size, workers, runtime, libraries | Warehouse size |
| Languages and workloads | Python and SQL in notebooks and jobs | Python, Scala, SQL, R: ETL, ML, everything | SQL queries and BI only |
| Idle cost | No charge when unused | Charges while running, until auto-termination | Shuts down on its own after inactivity |
| Startup | Seconds | Minutes | Seconds (serverless) |

## Classic compute variants

- **All-purpose cluster:** for interactive work in notebooks. Can be shared among users.
- **Job cluster:** created for a scheduled job and shut down when it finishes. Cheaper for automated workloads.
- **Auto-termination:** shuts the cluster down after a period of inactivity (for example, 30 minutes) so you don't pay while it sits idle.

## How auto-termination works

With auto-termination set to 30 minutes, the cluster charges for up to 30 idle minutes and then shuts itself off. The clock starts when the last run finishes.

| What happens on termination | Detail |
| --- | --- |
| The machines shut down | Billing stops |
| The notebook is kept | It lives in the workspace, not on the cluster |
| The cluster configuration is kept | It can be started again |
| In-memory state is lost | Variables, cached DataFrames and the session: cells must be re-run |

Without auto-termination, the cluster keeps running and billing until someone stops it manually.

## Serverless availability

Serverless may not be available in every workspace: it depends on the cloud region, the pricing plan and whether an admin has enabled it. Where it isn't, only classic compute appears.

## Who usually uses each one

- **Data engineers:** classic (job clusters for pipelines) or serverless.
- **Analysts:** SQL Warehouse for queries and dashboards.
- **ML engineers:** classic compute, for control over libraries and hardware (for example, GPUs).

If a notebook doesn't run, first check which compute it is attached to: that defines what can run and what it costs.

Exam tips: absolute statements ("always", "never", "only") are usually false, and "may not" is usually true. Also, false options about one compute type usually describe another. "No configuration" is serverless and "SQL only" is the SQL Warehouse.
