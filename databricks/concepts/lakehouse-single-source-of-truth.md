---
title: "Lakehouse: a single source of truth"
domain: databricks
type: concept
level: basic
source: "dataexpert.io"
tags: [lakehouse, warehouse, delta, unity-catalog]
lang: en
---

**English** | [Español](lakehouse-single-source-of-truth.es.md)

# Lakehouse: a single source of truth

Source: dataexpert.io, quiz from the lakehouse lesson.

The lakehouse guarantees a single trusted total because it removes copies: every process reads the same Delta table, instead of a data lake and a warehouse kept in sync by a nightly copy.

## The problem with the two-tier architecture

In the classic setup, data lands in the data lake and a nightly copy moves it to the warehouse for BI. That leaves two copies of the same table. If the copy fails, runs late or applies different logic, the BI report and the ML model can show different totals for the same day.

```mermaid
flowchart LR
    subgraph Two["Before: two copies, two possible totals"]
        direction TB
        L["Data lake<br/>copy 1 of orders"] -->|nightly copy| WH["Warehouse<br/>copy 2 of orders"]
    end
    subgraph LH["Lakehouse: one copy, one total"]
        direction TB
        BI[BI] --> T["Delta table orders<br/>single copy"]
        ML[ML] --> T
        REP[Reports] --> T
    end
```

*One copy of the data gives one total.*

## How the lakehouse solves it

- **No nightly copy:** there is no second version of the data to drift out of sync.
- **A single Delta table:** BI, ML and reports read the same table. Delta's ACID transactions let it serve everyone with consistent reads.

## What complements the design and what isn't part of it

- **Unity Catalog (complements):** centralizes permissions and lineage, so the total is verifiable and governed. On its own it doesn't prevent two copies with different numbers. In exam questions it may count as correct if the focus is "trusted", or as a distractor if the focus is "only one".
- **Blocking late data (not part of it):** Delta incorporates late data with `MERGE` or incremental writes. Dropping it would produce a wrong total.

Exam rule: "a single total" is answered with "a single copy of the data" (Delta Lake, no nightly copies). Central governance (Unity Catalog) makes it verifiable, but it isn't what removes the copies.

## Which workloads run on the same Spark engine

The lakehouse runs four kinds of analytical work on the same Spark engine and the same Delta tables:

| Workload | What it does |
| --- | --- |
| ETL | Reads, cleans, transforms and writes data; moves bronze → silver → gold |
| Streaming | Processes events as they arrive (Structured Streaming) |
| BI | Queries and dashboards on the tables |
| Machine learning | Trains and applies models on the same data |

**OLTP doesn't belong.** OLTP (*Online Transaction Processing*) serves an application's front end: thousands of small reads and writes per second with millisecond responses. Spark is an OLAP (analytical) engine: it processes large volumes, and launching a job takes seconds. The application uses a transactional database (PostgreSQL, MySQL) and its data enters the lakehouse through ETL or streaming.

## When a traditional warehouse is enough

A warehouse is enough only when the data is structured, the schema rarely changes and the only use is BI, for example a stable dashboard refreshed every morning. There a lakehouse adds complexity without much benefit.

| Need | Warehouse | Lakehouse |
| --- | --- | --- |
| A stable dashboard with a fixed schema | Enough | Also works, with more complexity |
| Streaming and batch on the same tables | Limited: batch loads | Yes, with Delta Lake |
| Raw or semi-structured data for data science and ML | Weak | Yes |
| Integrating many sources (web, app, store) | Requires external ETL and copies | Yes, with ETL or streaming on one copy |

Rule: warehouse = a simple, stable BI case. Lakehouse = many data types, many workloads and many teams on a single copy.

## Related

- [Medallion architecture: bronze, silver, gold](../patterns/medallion-architecture.md) (chapter 10): how ETL organizes the data in layers on top of the lakehouse.
