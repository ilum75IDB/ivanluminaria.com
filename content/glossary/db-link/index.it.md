---
title: "DB Link"
description: "Schema object Oracle che definisce un percorso di comunicazione verso un database remoto, abilitando query SQL dirette su tabelle e oggetti remoti."
translationKey: "glossary_db_link"
aka: "Database Link"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

Un DB Link è un oggetto di schema Oracle che incapsula le credenziali e le coordinate di connessione verso un database remoto. Una volta creato, permette di referenziare tabelle, viste e altri oggetti del database remoto direttamente nelle query SQL, come se fossero locali.

## Come funziona

Il DB Link si crea con `CREATE DATABASE LINK` e si usa aggiungendo `@nome_link` al nome dell'oggetto remoto:

```sql
CREATE DATABASE LINK prod_link
  CONNECT TO app_user IDENTIFIED BY secret
  USING 'PROD_TNS_ALIAS';

-- Query su tabella remota
SELECT * FROM orders@prod_link WHERE status = 'PENDING';
```

La connessione viene aperta al primo accesso e può essere privata (visibile solo all'utente che la crea) o pubblica (visibile a tutti gli utenti dello schema).

## Quando si usa e quando non si usa

Il DB Link è la scelta naturale per operazioni cross-database in tempo reale: repliche parziali, lookup su anagrafiche remote, INSERT/UPDATE distribuiti. Richiede però connettività di rete stabile tra i due database e privilegi adeguati su entrambi i lati.

Quando il DB Link non è disponibile — per restrizioni di rete, firewall, policy di sicurezza o mancanza di privilegi — la via alternativa consolidata per spostare grandi volumi è **Data Pump** (`expdp`/`impdp`) con trasferimento fisico dei file di dump. L'approccio è offline ma scalabile e non dipende dalla connettività continua tra i database.
