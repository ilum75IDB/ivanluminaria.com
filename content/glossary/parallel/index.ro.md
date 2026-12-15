---
title: "PARALLEL"
description: "Parametru Oracle Data Pump care distribuie lucrul de export/import pe mai mulți workeri simultani, necesitând wildcards-ul %U în numele dumpfile-ului."
translationKey: "glossary_parallel"
aka: "PARALLEL (Oracle Data Pump)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

`PARALLEL` este un parametru Oracle Data Pump (`expdp`/`impdp`) care controlează câți workeri rulează simultan în timpul unei operațiuni de export sau import. Fiecare worker gestionează o parte din volumul total de lucru, valorificând mai multe nuclee CPU și canale de I/O paralele pentru a reduce durata totală de execuție.

## Cum funcționează

Când se setează `PARALLEL=N`, Data Pump pornește până la N workeri. Deoarece fiecare worker scrie în (sau citește din) un fișier separat, numele dumpfile-ului **trebuie** să conțină wildcards-ul `%U`, care este înlocuit cu un număr secvențial de două cifre (`01`, `02`, …):

```bash
expdp system/pwd \
  DIRECTORY=DATA_PUMP_DIR \
  DUMPFILE=export_%U.dmp \
  LOGFILE=export.log \
  PARALLEL=4 \
  SCHEMAS=HR
```

Fără `%U`, Data Pump generează o eroare deoarece mai mulți workeri nu pot scrie în același fișier simultan.

## Când se folosește

`PARALLEL` este eficient pe seturi de date de mari dimensiuni (zeci de GB sau mai mult) unde blocajul este reprezentat de throughput-ul de I/O sau serializarea CPU. Înainte de a crește valoarea, este util să verifici:

- **Numărul de nuclee disponibile** pe serverul de baze de date: setarea `PARALLEL` peste numărul de nuclee fizice produce randamente descrescătoare.
- **Throughput-ul storage-ului**: pe storage partajat sau lent, mai mulți workeri pot satura canalul de I/O și pot degrada performanța în loc să o îmbunătățească.
- **Granularitatea obiectelor**: un număr redus de tabele foarte mici nu beneficiază de paralelism deoarece coordonarea dintre workeri depășește câștigul obținut.

Un punct de plecare rezonabil este jumătate din numărul de nuclee fizice, ajustat în funcție de rezultatele monitorizării.
