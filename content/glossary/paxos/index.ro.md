---
title: "Paxos"
description: "Familie de protocoale pentru consens distribuit între noduri potențial nesigure, stând la baza mecanismului de certificare din MySQL Group Replication."
translationKey: "glossary_paxos"
aka: "Paxos consensus protocol"
articles:
  - "/posts/mysql/replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication"
---

Paxos este o familie de protocoale care permite unui set de noduri distribuite să ajungă la un acord asupra unei valori — de obicei ordinea unei tranzacții — chiar și atunci când unele noduri sunt lente, inaccesibile sau au căzut. Reprezintă unul dintre fundamentele teoretice ale toleranței la defecțiuni în sistemele distribuite moderne.

## Cum funcționează

Protocolul se desfășoară în faze de *prepare* și *accept*: un nod *proposer* propune o valoare, colectează confirmarea majorității nodurilor (*quorum*) și abia apoi o declară acceptată. Regula quorum-ului garantează că două decizii conflictuale nu pot fi aprobate simultan.

În MySQL Group Replication, o variantă Paxos numită XCom certifică fiecare tranzacție înainte de COMMIT: toți membrii grupului trebuie să convină asupra ordinii de aplicare. Dacă un nod nu mai răspunde, grupul continuă să funcționeze atât timp cât rămâne majoritatea (ex. 3 noduri din 5).

## Când se folosește

Paxos intră în joc ori de câte ori se cere **consistență puternică** într-un cluster multi-nod: Group Replication în modul single-primary sau multi-primary, sisteme de coordonare precum etcd sau Zookeeper, și baze de date NewSQL precum CockroachDB sau Spanner. Costul este latența suplimentară introdusă de round-trip-urile de consens, ceea ce face Paxos nepotrivit pentru sarcini cu scrieri intensive pe rețele distribuite geografic cu latență ridicată.
