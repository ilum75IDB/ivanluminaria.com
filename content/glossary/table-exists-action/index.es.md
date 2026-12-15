---
title: "TABLE_EXISTS_ACTION"
description: "Parámetro de Oracle Data Pump impdp que define el comportamiento durante la importación cuando la tabla de destino ya existe: SKIP, APPEND, TRUNCATE o REPLACE."
translationKey: "glossary_table_exists_action"
aka: "TABLE_EXISTS_ACTION (Oracle Data Pump impdp)"
articles:
  - "/posts/oracle/expdp-impdp-su-grandi-volumi-guida-pratica-a-data-pump-in-un-caso-reale"
---

`TABLE_EXISTS_ACTION` es un parámetro de Oracle Data Pump (`impdp`) que controla qué ocurre cuando una tabla del dump ya existe en el esquema de destino. Si no se especifica, el valor por defecto es `SKIP`, lo que puede provocar importaciones silenciosamente incompletas cuando el esquema destino fue creado con antelación.

## Cómo funciona

El parámetro admite cuatro valores con efectos muy distintos sobre los datos existentes:

| Valor | Comportamiento |
|-------|----------------|
| `SKIP` | Ignora la tabla; no se importa ninguna fila (valor por defecto) |
| `APPEND` | Añade las filas del dump a las existentes, sin verificar duplicados |
| `TRUNCATE` | Ejecuta un `TRUNCATE` antes de cargar los datos del dump |
| `REPLACE` | Elimina y recrea la tabla, luego carga los datos |

```bash
impdp user/password \
  DIRECTORY=DATA_PUMP_DIR \
  DUMPFILE=export.dmp \
  TABLE_EXISTS_ACTION=TRUNCATE
```

## Cuándo usar cada valor

- **SKIP** es adecuado para importaciones parciales en las que solo deben poblarse las tablas ausentes en el esquema destino.
- **APPEND** sirve para consolidar datos de varios dumps en el mismo esquema, pero fallará si existen violaciones de restricciones `UNIQUE` o `PRIMARY KEY` por duplicados.
- **TRUNCATE** es la opción habitual en recargas periódicas: garantiza que los datos del destino coincidan exactamente con los del dump sin modificar la estructura de la tabla.
- **REPLACE** es necesario cuando el DDL de la tabla fuente ha cambiado y se debe propagar la nueva estructura; elimina índices locales, grants o sinónimos que no estén incluidos en el dump.

En cargas de grandes volúmenes, `TRUNCATE` es preferible a `REPLACE` porque evita la sobrecarga del re-logging del DDL y conserva los objetos dependientes ya presentes en el esquema destino.
