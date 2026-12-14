---
categories:
- mysql
date: '2026-12-15'
description: 'Come scegliere la topologia di replica MySQL per un sistema critico
  in produzione: analisi comparativa di asincrona, semi-sincrona e Group Replication
  con un caso reale in ambito PA.'
draft: false
image: replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication.cover.jpg
seoTitle: 'Replica MySQL: asincrona, semi-sincrona o Group Replication?'
tags:
- mysql
- replication
- high-availability
- group-replication
- semi-sync
title: 'Replica MySQL in produzione: asincrona, semi-sincrona o Group Replication?'
translationKey: replica_mysql_in_produzione_asincrona_semi_sincrona_o_group_replication
webo_generated_at: 2026-12-14
webo_status: scheduled
---

## La telefonata del tardo pomeriggio

Erano quasi le sei quando è arrivata la chiamata. Il capo, diretto come sempre: "Domani mattina alle nove abbiamo una riunione con l'ente. Vogliono capire come garantire la continuità del portale istituzionale. Preparati qualcosa di solido sulla replica MySQL."

Avevo Marco seduto di fronte a me — un collega junior che sarebbe venuto in riunione. L'ho guardato, lui ha alzato gli occhi dal monitor, e abbiamo capito entrambi che la serata sarebbe andata in una direzione precisa.

Il portale in questione eroga servizi ai cittadini: pratiche anagrafiche, richieste di servizio, accesso a documenti. Un'interruzione non è un disagio tecnico da gestire in silenzio — è una notizia. Il database sottostante gira su MySQL 8.0, con un carico prevalentemente in lettura e finestre di scrittura concentrate nelle ore di punta degli sportelli. L'ente aveva già subito un'interruzione di qualche ora qualche mese prima, non per un guasto del database in sé, ma per un problema di failover mal configurato. Adesso volevano garanzie architetturali, non rassicurazioni verbali.

La domanda tecnica era chiara: quale topologia di replica adottare? Replica asincrona, semi-sincrona, o MySQL Group Replication? Ognuna ha un profilo di compromessi diverso, e scegliere quella sbagliata avrebbe significato o sovra-ingegnerizzare un sistema che il team dell'ente non avrebbe saputo manutenere, o sotto-proteggerlo con un'architettura che non reggeva ai requisiti di continuità dichiarati.

Ho aperto un documento vuoto e ho detto a Marco: "Partiamo dai requisiti, non dalla tecnologia."

## Leggere il carico prima di scegliere l'architettura

Prima di toccare qualsiasi parametro di configurazione, abbiamo passato una mezz'ora a costruire il profilo di carico reale del sistema. È un passaggio che si salta spesso quando c'è fretta, e quasi sempre se ne paga il prezzo dopo.

Il portale aveva un pattern di accesso prevedibile: letture distribuite nell'arco della giornata lavorativa, scritture concentrate tra le 8:30 e le 12:30 quando gli sportelli fisici sono aperti. Il database `public_portal` conteneva tre tabelle principali: `citizen_registry` (dati anagrafici, aggiornamenti frequenti ma a bassa concorrenza), `service_requests` (inserimenti continui durante le ore di sportello, letture distribuite) e `audit_log` (insert-only, volume alto, nessuna lettura in produzione).

Il rapporto letture/scritture era circa 85/15 nelle ore normali, con picchi di scrittura che portavano il rapporto a 60/40 durante le finestre di sportello. Un sistema orientato alle letture, ma con una componente di scrittura che non si poteva ignorare — soprattutto per `citizen_registry`, dove la coerenza dei dati anagrafici era un requisito esplicito del cliente.

Il parametro critico era il RPO: quanto dato potevano permettersi di perdere in caso di guasto del nodo primario? La risposta dell'ente, dopo qualche discussione, era stata netta: zero per le transazioni su `citizen_registry`, qualche secondo di tolleranza per `service_requests`, e nessun vincolo stringente per `audit_log`.

Con questo quadro in mano, abbiamo potuto valutare le tre opzioni in modo strutturato.

## Replica asincrona: semplice, robusta, con un rischio che va capito

La replica asincrona è il modello di default di MySQL. Il nodo primario scrive sul binlog [3], il thread di replica sul nodo secondario legge e applica gli eventi in modo indipendente. Il primario non aspetta nessuna conferma: commit avvenuto, risposta al client, fine.

```bash
# Configurazione base binlog sul nodo primario
# /etc/mysql/mysql.conf.d/mysqld.cnf

[mysqld]
server_id       = 1
log_bin         = /var/log/mysql/mysql-bin.log
binlog_format   = ROW
binlog_row_image = FULL
```

La semplicità è reale. La configurazione è consolidata, la documentazione è abbondante, il comportamento in caso di failover è prevedibile. Per scenari di reporting o disaster recovery geografico — dove un nodo di analytics separato (`mysql-node-03` nel nostro schema) consuma dati con un lag accettabile — è ancora la scelta giusta.

Il rischio, però, è strutturale: il lag di replica. Tra il momento in cui il primario esegue il commit e il momento in cui il secondario applica la stessa transazione, esiste una finestra temporale. In condizioni normali è nell'ordine dei millisecondi. Sotto carico, o in presenza di transazioni lunghe, può crescere fino a secondi o minuti. Se il primario cade durante questa finestra, i dati non ancora replicati sono persi.

Per `citizen_registry` — dati anagrafici di cittadini — questo era inaccettabile. La replica asincrona pura era fuori dai requisiti.

Marco ha fatto la domanda giusta: "E se usiamo la replica asincrona solo per il nodo di analytics e mettiamo qualcos'altro per il failover?" Esatto. È quello che abbiamo costruito.

## Replica semi-sincrona: il compromesso che funziona

La replica semi-sincrona [1] introduce un meccanismo di acknowledgement: prima di restituire il controllo al client, il thread di scrittura sul primario attende che almeno uno slave abbia ricevuto e scritto gli eventi nel proprio relay log. Non che li abbia applicati — solo ricevuti. La differenza è sottile ma importante.

```bash
# Abilitazione semi-sync sul nodo primario (mysql-node-01)
# Richiede il plugin installato

INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';

SET GLOBAL rpl_semi_sync_master_enabled = ON;
SET GLOBAL rpl_semi_sync_master_wait_point = AFTER_SYNC;
SET GLOBAL rpl_semi_sync_master_timeout = 10000; -- 10 secondi
```

```bash
# Sul nodo replica semi-sincrona (mysql-node-02)

INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';

SET GLOBAL rpl_semi_sync_slave_enabled = ON;
```

Il parametro `rpl_semi_sync_master_wait_point = AFTER_SYNC` merita attenzione. Imposta il punto di attesa *dopo* la scrittura sul binlog del primario ma *prima* del commit nel motore di storage. Questo garantisce che, se il primario cade dopo aver ricevuto l'ACK dallo slave, lo slave ha già i dati — anche se il commit sul primario non è stato completato. È la configurazione più sicura per il RPO.

L'impatto sulla latenza è reale e va misurato, non stimato. Nei test sul portale dell'ente, la latenza media delle transazioni di scrittura è passata da 2,1 ms con replica asincrona a 14,5 ms con semi-sincrona attiva. Un aumento di circa sette volte in valore assoluto, ma in termini di esperienza utente — operazioni di sportello che durano comunque qualche secondo per la compilazione dei form — completamente invisibile.

C'è un comportamento da conoscere: se nessuno slave risponde entro il timeout configurato (`rpl_semi_sync_master_timeout`), il primario degrada automaticamente in modalità asincrona. È un fallback di sicurezza per evitare che un problema di rete blocchi le scritture, ma significa che la garanzia semi-sincrona non è assoluta. Va monitorato.

## MySQL Group Replication: quando la consistenza forte ha un costo

MySQL Group Replication [2] è un'architettura diversa per natura, non solo per configurazione. Ogni nodo partecipa a un protocollo di consenso basato su Paxos: una transazione viene certificata da tutti i membri del gruppo prima di essere applicata. In modalità single-primary, un solo nodo accetta scritture; in modalità multi-primary, tutti i nodi possono scrivere, con un meccanismo di rilevamento e risoluzione dei conflitti.

La consistenza è forte. Il RPO in caso di guasto di un nodo è zero per definizione, non per configurazione. Per sistemi con requisiti di coerenza assoluta e team infrastrutturali maturi, è la scelta corretta.

Il problema, in questo caso specifico, era altrove.

MGR ha requisiti di rete stringenti: latenza bassa e stabile tra i nodi, nessuna perdita di pacchetti, connettività simmetrica. L'infrastruttura dell'ente era ospitata in un data center della PA con SLA di rete definiti ma non eccezionali. Soprattutto, il team tecnico interno che avrebbe dovuto manutenere il sistema aveva esperienza con MySQL standard ma nessuna familiarità con la gestione di un cluster Paxos: split-brain, quorum loss, gestione dei membri espulsi dal gruppo.

Ho chiesto a Marco di stimare quanto tempo ci sarebbe voluto per formare il team interno su MGR a un livello operativo sufficiente. La sua risposta — "mesi, non settimane" — era onesta e corretta.

Un'architettura che nessuno sa manutenere in produzione non è un'architettura robusta. È una bomba a orologeria con un timer che non sai leggere.

## Le domande di Marco e la scelta sul campo

Erano quasi le undici quando abbiamo tirato le fila. Marco aveva un foglio pieno di appunti e una domanda che riassumeva bene il ragionamento: "Quindi MGR è meglio sulla carta, ma semi-sincrona è meglio per loro?"

Sì. E il "meglio" non è relativo — è contestuale ai vincoli reali.

La topologia che abbiamo proposto era questa:

- `mysql-node-01`: nodo primario, semi-sync master
- `mysql-node-02`: replica semi-sincrona, candidata al failover automatico con ProxySQL o MySQL Router
- `mysql-node-03`: replica asincrona, dedicata esclusivamente al nodo di analytics e reporting (legge `audit_log` e aggregati di `service_requests` senza impattare il primario)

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

Il RPO per `citizen_registry` e `service_requests` era garantito a zero per le transazioni confermate in semi-sync. Il nodo di analytics assorbiva il carico di lettura pesante senza toccare il primario. La complessità operativa era gestibile con le competenze esistenti del team.

Non era la soluzione più elegante sulla lavagna. Era la soluzione giusta per quel contesto.

## Il tavolo della mattina dopo

La riunione è durata un'ora e mezza. Dall'altra parte del tavolo c'erano il responsabile IT dell'ente, un funzionario tecnico e un rappresentante del fornitore che gestiva l'infrastruttura.

La parte tecnica l'abbiamo presentata in due livelli. Per il responsabile IT: "Con questa configurazione, se il server principale cade, il server di backup ha già tutti i dati confermati. Il tempo di ripristino del servizio dipende dalla procedura di failover, non dalla perdita di dati — perché i dati non si perdono." Per il funzionario tecnico, che aveva un background più operativo: abbiamo mostrato i parametri di configurazione, i valori di latenza misurati, e il comportamento atteso in caso di timeout semi-sync.

La domanda più interessante è arrivata dal fornitore: "Perché non Group Replication? È lo standard attuale." La risposta era già nel nostro documento: "MGR è lo standard per team con esperienza di cluster distribuiti e infrastrutture di rete certificate per quei requisiti. Per questo contesto, la semi-sincrona offre le stesse garanzie di RPO sulle transazioni critiche con una complessità operativa che il team può gestire autonomamente."

Nessuna obiezione sostanziale. L'architettura è stata approvata.

## Quello che resta sul quaderno di Marco

Sulla strada del ritorno, Marco mi ha chiesto se avremmo dovuto spingere di più per MGR — se avessimo "venduto" una soluzione inferiore per comodità.

La risposta è no, e il ragionamento vale la pena fissarlo.

Un'architettura di database non si valuta in isolamento. Si valuta nel contesto del team che la manuterrà, dell'infrastruttura su cui gira, dei requisiti reali del business e della capacità dell'organizzazione di rispondere a un incidente alle tre di notte. MGR con un team non formato non è alta disponibilità — è alta complessità senza le competenze per gestirla.

La replica semi-sincrona, configurata correttamente con `AFTER_SYNC` e un nodo di failover dedicato, copre il requisito di RPO zero per le transazioni critiche. Il nodo asincrono separa il carico di analytics senza impattare le scritture. La topologia è documentabile, testabile, e il team interno può imparare a gestirla in settimane, non mesi.

Marco ha scritto sul suo quaderno: "La complessità giusta è quella che puoi manutenere." Non è una frase mia — l'ha tirata fuori lui, e descrive bene il criterio che abbiamo usato.

La settimana dopo ci ha mandato un messaggio: aveva replicato la configurazione in un ambiente di test e stava sperimentando con i timeout semi-sync per capire il comportamento di degradazione in asincrono. Questo è il trasferimento di conoscenza che vale — non la riunione, ma quello che succede dopo.

## Fonti ufficiali

1. MySQL 8.0 Reference Manual — [Semi-Synchronous Replication](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html) — copre `rpl_semi_sync_master_enabled`, `rpl_semi_sync_master_wait_point`, comportamento di fallback in asincrono
2. MySQL 8.0 Reference Manual — [Group Replication](https://dev.mysql.com/doc/refman/8.0/en/group-replication.html) — copre architettura Paxos, modalità single-primary e multi-primary, requisiti di rete
3. MySQL 8.0 Reference Manual — [Binary Log Options and Variables](https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html) — copre `binlog_format`, `binlog_row_image`, configurazione base replica
4. Percona Database Performance Blog — [MySQL Replication Best Practices](https://www.percona.com/blog/) — `<TODO: scout articolo specifico su semi-sync tuning e failover best practices>`

## Glossario
- **[Binlog](/it/glossary/binlog/)** (MySQL) — Binary Log: file di registro sequenziale che traccia tutte le modifiche strutturali e dei dati eseguite su un'istanza MySQL. È il meccanismo fondamentale su cui si basa la replica e costituisce il punto di partenza per il disaster recovery point-in-time.

- **[RPO](/it/glossary/rpo/)** (Recovery Point Objective) — Metrica di disaster recovery che definisce la quantità massima di dati tollerabile che può andare persa a seguito di un guasto, espressa in unità di tempo. Un RPO di zero significa nessuna perdita di dati confermati.

- **[Semi-synchronous replication](/it/glossary/semi-synchronous-replication/)** (MySQL) — Modalità di replica in cui il thread di scrittura sul nodo primario attende la conferma di ricezione (ACK) da almeno uno slave prima di completare il commit. Garantisce che i dati confermati al client siano già presenti su almeno due nodi.

- **[Paxos](/it/glossary/relay-log/)** (Distributed Systems) — Famiglia di protocolli per il raggiungimento del consenso distribuito in una rete di nodi potenzialmente inaffidabili. Utilizzato alla base di MySQL Group Replication per certificare le transazioni tra tutti i membri del gruppo prima dell'applicazione.

- **[Relay log](/it/glossary/binlog/)** (MySQL) — File di log sul nodo replica che memorizza gli eventi ricevuti dal binlog del primario prima che vengano applicati al motore di storage locale. Nella semi-sincrona, l'ACK viene inviato al primario dopo la scrittura nel relay log, non dopo l'applicazione.
