---
title: "Paxos"
description: "Family of distributed consensus protocols used to agree on transaction order across potentially unreliable nodes, underpinning MySQL Group Replication."
translationKey: "glossary_paxos"
aka: "Paxos consensus protocol"
articles:
  - "/posts/mysql/replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication"
---

Paxos is a family of protocols that allows a set of distributed nodes to reach agreement on a value — typically the order of a transaction — even when some nodes are slow, unreachable, or crashed. It is one of the theoretical cornerstones of fault tolerance in modern distributed systems.

## How it works

The protocol operates in *prepare* and *accept* phases: a *proposer* node suggests a value, collects acknowledgment from a majority of nodes (*quorum*), and only then declares the value accepted. The quorum rule ensures that two conflicting decisions cannot both be approved simultaneously.

In MySQL Group Replication, a Paxos variant called XCom certifies every transaction before COMMIT: all group members must agree on the application order. If a node becomes unresponsive, the group keeps operating as long as a majority remains (e.g., 3 out of 5 nodes).

## When to use it

Paxos applies whenever **strong consistency** is required in a multi-node cluster: Group Replication in single-primary or multi-primary mode, coordination systems such as etcd or Zookeeper, and NewSQL databases like CockroachDB or Spanner. The trade-off is the additional latency introduced by consensus round-trips, which makes Paxos a poor fit for write-intensive workloads on geographically distributed networks with high latency.
