---
title: "TABLE_EXISTS_ACTION"
description: "Parametru Oracle Data Pump impdp care definește comportamentul la import când tabela de destinație există deja: SKIP, APPEND, TRUNCATE sau REPLACE."
translationKey: "glossary_table_exists_action"
aka: "TABLE_EXISTS_ACTION (Oracle Data Pump impdp)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

`TABLE_EXISTS_ACTION` este un parametru Oracle Data Pump (`impdp`) care controlează ce se întâmplă atunci când o tabelă din dump există deja în schema de destinație. Fără o valoare explicită, comportamentul implicit este `SKIP` — ceea ce poate genera importuri incomplete fără niciun mesaj de eroare, mai ales când schema țintă a fost creată în prealabil.

## Cum funcționează

Parametrul acceptă patru valori, fiecare cu un efect distinct asupra datelor existente:

| Valoare | Comportament |
|---------|--------------|
| `SKIP` | Ignoră tabela; nu se importă nicio înregistrare (implicit) |
| `APPEND` | Adaugă înregistrările din dump la cele existente, fără verificarea duplicatelor |
| `TRUNCATE` | Execută un `TRUNCATE` înainte de a încărca datele din dump |
| `REPLACE` | Șterge și recreează tabela, apoi încarcă datele |

```bash
impdp user/password \
  DIRECTORY=DATA_PUMP_DIR \
  DUMPFILE=export.dmp \
  TABLE_EXISTS_ACTION=TRUNCATE
```

## Când se folosește fiecare valoare

- **SKIP** este potrivit pentru importuri parțiale, unde trebuie populate doar tabelele absente din schema destinație.
- **APPEND** se folosește pentru a consolida date din mai multe dump-uri în aceeași schemă, dar va eșua dacă există duplicate ce violează constrângeri `UNIQUE` sau `PRIMARY KEY`.
- **TRUNCATE** este alegerea standard pentru reîncărcări periodice: garantează că datele din destinație corespund exact cu cele din dump, fără a modifica structura tabelei.
- **REPLACE** este necesar când DDL-ul tabelei sursă s-a modificat și noua structură trebuie propagată; elimină indecșii locali, grant-urile sau sinonimele care nu sunt incluse în dump.

La încărcări de volume mari, `TRUNCATE` este preferabil față de `REPLACE` deoarece evită overhead-ul re-logging-ului DDL și păstrează obiectele dependente deja prezente în schema destinație.
