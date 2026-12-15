---
title: "Directory Object"
description: "Oggetto Oracle che mappa un percorso fisico del filesystem: prerequisito obbligatorio per i job Data Pump expdp/impdp."
translationKey: "glossary_directory_object"
aka: "Oracle Directory Object"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

Un **Directory Object** è un oggetto di database Oracle che associa un nome logico a un percorso fisico sul filesystem del server. Non è una directory reale: è un alias che il database usa per riferirsi a quella path senza esporre il percorso diretto agli utenti. Data Pump — e altri strumenti Oracle come `UTL_FILE` — lo richiedono esplicitamente per sapere dove leggere o scrivere i file.

## Come funziona

La creazione è semplice, ma richiede il privilegio `CREATE ANY DIRECTORY` (o `CREATE DIRECTORY` sul proprio schema):

```sql
CREATE OR REPLACE DIRECTORY dp_export AS '/u01/oracle/datapump/export';
GRANT READ, WRITE ON DIRECTORY dp_export TO scott;
```

Il percorso deve esistere fisicamente sul server Oracle **prima** dell'esecuzione del job. Oracle non crea la directory sul filesystem: si limita a registrare il mapping nel dizionario dati (`DBA_DIRECTORIES`).

## Contesto operativo con Data Pump

Ogni job `expdp`/`impdp` riceve il Directory Object tramite il parametro `DIRECTORY`:

```bash
expdp scott/tiger \
  DIRECTORY=dp_export \
  DUMPFILE=full_%U.dmp \
  LOGFILE=full_export.log \
  FULL=y
```

Se il Directory Object non esiste, se l'utente non ha il privilegio `WRITE` su di esso, o se il percorso fisico non è accessibile dall'utente OS che esegue Oracle, il job termina immediatamente con errore. Verificare `DBA_DIRECTORIES` e i permessi filesystem è il primo passo di debug in qualsiasi problema Data Pump.

## Note

Oracle include di default il Directory Object `DATA_PUMP_DIR`, che punta a una path standard sotto `$ORACLE_BASE`. Usarlo in produzione è sconsigliato: condivide lo spazio con altri processi e non permette un controllo granulare degli accessi per schema o progetto.
