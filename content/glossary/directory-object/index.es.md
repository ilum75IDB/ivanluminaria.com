---
title: "Directory Object"
description: "Objeto Oracle que mapea un nombre lógico a una ruta física del servidor: requisito obligatorio para los jobs Data Pump expdp/impdp."
translationKey: "glossary_directory_object"
aka: "Oracle Directory Object"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

Un **Directory Object** es un objeto de base de datos Oracle que asocia un nombre lógico con una ruta física en el filesystem del servidor. No es un directorio real: es un alias que el motor de base de datos utiliza internamente para referenciar esa ruta sin exponerla directamente a los usuarios. Data Pump — y otras utilidades Oracle como `UTL_FILE` — lo exigen de forma explícita para saber dónde leer o escribir archivos.

## Cómo funciona

La creación requiere el privilegio `CREATE ANY DIRECTORY` (o `CREATE DIRECTORY` sobre el propio esquema):

```sql
CREATE OR REPLACE DIRECTORY dp_export AS '/u01/oracle/datapump/export';
GRANT READ, WRITE ON DIRECTORY dp_export TO scott;
```

La ruta debe existir físicamente en el servidor Oracle **antes** de ejecutar el job. Oracle no crea el directorio en el filesystem: únicamente registra el mapeo en el diccionario de datos (`DBA_DIRECTORIES`).

## Contexto operativo con Data Pump

Cada job `expdp`/`impdp` recibe el Directory Object a través del parámetro `DIRECTORY`:

```bash
expdp scott/tiger \
  DIRECTORY=dp_export \
  DUMPFILE=full_%U.dmp \
  LOGFILE=full_export.log \
  FULL=y
```

Si el Directory Object no existe, si el usuario carece del privilegio `WRITE` sobre él, o si la ruta física no es accesible por el usuario del sistema operativo que ejecuta Oracle, el job falla de inmediato. Revisar `DBA_DIRECTORIES` y los permisos del filesystem es el primer paso de diagnóstico ante cualquier problema con Data Pump.

## Notas

Oracle incluye por defecto un Directory Object llamado `DATA_PUMP_DIR`, que apunta a una ruta estándar bajo `$ORACLE_BASE`. Su uso en producción no es recomendable: comparte espacio con otros procesos y no permite un control de acceso granular por esquema o proyecto.
