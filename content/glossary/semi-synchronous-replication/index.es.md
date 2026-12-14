---
title: "Semi-synchronous replication"
description: "Modo de replicación MySQL en el que el primario espera el ACK de al menos una réplica antes de completar el COMMIT, garantizando cero pérdida de datos en dos nodos."
translationKey: "glossary_semi_synchronous_replication"
aka: "Replicación semi-síncrona"
articles:
  - "/posts/mysql/replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication"
---

La Semi-synchronous replication es un modo de replicación MySQL situado entre la replicación asíncrona (fire-and-forget) y la totalmente síncrona. El hilo de escritura del primario se bloquea tras el COMMIT hasta que al menos una réplica confirma la recepción del evento de binlog con un ACK. Solo entonces el resultado se devuelve al cliente.

## Cómo funciona

El plugin `rpl_semi_sync_master` (renombrado `rpl_semi_sync_source` desde MySQL 8.0.26) intercepta cada transacción antes de devolver el control a la aplicación. La réplica, con el plugin `rpl_semi_sync_slave` activo, envía el ACK en cuanto escribe el evento en su relay log, no necesariamente tras aplicarlo.

```sql
-- Activación en el primario
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
SET GLOBAL rpl_semi_sync_master_enabled = ON;
SET GLOBAL rpl_semi_sync_master_timeout = 1000; -- ms antes del fallback asíncrono

-- Activación en la réplica
INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';
SET GLOBAL rpl_semi_sync_slave_enabled = ON;
```

Si ninguna réplica responde dentro del tiempo definido en `rpl_semi_sync_master_timeout`, MySQL degrada automáticamente a modo asíncrono para no bloquear las escrituras.

## Cuándo se usa

La Semi-synchronous replication es adecuada cuando se quiere reducir el riesgo de pérdida de datos ante un crash del primario sin asumir la latencia completa de la replicación síncrona (propia de Group Replication o Galera). Es una opción habitual en arquitecturas con un primario y una o más réplicas de failover, donde perder una sola transacción confirmada es inaceptable pero unos pocos milisegundos de latencia adicional son tolerables.

El trade-off principal: la garantía cubre solo la recepción en el relay log de la réplica, no la aplicación del evento. En un failover inmediato, la réplica puede tener transacciones pendientes de aplicar.
