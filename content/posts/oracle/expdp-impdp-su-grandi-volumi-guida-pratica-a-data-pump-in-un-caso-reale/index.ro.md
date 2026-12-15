---
categories:
- oracle
date: '2026-12-22'
description: 'Cum muți o tabelă de 800 GB între instanțe Oracle izolate cu expdp/impdp:
  directory object, paralelism, remap și monitorizarea job-ului în producție.'
draft: false
image: expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale.cover.jpg
seoTitle: 'Oracle Data Pump: migrare 800 GB fără DB link'
tags:
- oracle
- data-pump
- migration
- expdp-impdp
- performance
title: 'Apelul de la mijlocul după-amiezii: cum am mutat 800 GB cu Oracle Data Pump'
translationKey: expdp_impdp_su_grandi_volumi_guida_pratica_a_data_pump_in_un_caso_reale
webo_generated_at: 2026-12-15
webo_status: scheduled
---

## Apelul de la mijlocul după-amiezii

Era mijlocul după-amiezii când a sunat Roberto. Nu era în panică — Roberto nu e genul — dar avea în voce tonul cuiva care știe exact că se află în afara zonei lui de confort și are nevoie de un punct de referință precis, nu de reasigurări vagi.

Era în deplasare la un mare grup de asigurări, singur, în fața unei situații care nu intra în repertoriul lui obișnuit: să mute o tabelă de aproximativ 800 GB dintr-o instanță Oracle în alta, pe un server fizic separat. Zero database link-uri configurabile între cele două instanțe — infrastructura companiei prevedea servere Oracle izolate din motive de securitate și segmentare de rețea — iar fereastra de mentenanță era deja deschisă.

De îndată ce am auzit combinația de constrângeri — 800 GB, niciun DB link, sisteme deconectate — răspunsul a venit de la sine: Oracle Data Pump. Nu a fost o intuiție strălucitoare. E pattern-ul pe care îl recunoști după ce l-ai întâlnit de suficiente ori: când volumele sunt masive și sistemele sunt separate, `expdp` și `impdp` sunt instrumentul nativ proiectat exact pentru asta.

I-am spus lui Roberto să deschidă o sesiune pe serverul sursă și am început.

## De ce `exp`/`imp` nu mai țin la volume mari

Înainte de a intra în detaliile operaționale, merită explicat de ce nu se mai folosește vechiul binom `exp`/`imp` pe volume de acest tip — și de ce Data Pump nu este pur și simplu o versiune actualizată a acelorași instrumente.

Vechiul `exp` era un proces client-side: citea datele din baza de date prin conexiunea SQL*Net și le scria în fișiere locale pe client. Pe tabele mici funcționa. Pe 800 GB, acea arhitectură devine imediat un bottleneck: tot traficul trece prin layer-ul de rețea client-server, procesul este single-threaded și nu există nicio modalitate nativă de a paraleliza munca.

Data Pump este arhitectural diferit [1]. Procesul rulează integral pe server: `expdp` și `impdp` sunt interfețe care invocă un job Oracle ce se execută direct pe serverul bazei de date, citește și scrie pe path-uri din filesystem-ul local al serverului și poate distribui munca pe mai mulți worker-i paraleli. Fișierul de dump nu trece niciodată prin client. Asta schimbă complet performanța pe volume masive.

O altă diferență relevantă: Data Pump lucrează cu un format binar proprietar Oracle, mai compact și mai rapid de scris față de formatul textual al `exp`. Și mai ales, suportă paralelismul nativ prin parametrul `PARALLEL`.

## Directory Object: prerequisitul care blochează totul

Înainte de a lansa orice comandă, există un prerequisit pe care cei care nu cunosc Data Pump tind să îl subestimeze: **directory object**-ul.

Data Pump nu scrie pe path-uri arbitrare din filesystem. Scrie pe path-uri care au fost înregistrate explicit în baza de date ca obiecte de tip `DIRECTORY`, cu permisiunile atribuite utilizatorilor care trebuie să le folosească. Este o alegere deliberată de securitate: împiedică un job de export să scrie în locații neautorizate ale serverului.

Pe serverul sursă, primul lucru de făcut este să verifici dacă există deja un directory object utilizabil sau să creezi unul:

```sql
-- Verifică directory object-urile existente
SELECT directory_name, directory_path FROM dba_directories;

-- Crearea unui nou directory object (necesită DBA sau CREATE ANY DIRECTORY)
CREATE OR REPLACE DIRECTORY dp_export_dir AS '/u04/app/oracle/admin/orcl/dpdump';

-- Atribuirea permisiunilor utilizatorului care va executa exportul
GRANT READ, WRITE ON DIRECTORY dp_export_dir TO system;
```

Path-ul fizic trebuie să existe pe filesystem-ul serverului, iar utilizatorul Oracle (de obicei `oracle` la nivel OS) trebuie să aibă permisiuni de citire și scriere pe acel director. E un punct care pare banal, dar în practică este unul dintre primele motive pentru care job-urile Data Pump eșuează la pornire cu erori de tipul `ORA-39002` sau `ORA-39070`.

Aceeași operațiune trebuie repetată pe serverul de destinație înainte de a executa importul: directory object-ul trebuie să existe acolo, să indice un path cu spațiu suficient, iar utilizatorul care va rula `impdp` trebuie să aibă permisiunile corespunzătoare.

În privința privilegiilor, utilizatorul care exportă o tabelă dintr-un alt schema are nevoie cel puțin de rolul `EXP_FULL_DATABASE`. Pentru import, `IMP_FULL_DATABASE`. Dacă se lucrează cu propriul schema, sunt suficiente permisiunile pe directory object [2].

## Parametrul `PARALLEL` și gestionarea fișierelor de dump

Cu directory object-ul configurat, Roberto era pregătit pentru comanda de export. Aici intră în joc parametrul care face diferența pe 800 GB: `PARALLEL`.

`PARALLEL=4` îi spune lui Data Pump să folosească 4 worker-i simultani pentru a citi datele și a scrie fișierele. Fiecare worker produce un fișier separat, motiv pentru care numele dumpfile-ului trebuie să conțină wildcard-ul `%U` — pe care Data Pump îl înlocuiește automat cu un număr progresiv (`01`, `02`, `03`, `04`):

```bash
expdp system/*** DIRECTORY=dp_export_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  LOGFILE=export_audit.log \
  TABLES=schema_prod.customer_audit_log \
  PARALLEL=4
```

Rezultatul este o serie de fișiere: `customer_audit_log_01.dmp`, `customer_audit_log_02.dmp`, și așa mai departe. Toate trebuie transferate pe serverul de destinație înainte de a executa importul.

Câteva considerații practice despre paralelism:

Valoarea optimă a `PARALLEL` depinde de core-urile disponibile pe server și de viteza subsistemului de I/O. A seta `PARALLEL=16` pe un server cu 4 core-uri și storage lent nu accelerează nimic — dimpotrivă, poate înrăutăți lucrurile din cauza contențiunii pe resurse. Un bun punct de plecare este jumătate din core-urile fizice disponibile, ajustat ulterior în funcție de timpii observați.

Pentru import, parametrul `PARALLEL` se folosește simetric:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  LOGFILE=import_audit.log \
  TABLES=schema_prod.customer_audit_log \
  TABLE_EXISTS_ACTION=APPEND \
  PARALLEL=4
```

Transferul fișierelor de dump între cele două servere — în acest caz prin `scp` sau un mount temporar — este singura parte a operațiunii care se desfășoară în afara Oracle. Este momentul în care se plătește costul volumului: 800 GB pe o rețea internă de 1 Gbps necesită aproximativ două ore doar pentru transfer. Cu 10 Gbps se coboară la douăzeci de minute. Merită verificată banda disponibilă înainte de a planifica fereastra de mentenanță.

## Filtre, remapare și `TABLE_EXISTS_ACTION`

În cazul lui Roberto, structura pe serverul de destinație era identică cu cea sursă, deci importul putea continua fără remapări. Dar în practica zilnică, migrările sunt rareori atât de liniare, iar Data Pump oferă un set de parametri pentru a gestiona diferențele dintre medii [2].

**`REMAP_SCHEMA`** este parametrul cel mai folosit când se mută o tabelă dintr-un schema în altul. Dacă tabela `customer_audit_log` se află în schema `PROD_OWNER` pe sursă și trebuie să ajungă în `STAGING_OWNER` pe destinație:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  REMAP_SCHEMA=PROD_OWNER:STAGING_OWNER \
  PARALLEL=4
```

**`REMAP_TABLE`** funcționează similar, dar la nivelul unei singure tabele, util când se dorește redenumirea tabelei de destinație:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  REMAP_TABLE=PROD_OWNER.customer_audit_log:STAGING_OWNER.audit_log_archive \
  PARALLEL=4
```

**`TABLE_EXISTS_ACTION`** merită atenție separată, deoarece comportamentul implicit poate surprinde. Opțiunile sunt patru:

- `SKIP` — sare peste tabelă dacă există deja (implicit)
- `APPEND` — adaugă rânduri fără a le atinge pe cele existente
- `TRUNCATE` — golește tabela înainte de a încărca
- `REPLACE` — șterge și recreează tabela, apoi încarcă

În cazul lui Roberto am folosit `APPEND` deoarece tabela de destinație exista deja ca structură goală. `TRUNCATE` ar fi fost alternativa dacă ar fi existat date de suprascris complet. `REPLACE` este opțiunea cea mai agresivă: recreează structura, deci aduce cu ea și indecși și constrângeri din dump — utilă când se dorește ca destinația să fie o copie fidelă a sursei.

**`EXCLUDE` și `INCLUDE`** servesc la filtrarea obiectelor incluse în dump. Dacă se dorește exportul doar al datelor fără indecși (pentru a-i recrea separat pe destinație, adesea mai rapid):

```bash
expdp system/*** DIRECTORY=dp_export_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  TABLES=schema_prod.customer_audit_log \
  EXCLUDE=INDEX \
  PARALLEL=4
```

## Monitorizare: ce faci când job-ul a pornit deja

Un job Data Pump pe 800 GB durează ore. Roberto lansase exportul și după patruzeci de minute voia să știe în ce punct se afla. Aici intră în joc mecanismul nativ de monitorizare.

Metoda cea mai directă este să te reconectezi la job-ul activ cu parametrul `ATTACH`. Data Pump atribuie automat un nume job-ului (vizibil în log-ul de pornire, de obicei în formatul `SYS_EXPORT_TABLE_01`), și dintr-o altă sesiune te poți atașa:

```bash
expdp system/*** ATTACH=SYS_EXPORT_TABLE_01
```

Odată intrat în consola interactivă a job-ului, comanda `STATUS` afișează starea curentă cu procentul estimat de completare și throughput-ul:

```text
Export> STATUS

Job: SYS_EXPORT_TABLE_01
  Operation: EXPORT
  Mode: TABLE
  State: EXECUTING
  Degree: 4
  Job Error Count: 0
  Dump File: /u04/app/oracle/admin/orcl/dpdump/customer_audit_log_%U.dmp
    written: 312 GB

Worker 1 Status:
  Process Name: DW00
  State: WORK WAITING

Worker 2 Status:
  Process Name: DW01
  State: EXECUTING
  Object Schema: SCHEMA_PROD
  Object Name: CUSTOMER_AUDIT_LOG
  Object Type: TABLE_EXPORT/TABLE/TABLE_DATA
  Completed Objects: 1
  Total Objects: 1
  Completed Rows: 1,847,293,041
```

Alternativ, view-ul `DBA_DATAPUMP_JOBS` permite interogarea job-urilor active direct prin SQL [3]:

```sql
SELECT job_name, operation, job_mode, state, degree
FROM dba_datapump_jobs
WHERE state = 'EXECUTING';
```

Iar `V$SESSION_LONGOPS` poate oferi o estimare a timpului rămas pentru operațiunile în curs, deși pe Data Pump estimarea este aproximativă deoarece depinde de distribuția datelor în segmente.

Dacă din orice motiv job-ul trebuie suspendat — sfârșitul ferestrei de mentenanță, necesitatea de a elibera I/O pentru alte procese — din consola interactivă comanda `STOP_JOB` suspendă execuția în mod controlat. Job-ul poate fi reluat ulterior cu `START_JOB` — Data Pump ține evidența stării și reia de la ultimul checkpoint, fără a reîncepe de la zero.

## Când importul s-a terminat

Importul pe serverul de destinație s-a încheiat fără erori. Log-ul final arăta numărul de rânduri importate, zero erori de integritate și timpul total al operațiunii — care cu 4 worker-i paraleli fusese sensibil mai mic decât ar fi necesitat o abordare serială.

Roberto a verificat numărul de rânduri din tabela de destinație comparându-l cu sursa, a controlat că indecșii fuseseră recreați corect și a închis ticket-ul.

Nu a fost nimic extraordinar în operațiunea în sine. Data Pump este un instrument matur, prezent în Oracle de aproape douăzeci de ani, proiectat exact pentru acest tip de scenariu. Valoarea apelului nu era în intuiția tehnică — era în faptul că Roberto nu a trebuit să piardă ore căutând documentație dispersată în timp ce fereastra de mentenanță se scurgea.

A cunoaște instrumentele native ale motorului pe care îl administrezi este una dintre cele mai concrete forme de pregătire operațională. `expdp` și `impdp` nu sunt comenzi exotice: sunt răspunsul standard la „trebuie să mut date masive între instanțe Oracle". A le avea clare — directory object, paralelism, remap, monitorizare — înseamnă să nu improvizezi când presiunea este reală.

Un lucru pe care l-am învățat în timp: documentația Oracle despre Data Pump este excelentă și detaliată, dar într-un moment de presiune operațională nu asta ai nevoie. Ai nevoie de cineva care să îți spună în ordinea corectă ce să faci, de ce și ce să verifici dacă ceva nu merge cum era prevăzut. Acest articol este încercarea de a pune în scris acea conversație.

## Fonti ufficiali

1. Oracle Database Utilities 19c — [Data Pump Export (expdp)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/datapump-export.html) — parametri `PARALLEL`, `DUMPFILE`, `DIRECTORY`, `EXCLUDE`/`INCLUDE`, directory object și privilegii.
2. Oracle Database Utilities 19c — [Data Pump Import (impdp)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/datapump-import.html) — parametri `TABLE_EXISTS_ACTION`, `REMAP_SCHEMA`, `REMAP_TABLE`.
3. Oracle Base (Tim Hall) — [Data Pump (expdp and impdp) in Oracle Database 10g, 11g, 12c, 19c and 21c](https://oracle-base.com/articles/10g/data-pump-10g) — exemple practice de monitorizare cu `ATTACH`, gestionare interactivă a job-urilor, `DBA_DATAPUMP_JOBS`.

## Glosar
- **[Data Pump](/ro/glossary/data-pump/)** (Oracle) — Utilitar server-side introdus în Oracle 10g pentru exportul și importul logic de înaltă performanță al metadatelor și datelor între baze de date. Înlocuiește vechiul binom `exp`/`imp` cu o arhitectură integral pe server și suport nativ pentru paralelism.

- **[Directory Object](/ro/glossary/data-pump/)** (Oracle) — Obiect de bază de date care mapează un path fizic pe filesystem-ul serverului Oracle. Indispensabil pentru Data Pump: fără un directory object valid cu permisiunile corecte, job-urile `expdp`/`impdp` nu pot citi sau scrie fișiere de dump.

- **[PARALLEL](/ro/glossary/directory-object/)** (Oracle Data Pump) — Parametru care distribuie munca de export sau import pe mai mulți worker-i simultani, valorificând core-uri și canale I/O multiple. Necesită ca numele dumpfile-ului să conțină wildcard-ul `%U` pentru a genera fișiere separate pentru fiecare worker.

- **[TABLE_EXISTS_ACTION](/ro/glossary/data-pump/)** (Oracle Data Pump) — Parametru de import care definește comportamentul când tabela de destinație există deja. Valori: `SKIP` (sare), `APPEND` (adaugă rânduri), `TRUNCATE` (golește și reîncarcă), `REPLACE` (șterge, recreează și reîncarcă).

- **[DB Link](/ro/glossary/directory-object/)** (Oracle) — Obiect de schema care definește un canal de comunicare între o bază de date locală și una la distanță, permițând accesul direct la tabele și obiecte remote prin SQL. Când nu este disponibil sau configurabil, Data Pump cu transferul fizic al fișierelor de dump este alternativa standard pentru volume mari.
