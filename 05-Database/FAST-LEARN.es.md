# ⚡ Aprendizaje rápido - Servicios de bases de datos

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)

> **Tiempo para completar**: 60-75 minutos | **Ponderación en el examen**: ~15-20 %

## 🎯 Conceptos imprescindibles (5 minutos)

### Selector de servicios de bases de datos (RANDI-NERD)
```
¿SQL RELACIONAL? → RDS (RDBMS administrado)
¿NoSQL CLAVE-VALOR? → DynamoDB
¿CACHÉ? → ElastiCache (Redis/Memcached)
¿ALMACÉN DE DATOS? → Redshift
¿GRAFOS? → Neptune
¿EN MEMORIA? → ElastiCache
¿SERIES TEMPORALES? → Timestream
¿LIBRO MAYOR? → QLDB
¿DOCUMENTOS? → DocumentDB (compatible con MongoDB)
```

**Ayuda memorística**: «RDS para relacional, Dynamo para datos dinámicos»

## 📊 Tablas de referencia rápida

### Motores de bases de datos RDS
| Motor | Tipo | Almacenamiento máximo | Caso de uso |
|--------|------|-------------|----------|
| **MySQL** | Código abierto | 64 TiB | Aplicaciones web, uso general |
| **PostgreSQL** | Código abierto | 64 TiB | Características avanzadas |
| **MariaDB** | Código abierto | 64 TiB | Derivado de MySQL |
| **Oracle** | Comercial | 64 TiB | Aplicaciones empresariales |
| **SQL Server** | Comercial | 16 TiB | Ecosistema de Microsoft |
| **Aurora** | Propietario de AWS | 128 TiB | Alto rendimiento |

### RDS frente a Aurora frente a DynamoDB
| Característica | RDS | Aurora | DynamoDB |
|---------|-----|--------|----------|
| **Tipo** | SQL | SQL | NoSQL |
| **AZ** | Única/Multi-AZ | Multi-AZ (predeterminado) | Multi-AZ (predeterminado) |
| **Réplicas de lectura** | Hasta 5 | Hasta 15 | N/A |
| **Escalado** | Vertical | Vertical + horizontal | Horizontal (automático) |
| **Rendimiento** | Estándar | 5 veces MySQL, 3 veces PostgreSQL | Milisegundos |
| **Mantenimiento** | Algo necesario | Mínimo | Ninguno |
| **Costo** | $$ | $$$ | $ (pago por uso) |

## 🔥 Temas frecuentes del examen

### 1. RDS Multi-AZ frente a réplicas de lectura
```
MULTI-AZ (ALTA DISPONIBILIDAD)
├── Replicación síncrona
├── Conmutación por error automática (< 2 min)
├── Solo en la misma región
├── Un nombre DNS (automático)
├── La instancia en espera NO es legible
└── Uso: recuperación de desastres, alta disponibilidad

RÉPLICAS DE LECTURA (ESCALADO DE LECTURAS)
├── Replicación asíncrona
├── Sin conmutación por error automática
├── Se admite el despliegue entre regiones
├── Cada una tiene su propio DNS
├── Las réplicas SÍ son legibles
└── Uso: cargas de trabajo con muchas lecturas, informes
```

**Ayuda memorística**: Multi-AZ = disponibilidad, réplica de lectura = rendimiento de lectura

### 2. Características de Aurora (¡crítico!)
```
VENTAJAS DE AURORA
├── 5 veces más rápida que MySQL
├── 3 veces más rápida que PostgreSQL
├── Hasta 15 réplicas de lectura
├── Almacenamiento con escalado automático (10 GB → 128 TB)
├── 6 copias en 3 AZ
├── Almacenamiento autorreparable
├── Conmutación por error automática < 30 segundos
└── Backtrack (punto en el tiempo sin restauración)

AURORA SERVERLESS
├── Escala automáticamente el cálculo
├── Pago por segundo
├── Adecuado para cargas de trabajo impredecibles
└── Pausa automática cuando está inactivo
```

### 3. Conceptos clave de DynamoDB
| Concepto | Descripción | Consejo para el examen |
|---------|-------------|----------|
| **Clave de partición** | Clave primaria (hash) | Identificador único |
| **Clave de ordenación** | Segunda clave opcional | Consultas de rango |
| **GSI** | Índice secundario global | Consultar por atributos que no son clave |
| **LSI** | Índice secundario local | Misma clave de partición, distinta ordenación |
| **Streams** | Captura de cambios | Activar Lambda |
| **DAX** | Caché en memoria | Latencia de microsegundos |

**Modos de capacidad**:
- **Aprovisionado**: se establecen RCU/WCU (más barato si es predecible)
- **Bajo demanda**: pago por solicitud (tráfico impredecible)

### 4. Comparación rápida de ElastiCache
| Característica | Redis | Memcached |
|---------|-------|-----------|
| **Tipos de datos** | Complejos (listas, conjuntos) | Simples (cadenas) |
| **Persistencia** | Sí (instantáneas) | No |
| **Replicación** | Sí (Multi-AZ) | No |
| **Copia de seguridad** | Sí | No |
| **Multihilo** | No | Sí |
| **Caso de uso** | Caché avanzada | Caché simple |

**Ayuda memorística**: «Redis = funciones completas, Memcached = solo memoria»

## 💡 Escenarios habituales del examen

### Escenario 1: alta disponibilidad para RDS
**P**: La base de datos debe sobrevivir a un fallo de AZ con un tiempo de inactividad mínimo
**✅ RESPUESTA**: Habilitar el despliegue RDS Multi-AZ (conmutación por error automática)

### Escenario 2: carga de trabajo con muchas lecturas
**P**: La base de datos experimenta un tráfico de lectura elevado; las escrituras son normales
**✅ RESPUESTA**: Agregar réplicas de lectura de RDS (hasta 5 o 15 para Aurora)

### Escenario 3: lecturas globales de baja latencia
**P**: Usuarios de todo el mundo necesitan acceso rápido de lectura a los datos
**✅ RESPUESTA**: DynamoDB Global Tables (multirregión, activa-activa)

### Escenario 4: reducir la carga de la base de datos
**P**: Las mismas consultas llegan repetidamente a la base de datos
**✅ RESPUESTA**: ElastiCache (Redis o Memcached) delante de la base de datos

### Escenario 5: uso impredecible de la base de datos
**P**: El uso de la base de datos varía mucho y a veces está inactiva
**✅ RESPUESTA**: Aurora Serverless (escalado automático, pago por segundo)

### Escenario 6: recuperación en un punto en el tiempo
**P**: Se necesita recuperar la base de datos a una hora específica de ayer
**✅ RESPUESTA**: Copias de seguridad automatizadas de RDS (retención 1-35 días) + restauración

### Escenario 7: NoSQL con rendimiento constante
**P**: Se necesita latencia de milisegundos de un solo dígito a cualquier escala
**✅ RESPUESTA**: DynamoDB (NoSQL totalmente administrado)

### Escenario 8: almacén de datos para análisis
**P**: Ejecutar consultas complejas sobre petabytes de datos
**✅ RESPUESTA**: Amazon Redshift (almacenamiento columnar, MPP)

## 🎓 Consejos para aprender rápido

### Tipos de copias de seguridad de RDS
```
COPIAS DE SEGURIDAD AUTOMATIZADAS
├── Copia completa diaria durante la ventana de mantenimiento
├── Registros de transacciones cada 5 minutos
├── Recuperación en un punto en el tiempo (retención 1-35 días)
├── Se eliminan cuando se elimina la instancia de RDS
└── Almacenamiento gratuito = tamaño de la base de datos

INSTANTÁNEAS MANUALES
├── Iniciadas por el usuario
├── Se conservan indefinidamente
├── Se pueden copiar a otra región
├── NO se eliminan cuando se elimina la instancia de RDS
└── Se cobra por el almacenamiento
```

### Consistencia de DynamoDB
```
LECTURAS CON CONSISTENCIA EVENTUAL (PREDETERMINADAS)
├── Pueden no reflejar una escritura reciente
├── Más baratas (1 RCU = 8 KB)
└── Uso: la mayoría de los casos

LECTURAS CON CONSISTENCIA FUERTE
├── Reflejan todas las escrituras exitosas
├── Más costosas (1 RCU = 4 KB)
└── Uso: cuando se necesitan los datos más recientes
```

### Opciones de escalado de RDS
```
ESCALADO VERTICAL
└── Cambiar el tipo de instancia
└── Requiere tiempo de inactividad (Multi-AZ lo minimiza)
└── Uso: se necesita más CPU/RAM

ESCALADO HORIZONTAL (LECTURAS)
└── Agregar réplicas de lectura
└── Sin tiempo de inactividad
└── Uso: cargas de trabajo con muchas lecturas

ESCALADO DE ALMACENAMIENTO
└── Aumentar el tamaño del almacenamiento
└── Sin tiempo de inactividad
└── Escalado automático disponible
```

## 📝 Datos rápidos

### Límites importantes de RDS
- **Máximo de réplicas de lectura**: 5 (RDS normal), 15 (Aurora)
- **Retención de copias de seguridad**: 0-35 días (0 = deshabilitada)
- **Multi-AZ**: conmutación por error automática < 2 minutos
- **Cifrado**: no se puede cifrar una base de datos existente (hay que crear una nueva)
- **Tipos de instancia**: db.t3, db.m5, db.r5, etc.

### Rendimiento de DynamoDB
- Latencia de **milisegundos de un solo dígito**
- **DAX**: latencia de microsegundos (caché en memoria)
- **Clave de partición**: elegir una de alta cardinalidad (muchos valores únicos)
- **Particiones activas**: evitar → distribuir el acceso de manera uniforme

### Componentes de precios de Aurora
1. **Almacenamiento**: $0.10/GB-mes (se escala automáticamente)
2. **Solicitudes de E/S**: $0.20/millón de solicitudes
3. **Copias de seguridad**: gratuitas hasta el tamaño de la base de datos
4. **Transferencia de datos**: tarifas estándar de AWS

### Datos rápidos de Redshift
- **Tipo**: almacén de datos (OLAP, no OLTP)
- **Almacenamiento columnar**: rápido para análisis
- **Procesamiento masivamente paralelo (MPP)**
- **Escala de petabytes**
- **Una sola AZ** (no Multi-AZ)
- **Instantáneas**: en S3, se pueden copiar a otras regiones

## 🚀 Repaso maestro de 5 minutos

### Árbol de decisión de bases de datos
```
1. ¿Qué tipo de datos?
   RELACIONALES (SQL) → Continuar con 2
   CLAVE-VALOR (NoSQL) → DynamoDB
   CACHÉ → ElastiCache
   ANALÍTICA → Redshift
   
2. ¿Se necesita la optimización de AWS?
   SÍ → Aurora (5 veces MySQL, 3 veces PostgreSQL)
   NO → RDS (MySQL, PostgreSQL, etc.)
   
3. Para ElastiCache, ¿se necesita persistencia?
   SÍ → Redis
   NO → Memcached
   
4. Para DynamoDB, ¿el tráfico es predecible?
   SÍ → Capacidad aprovisionada
   NO → Capacidad bajo demanda
```

### Prácticas recomendadas para RDS
✅ Habilitar copias de seguridad automatizadas (1-35 días)
✅ Usar Multi-AZ en producción
✅ Cifrar las bases de datos con datos sensibles
✅ Usar réplicas de lectura para cargas con muchas lecturas
✅ Monitorear con CloudWatch/Performance Insights
✅ Ventanas de mantenimiento regulares
✅ Usar autenticación de base de datos de IAM
✅ Habilitar la protección contra eliminación en producción

### Prácticas recomendadas para DynamoDB
✅ Elegir una buena clave de partición (alta cardinalidad)
✅ Usar GSI para patrones de consulta alternativos
✅ Habilitar DynamoDB Streams para el seguimiento de cambios
✅ Usar DAX para cargas de trabajo con muchas lecturas y compatibles con caché
✅ Habilitar la recuperación en un punto en el tiempo para tablas críticas
✅ Usar el modo bajo demanda para tráfico impredecible
✅ Habilitar el cifrado en reposo

### Errores habituales que se deben evitar
❌ Usar Multi-AZ para escalar lecturas (use réplicas de lectura)
❌ No habilitar copias de seguridad automatizadas
❌ Elegir mal la clave de partición de DynamoDB (particiones activas)
❌ Usar Redshift para OLTP (es para OLAP)
❌ Olvidar que Aurora solo es compatible con MySQL/PostgreSQL
❌ No usar ElastiCache para consultas repetidas
❌ Pensar que la instancia en espera de Multi-AZ es legible (¡no lo es!)
❌ Usar capacidad aprovisionada para tráfico impredecible de DynamoDB

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)

1. ¿Máximo de réplicas de lectura para Aurora? __
2. ¿La instancia en espera de Multi-AZ es legible? __
3. ¿Modelos de consistencia de DynamoDB? __
4. ¿Qué caché admite persistencia? __
5. ¿Retención máxima de copias de seguridad para RDS? __
6. ¿Hasta cuánto escala el almacenamiento de Aurora? __
7. ¿Qué es más rápido: Redis o DAX para DynamoDB? __
8. ¿Redshift es para OLTP u OLAP? __

---

### Cifrado de RDS
```
CIFRADO EN REPOSO
├── Cifrado con KMS
├── Debe habilitarse al crear la instancia
├── No se puede cifrar una instancia existente (crear una nueva desde una instantánea)
└── Cifra: datos, copias de seguridad, instantáneas, réplicas

CIFRADO EN TRÁNSITO
├── Certificados SSL/TLS
└── Forzar con el parámetro rds.force_ssl
```

### Opciones de migración de bases de datos
| Origen | Destino | Herramienta |
|--------|--------|------|
| Base de datos local | RDS | DMS (Database Migration Service) |
| RDS | RDS | Instantáneas o DMS |
| Motores diferentes | Cualquiera | DMS + SCT (conversión de esquema) |
| Conjuntos de datos grandes | RDS | Snowball + DMS |

### Aurora Global Database
- **Regiones**: hasta 10 regiones secundarias *(actualizado de 5 en 2025)*
- **Latencia**: replicación entre regiones < 1 segundo
- **Recuperación**: RTO < 1 minuto
- **Réplicas de lectura**: 16 en total entre las regiones secundarias
- **Caso de uso**: aplicaciones globales, DR

## ⏱️ Siguientes pasos
- Tiempo dedicado: ~60-75 min
- Práctica: crear una instancia de RDS y una tabla de DynamoDB
- Listo para: preguntas de práctica de bases de datos
- Continuar con: [Módulo 06 - Redes](../06-Networking/FAST-LEARN.md)

---

**Respuestas rápidas**: 
1) 15
2) No (solo durante la conmutación por error)
3) Consistencia eventual y consistencia fuerte
4) Redis (Memcached no)
5) 35 días
6) 128 TiB
7) DAX (microsegundos frente a milisegundos)
8) OLAP (análisis, no transacciones)

---

> **Nota de revisión:** el límite de «hasta 5» réplicas de lectura de RDS no es general. RDS para MySQL, MariaDB y PostgreSQL permite hasta 15; RDS para Oracle y SQL Server, hasta 5. Aurora permite hasta 15. La tabla y el dato rápido deben interpretarse según el motor.

> **Nota de revisión:** la afirmación «Redshift: una sola AZ (no Multi-AZ)» está desactualizada. Amazon Redshift admite despliegues Multi-AZ con clústeres RA3; la alta disponibilidad no es exclusiva de una única AZ.

> **Nota de revisión:** «16 réplicas de lectura en total entre las regiones secundarias» debe entenderse como hasta 16 instancias de lectura por cada clúster secundario, no como un total agregado entre todas las regiones.
