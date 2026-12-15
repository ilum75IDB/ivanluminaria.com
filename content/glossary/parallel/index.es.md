---
title: "PARALLEL"
description: "Parámetro de Oracle Data Pump que distribuye el trabajo de export/import entre varios workers simultáneos, requiriendo el comodín %U en el nombre del dumpfile."
translationKey: "glossary_parallel"
aka: "PARALLEL (Oracle Data Pump)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

`PARALLEL` es un parámetro de Oracle Data Pump (`expdp`/`impdp`) que controla cuántos procesos worker se ejecutan de forma simultánea durante una operación de export o import. Cada worker gestiona una parte del trabajo total, aprovechando múltiples núcleos de CPU y canales de I/O paralelos para reducir el tiempo total de ejecución.

## Cómo funciona

Al establecer `PARALLEL=N`, Data Pump lanza hasta N workers. Como cada worker escribe (o lee) en un archivo distinto, el nombre del dumpfile **debe** incluir el comodín `%U`, que se sustituye por un número secuencial de dos dígitos (`01`, `02`, …):

```bash
expdp system/pwd \
  DIRECTORY=DATA_PUMP_DIR \
  DUMPFILE=export_%U.dmp \
  LOGFILE=export.log \
  PARALLEL=4 \
  SCHEMAS=HR
```

Sin `%U`, Data Pump genera un error porque varios workers no pueden escribir en el mismo archivo al mismo tiempo.

## Cuándo utilizarlo

`PARALLEL` resulta eficaz en conjuntos de datos de gran tamaño (decenas de GB o más) donde el cuello de botella es el rendimiento de I/O o la serialización de CPU. Antes de aumentar el valor, conviene verificar:

- **Núcleos disponibles** en el servidor de base de datos: fijar `PARALLEL` por encima del número de núcleos físicos produce rendimientos decrecientes.
- **Rendimiento del almacenamiento**: en storage compartido o lento, más workers pueden saturar el canal de I/O y empeorar el rendimiento en lugar de mejorarlo.
- **Granularidad de los objetos**: un número reducido de tablas muy pequeñas no se beneficia del paralelismo porque la coordinación entre workers supera la ganancia obtenida.

Un punto de partida razonable es la mitad del número de núcleos físicos, ajustado según los resultados del monitoreo.
