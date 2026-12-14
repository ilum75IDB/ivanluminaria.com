---
categories:
- mysql
date: '2026-12-15'
description: 'Cómo elegir la topología de réplica MySQL para un sistema crítico en
  producción: análisis comparativo con un caso real en administración pública.'
draft: false
image: replica-mysql-in-produzione-asincrona-semi-sincrona-o-group-replication.cover.jpg
seoTitle: 'Réplica MySQL: asíncrona, semi-síncrona o Group Replication'
tags:
- mysql
- replication
- high-availability
- group-replication
- semi-sync
title: 'La llamada de última hora: réplica MySQL asincrona, semi-síncrona o Group
  Replication'
translationKey: replica_mysql_in_produzione_asincrona_semi_sincrona_o_group_replication
webo_generated_at: 2026-12-14
webo_status: scheduled
---

## La llamada de última hora

Eran casi las seis cuando llegó la llamada. El jefe, directo como siempre: "Mañana a las nueve tenemos una reunión con el organismo. Quieren entender cómo garantizar la continuidad del portal institucional. Prepara algo sólido sobre la réplica MySQL."

Tenía a Marco sentado frente a mí — un compañero junior que vendría a la reunión. Lo miré, él levantó los ojos del monitor, y los dos entendimos que la tarde iba a tomar una dirección muy concreta.

El portal en cuestión presta servicios a los ciudadanos: trámites de registro civil, solicitudes de servicio, acceso a documentos. Una interrupción no es un contratiempo técnico que gestionar en silencio — es una noticia. La base de datos subyacente corre sobre MySQL 8.0, con una carga predominantemente de lectura y ventanas de escritura concentradas en las horas punta de las oficinas de atención. El organismo ya había sufrido una interrupción de varias horas unos meses antes, no por un fallo del propio database, sino por un problema de failover mal configurado. Ahora querían garantías arquitectónicas, no palabras de tranquilidad.

La pregunta técnica era clara: ¿qué topología de réplica adoptar? ¿Réplica asíncrona, semi-síncrona, o MySQL Group Replication? Cada una tiene un perfil de compromisos distinto, y elegir la equivocada habría significado o bien sobrediseñar un sistema que el equipo del organismo no sabría mantener, o bien dejarlo desprotegido con una arquitectura que no aguantaba los requisitos de continuidad declarados.

Abrí un documento en blanco y le dije a Marco: "Empezamos por los requisitos, no por la tecnología."

## Leer la carga antes de elegir la arquitectura

Antes de tocar cualquier parámetro de configuración, pasamos media hora construyendo el perfil de carga real del sistema. Es un paso que se salta con frecuencia cuando hay prisa, y casi siempre se paga el precio después.

El portal tenía un patrón de acceso predecible: lecturas distribuidas a lo largo de la jornada laboral, escrituras concentradas entre las 8:30 y las 12:30 cuando las oficinas de atención presencial están abiertas. La base de datos `public_portal` contenía tres tablas principales: `citizen_registry` (datos de registro civil, actualizaciones frecuentes pero con baja concurrencia), `service_requests` (inserciones continuas durante las horas de oficina, lecturas distribuidas) y `audit_log` (insert-only, volumen alto, sin lecturas en producción).

La proporción lecturas/escrituras era aproximadamente 85/15 en horas normales, con picos de escritura que llevaban la proporción a 60/40 durante las ventanas de atención. Un sistema orientado a las lecturas, pero con una componente de escritura que no se podía ignorar — especialmente para `citizen_registry`, donde la coherencia de los datos de registro era un requisito explícito del cliente.

El parámetro crítico era el RPO: ¿cuántos datos podían permitirse perder en caso de fallo del nodo primario? La respuesta del organismo, tras cierta discusión, fue tajante: cero para las transacciones sobre `citizen_registry`, unos pocos segundos de tolerancia para `service_requests`, y ninguna restricción estricta para `audit_log`.

Con este cuadro en mano, pudimos evaluar las tres opciones de forma estructurada.

## Réplica asíncrona: simple, robusta, con un riesgo que hay que entender

La réplica asíncrona es el modelo por defecto de MySQL. El nodo primario escribe en el binlog [3], el hilo de réplica en el nodo secundario lee y aplica los eventos de forma independiente. El primario no espera ninguna confirmación: commit realizado, respuesta al cliente, fin.

```bash
# Configuración base binlog en el nodo primario
# /etc/mysql/mysql.conf.d/mysqld.cnf

[mysqld]
server_id       = 1
log_bin         = /var/log/mysql/mysql-bin.log
binlog_format   = ROW
binlog_row_image = FULL
```

La simplicidad es real. La configuración está consolidada, la documentación es abundante, el comportamiento en caso de failover es predecible. Para escenarios de reporting o disaster recovery geográfico — donde un nodo de analytics separado (`mysql-node-03` en nuestro esquema) consume datos con un lag aceptable — sigue siendo la elección correcta.

El riesgo, sin embargo, es estructural: el lag de réplica. Entre el momento en que el primario ejecuta el commit y el momento en que el secundario aplica la misma transacción, existe una ventana temporal. En condiciones normales está en el orden de los milisegundos. Bajo carga, o con transacciones largas, puede crecer hasta segundos o minutos. Si el primario cae durante esa ventana, los datos aún no replicados se pierden.

Para `citizen_registry` — datos de registro civil de ciudadanos — esto era inaceptable. La réplica asíncrona pura quedaba fuera de los requisitos.

Marco hizo la pregunta correcta: "¿Y si usamos la réplica asíncrona solo para el nodo de analytics y ponemos otra cosa para el failover?" Exacto. Eso es lo que construimos.

## Réplica semi-síncrona: el compromiso que funciona

La réplica semi-síncrona [1] introduce un mecanismo de acknowledgement: antes de devolver el control al cliente, el hilo de escritura en el primario espera que al menos un slave haya recibido y escrito los eventos en su propio relay log. No que los haya aplicado — solo recibido. La diferencia es sutil pero importante.

```bash
# Habilitación semi-sync en el nodo primario (mysql-node-01)
# Requiere el plugin instalado

INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';

SET GLOBAL rpl_semi_sync_master_enabled = ON;
SET GLOBAL rpl_semi_sync_master_wait_point = AFTER_SYNC;
SET GLOBAL rpl_semi_sync_master_timeout = 10000; -- 10 segundos
```

```bash
# En el nodo réplica semi-síncrona (mysql-node-02)

INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';

SET GLOBAL rpl_semi_sync_slave_enabled = ON;
```

El parámetro `rpl_semi_sync_master_wait_point = AFTER_SYNC` merece atención. Establece el punto de espera *después* de la escritura en el binlog del primario pero *antes* del commit en el motor de almacenamiento. Esto garantiza que, si el primario cae después de haber recibido el ACK del slave, el slave ya tiene los datos — aunque el commit en el primario no se haya completado. Es la configuración más segura para el RPO.

El impacto en la latencia es real y hay que medirlo, no estimarlo. En las pruebas sobre el portal del organismo, la latencia media de las transacciones de escritura pasó de 2,1 ms con réplica asíncrona a 14,5 ms con semi-síncrona activa. Un aumento de aproximadamente siete veces en valor absoluto, pero en términos de experiencia de usuario — operaciones de ventanilla que de todos modos duran varios segundos por la cumplimentación de formularios — completamente invisible.

Hay un comportamiento que conviene conocer: si ningún slave responde dentro del timeout configurado (`rpl_semi_sync_master_timeout`), el primario degrada automáticamente a modo asíncrono. Es un fallback de seguridad para evitar que un problema de red bloquee las escrituras, pero significa que la garantía semi-síncrona no es absoluta. Hay que monitorizarlo.

## MySQL Group Replication: cuando la consistencia fuerte tiene un coste

MySQL Group Replication [2] es una arquitectura diferente por naturaleza, no solo por configuración. Cada nodo participa en un protocolo de consenso basado en Paxos: una transacción se certifica por todos los miembros del grupo antes de aplicarse. En modo single-primary, un único nodo acepta escrituras; en modo multi-primary, todos los nodos pueden escribir, con un mecanismo de detección y resolución de conflictos.

La consistencia es fuerte. El RPO en caso de fallo de un nodo es cero por definición, no por configuración. Para sistemas con requisitos de coherencia absoluta y equipos de infraestructura maduros, es la elección correcta.

El problema, en este caso concreto, estaba en otro lado.

MGR tiene requisitos de red estrictos: latencia baja y estable entre los nodos, sin pérdida de paquetes, conectividad simétrica. La infraestructura del organismo estaba alojada en un centro de datos de la administración pública con SLA de red definidos pero no excepcionales. Sobre todo, el equipo técnico interno que tendría que mantener el sistema tenía experiencia con MySQL estándar pero ninguna familiaridad con la gestión de un cluster Paxos: split-brain, quorum loss, gestión de los miembros expulsados del grupo.

Le pedí a Marco que estimara cuánto tiempo haría falta para formar al equipo interno en MGR hasta un nivel operativo suficiente. Su respuesta — "meses, no semanas" — era honesta y correcta.

Una arquitectura que nadie sabe mantener en producción no es una arquitectura robusta. Es una bomba de relojería con un temporizador que no sabes leer.

## Las preguntas de Marco y la decisión sobre el terreno

Eran casi las once cuando sacamos conclusiones. Marco tenía una hoja llena de apuntes y una pregunta que resumía bien el razonamiento: "¿Entonces MGR es mejor sobre el papel, pero la semi-síncrona es mejor para ellos?"

Sí. Y el "mejor" no es relativo — es contextual a las restricciones reales.

La topología que propusimos era esta:

- `mysql-node-01`: nodo primario, semi-sync master
- `mysql-node-02`: réplica semi-síncrona, candidata al failover automático con ProxySQL o MySQL Router
- `mysql-node-03`: réplica asíncrona, dedicada exclusivamente al nodo de analytics y reporting (lee `audit_log` y agregados de `service_requests` sin impactar al primario)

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

El RPO para `citizen_registry` y `service_requests` quedaba garantizado a cero para las transacciones confirmadas en semi-sync. El nodo de analytics absorbía la carga de lectura pesada sin tocar el primario. La complejidad operativa era manejable con las competencias existentes del equipo.

No era la solución más elegante en la pizarra. Era la solución correcta para ese contexto.

## La mesa de la mañana siguiente

La reunión duró hora y media. Al otro lado de la mesa estaban el responsable de IT del organismo, un funcionario técnico y un representante del proveedor que gestionaba la infraestructura.

La parte técnica la presentamos en dos niveles. Para el responsable de IT: "Con esta configuración, si el servidor principal cae, el servidor de respaldo ya tiene todos los datos confirmados. El tiempo de restauración del servicio depende del procedimiento de failover, no de la pérdida de datos — porque los datos no se pierden." Para el funcionario técnico, que tenía un perfil más operativo: mostramos los parámetros de configuración, los valores de latencia medidos y el comportamiento esperado en caso de timeout semi-sync.

La pregunta más interesante llegó del proveedor: "¿Por qué no Group Replication? Es el estándar actual." La respuesta ya estaba en nuestro documento: "MGR es el estándar para equipos con experiencia en clusters distribuidos e infraestructuras de red certificadas para esos requisitos. Para este contexto, la semi-síncrona ofrece las mismas garantías de RPO en las transacciones críticas con una complejidad operativa que el equipo puede gestionar de forma autónoma."

Ninguna objeción sustancial. La arquitectura fue aprobada.

## Lo que queda en el cuaderno de Marco

De vuelta, Marco me preguntó si deberíamos haber empujado más por MGR — si habíamos "vendido" una solución inferior por comodidad.

La respuesta es no, y el razonamiento vale la pena fijarlo.

Una arquitectura de base de datos no se evalúa en aislamiento. Se evalúa en el contexto del equipo que la va a mantener, de la infraestructura sobre la que corre, de los requisitos reales del negocio y de la capacidad de la organización para responder a un incidente a las tres de la madrugada. MGR con un equipo sin formación no es alta disponibilidad — es alta complejidad sin las competencias para gestionarla.

La réplica semi-síncrona, configurada correctamente con `AFTER_SYNC` y un nodo de failover dedicado, cubre el requisito de RPO cero para las transacciones críticas. El nodo asíncrono separa la carga de analytics sin impactar las escrituras. La topología es documentable, testable, y el equipo interno puede aprender a gestionarla en semanas, no en meses.

Marco escribió en su cuaderno: "La complejidad correcta es la que puedes mantener." No es una frase mía — la sacó él, y describe bien el criterio que usamos.

La semana siguiente nos mandó un mensaje: había replicado la configuración en un entorno de pruebas y estaba experimentando con los timeouts semi-sync para entender el comportamiento de degradación a asíncrono. Eso es la transferencia de conocimiento que vale — no la reunión, sino lo que pasa después.

## Fuentes oficiales

1. MySQL 8.0 Reference Manual — [Semi-Synchronous Replication](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html) — cubre `rpl_semi_sync_master_enabled`, `rpl_semi_sync_master_wait_point`, comportamiento de fallback a asíncrono
2. MySQL 8.0 Reference Manual — [Group Replication](https://dev.mysql.com/doc/refman/8.0/en/group-replication.html) — cubre arquitectura Paxos, modos single-primary y multi-primary, requisitos de red
3. MySQL 8.0 Reference Manual — [Binary Log Options and Variables](https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html) — cubre `binlog_format`, `binlog_row_image`, configuración base de réplica
4. Percona Database Performance Blog — [MySQL Replication Best Practices](https://www.percona.com/blog/) — `<TODO: scout artículo específico sobre semi-sync tuning y failover best practices>`

## Glosario
- **[Binlog](/es/glossary/binlog/)** (MySQL) — Binary Log: archivo de registro secuencial que registra todos los cambios estructurales y de datos ejecutados en una instancia MySQL. Es el mecanismo fundamental sobre el que se basa la réplica y constituye el punto de partida para la recuperación point-in-time en caso de desastre.

- **[RPO](/es/glossary/rpo/)** (Recovery Point Objective) — Métrica de disaster recovery que define la cantidad máxima tolerable de datos que pueden perderse tras un fallo, expresada en unidades de tiempo. Un RPO de cero significa ninguna pérdida de datos confirmados.

- **[Semi-synchronous replication](/es/glossary/semi-synchronous-replication/)** (MySQL) — Modo de réplica en el que el hilo de escritura en el nodo primario espera la confirmación de recepción (ACK) de al menos un slave antes de completar el commit. Garantiza que los datos confirmados al cliente ya están presentes en al menos dos nodos.

- **[Paxos](/es/glossary/relay-log/)** (Distributed Systems) — Familia de protocolos para alcanzar el consenso distribuido en una red de nodos potencialmente no fiables. Utilizado como base de MySQL Group Replication para certificar las transacciones entre todos los miembros del grupo antes de su aplicación.

- **[Relay log](/es/glossary/binlog/)** (MySQL) — Archivo de log en el nodo réplica que almacena los eventos recibidos del binlog del primario antes de que se apliquen al motor de almacenamiento local. En la semi-síncrona, el ACK se envía al primario tras la escritura en el relay log, no tras la aplicación.
