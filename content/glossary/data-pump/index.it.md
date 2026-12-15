---
title: "Data Pump"
description: "Utility server-side Oracle per export/import logico ad alte prestazioni di metadati e dati, con supporto nativo al parallelismo. Sostituisce exp/imp."
translationKey: "glossary_data_pump"
aka: "Oracle Data Pump (expdp/impdp)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

Data Pump è l'utility server-side introdotta in Oracle 10g per l'esportazione e l'importazione logica di metadati e dati tra database Oracle. Sostituisce il vecchio binomio `exp`/`imp` con un'architettura interamente lato server, file in formato proprietario binario e supporto nativo al parallelismo.

## Come funziona

I due eseguibili principali sono `expdp` (export) e `impdp` (import). Entrambi operano esclusivamente su directory Oracle — oggetti di database che mappano un path fisico sul server — e non su path locali del client.

```bash
# Creazione della directory Oracle (una tantum, eseguita da DBA)
CREATE OR REPLACE DIRECTORY dp_dir AS '/u01/datapump';
GRANT READ, WRITE ON DIRECTORY dp_dir TO scott;

# Export di uno schema
expdp scott/tiger@orcl \
  SCHEMAS=SCOTT \
  DIRECTORY=dp_dir \
  DUMPFILE=scott_%U.dmp \
  LOGFILE=scott_exp.log \
  PARALLEL=4

# Import su database di destinazione
impdp system/manager@target \
  SCHEMAS=SCOTT \
  DIRECTORY=dp_dir \
  DUMPFILE=scott_%U.dmp \
  LOGFILE=scott_imp.log \
  PARALLEL=4
```

Il parametro `PARALLEL` controlla il numero di worker process attivi in contemporanea; il pattern `%U` nel nome del dump file genera automaticamente file multipli numerati, uno per worker.

## Quando si usa

Data Pump è lo strumento di riferimento per:

- **Migrazione di schema o database** tra ambienti (sviluppo → produzione, on-premise → cloud).
- **Refresh di ambienti non-produzione**: copia periodica di uno schema di produzione su un ambiente di test.
- **Backup logico** quando serve portabilità dei dati indipendente dalla versione fisica del datafile.
- **Riorganizzazione di tablespace** tramite `REMAP_TABLESPACE` durante l'import.

Il limite principale è che Data Pump esporta uno snapshot logico: non è un sostituto del backup fisico (RMAN) e non garantisce consistenza a livello di transazioni in-flight al momento dell'export se non si usa `FLASHBACK_TIME` o `FLASHBACK_SCN`.
