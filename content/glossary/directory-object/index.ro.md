---
title: "Directory Object"
description: "Obiect Oracle care mapează un nume logic la o cale fizică pe server: condiție obligatorie pentru job-urile Data Pump expdp/impdp."
translationKey: "glossary_directory_object"
aka: "Oracle Directory Object"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

Un **Directory Object** este un obiect de bază de date Oracle care asociază un nume logic cu o cale fizică pe filesystem-ul serverului. Nu este un director real: este un alias pe care motorul de bază de date îl folosește intern pentru a referenția acea cale fără a o expune direct utilizatorilor. Data Pump — și alte utilitare Oracle precum `UTL_FILE` — îl solicită explicit pentru a ști unde să citească sau să scrie fișierele.

## Cum funcționează

Crearea necesită privilegiul `CREATE ANY DIRECTORY` (sau `CREATE DIRECTORY` pe propriul schema):

```sql
CREATE OR REPLACE DIRECTORY dp_export AS '/u01/oracle/datapump/export';
GRANT READ, WRITE ON DIRECTORY dp_export TO scott;
```

Calea trebuie să existe fizic pe serverul Oracle **înainte** de rularea job-ului. Oracle nu creează directorul pe filesystem: înregistrează doar maparea în dicționarul de date (`DBA_DIRECTORIES`).

## Context operațional cu Data Pump

Fiecare job `expdp`/`impdp` primește Directory Object prin parametrul `DIRECTORY`:

```bash
expdp scott/tiger \
  DIRECTORY=dp_export \
  DUMPFILE=full_%U.dmp \
  LOGFILE=full_export.log \
  FULL=y
```

Dacă Directory Object nu există, dacă utilizatorul nu are privilegiul `WRITE` asupra lui, sau dacă calea fizică nu este accesibilă de către utilizatorul OS care rulează Oracle, job-ul eșuează imediat. Verificarea `DBA_DIRECTORIES` și a permisiunilor de filesystem reprezintă primul pas de diagnosticare pentru orice problemă Data Pump.

## Note

Oracle include implicit un Directory Object numit `DATA_PUMP_DIR`, care indică o cale standard sub `$ORACLE_BASE`. Utilizarea lui în producție nu este recomandată: împarte spațiul cu alte procese și nu permite un control granular al accesului pe schema sau proiect.
