---
title: "Directory Object"
description: "Oracle database object that maps a logical name to a physical filesystem path: mandatory prerequisite for Data Pump expdp/impdp jobs."
translationKey: "glossary_directory_object"
aka: "Oracle Directory Object"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

A **Directory Object** is an Oracle database object that binds a logical name to a physical path on the server's filesystem. It is not an actual directory: it is an alias the database uses internally to reference that path without exposing it directly to users. Data Pump — along with other Oracle utilities such as `UTL_FILE` — requires a Directory Object explicitly to know where to read or write files.

## How it works

Creating one requires the `CREATE ANY DIRECTORY` privilege (or `CREATE DIRECTORY` on the user's own schema):

```sql
CREATE OR REPLACE DIRECTORY dp_export AS '/u01/oracle/datapump/export';
GRANT READ, WRITE ON DIRECTORY dp_export TO scott;
```

The path must exist physically on the Oracle server **before** the job runs. Oracle does not create the filesystem directory: it only registers the mapping in the data dictionary (`DBA_DIRECTORIES`).

## Operational context with Data Pump

Every `expdp`/`impdp` job receives the Directory Object via the `DIRECTORY` parameter:

```bash
expdp scott/tiger \
  DIRECTORY=dp_export \
  DUMPFILE=full_%U.dmp \
  LOGFILE=full_export.log \
  FULL=y
```

If the Directory Object does not exist, if the user lacks the `WRITE` privilege on it, or if the physical path is not accessible by the OS user running Oracle, the job fails immediately. Checking `DBA_DIRECTORIES` and filesystem permissions is the first debugging step for any Data Pump issue.

## Notes

Oracle ships a default Directory Object called `DATA_PUMP_DIR`, pointing to a standard path under `$ORACLE_BASE`. Using it in production is discouraged: it shares space with other processes and does not allow granular access control per schema or project.
