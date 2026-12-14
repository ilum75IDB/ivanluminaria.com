---
title: "Semi-synchronous replication"
description: "Modalità di replica MySQL in cui il primario attende l'ACK di almeno uno slave prima di completare il COMMIT, garantendo zero data loss su due nodi."
translationKey: "glossary_semi_synchronous_replication"
aka: "Semi-sincrona, replica semi-sincrona MySQL"
articles:
  - "/posts/mysql/replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication"
---

La Semi-synchronous replication è una modalità di replica MySQL che si colloca tra la replica asincrona (fire-and-forget) e quella sincrona (attesa di scrittura su tutti i nodi). Il thread di scrittura sul primario si blocca dopo il COMMIT finché almeno uno slave non conferma la ricezione del binlog event con un ACK. Solo allora il risultato viene restituito al client.

## Come funziona

Il plugin `rpl_semi_sync_master` (o `rpl_semi_sync_source` da MySQL 8.0.26) intercetta ogni transazione prima che il controllo torni all'applicazione. Lo slave, con il plugin `rpl_semi_sync_slave` attivo, invia l'ACK non appena ha scritto l'evento nel proprio relay log — non necessariamente dopo averlo applicato.

```sql
-- Abilitazione sul primario
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
SET GLOBAL rpl_semi_sync_master_enabled = ON;
SET GLOBAL rpl_semi_sync_master_timeout = 1000; -- ms prima del fallback asincrono

-- Abilitazione sullo slave
INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';
SET GLOBAL rpl_semi_sync_slave_enabled = ON;
```

Se nessuno slave risponde entro `rpl_semi_sync_master_timeout`, MySQL degrada automaticamente in modalità asincrona per non bloccare le scritture.

## Quando si usa

La Semi-synchronous replication è adatta quando si vuole ridurre il rischio di data loss in caso di crash del primario senza pagare il costo di latenza piena della replica sincrona (tipica di Group Replication o Galera). È una scelta comune in architetture con un primario e uno o più slave dedicati a failover, dove perdere anche una sola transazione confermata è inaccettabile ma la latenza aggiuntiva di pochi millisecondi è tollerabile.

Il trade-off principale: la garanzia vale solo sulla ricezione nel relay log dello slave, non sull'applicazione. In caso di failover immediato, lo slave potrebbe avere transazioni non ancora applicate.
