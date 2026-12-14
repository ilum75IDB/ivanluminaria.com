---
title: "Semi-synchronous replication"
description: "MySQL replication mode where the primary waits for an ACK from at least one replica before completing the COMMIT, ensuring zero data loss across two nodes."
translationKey: "glossary_semi_synchronous_replication"
aka: "Semi-sync replication"
articles:
  - "/posts/mysql/replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication"
---

Semi-synchronous replication is a MySQL replication mode that sits between asynchronous (fire-and-forget) and fully synchronous replication. The primary's write thread blocks after the COMMIT until at least one replica acknowledges receipt of the binlog event. Only then is the result returned to the client.

## How it works

The `rpl_semi_sync_master` plugin (renamed `rpl_semi_sync_source` from MySQL 8.0.26) intercepts each transaction before control returns to the application. The replica, running the `rpl_semi_sync_slave` plugin, sends the ACK as soon as it has written the event to its relay log — not necessarily after applying it.

```sql
-- Enable on the primary
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
SET GLOBAL rpl_semi_sync_master_enabled = ON;
SET GLOBAL rpl_semi_sync_master_timeout = 1000; -- ms before async fallback

-- Enable on the replica
INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';
SET GLOBAL rpl_semi_sync_slave_enabled = ON;
```

If no replica responds within `rpl_semi_sync_master_timeout`, MySQL automatically falls back to asynchronous mode to avoid blocking writes.

## When to use it

Semi-synchronous replication is a good fit when you need to reduce data loss risk on primary crash without paying the full latency cost of synchronous replication (as in Group Replication or Galera). It is a common choice in architectures with one primary and one or more failover replicas, where losing even a single confirmed transaction is unacceptable but a few milliseconds of added latency is tolerable.

The main trade-off: the guarantee covers only relay log receipt on the replica, not event application. In an immediate failover scenario, the replica may hold transactions not yet applied.
