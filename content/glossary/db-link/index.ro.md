---
title: "DB Link"
description: "Obiect de schemă Oracle care definește o cale de comunicare către o bază de date remotă, permițând interogări SQL directe pe tabele și obiecte remote."
translationKey: "glossary_db_link"
aka: "Database Link"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

Un DB Link este un obiect de schemă Oracle care stochează credențialele și coordonatele de rețea necesare pentru a accesa o bază de date remotă. Odată definit, permite referențierea tabelelor, vederilor și altor obiecte remote direct în instrucțiuni SQL, ca și cum ar fi locale.

## Cum funcționează

DB Link-ul se creează cu `CREATE DATABASE LINK` și se folosește adăugând `@nume_link` la numele obiectului remote:

```sql
CREATE DATABASE LINK prod_link
  CONNECT TO app_user IDENTIFIED BY secret
  USING 'PROD_TNS_ALIAS';

-- Interogare pe tabel remote
SELECT * FROM orders@prod_link WHERE status = 'PENDING';
```

Conexiunea se deschide la primul acces. Un DB Link poate fi privat (vizibil doar pentru proprietarul său) sau public (vizibil pentru toți utilizatorii schemei).

## Când se folosește — și când nu

DB Link-urile sunt alegerea naturală pentru operațiuni cross-database în timp real: replicare parțială, lookup-uri pe date master remote, INSERT/UPDATE distribuite. Necesită conectivitate de rețea stabilă între cele două baze de date și privilegii adecvate pe fiecare parte.

Când un DB Link nu este disponibil — din cauza restricțiilor de rețea, firewall-urilor, politicilor de securitate sau lipsei de privilegii — alternativa consacrată pentru mutarea unor volume mari de date este **Data Pump** (`expdp`/`impdp`) cu transfer fizic al fișierelor dump. Abordarea este offline, dar foarte scalabilă și nu depinde de conectivitate continuă între baze de date.
