---
title: "Unity Catalog: governing data and AI"
domain: databricks
type: concept
level: intermediate
source: "dataexpert.io (chapter 8)"
tags: [unity-catalog, governance, grants, privileges, models, security]
lang: en
---

**English** | [Español](unity-catalog-governing-data-and-ai.es.md)

# Unity Catalog: governing data and AI (chapter 8)

Source: dataexpert.io, chapter 8, lesson [Unity Catalog: Governing Data and AI](https://learn.dataexpert.io/lesson/unitycataloggoverningdataandai-19283?view=read).

A grant is only as useful as every other lock on the path to it: the catalog, the schema and the object all have to be open.

## The failure

An analyst runs `SELECT * FROM sales.orders.invoices` and every query fails. The grant `GRANT SELECT ON TABLE sales.orders.invoices TO analysts` exists, so the permission is real. What's missing is the path to it.

## The three-part name is the path

Unity Catalog uses a three-level hierarchy, and each level has its own lock. The lesson compares it to a building:

| Name segment | Level | In the building |
| --- | --- | --- |
| `sales` | Catalog | The lobby |
| `orders` | Schema | A floor |
| `invoices` | Table | A room on that floor |

A request resolves the name left to right and checks each segment independently. Passing the table check does nothing if an earlier door was never opened.

```mermaid
flowchart LR
    R["Query on<br/>sales.orders.invoices"] --> C{"Catalog sales<br/>USE CATALOG?"}
    C -->|no| X1["Blocked"]
    C -->|yes| S{"Schema orders<br/>USE SCHEMA?"}
    S -->|no| X2["Blocked"]
    S -->|yes| T{"Table invoices<br/>SELECT?"}
    T -->|no| X3["Blocked"]
    T -->|yes| OK["Query runs"]
```

## Usage grants: doors, not rooms

`SELECT` on the table only opens the room. Two **usage grants** open the doors on the way:

```sql
GRANT SELECT ON TABLE sales.orders.invoices TO analysts;
GRANT USE SCHEMA ON SCHEMA sales.orders TO analysts;
GRANT USE CATALOG ON CATALOG sales TO analysts;
```

- `USE SCHEMA` and `USE CATALOG` give **no data** by themselves: they only open a path.
- It cuts both ways. `REVOKE USE CATALOG ON CATALOG sales FROM analysts` closes **every** table in `sales` at once, whatever the table-level grants say. One shut door anywhere blocks everything below it.

## Where to hang the key: table or schema

With three tables in `orders`, you can grant table by table or on the schema:

| | Table by table | On the schema |
| --- | --- | --- |
| Grants today | 5 (3 `SELECT` + 2 usage) | 3 (1 `SELECT ON SCHEMA` + 2 usage) |
| A fourth table is added | You must write a new grant | Readable the instant it exists |
| Risk | Repetitive, but nothing is shared by surprise | A new sensitive table (e.g. customer emails) is shared before anyone reviews it |

```mermaid
flowchart TB
    subgraph TBL["Table by table: SELECT on each table"]
        direction TB
        S1["Schema orders"] --> A1["invoices: shared"]
        S1 --> A2["table2: shared"]
        S1 --> A3["table3: shared"]
        S1 --> A4["customer_emails (new)<br/>no grant yet: not shared"]
    end
    subgraph SCH["On the schema: SELECT ON SCHEMA orders"]
        direction TB
        S2["Schema orders"] --> B1["invoices: shared"]
        S2 --> B2["table2: shared"]
        S2 --> B3["table3: shared"]
        S2 --> B4["customer_emails (new)<br/>shared automatically"]
    end
    classDef safe fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef risk fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    class A4 safe
    class B4 risk
```

*A schema-level grant also reaches tables created later, such as a new table with customer emails.*

```sql
-- on the schema: reaches every current and future table in it
GRANT SELECT ON SCHEMA sales.orders TO analysts;
```

Neither option is simply wrong. The rule from the lesson: **hang the key at the level where you want its reach to stop.** Whether new tables in that schema should be shared by default is a design decision.

## Beyond tables: models and functions

Functions are rooms too, and so are registered models: Databricks governs a registered model as a function. The same rule applies:

```sql
GRANT EXECUTE ON FUNCTION sales.orders.model TO analysts;
GRANT USE SCHEMA ON SCHEMA sales.orders TO analysts;
GRANT USE CATALOG ON CATALOG sales TO analysts;
```

With `EXECUTE` plus the two usage grants, analysts can load the model for inference. Databricks recommends granting `EXECUTE` **one model at a time**: a schema-level grant would silently hand over every future model added to that schema.

One governance layer, with one hierarchy and one grant style, covers both data and AI assets. The same idea applies to files: see [Volumes and unstructured data governance](volumes-and-unstructured-data-governance.md) (chapter 9).

## Diagnosis

When a query fails despite a grant that clearly exists, **walk the three-part name**: lobby (catalog), floor (schema), room (object). Check each lock in order, find the shut door and open it with the matching usage grant.

## Takeaway

A key hung at a level reaches everything below it, including tables and models that don't exist yet. That's why choosing the grant level is a design decision, not an afterthought.
