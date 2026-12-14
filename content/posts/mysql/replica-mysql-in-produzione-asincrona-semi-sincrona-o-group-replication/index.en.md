---
categories:
- mysql
date: '2026-12-15'
description: 'How to choose a MySQL replication topology for a critical production
  system: comparative analysis of async, semi-sync and Group Replication with a real
  public-sector case.'
draft: false
image: replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication.cover.jpg
seoTitle: 'MySQL Replication: async, semi-sync or Group Replication?'
tags:
- mysql
- replication
- high-availability
- group-replication
- semi-sync
title: 'The late afternoon call: MySQL replication topologies for a critical public-sector
  portal'
translationKey: replica_mysql_in_produzione_asincrona_semi_sincrona_o_group_replication
webo_generated_at: 2026-12-14
webo_status: scheduled
---

## The late afternoon call

It was almost six when the call came in. My manager, direct as always: "Tomorrow morning at nine we have a meeting with the agency. They want to understand how to guarantee continuity for the institutional portal. Put together something solid on MySQL replication."

Marco was sitting across from me — a junior colleague who'd be coming to the meeting. I looked at him, he looked up from his monitor, and we both understood the evening was heading in a very specific direction.

The portal in question delivers services to citizens: civil registry procedures, service requests, access to documents. An outage isn't a technical inconvenience to handle quietly — it's news. The underlying database runs on MySQL 8.0, with a predominantly read-heavy workload and write windows concentrated during peak counter hours. The agency had already experienced an outage of a few hours some months earlier, not due to a database failure itself, but because of a misconfigured failover. Now they wanted architectural guarantees, not verbal reassurances.

The technical question was clear: which replication topology to adopt? Asynchronous replication, semi-synchronous, or MySQL Group Replication? Each has a different trade-off profile, and choosing the wrong one would have meant either over-engineering a system the agency's team couldn't maintain, or under-protecting it with an architecture that wouldn't hold up to the stated continuity requirements.

I opened a blank document and told Marco: "We start from requirements, not from technology."

## Reading the workload before choosing the architecture

Before touching any configuration parameter, we spent half an hour building a real workload profile for the system. It's a step that gets skipped often when there's time pressure, and you almost always pay for it later.

The portal had a predictable access pattern: reads distributed throughout the working day, writes concentrated between 8:30 and 12:30 when the physical counters are open. The `public_portal` database contained three main tables: `citizen_registry` (civil registry data, frequent updates but low concurrency), `service_requests` (continuous inserts during counter hours, distributed reads) and `audit_log` (insert-only, high volume, no reads in production).

The read/write ratio was roughly 85/15 during normal hours, with write peaks bringing it to 60/40 during counter windows. A read-oriented system, but with a write component that couldn't be ignored — especially for `citizen_registry`, where the consistency of civil registry data was an explicit client requirement.

The critical parameter was RPO: how much data could they afford to lose in the event of a primary node failure? The agency's answer, after some discussion, was unambiguous: zero for transactions on `citizen_registry`, a few seconds of tolerance for `service_requests`, and no hard constraint for `audit_log`.

With this picture in hand, we could evaluate the three options in a structured way.

## Asynchronous replication: simple, robust, with a risk you need to understand

Asynchronous replication is MySQL's default model. The primary node writes to the binlog [3], the replication thread on the secondary reads and applies events independently. The primary waits for no confirmation: commit done, response to client, end of story.

```bash
# Basic binlog configuration on the primary node
# /etc/mysql/mysql.conf.d/mysqld.cnf

[mysqld]
server_id       = 1
log_bin         = /var/log/mysql/mysql-bin.log
binlog_format   = ROW
binlog_row_image = FULL
```

The simplicity is real. The configuration is well-established, documentation is abundant, and failover behaviour is predictable. For reporting or geographic disaster recovery scenarios — where a separate analytics node (`mysql-node-03` in our schema) consumes data with an acceptable lag — it's still the right choice.

The risk, however, is structural: replication lag. Between the moment the primary commits and the moment the secondary applies the same transaction, there's a time window. Under normal conditions it's in the order of milliseconds. Under load, or with long-running transactions, it can grow to seconds or minutes. If the primary goes down during this window, data not yet replicated is lost.

For `citizen_registry` — citizens' civil registry data — this was unacceptable. Pure asynchronous replication was out of scope for the requirements.

Marco asked the right question: "What if we use async replication only for the analytics node and put something else in place for failover?" Exactly. That's what we built.

## Semi-synchronous replication: the trade-off that works

Semi-synchronous replication [1] introduces an acknowledgement mechanism: before returning control to the client, the write thread on the primary waits for at least one slave to have received and written the events to its own relay log. Not applied — just received. The distinction is subtle but important.

```bash
# Enabling semi-sync on the primary node (mysql-node-01)
# Requires the plugin to be installed

INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';

SET GLOBAL rpl_semi_sync_master_enabled = ON;
SET GLOBAL rpl_semi_sync_master_wait_point = AFTER_SYNC;
SET GLOBAL rpl_semi_sync_master_timeout = 10000; -- 10 seconds
```

```bash
# On the semi-synchronous replica node (mysql-node-02)

INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';

SET GLOBAL rpl_semi_sync_slave_enabled = ON;
```

The `rpl_semi_sync_master_wait_point = AFTER_SYNC` parameter deserves attention. It sets the wait point *after* writing to the primary's binlog but *before* committing to the storage engine. This guarantees that if the primary goes down after receiving the ACK from the slave, the slave already has the data — even if the commit on the primary wasn't completed. It's the safest configuration for RPO.

The latency impact is real and needs to be measured, not estimated. In tests on the agency's portal, the average latency of write transactions went from 2.1 ms with asynchronous replication to 14.5 ms with semi-sync active. An increase of roughly seven times in absolute terms, but in terms of user experience — counter operations that take a few seconds anyway for form completion — completely invisible.

There's a behaviour worth knowing: if no slave responds within the configured timeout (`rpl_semi_sync_master_timeout`), the primary automatically degrades to asynchronous mode. It's a safety fallback to prevent a network issue from blocking writes, but it means the semi-synchronous guarantee is not absolute. It needs to be monitored.

## MySQL Group Replication: when strong consistency has a cost

MySQL Group Replication [2] is a fundamentally different architecture — not just a different configuration. Each node participates in a Paxos-based consensus protocol: a transaction is certified by all group members before being applied. In single-primary mode, only one node accepts writes; in multi-primary mode, all nodes can write, with a conflict detection and resolution mechanism.

Consistency is strong. RPO in the event of a node failure is zero by definition, not by configuration. For systems with absolute consistency requirements and mature infrastructure teams, it's the right choice.

The problem, in this specific case, was elsewhere.

MGR has strict network requirements: low and stable latency between nodes, no packet loss, symmetric connectivity. The agency's infrastructure was hosted in a public-sector data centre with defined but not exceptional network SLAs. More importantly, the internal technical team that would have to maintain the system had experience with standard MySQL but no familiarity with managing a Paxos cluster: split-brain scenarios, quorum loss, managing members expelled from the group.

I asked Marco to estimate how long it would take to bring the internal team up to an operationally sufficient level on MGR. His answer — "months, not weeks" — was honest and correct.

An architecture that nobody knows how to maintain in production isn't a robust architecture. It's a time bomb with a timer you can't read.

## Marco's questions and the decision on the ground

It was almost eleven when we pulled things together. Marco had a sheet full of notes and a question that summed up the reasoning well: "So MGR is better on paper, but semi-sync is better for them?"

Yes. And "better" isn't relative — it's contextual to the real constraints.

The topology we proposed was this:

- `mysql-node-01`: primary node, semi-sync master
- `mysql-node-02`: semi-synchronous replica, candidate for automatic failover with ProxySQL or MySQL Router
- `mysql-node-03`: asynchronous replica, dedicated exclusively to the analytics and reporting node (reads `audit_log` and aggregates from `service_requests` without impacting the primary)

```text
                    ┌─────────────────────┐
                    │   mysql-node-01     │
                    │   (primary)         │
                    │   semi-sync master  │
                    └──────┬──────────────┘
                           │
              ┌────────────┴────────────┐
              │ semi-sync ACK           │ async (no ACK)
              ▼                         ▼
   ┌──────────────────┐      ┌──────────────────┐
   │  mysql-node-02   │      │  mysql-node-03   │
   │  (failover)      │      │  (analytics)     │
   │  semi-sync slave │      │  async replica   │
   └──────────────────┘      └──────────────────┘
```

RPO for `citizen_registry` and `service_requests` was guaranteed at zero for transactions confirmed in semi-sync. The analytics node absorbed the heavy read workload without touching the primary. Operational complexity was manageable with the team's existing skills.

It wasn't the most elegant solution on the whiteboard. It was the right solution for that context.

## The table the morning after

The meeting lasted an hour and a half. On the other side of the table were the agency's IT manager, a technical officer, and a representative from the vendor managing the infrastructure.

We presented the technical part at two levels. For the IT manager: "With this configuration, if the main server goes down, the backup server already has all the confirmed data. Service recovery time depends on the failover procedure, not on data loss — because there is no data loss." For the technical officer, who had a more operational background: we showed the configuration parameters, the measured latency values, and the expected behaviour in the event of a semi-sync timeout.

The most interesting question came from the vendor: "Why not Group Replication? It's the current standard." The answer was already in our document: "MGR is the standard for teams with distributed cluster experience and network infrastructure certified to those requirements. For this context, semi-synchronous replication offers the same RPO guarantees on critical transactions with an operational complexity the team can manage independently."

No substantive objections. The architecture was approved.

## What stays in Marco's notebook

On the way back, Marco asked me whether we should have pushed harder for MGR — whether we had "sold" an inferior solution for the sake of convenience.

The answer is no, and the reasoning is worth pinning down.

A database architecture isn't evaluated in isolation. It's evaluated in the context of the team that will maintain it, the infrastructure it runs on, the real business requirements, and the organisation's capacity to respond to an incident at three in the morning. MGR with an untrained team isn't high availability — it's high complexity without the skills to manage it.

Semi-synchronous replication, correctly configured with `AFTER_SYNC` and a dedicated failover node, covers the zero-RPO requirement for critical transactions. The asynchronous node separates the analytics workload without impacting writes. The topology is documentable, testable, and the internal team can learn to manage it in weeks, not months.

Marco wrote in his notebook: "The right complexity is the complexity you can maintain." It's not something I said — he came up with it himself, and it describes well the criterion we used.

The following week he sent a message: he had replicated the configuration in a test environment and was experimenting with semi-sync timeouts to understand the degradation behaviour in asynchronous mode. That's the knowledge transfer that matters — not the meeting, but what happens after.

## Official sources

1. MySQL 8.0 Reference Manual — [Semi-Synchronous Replication](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html) — covers `rpl_semi_sync_master_enabled`, `rpl_semi_sync_master_wait_point`, fallback behaviour to asynchronous mode
2. MySQL 8.0 Reference Manual — [Group Replication](https://dev.mysql.com/doc/refman/8.0/en/group-replication.html) — covers Paxos architecture, single-primary and multi-primary modes, network requirements
3. MySQL 8.0 Reference Manual — [Binary Log Options and Variables](https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html) — covers `binlog_format`, `binlog_row_image`, basic replication configuration
4. Percona Database Performance Blog — [MySQL Replication Best Practices](https://www.percona.com/blog/) — `<TODO: scout specific article on semi-sync tuning and failover best practices>`

## Glossary
- **[Binlog](/en/glossary/binlog/)** (MySQL) — Binary Log: sequential log file that tracks all structural and data changes executed on a MySQL instance. It is the fundamental mechanism underpinning replication and the starting point for point-in-time disaster recovery.

- **[RPO](/en/glossary/rpo/)** (Recovery Point Objective) — Disaster recovery metric that defines the maximum tolerable amount of data that can be lost following a failure, expressed in units of time. An RPO of zero means no loss of confirmed data.

- **[Semi-synchronous replication](/en/glossary/semi-synchronous-replication/)** (MySQL) — Replication mode in which the write thread on the primary node waits for a receipt acknowledgement (ACK) from at least one slave before completing the commit. Guarantees that data confirmed to the client is already present on at least two nodes.

- **[Paxos](/en/glossary/relay-log/)** (Distributed Systems) — Family of protocols for achieving distributed consensus across a network of potentially unreliable nodes. Used as the foundation of MySQL Group Replication to certify transactions among all group members before application.

- **[Relay log](/en/glossary/binlog/)** (MySQL) — Log file on the replica node that stores events received from the primary's binlog before they are applied to the local storage engine. In semi-synchronous replication, the ACK is sent to the primary after writing to the relay log, not after application.
