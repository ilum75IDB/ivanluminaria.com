---
title: "Data Pump"
description: "Utilidad server-side de Oracle para exportación e importación lógica de alto rendimiento de metadatos y datos entre bases de datos. Reemplaza al binomio exp/imp."
translationKey: "glossary_data_pump"
aka: "Oracle Data Pump (expdp/impdp)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

Data Pump es la utilidad server-side introducida en Oracle 10g para la exportación e importación lógica de metadatos y datos entre bases de datos Oracle. Reemplaza al antiguo binomio `exp`/`imp` con una arquitectura completamente del lado del servidor, un formato de archivo binario propietario y soporte nativo de paralelismo.

## Cómo funciona

Los dos ejecutables principales son `expdp` (export) e `impdp` (import). Ambos operan exclusivamente sobre directorios Oracle — objetos de base de datos que mapean una ruta física en el servidor — y no sobre rutas locales del cliente.

```bash
# Creación del directorio Oracle (una sola vez, ejecutado por el DBA)
CREATE OR REPLACE DIRECTORY dp_dir AS '/u01/datapump';
GRANT READ, WRITE ON DIRECTORY dp_dir TO scott;

# Export de un esquema
expdp scott/tiger@orcl \
  SCHEMAS=SCOTT \
  DIRECTORY=dp_dir \
  DUMPFILE=scott_%U.dmp \
  LOGFILE=scott_exp.log \
  PARALLEL=4

# Import en la base de datos destino
impdp system/manager@target \
  SCHEMAS=SCOTT \
  DIRECTORY=dp_dir \
  DUMPFILE=scott_%U.dmp \
  LOGFILE=scott_imp.log \
  PARALLEL=4
```

El parámetro `PARALLEL` controla el número de worker processes activos en simultáneo; el patrón `%U` en el nombre del archivo de dump genera automáticamente múltiples archivos numerados, uno por worker.

## Cuándo se usa

Data Pump es la herramienta de referencia para:

- **Migración de esquema o base de datos** entre entornos (desarrollo → producción, on-premise → cloud).
- **Refresco de entornos no productivos**: copia periódica de un esquema de producción en un entorno de pruebas.
- **Backup lógico** cuando se necesita portabilidad de datos independiente de la versión física del datafile.
- **Reorganización de tablespace** mediante `REMAP_TABLESPACE` durante el import.

La limitación principal es que Data Pump exporta un snapshot lógico: no sustituye al backup físico (RMAN) y no garantiza consistencia para transacciones en curso en el momento del export, salvo que se especifique `FLASHBACK_TIME` o `FLASHBACK_SCN`.
