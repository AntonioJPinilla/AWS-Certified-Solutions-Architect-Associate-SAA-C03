# 05: Servicios de bases de datos - Aprendizaje ultra-rápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## RDS (Relational Database Service)

### Motores compatibles
- PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, **Aurora**

### Características clave
- **Copias de seguridad automatizadas**: 1-35 días (7 predeterminados), PITR
- **Instantáneas manuales**: se conservan para siempre
- **Multi-AZ**: replicación síncrona, **recuperación de desastres** (no escalado de lecturas)
- **Réplicas de lectura**: asíncronas, **escalado de lecturas**, máximo **15**
- **Escalado automático del almacenamiento**: aumenta automáticamente cuando queda poco

### Multi-AZ frente a réplicas de lectura
| Característica | Multi-AZ | Réplica de lectura |
|---------|----------|--------------|
| Propósito | Alta disponibilidad | Escalado de lecturas |
| Replicación | Síncrona | Asíncrona |
| Conmutación por error | Automática | Promoción manual |
| Misma región | Sí | Puede ser entre regiones |
| Punto de conexión | DNS único | DNS separado |
| Instancia en espera legible | No | Sí |

### Copias de seguridad de RDS
- **Automatizadas**: completa diaria + registros de transacciones cada 5 min
- **Se eliminan con la instancia** (se pueden conservar)
- **Instantáneas manuales**: iniciadas por el usuario, se conservan para siempre

## Aurora

### Características de Aurora
- **Propietaria de AWS** (compatible con MySQL/PostgreSQL)
- Rendimiento **5 veces MySQL, 3 veces PostgreSQL**
- **Almacenamiento**: 10 GB → 128 TB (crece automáticamente en incrementos de 10 GB)
- **6 copias** en 3 AZ (quórum de escritura 4/6, quórum de lectura 3/6)
- **Autorreparable** (replicación entre pares)
- **Conmutación por error automática** <30 segundos
- **15 réplicas de lectura** (MySQL tiene un máximo de 5)

### Puntos de conexión de Aurora
- **Punto de conexión de escritura**: apunta al maestro (lectura/escritura)
- **Punto de conexión de lectura**: equilibrio de carga entre réplicas de lectura
- **Punto de conexión personalizado**: subconjunto de instancias

### Aurora Serverless
- **Escalado automático** según la carga
- **Pago por segundo** utilizado
- **Caso de uso**: cargas de trabajo poco frecuentes e impredecibles

### Aurora Global Database
- **1 región primaria** (lectura/escritura)
- **Hasta 10 regiones secundarias** (solo lectura) *(2025: antes 5)*
- Retardo de replicación **<1 segundo**
- **RTO <1 minuto** para recuperación de desastres

## DynamoDB

### Conceptos básicos de DynamoDB
- Base de datos **NoSQL** de clave-valor y documentos
- Latencia de **milisegundos de un solo dígito**
- **Sin servidor**, totalmente administrada
- **Tamaño máximo de elemento**: 400 KB
- Capacidad con **escalado automático**

### Claves primarias
- **Clave de partición**: hash, identificador único
- **Clave de partición + clave de ordenación**: compuesta, consultas flexibles

### Capacidad de lectura/escritura
- **Aprovisionada**: se establecen RCU/WCU (más barata, predecible)
- **Bajo demanda**: pago por solicitud (carga impredecible)
- **1 WCU** = 1 KB/s de escritura
- **1 RCU** = 4 KB/s con consistencia fuerte (u 8 KB/s con consistencia eventual)

### Características de DynamoDB
- **Global Tables**: multirregión, multiactiva, replicación <1 s
- **DynamoDB Streams**: flujo ordenado de cambios de elementos (retención 24 h)
- **TTL**: eliminación automática de elementos expirados
- **DAX**: caché en memoria, latencia de microsegundos
- **Copias de seguridad**: bajo demanda o PITR (35 días)

### Índices de DynamoDB
- **Índice secundario local (LSI)**: misma clave de partición, distinta clave de ordenación, **máximo 5**, **se debe crear con la tabla**
- **Índice secundario global (GSI)**: clave de partición/ordenación diferente, **máximo 20**, se puede crear en cualquier momento

## ElastiCache

### Motores de ElastiCache
- **Redis**: persistencia, copia de seguridad/restauración, Multi-AZ, réplicas de lectura, pub/sub
- **Memcached**: simple, multihilo, sin persistencia

### Estrategias de caché
- **Carga diferida**: se almacena en caché cuando falla una lectura (posibles datos obsoletos)
- **Escritura directa (write-through)**: se escribe en la caché cuando se actualiza la base de datos (sin datos obsoletos)
- **TTL**: agregar expiración a los elementos de la caché

### Redis frente a Memcached
| Característica | Redis | Memcached |
|---------|-------|-----------|
| Persistencia | ✅ | ❌ |
| Copia de seguridad | ✅ | ❌ |
| Multi-AZ | ✅ | ❌ |
| Réplicas de lectura | ✅ | ❌ |
| Pub/Sub | ✅ | ❌ |
| Multihilo | ❌ | ✅ |

## Redshift
- **Almacén de datos** (OLAP, análisis)
- Almacenamiento **columnar**, ejecución paralela de consultas
- **Escala de petabytes**
- **No para OLTP** (use RDS/Aurora)
- **Redshift Spectrum**: consulta S3 directamente

## DocumentDB
- **Compatible con MongoDB**
- Totalmente administrada, alta disponibilidad
- Replica 6 copias en 3 AZ

## Neptune
- **Base de datos de grafos**
- Redes sociales, detección de fraude
- Grafos de conocimiento

## QLDB (Quantum Ledger Database)
- Libro mayor **inmutable**
- Verificable criptográficamente
- Transacciones financieras, cadena de suministro

## Timestream
- Base de datos de **series temporales**
- IoT, métricas operativas

## Consejos rápidos para el examen
- **Multi-AZ**: recuperación de desastres, no escalado de lecturas
- **Réplicas de lectura**: escalado de lecturas, pueden estar entre regiones
- **Aurora**: mejor rendimiento, propietaria de AWS
- **DynamoDB**: NoSQL, latencia de milisegundos de un solo dígito
- **ElastiCache**: latencia por debajo del milisegundo
- **Redis**: funciones avanzadas, persistencia
- **Memcached**: simple, multihilo
- **Redshift**: almacén de datos, análisis
- **Cifrado en reposo**: disponible para todas las bases de datos
- **Copias de seguridad automatizadas**: RDS 1-35 días

---

> **Nota de revisión:** la afirmación «15 réplicas de lectura (MySQL tiene un máximo de 5)» es incorrecta para RDS. RDS para MySQL, MariaDB y PostgreSQL permite hasta 15 réplicas de lectura; el límite de 5 corresponde a RDS para Oracle y SQL Server. Aurora permite hasta 15.
