---
title: "TABLE_EXISTS_ACTION"
description: "Parametro Oracle Data Pump impdp che controlla il comportamento durante l'import quando la tabella di destinazione esiste già: SKIP, APPEND, TRUNCATE o REPLACE."
translationKey: "glossary_table_exists_action"
aka: "TABLE_EXISTS_ACTION (Oracle Data Pump impdp)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

`TABLE_EXISTS_ACTION` è un parametro di Oracle Data Pump (`impdp`) che determina cosa succede quando una tabella da importare esiste già nello schema di destinazione. Senza specificarlo esplicitamente, il comportamento predefinito è `SKIP`, che può sorprendere chi si aspetta un'importazione completa.

## Come funziona

Il parametro accetta quattro valori, con effetti molto diversi sul dato esistente:

| Valore | Comportamento |
|--------|---------------|
| `SKIP` | Ignora la tabella e non importa alcuna riga (default) |
| `APPEND` | Aggiunge le righe del dump a quelle già presenti, senza verificare duplicati |
| `TRUNCATE` | Svuota la tabella con un `TRUNCATE` prima di ricaricare i dati |
| `REPLACE` | Esegue `DROP` + `CREATE` della tabella, poi carica i dati |

```bash
impdp user/password \
  DIRECTORY=DATA_PUMP_DIR \
  DUMPFILE=export.dmp \
  TABLE_EXISTS_ACTION=TRUNCATE
```

## Quando si usa

- **SKIP** è utile quando si importa un dump parziale e si vuole toccare solo le tabelle assenti nello schema target.
- **APPEND** si usa per consolidare dati da più dump sullo stesso schema, ma richiede attenzione ai vincoli di unicità: se esistono constraint `UNIQUE` o `PRIMARY KEY`, l'import fallisce sui duplicati.
- **TRUNCATE** è la scelta più comune nei refresh periodici: garantisce che i dati siano esattamente quelli del dump, senza ricrearne la struttura.
- **REPLACE** è necessario quando la struttura della tabella è cambiata nel dump sorgente e si vuole propagare il DDL; comporta la perdita di eventuali indici o grant locali non inclusi nel dump.

Nei carichi su grandi volumi, `TRUNCATE` è preferibile a `REPLACE` perché evita il re-logging del DDL e mantiene gli oggetti dipendenti (indici, sinonimi, grant) già presenti nel target.
