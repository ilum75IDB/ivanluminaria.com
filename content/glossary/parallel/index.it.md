---
title: "PARALLEL"
description: "Parametro Oracle Data Pump che distribuisce il lavoro di export/import su più worker simultanei, richiedendo il wildcard %U nel nome del dumpfile."
translationKey: "glossary_parallel"
aka: "PARALLEL (Oracle Data Pump)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

`PARALLEL` è un parametro di Oracle Data Pump (`expdp`/`impdp`) che controlla quanti worker process operano in contemporanea durante un'operazione di export o import. Ogni worker gestisce un sottoinsieme del lavoro totale, sfruttando core CPU multipli e canali I/O paralleli per ridurre il tempo complessivo di esecuzione.

## Come funziona

Quando si imposta `PARALLEL=N`, Data Pump avvia fino a N worker. Poiché ogni worker scrive (o legge) su un file distinto, il nome del dumpfile **deve** contenere il wildcard `%U`, che viene sostituito con un numero sequenziale a due cifre (`01`, `02`, …):

```bash
expdp system/pwd \
  DIRECTORY=DATA_PUMP_DIR \
  DUMPFILE=export_%U.dmp \
  LOGFILE=export.log \
  PARALLEL=4 \
  SCHEMAS=HR
```

Senza `%U`, Data Pump genera un errore perché più worker non possono scrivere sullo stesso file contemporaneamente.

## Quando si usa

`PARALLEL` è efficace su dataset di grandi dimensioni (decine di GB o più) dove il collo di bottiglia è la velocità di I/O o la serializzazione CPU. Prima di alzare il valore, è utile verificare:

- **Numero di core disponibili** sul server di database: impostare `PARALLEL` oltre il numero di core fisici produce rendimenti decrescenti.
- **Throughput dello storage**: su storage condiviso o lento, più worker possono saturare il canale e peggiorare le performance invece di migliorarle.
- **Granularità degli oggetti**: tabelle molto piccole o in numero ridotto non beneficiano del parallelismo perché il coordinamento tra worker supera il guadagno.

Un valore di partenza ragionevole è pari al numero di core fisici diviso due, da aggiustare in base ai risultati di monitoraggio.
