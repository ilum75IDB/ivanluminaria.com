---
title: "Paxos"
description: "Familia de protocolos de consenso distribuido para acordar el orden de transacciones entre nodos potencialmente no fiables, base de MySQL Group Replication."
translationKey: "glossary_paxos"
aka: "Paxos consensus protocol"
articles:
  - "/posts/mysql/replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication"
---

Paxos es una familia de protocolos que permite a un conjunto de nodos distribuidos alcanzar un acuerdo sobre un valor — habitualmente el orden de una transacción — incluso cuando algunos nodos son lentos, inalcanzables o han fallado. Es uno de los fundamentos teóricos de la tolerancia a fallos en los sistemas distribuidos modernos.

## Cómo funciona

El protocolo se articula en fases de *prepare* y *accept*: un nodo *proposer* propone un valor, recoge la confirmación de la mayoría de los nodos (*quorum*) y solo entonces lo declara aceptado. La regla del quorum garantiza que dos decisiones en conflicto no puedan aprobarse simultáneamente.

En MySQL Group Replication, una variante de Paxos llamada XCom certifica cada transacción antes del COMMIT: todos los miembros del grupo deben acordar el orden de aplicación. Si un nodo deja de responder, el grupo sigue funcionando mientras se mantenga la mayoría (p. ej., 3 nodos de 5).

## Cuándo se utiliza

Paxos entra en juego cuando se requiere **consistencia fuerte** en un clúster multi-nodo: Group Replication en modo single-primary o multi-primary, sistemas de coordinación como etcd o Zookeeper, y bases de datos NewSQL como CockroachDB o Spanner. El coste es la latencia adicional que introducen los round-trips de consenso, lo que hace que Paxos no sea adecuado para cargas de escritura intensiva en redes geográficamente distribuidas con alta latencia.
