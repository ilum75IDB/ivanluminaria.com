---
categories:
- oracle
date: '2026-12-22'
description: 'How to move an 800 GB table between isolated Oracle instances using
  expdp/impdp: directory objects, parallelism, remap, and job monitoring in production.'
draft: false
image: expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale.cover.jpg
seoTitle: 'Oracle Data Pump: migrate 800 GB without a DB link'
tags:
- oracle
- data-pump
- migration
- expdp-impdp
- performance
title: 'Roberto''s mid-afternoon call: migrating 800 GB with Oracle Data Pump'
translationKey: expdp_impdp_su_grandi_volumi_guida_pratica_a_data_pump_in_un_caso_reale
webo_generated_at: 2026-12-15
webo_status: scheduled
---

## Roberto's mid-afternoon call

It was mid-afternoon when Roberto called. He wasn't panicking — that's not his style — but he had that tone of someone who knows exactly that they're outside their comfort zone and needs a precise reference point, not generic reassurance.

He was on-site at a large insurance group, alone, facing a problem outside his usual repertoire: moving a table of roughly 800 GB from one Oracle instance to another on a physically separate server. Zero database links configurable between the two instances — the company's infrastructure ran isolated Oracle servers for security and network segmentation reasons — and the maintenance window was already open.

As soon as I heard the combination of constraints — 800 GB, no DB link, disconnected systems — the answer came on its own: Oracle Data Pump. It wasn't a brilliant insight. It's the pattern you recognize after encountering it enough times: when volumes are massive and systems are separated, `expdp` and `impdp` are the native tool designed exactly for this.

I told Roberto to open a session on the source server and we got started.

## Why `exp`/`imp` doesn't hold up anymore

Before getting into the operational details, it's worth explaining why the old `exp`/`imp` pair is no longer used on volumes like this — and why Data Pump isn't simply an updated version of the same tools.

The old `exp` was a client-side process: it read data from the database through the SQL*Net connection and wrote it to files local to the client. On small tables it worked fine. On 800 GB, that architecture becomes an immediate bottleneck: all traffic flows through the client-server network layer, the process is single-threaded, and there's no native way to parallelize the work.

Data Pump is architecturally different [1]. The process runs entirely server-side: `expdp` and `impdp` are interfaces that invoke an Oracle job executing directly on the database server, reading and writing to paths on the server's local filesystem, and capable of distributing work across multiple parallel workers. The dump file never passes through the client. This completely changes performance on massive volumes.

Another relevant difference: Data Pump works with a proprietary Oracle binary format, more compact and faster to write than the text format of `exp`. And crucially, it supports native parallelism through the `PARALLEL` parameter.

## Directory Object: the prerequisite that often blocks everything

Before launching any command, there's a prerequisite that people unfamiliar with Data Pump tend to underestimate: the **directory object**.

Data Pump doesn't write to arbitrary filesystem paths. It writes to paths that have been explicitly registered in the database as `DIRECTORY` objects, with permissions assigned to the users who need to use them. It's a deliberate security choice: it prevents an export job from writing to unauthorized locations on the server.

On the source server, the first thing to do is check whether a usable directory object already exists, or create one:

```sql
-- Check existing directory objects
SELECT directory_name, directory_path FROM dba_directories;

-- Create a new directory object (requires DBA or CREATE ANY DIRECTORY)
CREATE OR REPLACE DIRECTORY dp_export_dir AS '/u04/app/oracle/admin/orcl/dpdump';

-- Grant permissions to the user who will run the export
GRANT READ, WRITE ON DIRECTORY dp_export_dir TO system;
```

The physical path must exist on the server's filesystem and the Oracle OS user (typically `oracle`) must have read and write permissions on that directory. It seems trivial but in practice it's one of the first reasons Data Pump jobs fail at startup with errors like `ORA-39002` or `ORA-39070`.

The same operation must be repeated on the destination server before running the import: the directory object must exist there, point to a path with sufficient space, and the user running `impdp` must have the corresponding permissions.

Regarding privileges, the user exporting an entire table from another schema needs at least the `EXP_FULL_DATABASE` role. For import, `IMP_FULL_DATABASE`. If working within your own schema, permissions on the directory object are sufficient [2].

## The `PARALLEL` parameter and dump file management

With the directory object configured, Roberto was ready for the export command. This is where the parameter that makes the difference on 800 GB comes in: `PARALLEL`.

`PARALLEL=4` tells Data Pump to use 4 simultaneous workers to read data and write files. Each worker produces a separate file, which is why the dumpfile name must contain the `%U` wildcard — which Data Pump automatically replaces with a sequential number (`01`, `02`, `03`, `04`):

```bash
expdp system/*** DIRECTORY=dp_export_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  LOGFILE=export_audit.log \
  TABLES=schema_prod.customer_audit_log \
  PARALLEL=4
```

The result is a series of files: `customer_audit_log_01.dmp`, `customer_audit_log_02.dmp`, and so on. All of them must be transferred to the destination server before running the import.

A few practical notes on parallelism:

The optimal value of `PARALLEL` depends on the cores available on the server and the speed of the I/O subsystem. Setting `PARALLEL=16` on a server with 4 cores and slow storage won't speed anything up — in fact, it can make things worse due to resource contention. A good starting point is half the available physical cores, then adjust based on observed timings.

For the import, the `PARALLEL` parameter is used symmetrically:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  LOGFILE=import_audit.log \
  TABLES=schema_prod.customer_audit_log \
  TABLE_EXISTS_ACTION=APPEND \
  PARALLEL=4
```

Transferring the dump files between the two servers — in this case via `scp` or a temporary mount — is the only part of the operation that happens outside Oracle. It's where you pay the cost of volume: 800 GB over a 1 Gbps internal network takes roughly two hours just for the transfer. With 10 Gbps you're down to twenty minutes. It's worth checking available bandwidth before planning the maintenance window.

## Filters, remapping, and `TABLE_EXISTS_ACTION`

In Roberto's case the structure on the destination server was identical to the source, so the import could proceed without remapping. But in day-to-day practice migrations are rarely that straightforward, and Data Pump offers a set of parameters to handle differences between environments [2].

**`REMAP_SCHEMA`** is the most commonly used parameter when moving a table from one schema to another. If the table `customer_audit_log` is in schema `PROD_OWNER` on the source and needs to land in `STAGING_OWNER` on the destination:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  REMAP_SCHEMA=PROD_OWNER:STAGING_OWNER \
  PARALLEL=4
```

**`REMAP_TABLE`** works similarly but at the individual table level, useful when you want to rename the destination table:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  REMAP_TABLE=PROD_OWNER.customer_audit_log:STAGING_OWNER.audit_log_archive \
  PARALLEL=4
```

**`TABLE_EXISTS_ACTION`** deserves separate attention because the default behavior can catch you off guard. There are four options:

- `SKIP` — skips the table if it already exists (default)
- `APPEND` — adds rows without touching existing ones
- `TRUNCATE` — empties the table before loading
- `REPLACE` — drops and recreates the table, then loads

In Roberto's case we used `APPEND` because the destination table already existed as an empty structure. `TRUNCATE` would have been the alternative if there were data to completely overwrite. `REPLACE` is the most aggressive option: it recreates the structure, so it also brings along indexes and constraints from the dump — useful when you want the destination to be a faithful copy of the source.

**`EXCLUDE` and `INCLUDE`** are used to filter which objects are included in the dump. If you want to export only the data without indexes (to recreate them separately on the destination, often faster):

```bash
expdp system/*** DIRECTORY=dp_export_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  TABLES=schema_prod.customer_audit_log \
  EXCLUDE=INDEX \
  PARALLEL=4
```

## Monitoring: what to do once the job is already running

A Data Pump job on 800 GB takes hours. Roberto had launched the export and forty minutes in he wanted to know how far along it was. This is where the native monitoring mechanism comes in.

The most direct approach is to reconnect to the active job using the `ATTACH` parameter. Data Pump automatically assigns a name to the job (visible in the startup log, typically in the format `SYS_EXPORT_TABLE_01`), and from another session you can attach to it:

```bash
expdp system/*** ATTACH=SYS_EXPORT_TABLE_01
```

Once inside the job's interactive console, the `STATUS` command shows the current state with an estimated completion percentage and throughput:

```text
Export> STATUS

Job: SYS_EXPORT_TABLE_01
  Operation: EXPORT
  Mode: TABLE
  State: EXECUTING
  Degree: 4
  Job Error Count: 0
  Dump File: /u04/app/oracle/admin/orcl/dpdump/customer_audit_log_%U.dmp
    written: 312 GB

Worker 1 Status:
  Process Name: DW00
  State: WORK WAITING

Worker 2 Status:
  Process Name: DW01
  State: EXECUTING
  Object Schema: SCHEMA_PROD
  Object Name: CUSTOMER_AUDIT_LOG
  Object Type: TABLE_EXPORT/TABLE/TABLE_DATA
  Completed Objects: 1
  Total Objects: 1
  Completed Rows: 1,847,293,041
```

Alternatively, the `DBA_DATAPUMP_JOBS` view lets you query active jobs directly via SQL [3]:

```sql
SELECT job_name, operation, job_mode, state, degree
FROM dba_datapump_jobs
WHERE state = 'EXECUTING';
```

And `V$SESSION_LONGOPS` can give an estimate of remaining time for operations in progress, though on Data Pump the estimate is approximate because it depends on how data is distributed across segments.

If for any reason the job needs to be paused — end of the maintenance window, need to free up I/O for other processes — the `STOP_JOB` command from the interactive console suspends execution in a controlled way. The job can be resumed later with `START_JOB` — Data Pump tracks state and picks up from the last checkpoint, without starting over from scratch.

## When the import finishes

The import on the destination server completed without errors. The final log showed the imported row count, zero integrity errors, and the total operation time — which with 4 parallel workers had been noticeably shorter than a serial approach would have required.

Roberto verified the row count on the destination table against the source, confirmed that the indexes had been recreated correctly, and closed the ticket.

There was nothing extraordinary about the operation itself. Data Pump is a mature tool, present in Oracle for nearly twenty years, designed exactly for this type of scenario. The value of the call wasn't in the technical insight — it was in the fact that Roberto didn't have to spend hours hunting through scattered documentation while the maintenance window ticked away.

Knowing the native tools of the engine you administer is one of the most concrete forms of operational readiness. `expdp` and `impdp` aren't exotic commands: they're the standard answer to "I need to move massive data between Oracle instances." Having them clear — directory objects, parallelism, remap, monitoring — means not having to improvise when the pressure is real.

One thing I've learned over time: Oracle's documentation on Data Pump is excellent and detailed, but under operational pressure that's not what you need. What you need is someone who tells you in the right order what to do, why, and what to check if something doesn't go as expected. This article is an attempt to write down that conversation.

## Official sources

1. Oracle Database Utilities 19c — [Data Pump Export (expdp)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/datapump-export.html) — `PARALLEL`, `DUMPFILE`, `DIRECTORY`, `EXCLUDE`/`INCLUDE` parameters, directory objects and privileges.
2. Oracle Database Utilities 19c — [Data Pump Import (impdp)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/datapump-import.html) — `TABLE_EXISTS_ACTION`, `REMAP_SCHEMA`, `REMAP_TABLE` parameters.
3. Oracle Base (Tim Hall) — [Data Pump (expdp and impdp) in Oracle Database 10g, 11g, 12c, 19c and 21c](https://oracle-base.com/articles/10g/data-pump-10g) — practical monitoring examples with `ATTACH`, interactive job management, `DBA_DATAPUMP_JOBS`.

## Glossary
- **[Data Pump](/en/glossary/data-pump/)** (Oracle) — Server-side utility introduced in Oracle 10g for high-performance logical export and import of metadata and data between databases. Replaces the old `exp`/`imp` pair with a fully server-side architecture and native parallelism support.

- **[Directory Object](/en/glossary/data-pump/)** (Oracle) — A database object that maps a physical path on the Oracle server's filesystem. Essential for Data Pump: without a valid directory object with the correct permissions, `expdp`/`impdp` jobs cannot read or write dump files.

- **[PARALLEL](/en/glossary/directory-object/)** (Oracle Data Pump) — Parameter that splits export or import work across multiple simultaneous workers, leveraging multiple cores and I/O channels. Requires the dumpfile name to contain the `%U` wildcard to generate separate files for each worker.

- **[TABLE_EXISTS_ACTION](/en/glossary/data-pump/)** (Oracle Data Pump) — Import parameter that defines behavior when the destination table already exists. Values: `SKIP` (skip), `APPEND` (add rows), `TRUNCATE` (empty and reload), `REPLACE` (drop, recreate, and reload).

- **[DB Link](/en/glossary/directory-object/)** (Oracle) — A schema object that defines a communication path between a local database and a remote one, allowing direct access to remote tables and objects via SQL. When unavailable or not configurable, Data Pump with physical transfer of dump files is the standard alternative for large volumes.
