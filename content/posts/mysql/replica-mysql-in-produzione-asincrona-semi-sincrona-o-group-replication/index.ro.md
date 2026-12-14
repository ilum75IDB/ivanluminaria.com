---
categories:
- mysql
date: '2026-12-15'
description: 'Cum alegi topologia de replicare MySQL pentru un sistem critic în producție:
  analiză comparativă cu un caz real din sectorul administrației publice.'
draft: false
image: replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication.cover.jpg
seoTitle: 'Replicare MySQL: asincronă, semi-sincronă sau Group Replication?'
tags:
- mysql
- replication
- high-availability
- group-replication
- semi-sync
title: 'Apelul de la sfârșitul după-amiezii: replica MySQL asincrona, semi-sincronă
  sau Group Replication?'
translationKey: replica_mysql_in_produzione_asincrona_semi_sincrona_o_group_replication
webo_generated_at: 2026-12-14
webo_status: scheduled
---

## Apelul de la sfârșitul după-amiezii

Era aproape șase când a venit apelul. Șeful, direct ca întotdeauna: „Mâine dimineață la nouă avem o întâlnire cu instituția. Vor să înțeleagă cum să garanteze continuitatea portalului instituțional. Pregătește ceva solid despre replicarea MySQL."

Îl aveam pe Marco în față — un coleg junior care urma să vină la întâlnire. L-am privit, el și-a ridicat ochii de pe monitor, și am înțeles amândoi că seara o să meargă într-o direcție precisă.

Portalul în cauză furnizează servicii cetățenilor: evidență demografică, cereri de servicii, acces la documente. O întrerupere nu e un inconvenient tehnic de gestionat în liniște — e o știre. Baza de date rulează pe MySQL 8.0, cu un trafic predominant de citire și ferestre de scriere concentrate în orele de vârf ale ghișeelor. Instituția mai suferise o întrerupere de câteva ore cu câteva luni în urmă, nu din cauza unei defecțiuni a bazei de date în sine, ci a unui failover prost configurat. Acum voiau garanții arhitecturale, nu asigurări verbale.

Întrebarea tehnică era clară: ce topologie de replicare să adoptăm? Replicare asincronă, semi-sincronă sau MySQL Group Replication? Fiecare are un profil de compromisuri diferit, iar alegerea greșită ar fi însemnat fie supra-inginerie pentru un sistem pe care echipa instituției nu l-ar fi știut întreține, fie sub-protecție cu o arhitectură care nu ținea față de cerințele de continuitate declarate.

Am deschis un document gol și i-am spus lui Marco: „Pornim de la cerințe, nu de la tehnologie."

## Citește traficul înainte să alegi arhitectura

Înainte de a atinge vreun parametru de configurare, am petrecut o jumătate de oră construind profilul real de trafic al sistemului. E un pas care se sare adesea când e grabă, și aproape întotdeauna se plătește mai târziu.

Portalul avea un pattern de acces previzibil: citiri distribuite pe parcursul zilei de lucru, scrieri concentrate între 8:30 și 12:30 când ghișeele fizice sunt deschise. Baza de date `public_portal` conținea trei tabele principale: `citizen_registry` (date demografice, actualizări frecvente dar cu concurență redusă), `service_requests` (inserări continue în orele de ghișeu, citiri distribuite) și `audit_log` (insert-only, volum mare, nicio citire în producție).

Raportul citiri/scrieri era aproximativ 85/15 în orele normale, cu vârfuri de scriere care aduceau raportul la 60/40 în ferestrele de ghișeu. Un sistem orientat spre citire, dar cu o componentă de scriere care nu putea fi ignorată — mai ales pentru `citizen_registry`, unde consistența datelor demografice era o cerință explicită a clientului.

Parametrul critic era RPO-ul: câte date își puteau permite să piardă în cazul unui defect al nodului primar? Răspunsul instituției, după câteva discuții, fusese ferm: zero pentru tranzacțiile pe `citizen_registry`, câteva secunde de toleranță pentru `service_requests`, și nicio constrângere strictă pentru `audit_log`.

Cu această imagine în mână, am putut evalua cele trei opțiuni în mod structurat.

## Replicarea asincronă: simplă, robustă, cu un risc de înțeles

Replicarea asincronă este modelul implicit al MySQL. Nodul primar scrie în binlog [3], thread-ul de replicare de pe nodul secundar citește și aplică evenimentele independent. Primarul nu așteaptă nicio confirmare: commit efectuat, răspuns la client, gata.

```bash
# Configurare de bază binlog pe nodul primar
# /etc/mysql/mysql.conf.d/mysqld.cnf

[mysqld]
server_id       = 1
log_bin         = /var/log/mysql/mysql-bin.log
binlog_format   = ROW
binlog_row_image = FULL
```

Simplitatea e reală. Configurarea e consolidată, documentația e abundentă, comportamentul în caz de failover e previzibil. Pentru scenarii de raportare sau disaster recovery geografic — unde un nod de analytics separat (`mysql-node-03` în schema noastră) consumă date cu un lag acceptabil — rămâne alegerea corectă.

Riscul, însă, e structural: lag-ul de replicare. Între momentul în care primarul execută commit-ul și momentul în care secundarul aplică aceeași tranzacție, există o fereastră temporală. În condiții normale e de ordinul milisecundelor. Sub sarcină, sau în prezența unor tranzacții lungi, poate crește până la secunde sau minute. Dacă primarul cade în această fereastră, datele nereiplicate sunt pierdute.

Pentru `citizen_registry` — date demografice ale cetățenilor — asta era inacceptabil. Replicarea asincronă pură era în afara cerințelor.

Marco a pus întrebarea potrivită: „Și dacă folosim replicarea asincronă doar pentru nodul de analytics și punem altceva pentru failover?" Exact. Asta am construit.

## Replicarea semi-sincronă: compromisul care funcționează

Replicarea semi-sincronă [1] introduce un mecanism de acknowledgement: înainte de a returna controlul clientului, thread-ul de scriere de pe primar așteaptă ca cel puțin un slave să fi primit și scris evenimentele în propriul relay log. Nu să le fi aplicat — doar primit. Diferența e subtilă, dar importantă.

```bash
# Activare semi-sync pe nodul primar (mysql-node-01)
# Necesită plugin-ul instalat

INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';

SET GLOBAL rpl_semi_sync_master_enabled = ON;
SET GLOBAL rpl_semi_sync_master_wait_point = AFTER_SYNC;
SET GLOBAL rpl_semi_sync_master_timeout = 10000; -- 10 secunde
```

```bash
# Pe nodul replica semi-sincronă (mysql-node-02)

INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';

SET GLOBAL rpl_semi_sync_slave_enabled = ON;
```

Parametrul `rpl_semi_sync_master_wait_point = AFTER_SYNC` merită atenție. Setează punctul de așteptare *după* scrierea în binlog-ul primarului, dar *înainte* de commit în motorul de stocare. Asta garantează că, dacă primarul cade după ce a primit ACK-ul de la slave, slave-ul are deja datele — chiar dacă commit-ul pe primar nu a fost finalizat. E configurația cea mai sigură pentru RPO.

Impactul asupra latenței e real și trebuie măsurat, nu estimat. În testele pe portalul instituției, latența medie a tranzacțiilor de scriere a trecut de la 2,1 ms cu replicare asincronă la 14,5 ms cu semi-sincronă activă. O creștere de aproximativ șapte ori în valoare absolută, dar din perspectiva experienței utilizatorului — operațiuni de ghișeu care durează oricum câteva secunde pentru completarea formularelor — complet invizibilă.

Există un comportament de știut: dacă niciun slave nu răspunde în intervalul de timeout configurat (`rpl_semi_sync_master_timeout`), primarul degradează automat în modul asincron. E un fallback de siguranță pentru a evita ca o problemă de rețea să blocheze scrierile, dar înseamnă că garanția semi-sincronă nu e absolută. Trebuie monitorizat.

## MySQL Group Replication: când consistența puternică are un cost

MySQL Group Replication [2] e o arhitectură diferită prin natură, nu doar prin configurare. Fiecare nod participă la un protocol de consens bazat pe Paxos: o tranzacție este certificată de toți membrii grupului înainte de a fi aplicată. În modul single-primary, un singur nod acceptă scrieri; în modul multi-primary, toți nodurile pot scrie, cu un mecanism de detectare și rezolvare a conflictelor.

Consistența e puternică. RPO-ul în cazul defectării unui nod e zero prin definiție, nu prin configurare. Pentru sisteme cu cerințe de coerență absolută și echipe infrastructurale mature, e alegerea corectă.

Problema, în acest caz specific, era în altă parte.

MGR are cerințe stricte de rețea: latență scăzută și stabilă între noduri, nicio pierdere de pachete, conectivitate simetrică. Infrastructura instituției era găzduită într-un data center al administrației publice cu SLA-uri de rețea definite, dar nu excepționale. Mai ales, echipa tehnică internă care ar fi trebuit să întrețină sistemul avea experiență cu MySQL standard, dar nicio familiaritate cu gestionarea unui cluster Paxos: split-brain, quorum loss, gestionarea membrilor expulzați din grup.

L-am rugat pe Marco să estimeze cât timp ar fi nevoie pentru a forma echipa internă pe MGR la un nivel operațional suficient. Răspunsul lui — „luni, nu săptămâni" — era sincer și corect.

O arhitectură pe care nimeni nu știe să o întrețină în producție nu e o arhitectură robustă. E o bombă cu ceas cu un timer pe care nu știi să-l citești.

## Întrebările lui Marco și alegerea pe teren

Era aproape unsprezece când am tras concluziile. Marco avea o foaie plină de notițe și o întrebare care rezuma bine raționamentul: „Deci MGR e mai bun pe hârtie, dar semi-sincronă e mai bună pentru ei?"

Da. Și „mai bun" nu e relativ — e contextual față de constrângerile reale.

Topologia pe care am propus-o era aceasta:

- `mysql-node-01`: nod primar, semi-sync master
- `mysql-node-02`: replică semi-sincronă, candidat la failover automat cu ProxySQL sau MySQL Router
- `mysql-node-03`: replică asincronă, dedicată exclusiv nodului de analytics și raportare (citește `audit_log` și agregate din `service_requests` fără a impacta primarul)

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

RPO-ul pentru `citizen_registry` și `service_requests` era garantat la zero pentru tranzacțiile confirmate în semi-sync. Nodul de analytics absorba sarcina grea de citire fără a atinge primarul. Complexitatea operațională era gestionabilă cu competențele existente ale echipei.

Nu era soluția cea mai elegantă pe tablă. Era soluția potrivită pentru acel context.

## Masa de dimineață

Întâlnirea a durat o oră și jumătate. De cealaltă parte a mesei se aflau responsabilul IT al instituției, un funcționar tehnic și un reprezentant al furnizorului care gestiona infrastructura.

Partea tehnică am prezentat-o pe două niveluri. Pentru responsabilul IT: „Cu această configurare, dacă serverul principal cade, serverul de backup are deja toate datele confirmate. Timpul de restaurare a serviciului depinde de procedura de failover, nu de pierderea de date — pentru că datele nu se pierd." Pentru funcționarul tehnic, care avea un background mai operațional: am arătat parametrii de configurare, valorile de latență măsurate și comportamentul așteptat în caz de timeout semi-sync.

Cea mai interesantă întrebare a venit de la furnizor: „De ce nu Group Replication? E standardul actual." Răspunsul era deja în documentul nostru: „MGR e standardul pentru echipe cu experiență în clustere distribuite și infrastructuri de rețea certificate pentru acele cerințe. Pentru acest context, semi-sincronă oferă aceleași garanții de RPO pe tranzacțiile critice, cu o complexitate operațională pe care echipa o poate gestiona autonom."

Nicio obiecție substanțială. Arhitectura a fost aprobată.

## Ce rămâne în caietul lui Marco

Pe drumul de întoarcere, Marco m-a întrebat dacă ar fi trebuit să insistăm mai mult pentru MGR — dacă am fi „vândut" o soluție inferioară din comoditate.

Răspunsul e nu, și raționamentul merită fixat.

O arhitectură de baze de date nu se evaluează în izolare. Se evaluează în contextul echipei care o va întreține, al infrastructurii pe care rulează, al cerințelor reale ale business-ului și al capacității organizației de a răspunde la un incident la trei noaptea. MGR cu o echipă neformată nu înseamnă înaltă disponibilitate — înseamnă complexitate ridicată fără competențele necesare pentru a o gestiona.

Replicarea semi-sincronă, configurată corect cu `AFTER_SYNC` și un nod de failover dedicat, acoperă cerința de RPO zero pentru tranzacțiile critice. Nodul asincron separă sarcina de analytics fără a impacta scrierile. Topologia e documentabilă, testabilă, iar echipa internă poate învăța să o gestioneze în săptămâni, nu luni.

Marco a scris în caietul lui: „Complexitatea potrivită e cea pe care o poți întreține." Nu e o frază de-a mea — a scos-o el, și descrie bine criteriul pe care l-am folosit.

Săptămâna următoare ne-a trimis un mesaj: replicase configurația într-un mediu de test și experimenta cu timeout-urile semi-sync pentru a înțelege comportamentul de degradare în asincron. Ăsta e transferul de cunoaștere care contează — nu întâlnirea, ci ce se întâmplă după.

## Surse oficiale

1. MySQL 8.0 Reference Manual — [Semi-Synchronous Replication](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html) — acoperă `rpl_semi_sync_master_enabled`, `rpl_semi_sync_master_wait_point`, comportamentul de fallback în asincron
2. MySQL 8.0 Reference Manual — [Group Replication](https://dev.mysql.com/doc/refman/8.0/en/group-replication.html) — acoperă arhitectura Paxos, modurile single-primary și multi-primary, cerințe de rețea
3. MySQL 8.0 Reference Manual — [Binary Log Options and Variables](https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html) — acoperă `binlog_format`, `binlog_row_image`, configurare de bază replicare
4. Percona Database Performance Blog — [MySQL Replication Best Practices](https://www.percona.com/blog/) — `<TODO: scout articol specific despre semi-sync tuning și failover best practices>`

## Glosar
- **[Binlog](/ro/glossary/binlog/)** (MySQL) — Binary Log: fișier de jurnal secvențial care înregistrează toate modificările structurale și de date executate pe o instanță MySQL. Este mecanismul fundamental pe care se bazează replicarea și constituie punctul de plecare pentru disaster recovery point-in-time.

- **[RPO](/ro/glossary/rpo/)** (Recovery Point Objective) — Metrică de disaster recovery care definește cantitatea maximă tolerabilă de date ce poate fi pierdută în urma unui defect, exprimată în unități de timp. Un RPO de zero înseamnă nicio pierdere de date confirmate.

- **[Semi-synchronous replication](/ro/glossary/semi-synchronous-replication/)** (MySQL) — Mod de replicare în care thread-ul de scriere de pe nodul primar așteaptă confirmarea de recepție (ACK) de la cel puțin un slave înainte de a finaliza commit-ul. Garantează că datele confirmate clientului sunt deja prezente pe cel puțin două noduri.

- **[Paxos](/ro/glossary/relay-log/)** (Distributed Systems) — Familie de protocoale pentru atingerea consensului distribuit într-o rețea de noduri potențial nesigure. Utilizat la baza MySQL Group Replication pentru a certifica tranzacțiile între toți membrii grupului înainte de aplicare.

- **[Relay log](/ro/glossary/binlog/)** (MySQL) — Fișier de jurnal pe nodul replică care stochează evenimentele primite din binlog-ul primarului înainte ca acestea să fie aplicate motorului de stocare local. În semi-sincronă, ACK-ul este trimis primarului după scrierea în relay log, nu după aplicare.
