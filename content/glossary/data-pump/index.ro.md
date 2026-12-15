---
title: "Data Pump"
description: "Utilitar server-side Oracle pentru export și import logic de înaltă performanță al metadatelor și datelor între baze de date. Înlocuiește perechea exp/imp."
translationKey: "glossary_data_pump"
aka: "Oracle Data Pump (expdp/impdp)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

Data Pump este utilitarul server-side introdus în Oracle 10g pentru exportul și importul logic al metadatelor și datelor între baze de date Oracle. Înlocuiește perechea clasică `exp`/`imp` printr-o arhitectură complet pe partea serverului, un format de fișier binar proprietar și suport nativ pentru paralelism.

## Cum funcționează

Cele două executabile principale sunt `expdp` (export) și `impdp` (import). Ambele operează exclusiv pe directoare Oracle — obiecte de bază de date care mapează o cale fizică pe server — nu pe căi locale ale clientului.

```bash
# Crearea directorului Oracle (o singură dată, executat de DBA)
CREATE OR REPLACE DIRECTORY dp_dir AS '/u01/datapump';
GRANT READ, WRITE ON DIRECTORY dp_dir TO scott;

# Export al unui schema
expdp scott/tiger@orcl \
  SCHEMAS=SCOTT \
  DIRECTORY=dp_dir \
  DUMPFILE=scott_%U.dmp \
  LOGFILE=scott_exp.log \
  PARALLEL=4

# Import pe baza de date destinație
impdp system/manager@target \
  SCHEMAS=SCOTT \
  DIRECTORY=dp_dir \
  DUMPFILE=scott_%U.dmp \
  LOGFILE=scott_imp.log \
  PARALLEL=4
```

Parametrul `PARALLEL` controlează numărul de worker processes active simultan; pattern-ul `%U` din numele fișierului dump generează automat fișiere multiple numerotate, câte unul per worker.

## Când se folosește

Data Pump este instrumentul de referință pentru:

- **Migrarea unui schema sau a unei baze de date** între medii (dezvoltare → producție, on-premise → cloud).
- **Reîmprospătarea mediilor non-producție**: copie periodică a unui schema de producție într-un mediu de testare.
- **Backup logic** atunci când este necesară portabilitatea datelor independentă de versiunea fizică a datafile-urilor.
- **Reorganizarea tablespace-urilor** prin `REMAP_TABLESPACE` în timpul importului.

Limitarea principală este că Data Pump exportă un snapshot logic: nu înlocuiește backup-ul fizic (RMAN) și nu garantează consistența tranzacțiilor în curs la momentul exportului, dacă nu se specifică `FLASHBACK_TIME` sau `FLASHBACK_SCN`.
