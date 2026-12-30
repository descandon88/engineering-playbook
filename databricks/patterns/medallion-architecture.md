---
title: "Medallion architecture: bronze, silver, gold"
domain: databricks
type: pattern
level: basic
source: "dataexpert.io (chapter 10)"
tags: [medallion, bronze, silver, gold, pipelines, data-quality, quarantine, replay]
lang: en
---

**English** | [Español](medallion-architecture.es.md)

# Medallion architecture: bronze, silver, gold (chapter 10)

Source: dataexpert.io, chapter 10, lesson [Medallion Architecture: Bronze, Silver, Gold](https://learn.dataexpert.io/lesson/medallionarchitecturebronzesilvergold-25527?view=read).

Keep every raw row untouched in bronze: it is the only thing that makes every later mistake recoverable.

## The mental model: a shoebox of receipts

You never write on the receipts. You type them into a ledger and total the ledger for the report. If the ledger is wrong, you type it again from the shoebox.

The medallion pattern sorts data into three layers by how refined it is. Each layer can be rebuilt from the previous one, except bronze, which has nothing before it. That asymmetry is why bronze must stay untouched.

| Layer | In the analogy | Question it answers | Can it be rebuilt? |
| --- | --- | --- | --- |
| Bronze | The shoebox | What arrived? | No: it is the source of truth |
| Silver | The ledger | Is it right? | Yes, from bronze |
| Gold | The report total | Useful for what? | Yes, from silver |

## The lesson's example

An online shop sends 40,000 order events a day:

```mermaid
flowchart LR
    SRC["Order events<br/>40,000 per day"] --> B["Bronze<br/>all 40,000, unmodified<br/>duplicates and bad rows included"]
    B --> CL["Silver cleaning<br/>schema check + deduplication"]
    CL -->|"1,200 duplicates dropped"| X["Discarded"]
    CL -->|"300 rows without customer ID"| Q["Quarantine table"]
    CL --> S["Silver<br/>38,500 clean rows"]
    S --> G1["Gold: revenue per region per day<br/>12 rows per day"]
    S --> G2["Gold: revenue per product<br/>another question, another gold table"]
```

## Bronze: what arrived?

- Stores raw, unvalidated data **exactly as it arrived**: duplicates, missing fields, odd formats, all of it.
- A row with a broken date goes in anyway: refusing it here loses it for good, because there is no earlier layer to recover it from.
- It keeps the full history, so you can reprocess and audit later.
- The cost: it stores everything, indefinitely, and it is the one layer you can't rebuild.

## Silver: is it right?

- Validates the schema and removes duplicates.
- A Delta Live Tables **expectation** can warn, drop or fail on a bad row, but it can't move it. Setting rows aside in a **quarantine table** is a step you write yourself: a design choice, not a built-in feature.
- "Correct" depends on rules someone wrote, and rules can be wrong.

**The failure from the lesson:** a deduplication rule was too strict and dropped real orders for a week. The fix isn't a recovery project: correct the rule and **replay that week from bronze**, which still has all ~280,000 events.

```mermaid
flowchart LR
    B["Bronze<br/>still holds the whole week"] -->|replay| R["Corrected silver rule"] --> S["Silver rebuilt"] --> G["Gold rebuilt"]
```

## Gold: useful for what?

- Shaped for **one question**. Finance wants revenue per region per day: 12 rows a day instead of scanning every event.
- A new question means a **new gold table** from the same silver; you don't touch bronze or silver.
- Three layers is a common pattern, not a requirement: several gold tables for different needs is normal.

## When to add a layer or table

The test isn't "do I have bronze, silver and gold". It is **whether each step does a job nothing else can**.

- **Fraud detection** needs orders within seconds; a daily gold table can't serve it. It gets its own gold table, fed from silver as orders land.
- The **quarantine table** earned its place the same way: no expectation could hold those 300 rows.

## Takeaway

Never write on the receipts. As long as bronze keeps the original data, every later layer can be typed again. See also [Lakehouse: a single source of truth](../concepts/lakehouse-single-source-of-truth.md).
