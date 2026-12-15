---
categories:
- oracle
date: '2026-12-22'
description: 'Come spostare una tabella da 800 GB tra istanze Oracle isolate usando
  expdp/impdp: directory object, parallelismo, remap e monitoraggio job in produzione.'
draft: false
image: expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale.cover.jpg
seoTitle: 'Oracle Data Pump: migrare 800 GB senza DB link'
tags:
- oracle
- data-pump
- migration
- expdp-impdp
- performance
title: 'expdp/impdp su grandi volumi: guida pratica a Data Pump in un caso reale'
translationKey: expdp_impdp_su_grandi_volumi_guida_pratica_a_data_pump_in_un_caso_reale
webo_generated_at: 2026-12-15
webo_status: scheduled
---

## La telefonata di metà pomeriggio

Era metà pomeriggio quando è arrivata la chiamata di Roberto. Non era in panico — Roberto non è il tipo — ma aveva quella voce di chi sa esattamente di trovarsi fuori dalla propria zona di comfort e ha bisogno di un punto di riferimento preciso, non di rassicurazioni generiche.

Era in trasferta presso un grande gruppo assicurativo, da solo, davanti a un problema che non rientrava nel suo repertorio abituale: spostare una tabella da circa 800 GB da un'istanza Oracle a un'altra su un server fisicamente separato. Zero database link configurabili tra le due istanze — l'infrastruttura dell'azienda prevedeva server Oracle isolati per ragioni di sicurezza e segmentazione di rete — e la finestra di manutenzione era già aperta.

Appena ho sentito la combinazione dei vincoli — 800 GB, nessun DB link, sistemi disconnessi — la risposta è venuta da sola: Oracle Data Pump. Non è stata un'intuizione brillante. È il pattern che riconosci dopo averlo incontrato abbastanza volte: quando i volumi sono massicci e i sistemi sono separati, `expdp` e `impdp` sono lo strumento nativo progettato esattamente per questo.

Ho detto a Roberto di aprire una sessione sul server sorgente e abbiamo cominciato.

## Perché `exp`/`imp` non reggono più

Prima di entrare nei dettagli operativi, vale la pena spiegare perché non si usa più il vecchio binomio `exp`/`imp` su volumi di questo tipo — e perché Data Pump non è semplicemente una versione aggiornata degli stessi strumenti.

Il vecchio `exp` era un processo client-side: leggeva i dati dal database attraverso la connessione SQL*Net e li scriveva su file locali al client. Su tabelle piccole funzionava. Su 800 GB, quella architettura diventa un collo di bottiglia immediato: tutto il traffico passa per il layer di rete client-server, il processo è single-threaded, e non c'è modo nativo di parallelizzare il lavoro.

Data Pump è architetturalmente diverso [1]. Il processo gira interamente lato server: `expdp` e `impdp` sono interfacce che invocano un job Oracle che esegue direttamente sul database server, legge e scrive su path del filesystem locale al server, e può distribuire il lavoro su più worker paralleli. Il file di dump non passa mai per il client. Questo cambia completamente le prestazioni su volumi massicci.

Un'altra differenza rilevante: Data Pump lavora con un formato binario proprietario Oracle, più compatto e più veloce da scrivere rispetto al formato testuale di `exp`. E soprattutto, supporta il parallelismo nativo attraverso il parametro `PARALLEL`.

## Directory Object: il prerequisito che spesso blocca tutto

Prima di lanciare qualsiasi comando, c'è un prerequisito che chi non conosce Data Pump tende a sottovalutare: il **directory object**.

Data Pump non scrive su path arbitrari del filesystem. Scrive su path che sono stati esplicitamente registrati nel database come oggetti di tipo `DIRECTORY`, con i permessi assegnati agli utenti che devono usarli. È una scelta di sicurezza deliberata: impedisce che un job di export scriva in posizioni non autorizzate del server.

Sul server sorgente, la prima cosa da fare è verificare se esiste già un directory object utilizzabile, oppure crearne uno:

```sql
-- Verifica directory object esistenti
SELECT directory_name, directory_path FROM dba_directories;

-- Creazione di un nuovo directory object (richiede DBA o CREATE ANY DIRECTORY)
CREATE OR REPLACE DIRECTORY dp_export_dir AS '/u04/app/oracle/admin/orcl/dpdump';

-- Assegnazione dei permessi all'utente che eseguirà l'export
GRANT READ, WRITE ON DIRECTORY dp_export_dir TO system;
```

Il path fisico deve esistere sul filesystem del server e l'utente Oracle (tipicamente `oracle` a livello OS) deve avere i permessi di lettura e scrittura su quella directory. È un punto che sembra banale ma in pratica è uno dei primi motivi per cui i job Data Pump falliscono all'avvio con errori di tipo `ORA-39002` o `ORA-39070`.

La stessa operazione va ripetuta sul server di destinazione prima di eseguire l'import: il directory object deve esistere lì, puntare a un path con spazio sufficiente, e l'utente che eseguirà `impdp` deve avere i permessi corrispondenti.

Per quanto riguarda i privilegi, l'utente che esegue l'export di un'intera tabella di un altro schema ha bisogno almeno del ruolo `EXP_FULL_DATABASE`. Per l'import, `IMP_FULL_DATABASE`. Se si lavora con il proprio schema, bastano i permessi sul directory object [2].

## Il parametro `PARALLEL` e la gestione dei file di dump

Con il directory object configurato, Roberto era pronto per il comando di export. Qui entra in gioco il parametro che fa la differenza su 800 GB: `PARALLEL`.

`PARALLEL=4` dice a Data Pump di usare 4 worker simultanei per leggere i dati e scrivere i file. Ogni worker produce un file separato, e per questo il nome del dumpfile deve contenere il wildcard `%U` — che Data Pump sostituisce automaticamente con un numero progressivo (`01`, `02`, `03`, `04`):

```bash
expdp system/*** DIRECTORY=dp_export_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  LOGFILE=export_audit.log \
  TABLES=schema_prod.customer_audit_log \
  PARALLEL=4
```

Il risultato è una serie di file: `customer_audit_log_01.dmp`, `customer_audit_log_02.dmp`, e così via. Tutti devono essere trasferiti sul server di destinazione prima di eseguire l'import.

Qualche considerazione pratica sul parallelismo:

Il valore ottimale di `PARALLEL` dipende dai core disponibili sul server e dalla velocità del sottosistema di I/O. Impostare `PARALLEL=16` su un server con 4 core e storage lento non accelera nulla — anzi, può peggiorare le cose per la contesa sulle risorse. Un buon punto di partenza è la metà dei core fisici disponibili, poi si aggiusta in base ai tempi osservati.

Per l'import, il parametro `PARALLEL` si usa in modo simmetrico:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  LOGFILE=import_audit.log \
  TABLES=schema_prod.customer_audit_log \
  TABLE_EXISTS_ACTION=APPEND \
  PARALLEL=4
```

Il trasferimento dei file di dump tra i due server — in questo caso tramite `scp` o un mount temporaneo — è l'unica parte dell'operazione che avviene fuori da Oracle. È il momento in cui si paga il costo del volume: 800 GB su una rete interna a 1 Gbps richiede circa due ore solo per il trasferimento. Con 10 Gbps si scende a venti minuti. Vale la pena verificare la banda disponibile prima di pianificare la finestra di manutenzione.

## Filtri, rimappatura e `TABLE_EXISTS_ACTION`

Nel caso di Roberto la struttura sul server di destinazione era identica a quella sorgente, quindi l'import poteva procedere senza rimappature. Ma nella pratica quotidiana le migrazioni raramente sono così lineari, e Data Pump offre un set di parametri per gestire le differenze tra ambienti [2].

**`REMAP_SCHEMA`** è il parametro più usato quando si sposta una tabella da uno schema a un altro. Se la tabella `customer_audit_log` è nello schema `PROD_OWNER` sulla sorgente e deve finire in `STAGING_OWNER` sulla destinazione:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  REMAP_SCHEMA=PROD_OWNER:STAGING_OWNER \
  PARALLEL=4
```

**`REMAP_TABLE`** funziona in modo analogo ma a livello di singola tabella, utile quando si vuole rinominare la tabella di destinazione:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  REMAP_TABLE=PROD_OWNER.customer_audit_log:STAGING_OWNER.audit_log_archive \
  PARALLEL=4
```

**`TABLE_EXISTS_ACTION`** merita attenzione separata perché il comportamento di default può sorprendere. Le opzioni sono quattro:

- `SKIP` — salta la tabella se esiste già (default)
- `APPEND` — aggiunge le righe senza toccare quelle esistenti
- `TRUNCATE` — svuota la tabella prima di caricare
- `REPLACE` — elimina e ricrea la tabella, poi carica

Nel caso di Roberto abbiamo usato `APPEND` perché la tabella di destinazione esisteva già come struttura vuota. `TRUNCATE` sarebbe stata l'alternativa se ci fossero stati dati da sovrascrivere completamente. `REPLACE` è l'opzione più aggressiva: ricrea la struttura, quindi porta con sé anche indici e constraint dal dump — utile quando si vuole che la destinazione sia una copia fedele della sorgente.

**`EXCLUDE` e `INCLUDE`** servono per filtrare gli oggetti inclusi nel dump. Se si vuole esportare solo i dati senza gli indici (per ricrearli separatamente sulla destinazione, spesso più veloce):

```bash
expdp system/*** DIRECTORY=dp_export_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  TABLES=schema_prod.customer_audit_log \
  EXCLUDE=INDEX \
  PARALLEL=4
```

## Monitoraggio: cosa fare quando il job è già partito

Un job Data Pump su 800 GB dura ore. Roberto aveva lanciato l'export e dopo quaranta minuti voleva sapere a che punto fosse. Qui entra in gioco il meccanismo di monitoraggio nativo.

Il modo più diretto è riconnettersi al job attivo con il parametro `ATTACH`. Data Pump assegna automaticamente un nome al job (visibile nel log di avvio, tipicamente nel formato `SYS_EXPORT_TABLE_01`), e da un'altra sessione è possibile agganciarsi:

```bash
expdp system/*** ATTACH=SYS_EXPORT_TABLE_01
```

Una volta dentro la console interattiva del job, il comando `STATUS` mostra lo stato corrente con percentuale di completamento stimata e throughput:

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

In alternativa, la vista `DBA_DATAPUMP_JOBS` permette di interrogare i job attivi direttamente via SQL [3]:

```sql
SELECT job_name, operation, job_mode, state, degree
FROM dba_datapump_jobs
WHERE state = 'EXECUTING';
```

E `V$SESSION_LONGOPS` può dare una stima del tempo rimanente per le operazioni in corso, anche se su Data Pump la stima è approssimativa perché dipende dalla distribuzione dei dati nei segmenti.

Se per qualsiasi motivo il job deve essere sospeso (fine della finestra di manutenzione, necessità di liberare I/O per altri processi), dalla console interattiva il comando `STOP_JOB` sospende l'esecuzione in modo controllato. Il job può essere ripreso successivamente con `START_JOB` — Data Pump tiene traccia dello stato e riprende dall'ultimo checkpoint, senza ricominciare da zero.

## Quando l'import ha finito

L'import sul server di destinazione si è concluso senza errori. Il log finale mostrava il conteggio delle righe importate, zero errori di integrità, e il tempo totale dell'operazione — che con 4 worker paralleli era stato sensibilmente inferiore a quello che avrebbe richiesto un approccio seriale.

Roberto ha verificato il conteggio delle righe sulla tabella di destinazione confrontandolo con la sorgente, ha controllato che gli indici fossero stati ricreati correttamente, e ha chiuso il ticket.

Non c'è stato nulla di straordinario nell'operazione in sé. Data Pump è uno strumento maturo, presente in Oracle da quasi vent'anni, progettato esattamente per questo tipo di scenario. Il valore della telefonata non era nell'intuizione tecnica — era nel fatto che Roberto non ha dovuto perdere ore a cercare documentazione dispersa mentre la finestra di manutenzione scorreva.

Conoscere gli strumenti nativi del motore che si amministra è una delle forme più concrete di preparazione operativa. `expdp` e `impdp` non sono comandi esotici: sono la risposta standard a "devo spostare dati massicci tra istanze Oracle". Averli chiari — directory object, parallelismo, remap, monitoraggio — significa non dover improvvisare quando la pressione è reale.

Una cosa che ho imparato nel tempo: la documentazione Oracle su Data Pump è eccellente e dettagliata, ma in un momento di pressione operativa non è quello che serve. Quello che serve è qualcuno che ti dica nell'ordine giusto cosa fare, perché, e cosa controllare se qualcosa non va come previsto. Questo articolo è il tentativo di mettere per iscritto quella conversazione.

## Fonti ufficiali

1. Oracle Database Utilities 19c — [Data Pump Export (expdp)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/datapump-export.html) — parametri `PARALLEL`, `DUMPFILE`, `DIRECTORY`, `EXCLUDE`/`INCLUDE`, directory object e privilegi.
2. Oracle Database Utilities 19c — [Data Pump Import (impdp)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/datapump-import.html) — parametri `TABLE_EXISTS_ACTION`, `REMAP_SCHEMA`, `REMAP_TABLE`.
3. Oracle Base (Tim Hall) — [Data Pump (expdp and impdp) in Oracle Database 10g, 11g, 12c, 19c and 21c](https://oracle-base.com/articles/10g/data-pump-10g) — esempi pratici di monitoraggio con `ATTACH`, gestione job interattiva, `DBA_DATAPUMP_JOBS`.

## Glossario
- **[Data Pump](/it/glossary/data-pump/)** (Oracle) — Utility server-side introdotta in Oracle 10g per l'esportazione e l'importazione logica ad alte prestazioni di metadati e dati tra database. Sostituisce il vecchio binomio `exp`/`imp` con un'architettura interamente lato server e supporto nativo al parallelismo.

- **[Directory Object](/it/glossary/data-pump/)** (Oracle) — Oggetto di database che mappa un percorso fisico sul filesystem del server Oracle. Indispensabile per Data Pump: senza un directory object valido con i permessi corretti, i job `expdp`/`impdp` non possono leggere né scrivere file di dump.

- **[PARALLEL](/it/glossary/directory-object/)** (Oracle Data Pump) — Parametro che suddivide il lavoro di export o import su più worker simultanei, sfruttando core e canali I/O multipli. Richiede che il nome del dumpfile contenga il wildcard `%U` per generare file separati per ciascun worker.

- **[TABLE_EXISTS_ACTION](/it/glossary/data-pump/)** (Oracle Data Pump) — Parametro di importazione che definisce il comportamento quando la tabella di destinazione esiste già. Valori: `SKIP` (salta), `APPEND` (aggiunge righe), `TRUNCATE` (svuota e ricarica), `REPLACE` (elimina, ricrea e ricarica).

- **[DB Link](/it/glossary/directory-object/)** (Oracle) — Schema object che definisce un percorso di comunicazione tra un database locale e uno remoto, permettendo di accedere direttamente a tabelle e oggetti remoti via SQL. Quando non è disponibile o configurabile, Data Pump con trasferimento fisico dei file di dump è l'alternativa standard per grandi volumi.
