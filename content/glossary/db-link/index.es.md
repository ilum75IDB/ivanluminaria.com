---
title: "DB Link"
description: "Objeto de esquema Oracle que define una ruta de comunicación hacia una base de datos remota, permitiendo consultas SQL directas sobre tablas y objetos remotos."
translationKey: "glossary_db_link"
aka: "Database Link"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

Un DB Link es un objeto de esquema Oracle que encapsula las credenciales y coordenadas de conexión hacia una base de datos remota. Una vez creado, permite referenciar tablas, vistas y otros objetos del sistema remoto directamente en sentencias SQL, como si fueran locales.

## Cómo funciona

El DB Link se crea con `CREATE DATABASE LINK` y se utiliza añadiendo `@nombre_link` al nombre del objeto remoto:

```sql
CREATE DATABASE LINK prod_link
  CONNECT TO app_user IDENTIFIED BY secret
  USING 'PROD_TNS_ALIAS';

-- Consulta sobre tabla remota
SELECT * FROM orders@prod_link WHERE status = 'PENDING';
```

La conexión se abre en el primer acceso. Un DB Link puede ser privado (visible solo para su propietario) o público (visible para todos los usuarios del esquema).

## Cuándo usarlo — y cuándo no

Los DB Links son la opción natural para operaciones cross-database en tiempo real: replicación parcial, lookups contra datos maestros remotos, INSERT/UPDATE distribuidos. Requieren conectividad de red estable entre ambas bases de datos y privilegios adecuados en cada lado.

Cuando un DB Link no está disponible — por restricciones de red, firewalls, políticas de seguridad o falta de privilegios — la alternativa consolidada para mover grandes volúmenes de datos es **Data Pump** (`expdp`/`impdp`) con transferencia física de los archivos de dump. El enfoque es offline pero altamente escalable y no depende de conectividad continua entre las bases de datos.
