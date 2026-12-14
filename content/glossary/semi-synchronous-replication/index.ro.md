---
title: "Semi-synchronous replication"
description: "Mod de replicare MySQL în care nodul primar așteaptă ACK-ul de la cel puțin un replica înainte de a finaliza COMMIT-ul, garantând zero pierdere de date pe două noduri."
translationKey: "glossary_semi_synchronous_replication"
aka: "Replicare semi-sincronă"
articles:
  - "/posts/mysql/replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication"
---

Semi-synchronous replication este un mod de replicare MySQL poziționat între replicarea asincronă (fire-and-forget) și cea complet sincronă. Thread-ul de scriere de pe nodul primar se blochează după COMMIT până când cel puțin un replica confirmă recepția evenimentului din binlog printr-un ACK. Abia atunci rezultatul este returnat clientului.

## Cum funcționează

Plugin-ul `rpl_semi_sync_master` (redenumit `rpl_semi_sync_source` începând cu MySQL 8.0.26) interceptează fiecare tranzacție înainte ca controlul să revină aplicației. Replica, cu plugin-ul `rpl_semi_sync_slave` activ, trimite ACK-ul imediat ce a scris evenimentul în propriul relay log — nu neapărat după ce l-a aplicat.

```sql
-- Activare pe nodul primar
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
SET GLOBAL rpl_semi_sync_master_enabled = ON;
SET GLOBAL rpl_semi_sync_master_timeout = 1000; -- ms înainte de fallback asincron

-- Activare pe replica
INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';
SET GLOBAL rpl_semi_sync_slave_enabled = ON;
```

Dacă nicio replică nu răspunde în intervalul definit de `rpl_semi_sync_master_timeout`, MySQL degradează automat la modul asincron pentru a nu bloca scrierile.

## Când se folosește

Semi-synchronous replication este potrivită atunci când se dorește reducerea riscului de pierdere a datelor la un crash al nodului primar, fără a plăti costul complet de latență al replicării sincrone (specific Group Replication sau Galera). Este o alegere frecventă în arhitecturi cu un nod primar și unul sau mai mulți replici dedicați failover-ului, unde pierderea chiar și a unei singure tranzacții confirmate este inacceptabilă, dar câteva milisecunde de latență suplimentară sunt tolerabile.

Trade-off-ul principal: garanția acoperă doar recepția în relay log-ul replicii, nu aplicarea evenimentului. Într-un failover imediat, replica poate conține tranzacții neaplicate încă.
