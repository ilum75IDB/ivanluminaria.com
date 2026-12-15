---
title: "TABLE_EXISTS_ACTION"
description: "Oracle Data Pump impdp parameter that controls import behavior when the target table already exists: SKIP, APPEND, TRUNCATE, or REPLACE."
translationKey: "glossary_table_exists_action"
aka: "TABLE_EXISTS_ACTION (Oracle Data Pump impdp)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

`TABLE_EXISTS_ACTION` is an Oracle Data Pump (`impdp`) parameter that determines what happens when a table being imported already exists in the target schema. Without an explicit value, the default is `SKIP` — which can lead to silently incomplete imports if the target schema was pre-created.

## How it works

The parameter accepts four values, each with a distinct effect on existing data:

| Value | Behavior |
|-------|----------|
| `SKIP` | Ignores the table entirely; no rows are imported (default) |
| `APPEND` | Appends dump rows to existing rows, without duplicate checking |
| `TRUNCATE` | Issues a `TRUNCATE` before loading data from the dump |
| `REPLACE` | Drops and recreates the table, then loads data |

```bash
impdp user/password \
  DIRECTORY=DATA_PUMP_DIR \
  DUMPFILE=export.dmp \
  TABLE_EXISTS_ACTION=TRUNCATE
```

## When to use each value

- **SKIP** is appropriate for partial imports where only missing tables should be populated.
- **APPEND** suits scenarios where data from multiple dumps needs to be merged into the same schema, but it will fail on `UNIQUE` or `PRIMARY KEY` violations if duplicates exist.
- **TRUNCATE** is the standard choice for periodic refreshes: it guarantees the target data matches the dump exactly, without touching the table's structure.
- **REPLACE** is needed when the source table's DDL has changed and the new structure must be propagated; it drops any local indexes, grants, or synonyms not included in the dump.

For large-volume loads, `TRUNCATE` is generally preferable to `REPLACE` because it avoids DDL re-logging overhead and preserves dependent objects already present in the target schema.
