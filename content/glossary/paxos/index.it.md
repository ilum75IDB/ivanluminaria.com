---
title: "Paxos"
description: "Famiglia di protocolli per il consenso distribuito tra nodi potenzialmente inaffidabili, alla base di MySQL Group Replication."
translationKey: "glossary_paxos"
aka: "Paxos consensus protocol"
articles:
  - "/posts/mysql/replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication"
---

Paxos è una famiglia di protocolli che consente a un insieme di nodi distribuiti di raggiungere un accordo su un valore — tipicamente l'ordine di una transazione — anche in presenza di nodi lenti, irraggiungibili o in crash. È uno dei fondamenti teorici della tolleranza ai guasti nei sistemi distribuiti moderni.

## Come funziona

Il protocollo si articola in fasi di *prepare* e *accept*: un nodo *proposer* propone un valore, raccoglie il consenso dalla maggioranza dei nodi (*quorum*) e solo dopo lo dichiara accettato. La regola del quorum garantisce che due decisioni in conflitto non possano essere entrambe approvate contemporaneamente.

In MySQL Group Replication, una variante di Paxos (denominata XCom) certifica ogni transazione prima del COMMIT: tutti i membri del gruppo devono concordare sull'ordine di applicazione. Se un nodo non risponde, il gruppo continua a funzionare finché rimane la maggioranza (es. 3 nodi su 5).

## Quando si usa

Paxos entra in gioco ogni volta che si richiede **consistenza forte** in un cluster multi-master: Group Replication in modalità single-primary o multi-primary, sistemi come etcd o Zookeeper per la coordinazione dei metadati, e database NewSQL come CockroachDB o Spanner. Il costo è la latenza aggiuntiva introdotta dai round-trip di consenso, che rende Paxos inadatto a carichi write-intensive su reti geograficamente distribuite con alta latenza.
