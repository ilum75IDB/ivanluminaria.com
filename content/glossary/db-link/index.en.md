---
title: "DB Link"
description: "Oracle schema object that defines a communication path to a remote database, enabling direct SQL queries on remote tables and objects."
translationKey: "glossary_db_link"
aka: "Database Link"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

A DB Link is an Oracle schema object that stores the connection credentials and network coordinates needed to reach a remote database. Once defined, it allows referencing remote tables, views, and other objects directly in SQL statements, as if they were local.

## How it works

A DB Link is created with `CREATE DATABASE LINK` and used by appending `@link_name` to the remote object name:

```sql
CREATE DATABASE LINK prod_link
  CONNECT TO app_user IDENTIFIED BY secret
  USING 'PROD_TNS_ALIAS';

-- Query against a remote table
SELECT * FROM orders@prod_link WHERE status = 'PENDING';
```

The connection is opened on first access. A DB Link can be private (visible only to its owner) or public (visible to all schema users).

## When to use it — and when not to

DB Links are the natural fit for real-time cross-database operations: partial replication, lookups against remote master data, distributed INSERT/UPDATE. They require stable network connectivity between both databases and adequate privileges on each side.

When a DB Link is unavailable — due to network restrictions, firewalls, security policies, or missing privileges — the established alternative for moving large data volumes is **Data Pump** (`expdp`/`impdp`) with physical transfer of dump files. The approach is offline but highly scalable and does not depend on continuous connectivity between the two databases.
