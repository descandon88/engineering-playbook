---
title: "Volumes and unstructured data governance"
domain: databricks
type: concept
level: intermediate
source: "dataexpert.io (chapter 9)"
tags: [unity-catalog, volumes, governance, grants, tags, audit, unstructured-data]
lang: en
---

**English** | [Español](volumes-and-unstructured-data-governance.es.md)

# Volumes and unstructured data governance (chapter 9)

Source: dataexpert.io, chapter 9, lesson [Volumes and Unstructured Data Governance](https://learn.dataexpert.io/lesson/volumesandunstructureddatagovernance-5872d?view=read).

Files are governed the same way as tables: a Unity Catalog **volume** is the door, and a grant always opens the whole room, never a single file.

## What a volume is

A cloud bucket full of PDFs can't tell you who may read them or who already did. A Unity Catalog volume turns those raw files into a governed object, just as a table does with raw rows.

A volume lives under a catalog and a schema, like a table, and its files get a predictable path:

```
/Volumes/<catalog>/<schema>/<volume_name>/...
/Volumes/main/claims/documents        # e.g. 40,000 claim PDFs
```

```mermaid
flowchart TB
    CAT["Catalog: main"] --> SCH["Schema: claims"]
    SCH --> T["Table: claims_fields<br/>rows you query"]
    SCH --> V1["Volume: documents<br/>files you open"]
    SCH --> V2["Volume: medical_documents<br/>sensitive files, own grant, tag PII"]
```

The lesson describes a volume as a records room with three tools: the **grant** (who holds a key), the **audit log** (who was handed a key) and the **tag** (the label on the door).

## Managed vs. external volumes

In both cases the bytes stay in your cloud storage; they never move into Unity Catalog. The difference is who enforces access.

```mermaid
flowchart LR
    subgraph M["Managed volume"]
        U1[User] --> UC1["Unity Catalog<br/>owns the storage location"] --> S1[(Storage)]
    end
    subgraph E["External volume"]
        U2[User] --> UC2["Unity Catalog grant<br/>front door"] --> S2[(Your existing bucket)]
        X["Someone with cloud IAM access"] -.->|back window UC doesn't close| S2
    end
```

| | Managed | External |
| --- | --- | --- |
| Storage location | Owned by Unity Catalog | A bucket you already have |
| Access control | Every read goes through UC | UC controls the front door; the bucket's cloud IAM permissions still apply |
| What you must do | Grant in UC | Grant in UC **and** lock the bucket with cloud permissions |

## Grants: all or nothing per volume

The syntax is the same as for tables. The group also needs `USE CATALOG` and `USE SCHEMA` on the parents, or it can't even reach the door:

```sql
GRANT USE CATALOG ON CATALOG main TO `analysts`;
GRANT USE SCHEMA ON SCHEMA main.claims TO `analysts`;
GRANT READ VOLUME ON VOLUME main.claims.documents TO `analysts`;
```

**The catch:** the grant sits on the volume, not on each file. There is no finer lock inside a volume. If 1,000 of the 40,000 PDFs are medical records and they share the volume, `READ VOLUME` gives analysts the medical files too.

The fix is **structural**, not a permission trick:

- Move the sensitive files to **their own volume** with their own grant.
- Don't grant at the schema level as a shortcut: it opens every volume under it.
- Grant at the volume level, deliberately, one room at a time.

## Rows in a table, files in a volume

A typical pipeline reads PDFs from a volume and writes the extracted fields to a table. The PDFs never move.

```mermaid
flowchart LR
    V["documents<br/>Unity Catalog volume"] --> P["Extraction pipeline"] --> T["claims_fields<br/>Delta table"]
    T -.->|lineage points back to the volume path| V
```

| What | Where | Why |
| --- | --- | --- |
| Rows you query (`SELECT ... WHERE ...`) | Table | SQL, filters, aggregations |
| Files you open, parse or hand to a model | Volume | Tools open files by path, and a volume gives them a stable one |

**Shortcut to avoid:** storing the raw PDF bytes in a binary column of the table. The documents would exist twice, the sensitive ones behind a second lock that is easy to forget, and tools that open files by path can't open a blob inside a row.

## Tags and the audit log

Tag the sensitive volume so its classification travels with it:

```sql
ALTER VOLUME main.claims.medical_documents
SET TAGS ('sensitivity' = 'PII');
```

A catalog-wide search for `sensitivity = PII` then finds every volume split off this way: governance by search, not by memory.

Unity Catalog also records volume actions in the system table `system.access.audit`: creating, listing and altering a volume, and issuing a **temporary credential** to an external tool (notebooks, model-serving endpoints, third-party apps). The lesson shows a simplified query; the real table stores the user in `user_identity` and the details in `request_params` (complement, not from the lesson):

```sql
SELECT event_time, user_identity.email, action_name, request_params
FROM system.access.audit
WHERE service_name = 'unityCatalog'
  AND request_params['full_name_arg'] LIKE '%medical_documents%';
```

**Limit of the log:** it records who was handed a key to the room, not which files they opened inside. Don't expect file-level read tracking from `system.access.audit`.

## Takeaway

Design the rooms before handing out keys: separate sensitive files into their own volume, grant per volume, tag what is sensitive, and know that the audit log proves access to the room, not to each file.

## Related

- [Unity Catalog: governing data and AI](unity-catalog-governing-data-and-ai.md) (chapter 8): the catalog → schema → object path and usage grants that volumes rely on.
