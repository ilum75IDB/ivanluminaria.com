---
title: "Data Pump"
description: "Oracle server-side utility for high-performance logical export and import of metadata and data between databases. Replaces the legacy exp/imp pair."
translationKey: "glossary_data_pump"
aka: "Oracle Data Pump (expdp/impdp)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

Data Pump is the server-side utility introduced in Oracle 10g for the logical export and import of metadata and data between Oracle databases. It replaces the legacy `exp`/`imp` pair with a fully server-side architecture, a proprietary binary file format, and native parallelism support.

## How it works

The two main executables are `expdp` (export) and `impdp` (import). Both operate exclusively on Oracle directory objects — database objects that map to a physical path on the server — not on client-side local paths.

```bash
# Create the Oracle directory (one-time, executed by DBA)
CREATE OR REPLACE DIRECTORY dp_dir AS '/u01/datapump';
GRANT READ, WRITE ON DIRECTORY dp_dir TO scott;

# Export a schema
expdp scott/tiger@orcl \
  SCHEMAS=SCOTT \
  DIRECTORY=dp_dir \
  DUMPFILE=scott_%U.dmp \
  LOGFILE=scott_exp.log \
  PARALLEL=4

# Import on the target database
impdp system/manager@target \
  SCHEMAS=SCOTT \
  DIRECTORY=dp_dir \
  DUMPFILE=scott_%U.dmp \
  LOGFILE=scott_imp.log \
  PARALLEL=4
```

The `PARALLEL` parameter controls the number of active worker processes running concurrently; the `%U` pattern in the dump file name automatically generates multiple numbered files, one per worker.

## When to use it

Data Pump is the go-to tool for:

- **Schema or database migration** across environments (development → production, on-premise → cloud).
- **Non-production environment refresh**: periodic copy of a production schema into a test environment.
- **Logical backup** when data portability independent of the physical datafile version is required.
- **Tablespace reorganization** via `REMAP_TABLESPACE` at import time.

The main limitation is that Data Pump exports a logical snapshot: it is not a substitute for physical backup (RMAN) and does not guarantee consistency for in-flight transactions at export time unless `FLASHBACK_TIME` or `FLASHBACK_SCN` is specified.
