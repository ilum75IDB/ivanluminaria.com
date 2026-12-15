---
title: "PARALLEL"
description: "Oracle Data Pump parameter that distributes export/import work across multiple simultaneous workers, requiring the %U wildcard in the dumpfile name."
translationKey: "glossary_parallel"
aka: "PARALLEL (Oracle Data Pump)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

`PARALLEL` is an Oracle Data Pump (`expdp`/`impdp`) parameter that controls how many worker processes run concurrently during an export or import operation. Each worker handles a subset of the total workload, leveraging multiple CPU cores and parallel I/O channels to reduce overall execution time.

## How it works

When `PARALLEL=N` is set, Data Pump starts up to N workers. Because each worker writes to (or reads from) a separate file, the dumpfile name **must** include the `%U` wildcard, which is replaced with a two-digit sequential number (`01`, `02`, …):

```bash
expdp system/pwd \
  DIRECTORY=DATA_PUMP_DIR \
  DUMPFILE=export_%U.dmp \
  LOGFILE=export.log \
  PARALLEL=4 \
  SCHEMAS=HR
```

Without `%U`, Data Pump raises an error because multiple workers cannot write to the same file simultaneously.

## When to use it

`PARALLEL` is effective on large datasets (tens of GB or more) where the bottleneck is I/O throughput or CPU serialization. Before increasing the value, check:

- **Available cores** on the database server: setting `PARALLEL` above the physical core count yields diminishing returns.
- **Storage throughput**: on shared or slow storage, additional workers can saturate the I/O channel and degrade performance rather than improve it.
- **Object granularity**: a small number of very small tables will not benefit from parallelism because worker coordination overhead outweighs the gain.

A reasonable starting point is half the number of physical cores, adjusted based on monitoring results.
