---
categories:
- oracle
date: '2026-12-22'
description: 'Cómo mover una tabla de 800 GB entre instancias Oracle aisladas usando
  expdp/impdp: directory object, paralelismo, remap y monitoreo del job en producción.'
draft: false
image: expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale.cover.jpg
seoTitle: 'Oracle Data Pump: migrar 800 GB sin DB link con expdp/impdp'
tags:
- oracle
- data-pump
- migration
- expdp-impdp
- performance
title: 'La llamada de media tarde: migrar 800 GB con Oracle Data Pump sin DB link'
translationKey: expdp_impdp_su_grandi_volumi_guida_pratica_a_data_pump_in_un_caso_reale
webo_generated_at: 2026-12-15
webo_status: scheduled
---

## La llamada de media tarde

Era media tarde cuando llegó la llamada de Roberto. No estaba en pánico — Roberto no es de ese tipo — pero tenía esa voz de quien sabe exactamente que está fuera de su zona de confort y necesita un punto de referencia preciso, no palabras de aliento genéricas.

Estaba de viaje en un gran grupo asegurador, solo, frente a una situación que no entraba en su repertorio habitual: mover una tabla de aproximadamente 800 GB de una instancia Oracle a otra en un servidor físicamente separado. Cero database links configurables entre las dos instancias — la infraestructura de la empresa tenía servidores Oracle aislados por razones de seguridad y segmentación de red — y la ventana de mantenimiento ya estaba abierta.

En cuanto escuché la combinación de restricciones — 800 GB, sin DB link, sistemas desconectados — la respuesta llegó sola: Oracle Data Pump. No fue una intuición brillante. Es el patrón que reconoces después de haberlo encontrado suficientes veces: cuando los volúmenes son masivos y los sistemas están separados, `expdp` e `impdp` son la herramienta nativa diseñada exactamente para esto.

Le dije a Roberto que abriera una sesión en el servidor origen y empezamos.

## Por qué `exp`/`imp` ya no aguantan

Antes de entrar en los detalles operativos, vale la pena explicar por qué ya no se usa el viejo binomio `exp`/`imp` con volúmenes de este tipo — y por qué Data Pump no es simplemente una versión actualizada de las mismas herramientas.

El viejo `exp` era un proceso client-side: leía los datos del database a través de la conexión SQL*Net y los escribía en archivos locales al cliente. Con tablas pequeñas funcionaba. Con 800 GB, esa arquitectura se convierte en un cuello de botella inmediato: todo el tráfico pasa por la capa de red cliente-servidor, el proceso es single-threaded, y no hay forma nativa de paralelizar el trabajo.

Data Pump es arquitectónicamente diferente [1]. El proceso corre íntegramente en el lado servidor: `expdp` e `impdp` son interfaces que invocan un job Oracle que se ejecuta directamente en el database server, lee y escribe en paths del filesystem local al servidor, y puede distribuir el trabajo entre varios workers paralelos. El archivo de dump nunca pasa por el cliente. Esto cambia completamente el rendimiento con volúmenes masivos.

Otra diferencia relevante: Data Pump trabaja con un formato binario propietario de Oracle, más compacto y más rápido de escribir que el formato textual de `exp`. Y sobre todo, soporta paralelismo nativo a través del parámetro `PARALLEL`.

## Directory Object: el prerequisito que suele bloquearlo todo

Antes de lanzar cualquier comando, hay un prerequisito que quien no conoce Data Pump tiende a subestimar: el **directory object**.

Data Pump no escribe en paths arbitrarios del filesystem. Escribe en paths que han sido registrados explícitamente en el database como objetos de tipo `DIRECTORY`, con los permisos asignados a los usuarios que deben usarlos. Es una decisión de seguridad deliberada: impide que un job de export escriba en ubicaciones no autorizadas del servidor.

En el servidor origen, lo primero es verificar si ya existe un directory object utilizable, o crear uno nuevo:

```sql
-- Verificar directory objects existentes
SELECT directory_name, directory_path FROM dba_directories;

-- Creación de un nuevo directory object (requiere DBA o CREATE ANY DIRECTORY)
CREATE OR REPLACE DIRECTORY dp_export_dir AS '/u04/app/oracle/admin/orcl/dpdump';

-- Asignación de permisos al usuario que ejecutará el export
GRANT READ, WRITE ON DIRECTORY dp_export_dir TO system;
```

El path físico debe existir en el filesystem del servidor y el usuario Oracle (típicamente `oracle` a nivel OS) debe tener permisos de lectura y escritura en ese directorio. Es un punto que parece trivial pero en la práctica es una de las primeras razones por las que los jobs de Data Pump fallan al arrancar con errores del tipo `ORA-39002` o `ORA-39070`.

La misma operación hay que repetirla en el servidor de destino antes de ejecutar el import: el directory object debe existir allí, apuntar a un path con espacio suficiente, y el usuario que ejecutará `impdp` debe tener los permisos correspondientes.

En cuanto a los privilegios, el usuario que ejecuta el export de una tabla completa de otro schema necesita al menos el rol `EXP_FULL_DATABASE`. Para el import, `IMP_FULL_DATABASE`. Si se trabaja con el propio schema, bastan los permisos sobre el directory object [2].

## El parámetro `PARALLEL` y la gestión de los archivos de dump

Con el directory object configurado, Roberto estaba listo para el comando de export. Aquí entra en juego el parámetro que marca la diferencia con 800 GB: `PARALLEL`.

`PARALLEL=4` le dice a Data Pump que use 4 workers simultáneos para leer los datos y escribir los archivos. Cada worker produce un archivo separado, y por eso el nombre del dumpfile debe contener el wildcard `%U` — que Data Pump sustituye automáticamente por un número progresivo (`01`, `02`, `03`, `04`):

```bash
expdp system/*** DIRECTORY=dp_export_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  LOGFILE=export_audit.log \
  TABLES=schema_prod.customer_audit_log \
  PARALLEL=4
```

El resultado es una serie de archivos: `customer_audit_log_01.dmp`, `customer_audit_log_02.dmp`, y así sucesivamente. Todos deben transferirse al servidor de destino antes de ejecutar el import.

Algunas consideraciones prácticas sobre el paralelismo:

El valor óptimo de `PARALLEL` depende de los cores disponibles en el servidor y de la velocidad del subsistema de I/O. Configurar `PARALLEL=16` en un servidor con 4 cores y almacenamiento lento no acelera nada — al contrario, puede empeorar las cosas por la contención de recursos. Un buen punto de partida es la mitad de los cores físicos disponibles, y luego se ajusta en función de los tiempos observados.

Para el import, el parámetro `PARALLEL` se usa de forma simétrica:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  LOGFILE=import_audit.log \
  TABLES=schema_prod.customer_audit_log \
  TABLE_EXISTS_ACTION=APPEND \
  PARALLEL=4
```

La transferencia de los archivos de dump entre los dos servidores — en este caso mediante `scp` o un mount temporal — es la única parte de la operación que ocurre fuera de Oracle. Es el momento en que se paga el coste del volumen: 800 GB sobre una red interna a 1 Gbps requiere aproximadamente dos horas solo para la transferencia. Con 10 Gbps se baja a veinte minutos. Vale la pena verificar el ancho de banda disponible antes de planificar la ventana de mantenimiento.

## Filtros, remapeo y `TABLE_EXISTS_ACTION`

En el caso de Roberto la estructura en el servidor de destino era idéntica a la del origen, así que el import podía proceder sin remapeos. Pero en la práctica cotidiana las migraciones raramente son tan lineales, y Data Pump ofrece un conjunto de parámetros para gestionar las diferencias entre entornos [2].

**`REMAP_SCHEMA`** es el parámetro más usado cuando se mueve una tabla de un schema a otro. Si la tabla `customer_audit_log` está en el schema `PROD_OWNER` en el origen y debe acabar en `STAGING_OWNER` en el destino:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  REMAP_SCHEMA=PROD_OWNER:STAGING_OWNER \
  PARALLEL=4
```

**`REMAP_TABLE`** funciona de forma análoga pero a nivel de tabla individual, útil cuando se quiere renombrar la tabla de destino:

```bash
impdp system/*** DIRECTORY=dp_import_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  REMAP_TABLE=PROD_OWNER.customer_audit_log:STAGING_OWNER.audit_log_archive \
  PARALLEL=4
```

**`TABLE_EXISTS_ACTION`** merece atención aparte porque el comportamiento por defecto puede sorprender. Las opciones son cuatro:

- `SKIP` — omite la tabla si ya existe (valor por defecto)
- `APPEND` — añade las filas sin tocar las existentes
- `TRUNCATE` — vacía la tabla antes de cargar
- `REPLACE` — elimina y recrea la tabla, luego carga

En el caso de Roberto usamos `APPEND` porque la tabla de destino ya existía como estructura vacía. `TRUNCATE` habría sido la alternativa si hubiera habido datos que sobreescribir completamente. `REPLACE` es la opción más agresiva: recrea la estructura, por lo que trae consigo también índices y constraints del dump — útil cuando se quiere que el destino sea una copia fiel del origen.

**`EXCLUDE` e `INCLUDE`** sirven para filtrar los objetos incluidos en el dump. Si se quiere exportar solo los datos sin los índices (para recrearlos por separado en el destino, a menudo más rápido):

```bash
expdp system/*** DIRECTORY=dp_export_dir \
  DUMPFILE=customer_audit_log_%U.dmp \
  TABLES=schema_prod.customer_audit_log \
  EXCLUDE=INDEX \
  PARALLEL=4
```

## Monitoreo: qué hacer cuando el job ya está en marcha

Un job de Data Pump sobre 800 GB dura horas. Roberto había lanzado el export y cuarenta minutos después quería saber en qué punto estaba. Aquí entra en juego el mecanismo de monitoreo nativo.

La forma más directa es reconectarse al job activo con el parámetro `ATTACH`. Data Pump asigna automáticamente un nombre al job (visible en el log de arranque, típicamente con el formato `SYS_EXPORT_TABLE_01`), y desde otra sesión es posible engancharse:

```bash
expdp system/*** ATTACH=SYS_EXPORT_TABLE_01
```

Una vez dentro de la consola interactiva del job, el comando `STATUS` muestra el estado actual con porcentaje de completado estimado y throughput:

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

Como alternativa, la vista `DBA_DATAPUMP_JOBS` permite consultar los jobs activos directamente vía SQL [3]:

```sql
SELECT job_name, operation, job_mode, state, degree
FROM dba_datapump_jobs
WHERE state = 'EXECUTING';
```

Y `V$SESSION_LONGOPS` puede dar una estimación del tiempo restante para las operaciones en curso, aunque con Data Pump la estimación es aproximada porque depende de la distribución de los datos en los segmentos.

Si por cualquier motivo el job debe suspenderse — fin de la ventana de mantenimiento, necesidad de liberar I/O para otros procesos — desde la consola interactiva el comando `STOP_JOB` suspende la ejecución de forma controlada. El job puede reanudarse posteriormente con `START_JOB` — Data Pump mantiene el estado y retoma desde el último checkpoint, sin empezar desde cero.

## Cuando el import ha terminado

El import en el servidor de destino se completó sin errores. El log final mostraba el recuento de filas importadas, cero errores de integridad, y el tiempo total de la operación — que con 4 workers paralelos había sido sensiblemente inferior al que habría requerido un enfoque serial.

Roberto verificó el recuento de filas en la tabla de destino comparándolo con el origen, comprobó que los índices se hubieran recreado correctamente, y cerró el ticket.

No hubo nada extraordinario en la operación en sí. Data Pump es una herramienta madura, presente en Oracle desde hace casi veinte años, diseñada exactamente para este tipo de escenario. El valor de la llamada no estaba en la intuición técnica — estaba en que Roberto no tuvo que perder horas buscando documentación dispersa mientras la ventana de mantenimiento corría.

Conocer las herramientas nativas del motor que se administra es una de las formas más concretas de preparación operativa. `expdp` e `impdp` no son comandos exóticos: son la respuesta estándar a "tengo que mover datos masivos entre instancias Oracle". Tenerlos claros — directory object, paralelismo, remap, monitoreo — significa no tener que improvisar cuando la presión es real.

Algo que he aprendido con el tiempo: la documentación de Oracle sobre Data Pump es excelente y detallada, pero en un momento de presión operativa no es lo que se necesita. Lo que se necesita es alguien que te diga en el orden correcto qué hacer, por qué, y qué revisar si algo no sale como se esperaba. Este artículo es el intento de poner por escrito esa conversación.

## Fuentes oficiales

1. Oracle Database Utilities 19c — [Data Pump Export (expdp)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/datapump-export.html) — parámetros `PARALLEL`, `DUMPFILE`, `DIRECTORY`, `EXCLUDE`/`INCLUDE`, directory object y privilegios.
2. Oracle Database Utilities 19c — [Data Pump Import (impdp)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/datapump-import.html) — parámetros `TABLE_EXISTS_ACTION`, `REMAP_SCHEMA`, `REMAP_TABLE`.
3. Oracle Base (Tim Hall) — [Data Pump (expdp and impdp) in Oracle Database 10g, 11g, 12c, 19c and 21c](https://oracle-base.com/articles/10g/data-pump-10g) — ejemplos prácticos de monitoreo con `ATTACH`, gestión interactiva de jobs, `DBA_DATAPUMP_JOBS`.

## Glosario
- **[Data Pump](/es/glossary/data-pump/)** (Oracle) — Utilidad server-side introducida en Oracle 10g para la exportación e importación lógica de alto rendimiento de metadatos y datos entre databases. Reemplaza el viejo binomio `exp`/`imp` con una arquitectura íntegramente en el lado servidor y soporte nativo al paralelismo.

- **[Directory Object](/es/glossary/data-pump/)** (Oracle) — Objeto de database que mapea un path físico en el filesystem del servidor Oracle. Indispensable para Data Pump: sin un directory object válido con los permisos correctos, los jobs `expdp`/`impdp` no pueden leer ni escribir archivos de dump.

- **[PARALLEL](/es/glossary/directory-object/)** (Oracle Data Pump) — Parámetro que distribuye el trabajo de export o import entre varios workers simultáneos, aprovechando múltiples cores y canales de I/O. Requiere que el nombre del dumpfile contenga el wildcard `%U` para generar archivos separados para cada worker.

- **[TABLE_EXISTS_ACTION](/es/glossary/data-pump/)** (Oracle Data Pump) — Parámetro de importación que define el comportamiento cuando la tabla de destino ya existe. Valores: `SKIP` (omite), `APPEND` (añade filas), `TRUNCATE` (vacía y recarga), `REPLACE` (elimina, recrea y recarga).

- **[DB Link](/es/glossary/directory-object/)** (Oracle) — Schema object que define un canal de comunicación entre un database local y uno remoto, permitiendo acceder directamente a tablas y objetos remotos vía SQL. Cuando no está disponible o no es configurable, Data Pump con transferencia física de los archivos de dump es la alternativa estándar para grandes volúmenes.
