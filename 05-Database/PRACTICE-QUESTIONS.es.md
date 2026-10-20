# Servicios de bases de datos - Preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales del examen** de certificación de AWS.

## Preguntas con formato de examen (SAA-C03)

---

### Pregunta 1
Una empresa necesita una base de datos relacional con escalado automático, alta disponibilidad en varias AZ y conmutación por error automática. Desea minimizar la administración de la base de datos. ¿Qué servicio debería utilizarse?

A. Amazon RDS MySQL  
B. Amazon Aurora  
C. Amazon DynamoDB  
D. Amazon Redshift  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Amazon Aurora** proporciona:
  - Compatibilidad con MySQL/PostgreSQL
  - 5 veces el rendimiento de MySQL, 3 veces el de PostgreSQL
  - Escalado automático (almacenamiento de hasta 128 TB)
  - Multi-AZ por diseño (6 copias en 3 AZ)
  - Conmutación por error automática (< 30 segundos)
  - Opción Serverless disponible

**Aurora frente a RDS**:
- **Aurora**: mejor rendimiento, almacenamiento con escalado automático, replicación más rápida
- **RDS**: MySQL/PostgreSQL estándar, más simple

**Características de Aurora**:
- Hasta 15 réplicas de lectura
- Copia de seguridad continua en S3
- Recuperación en un punto en el tiempo
- Backtrack (rebobinado de la base de datos)

**Referencias:** Amazon Aurora, RDS frente a Aurora
</details>

---

### Pregunta 2
Una aplicación requiere latencia inferior al milisegundo para operaciones de lectura y escritura, con escalado automático para gestionar millones de solicitudes por segundo. ¿Qué base de datos debería utilizarse?

A. Amazon RDS  
B. Amazon DynamoDB  
C. Amazon Aurora  
D. Amazon DocumentDB  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Amazon DynamoDB** es una base de datos NoSQL totalmente administrada
  - Latencia de milisegundos de un solo dígito
  - Escala a más de 10 billones de solicitudes al día
  - Escalado automático
  - Replicación Multi-AZ integrada
  - Opción sin servidor (precio bajo demanda)

**Características de DynamoDB**:
- Base de datos de clave-valor y documentos
- DynamoDB Streams (captura de cambios)
- Global Tables (replicación multirregión)
- DynamoDB Accelerator (DAX) para latencia de microsegundos
- Recuperación en un punto en el tiempo
- Modos de capacidad bajo demanda y aprovisionada

**Cuándo usar DynamoDB**:
- Se necesita escala extrema
- Cargas de trabajo variables
- Se necesita latencia inferior a 10 ms
- Modelo de datos de clave-valor o documentos

**Referencias:** Amazon DynamoDB, bases de datos NoSQL
</details>

---

### Pregunta 3
Una empresa quiere almacenar en caché los resultados de las consultas a la base de datos para reducir la carga de lectura en su base de datos RDS y mejorar los tiempos de respuesta. ¿Qué servicio debería utilizarse?

A. Amazon CloudFront  
B. Amazon ElastiCache  
C. DynamoDB Accelerator (DAX)  
D. Amazon S3  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Amazon ElastiCache** proporciona almacenamiento en caché en memoria
  - Motores Redis o Memcached
  - Latencia de microsegundos
  - Reduce la carga de la base de datos
  - Almacenamiento de sesiones
  - Tablas de clasificación, análisis en tiempo real

**Motores de ElastiCache**:

| Característica | Redis | Memcached |
|---------|-------|-----------|
| **Tipos de datos** | Avanzados (cadenas, conjuntos, conjuntos ordenados) | Simples (cadenas) |
| **Persistencia** | Sí (instantáneas) | No |
| **Replicación** | Sí (Multi-AZ) | No |
| **Pub/Sub** | Sí | No |
| **Conjuntos ordenados** | Sí (tablas de clasificación) | No |
| **Multihilo** | No | Sí |

**Patrón común**: Aplicación → ElastiCache → RDS (cache-aside)

**Referencias:** Amazon ElastiCache, estrategias de caché
</details>

---

### Pregunta 4
Un almacén de datos requiere consultas analíticas complejas sobre petabytes de datos. ¿Qué servicio de base de datos de AWS es MÁS adecuado?

A. Amazon RDS  
B. Amazon DynamoDB  
C. Amazon Redshift  
D. Amazon Aurora  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Amazon Redshift** es un servicio de almacén de datos
  - Almacenamiento columnar
  - Procesamiento masivamente paralelo (MPP)
  - Escala de petabytes
  - Consultas SQL (compatible con PostgreSQL)
  - Integración con S3, EMR, Glue

**Características de Redshift**:
- Almacenamiento columnar (mejor compresión, consultas más rápidas)
- Redshift Spectrum (consultar datos de S3 directamente)
- Copias de seguridad e instantáneas automáticas
- Cifrado en reposo y en tránsito
- Escalado de concurrencia (gestionar ráfagas de consultas)
- Caché de resultados

**Redshift frente a RDS**:
- **Redshift**: análisis, OLAP, almacén de datos
- **RDS**: transaccional, OLTP, base de datos operativa

**Casos de uso**:
- Inteligencia empresarial
- Análisis de datos históricos
- Análisis a gran escala
- Generación de informes

**Referencias:** Amazon Redshift, almacenamiento de datos
</details>

---

### Pregunta 5
Una aplicación MongoDB necesita migrarse a AWS con cambios mínimos. ¿Qué servicio debería utilizarse?

A. Amazon RDS  
B. Amazon DynamoDB  
C. Amazon DocumentDB  
D. Amazon Neptune  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Amazon DocumentDB** es una base de datos de documentos compatible con MongoDB
  - Totalmente administrada
  - Compatibilidad con MongoDB 3.6 y 4.0
  - Escala a millones de solicitudes por segundo
  - Replicación Multi-AZ
  - Copias de seguridad automáticas

**Características de DocumentDB**:
- Modelo de datos de documentos (JSON)
- Compatible con controladores y herramientas de MongoDB
- El almacenamiento se escala automáticamente hasta 64 TB
- Hasta 15 réplicas de lectura
- Copia de seguridad continua en S3

**Migración**: use AWS Database Migration Service (DMS)

**Cuándo usarlo**:
- Cargas de trabajo MongoDB existentes
- Datos orientados a documentos
- Se necesita un servicio administrado

**Referencias:** Amazon DocumentDB, MongoDB en AWS
</details>

---

### Pregunta 6
Una aplicación necesita almacenar relaciones entre entidades de datos (conexiones de redes sociales, detección de fraude). ¿Qué base de datos es MÁS adecuada?

A. Amazon RDS  
B. Amazon DynamoDB  
C. Amazon Neptune  
D. Amazon DocumentDB  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Amazon Neptune** es una base de datos de grafos
  - Almacena y consulta datos altamente conectados
  - Compatible con Gremlin y SPARQL
  - Consultas rápidas de relaciones
  - Replicación Multi-AZ

**Casos de uso de Neptune**:
- Redes sociales
- Detección de fraude
- Motores de recomendación
- Grafos de conocimiento
- Topología de red
- Cadena de suministro

**Grafos frente a relacional**:
- **Grafos**: relaciones complejas, recorridos
- **Relacional**: las uniones se vuelven costosas para relaciones profundas
- Las bases de datos de grafos optimizan las consultas de relaciones

**Referencias:** Amazon Neptune, bases de datos de grafos
</details>

---

### Pregunta 7
Una empresa necesita ejecutar una base de datos RDS con conmutación por error automática a una instancia en espera en otra AZ. ¿Qué debería configurarse?

A. Réplicas de lectura de RDS  
B. Despliegue Multi-AZ de RDS  
C. Instantáneas de RDS  
D. Replicación entre regiones de RDS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **RDS Multi-AZ** proporciona alta disponibilidad
  - Replicación síncrona a la instancia en espera
  - Conmutación por error automática (1-2 minutos)
  - Misma región, diferente AZ
  - Sin intervención manual

**Multi-AZ frente a réplicas de lectura**:

| Característica | Multi-AZ | Réplicas de lectura |
|---------|----------|---------------|
| **Propósito** | Alta disponibilidad | Escalado de lecturas |
| **Replicación** | Síncrona | Asíncrona |
| **Conmutación por error** | Automática | Promoción manual |
| **Acceso** | La instancia en espera no es accesible | Se puede leer de las réplicas |
| **Región** | La misma | La misma o entre regiones |

**Desencadenantes de la conmutación por error de Multi-AZ**:
- Fallo de AZ
- Fallo de instancia
- Fallo de almacenamiento
- Aplicación de parches de software (planificada)

**Referencias:** RDS Multi-AZ, alta disponibilidad
</details>

---

### Pregunta 8
Una aplicación requiere DynamoDB, pero necesita admitir consultas complejas con varios atributos. ¿Qué característica debería utilizarse?

A. DynamoDB Streams  
B. Índice secundario global (GSI) de DynamoDB  
C. Escalado automático de DynamoDB  
D. DynamoDB Accelerator (DAX)  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Índice secundario global (GSI)**:
  - Consulta por atributos que no son la clave primaria
  - Claves de partición y ordenación diferentes de las de la tabla base
  - Lecturas con consistencia eventual
  - Se puede agregar después de crear la tabla

**Tipos de índices de DynamoDB**:

| Tipo | Claves | Proyección | Creación |
|------|--------|------------|----------|
| **LSI** | Misma clave de partición | Se puede elegir | Solo al crear la tabla |
| **GSI** | Claves diferentes | Se puede elegir | En cualquier momento |

**Casos de uso de GSI**:
- Consultar por atributos diferentes
- Admitir varios patrones de acceso
- Consultas flexibles

**Ejemplo**:
- Tabla: clave de partición = UserID
- GSI: clave de partición = Email
- Ahora se puede consultar por correo electrónico

**Referencias:** índices de DynamoDB, GSI frente a LSI
</details>

---

### Pregunta 9
Una empresa quiere lograr latencia de microsegundos para las operaciones de lectura de DynamoDB. ¿Qué característica debería habilitarse?

A. DynamoDB Streams  
B. DynamoDB Global Tables  
C. DynamoDB Accelerator (DAX)  
D. Escalado automático de DynamoDB  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **DynamoDB Accelerator (DAX)**:
  - Caché en memoria para DynamoDB
  - Latencia de microsegundos (frente a milisegundos)
  - Totalmente administrado, alta disponibilidad
  - Sin cambios en el código de la aplicación (reemplazo directo)

**Beneficios de DAX**:
- Mejora del rendimiento 10 veces para cargas de trabajo con muchas lecturas
- Reduce la carga de lectura en DynamoDB
- Lecturas con consistencia eventual
- Caché de escritura directa (write-through)

**DAX frente a ElastiCache**:
- **DAX**: específico de DynamoDB, integración más sencilla
- **ElastiCache**: de propósito general, más control

**Cuándo usar DAX**:
- Cargas de trabajo con muchas lecturas
- Se necesita latencia de microsegundos
- Lecturas repetidas de los mismos elementos
- Subastas en tiempo real, juegos

**Referencias:** DynamoDB Accelerator (DAX), almacenamiento en caché
</details>

---

### Pregunta 10
Una base de datos RDS necesita gestionar un mayor tráfico de lectura. El tráfico de escritura es bajo. ¿Cuál es la solución MÁS rentable?

A. Actualizar a una instancia más grande  
B. Habilitar RDS Multi-AZ  
C. Crear réplicas de lectura de RDS  
D. Usar ElastiCache  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Réplicas de lectura de RDS**:
  - Replicación asíncrona
  - Descarga el tráfico de lectura de la instancia primaria
  - Hasta 15 réplicas (Aurora)
  - Misma región o entre regiones
  - Se pueden promover a instancias independientes

**Casos de uso de las réplicas de lectura**:
- Cargas de trabajo con muchas lecturas
- Informes/análisis (separados de producción)
- Recuperación de desastres entre regiones (promoción)
- Escalado de lecturas

**Beneficios**:
- Escalado rentable para lecturas
- Sin impacto en la instancia primaria
- Se pueden usar diferentes tipos de instancia

**Retardo de replicación**: monitorear con la métrica de CloudWatch

**Referencias:** réplicas de lectura de RDS, escalado de lecturas
</details>

---

### Pregunta 11
Una aplicación global requiere que las tablas de DynamoDB se repliquen en varias regiones de AWS con lecturas y escrituras locales de baja latencia. ¿Qué característica debería utilizarse?

A. DynamoDB Streams  
B. DynamoDB Global Tables  
C. Replicación entre regiones de DynamoDB  
D. AWS Database Migration Service  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **DynamoDB Global Tables**:
  - Replicación multirregión y multiactiva
  - Replicación bidireccional
  - Lectura/escritura local en cada región
  - Latencia inferior a un segundo
  - Resolución de conflictos (gana la última escritura)

**Requisitos de Global Tables**:
- DynamoDB Streams habilitado
- Mismo nombre de tabla en todas las regiones
- Misma estructura de clave primaria

**Casos de uso**:
- Aplicaciones globales
- Recuperación de desastres
- Alta disponibilidad multirregión
- Reducir la latencia para usuarios globales

**Referencias:** DynamoDB Global Tables, multirregión
</details>

---

### Pregunta 12
Una empresa necesita garantizar que las copias de seguridad de la base de datos RDS se conserven durante 90 días por motivos de cumplimiento. ¿Qué debería configurarse?

A. Copias de seguridad automatizadas con retención de 90 días  
B. Instantáneas manuales  
C. Copias de seguridad automatizadas (35 días) e instantáneas manuales  
D. Replicación entre regiones de RDS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Copias de seguridad automatizadas de RDS**: retención máxima de 35 días
- **Instantáneas manuales**: se conservan hasta que se eliminan explícitamente
- Para > 35 días: use instantáneas manuales

**Tipos de copias de seguridad de RDS**:

| Tipo | Retención | Se elimina con la base de datos | Caso de uso |
|------|-----------|-----------------|----------|
| **Automatizadas** | 1-35 días | Sí | Recuperación en un punto en el tiempo |
| **Manuales** | Hasta que se eliminen | No | Retención a largo plazo |

**Práctica recomendada para retención prolongada**:
1. Habilitar copias de seguridad automatizadas (35 días)
2. Crear instantáneas manuales para el largo plazo
3. Usar políticas de ciclo de vida para copiar a S3/Glacier

**Características de las copias de seguridad automatizadas**:
- Instantánea completa diaria
- Registros de transacciones cada 5 minutos
- Recuperación en un punto en el tiempo dentro del período de retención

**Referencias:** copias de seguridad de RDS, retención de copias de seguridad
</details>

---

### Pregunta 13
Una aplicación necesita almacenamiento de datos de series temporales para datos de sensores IoT con políticas automáticas de retención de datos. ¿Qué base de datos es MÁS adecuada?

A. Amazon DynamoDB  
B. Amazon RDS  
C. Amazon Timestream  
D. Amazon Redshift  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Amazon Timestream** está diseñado específicamente para datos de series temporales
  - IoT, DevOps, análisis
  - Gestión automática del ciclo de vida de los datos
  - Análisis de series temporales integrado
  - 1000 veces más rápida y 1/10 del costo que las bases de datos relacionales

**Características de Timestream**:
- Niveles automáticos (memoria → magnético)
- Funciones integradas de series temporales
- Sin servidor, escalado automático
- Consultas SQL

**Casos de uso**:
- Datos de sensores IoT
- Monitoreo de aplicaciones
- Métricas de DevOps
- Telemetría industrial

**Timestream frente a alternativas**:
- **DynamoDB**: NoSQL general, TTL manual
- **Redshift**: almacén de datos, no optimizado para series temporales
- **Timestream**: propósito específico, mejor para series temporales

**Referencias:** Amazon Timestream, bases de datos de series temporales
</details>

---

### Pregunta 14
Una empresa quiere migrar una base de datos Oracle local a AWS con un tiempo de inactividad mínimo. ¿Qué servicio debería utilizarse?

A. AWS Database Migration Service (DMS)  
B. AWS DataSync  
C. AWS Snowball  
D. Exportación/importación manual  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- **AWS DMS** (Database Migration Service):
  - Migrar bases de datos con un tiempo de inactividad mínimo
  - La base de datos de origen sigue operativa
  - Admite migraciones homogéneas y heterogéneas
  - Replicación continua de datos

**Tipos de migración de DMS**:
1. **Homogénea**: Oracle → Oracle, MySQL → Aurora MySQL
2. **Heterogénea**: Oracle → Aurora PostgreSQL (use SCT)

**Características de DMS**:
- Replicación continua
- Multi-AZ para alta disponibilidad
- Conmutación por error automática
- Compatible con muchos motores de bases de datos

**Pasos de la migración**:
1. Crear una instancia de replicación
2. Configurar los puntos de conexión de origen y destino
3. Crear una tarea de migración
4. Carga completa + CDC (Change Data Capture)
5. Cutover cuando esté listo

**Referencias:** AWS Database Migration Service, migración de bases de datos
</details>

---

### Pregunta 15
Una aplicación usa RDS MySQL. La empresa quiere cifrar una base de datos existente sin cifrar. ¿Cuál es el enfoque correcto?

A. Habilitar el cifrado en la base de datos existente  
B. Crear una instantánea cifrada y restaurarla en una nueva instancia cifrada  
C. Usar AWS KMS para cifrar en el lugar  
D. Exportar los datos y reimportarlos a una instancia cifrada  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **No se puede cifrar directamente una instancia de RDS existente**
- Se debe crear una copia cifrada

**Proceso de cifrado**:
1. Crear una instantánea de la base de datos sin cifrar
2. Copiar la instantánea con el cifrado habilitado
3. Restaurar la instantánea cifrada en una nueva instancia de base de datos
4. Actualizar el punto de conexión de la aplicación
5. Eliminar la instancia antigua

**Cifrado de RDS**:
- Usa AWS KMS para la gestión de claves
- Cifra los datos en reposo (almacenamiento, copias de seguridad, instantáneas, réplicas de lectura)
- No se puede deshabilitar el cifrado una vez habilitado
- Impacto mínimo en el rendimiento

**Alternativa**: usar AWS DMS para migrar con el cifrado habilitado

**Referencias:** cifrado de RDS, cifrado de bases de datos existentes
</details>

---

### Pregunta 16
Una tabla de DynamoDB experimenta patrones de tráfico variables a lo largo del día. ¿Qué modo de capacidad debería utilizarse para optimizar los costos?

A. Capacidad aprovisionada  
B. Capacidad bajo demanda  
C. Capacidad reservada  
D. Escalado automático  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Capacidad bajo demanda**:
  - Pago por solicitud
  - Sin planificación de capacidad
  - Escala automáticamente
  - Ideal para cargas de trabajo impredecibles o variables

**Comparación de modos de capacidad**:

| Modo | Ideal para | Precios | Escalado |
|------|----------|---------|---------|
| **Bajo demanda** | Tráfico variable | Por solicitud | Automático |
| **Aprovisionado** | Tráfico predecible | Por hora (RCU/WCU) | Manual o escalado automático |

**Cuándo usar**:
- **Bajo demanda**: tablas nuevas, tráfico impredecible o con picos
- **Aprovisionado**: tráfico predecible y constante, optimización de costos

**Costo**: el modo bajo demanda puede ser más costoso para cargas de trabajo constantes

**Se puede cambiar entre modos** una vez cada 24 horas

**Referencias:** modos de capacidad de DynamoDB, bajo demanda frente a aprovisionado
</details>

---

### Pregunta 17
Una aplicación requiere transacciones ACID en varias tablas de DynamoDB. ¿Qué característica debería utilizarse?

A. DynamoDB Streams  
B. Transacciones de DynamoDB  
C. Operaciones por lotes de DynamoDB  
D. DynamoDB Global Tables  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Transacciones de DynamoDB**:
  - Propiedades ACID (atomicidad, consistencia, aislamiento, durabilidad)
  - Operaciones de todo o nada
  - Hasta 100 elementos o 4 MB por transacción
  - TransactWriteItems y TransactGetItems

**Casos de uso de transacciones**:
- Transacciones financieras
- Procesamiento de pedidos
- Gestión de inventario
- Necesidad de consistencia de datos entre elementos

**API de transacciones**:
- `TransactWriteItems`: escrituras atómicas
- `TransactGetItems`: lecturas de instantánea

**Costo**: 2 veces el costo de las lecturas/escrituras estándar

**Referencias:** transacciones de DynamoDB, cumplimiento de ACID
</details>

---

### Pregunta 18
Una empresa quiere rastrear cambios en los elementos de DynamoDB en tiempo real para actualizar vistas materializadas y activar flujos de trabajo. ¿Qué característica debería utilizarse?

A. Escalado automático de DynamoDB  
B. DynamoDB Streams  
C. Copias de seguridad de DynamoDB  
D. CloudWatch Events  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **DynamoDB Streams**:
  - Registro ordenado de cambios a nivel de elemento
  - Casi en tiempo real (normalmente < 1 segundo)
  - Retención de 24 horas
  - Entrega exactamente una vez

**Tipos de vista de flujo**:
- **KEYS_ONLY**: solo atributos de clave
- **NEW_IMAGE**: elemento completo después del cambio
- **OLD_IMAGE**: elemento completo antes del cambio
- **NEW_AND_OLD_IMAGES**: antes y después

**Casos de uso**:
- Actualizar vistas materializadas
- Activar funciones Lambda
- Replicación entre regiones (Global Tables)
- Canalizaciones de datos
- Análisis

**Patrón común**: DynamoDB Streams → Lambda → Procesar cambios

**Referencias:** DynamoDB Streams, captura de datos de cambios
</details>

---

### Pregunta 19
Un clúster de bases de datos Aurora necesita gestionar consultas analíticas sin afectar el tráfico de producción. ¿Qué debería configurarse?

A. Réplicas de lectura de Aurora  
B. Aurora Serverless  
C. Aurora Global Database  
D. Réplicas de lectura de RDS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- **Réplicas de lectura de Aurora**:
  - Hasta 15 réplicas
  - Bajo retardo de replicación (< 10 ms)
  - Descarga el tráfico de lectura
  - Pueden tener puntos de conexión personalizados

**Puntos de conexión personalizados de Aurora**:
- Dirigir cargas de trabajo específicas a réplicas específicas
- Ejemplo: consultas analíticas a instancias más grandes

**Punto de conexión de lectura**:
- Equilibra la carga entre todas las réplicas de lectura
- Conmutación por error automática si falla la instancia primaria

**Escalado automático de Aurora**:
- Agrega o elimina réplicas automáticamente según la carga

**Referencias:** réplicas de lectura de Aurora, puntos de conexión de Aurora
</details>

---

### Pregunta 20
Una aplicación sin servidor necesita una base de datos que escale automáticamente la capacidad según la carga de trabajo. ¿Qué opción es MÁS adecuada?

A. RDS con escalado automático  
B. Aurora Serverless  
C. DynamoDB bajo demanda  
D. Tanto B como C  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: D**

**Explicación:**
Ambas son adecuadas para aplicaciones sin servidor:

**Aurora Serverless**:
- Escala automáticamente la capacidad de cálculo
- Pago por segundo de cálculo
- Ideal para cargas de trabajo intermitentes o impredecibles
- Base de datos SQL (PostgreSQL/MySQL)

**DynamoDB bajo demanda**:
- Escala automáticamente el rendimiento
- Pago por solicitud
- Base de datos NoSQL
- Latencia inferior a 10 ms

**Elegir según**:
- **Se necesita SQL, relacional** → Aurora Serverless
- **Se necesita NoSQL, escala extrema** → DynamoDB bajo demanda
- **Cargas de trabajo intermitentes** → Ambas funcionan
- **Entornos de desarrollo/pruebas** → Aurora Serverless
- **Aplicaciones sin servidor** → Ambas funcionan

**Referencias:** Aurora Serverless, DynamoDB bajo demanda, bases de datos sin servidor
</details>

---

### Pregunta 21
Un equipo de desarrollo necesita una base de datos compatible con Apache Cassandra, totalmente administrada, escalable y de alta disponibilidad. ¿Qué servicio de AWS debería usar?

A. Amazon Keyspaces  
B. Amazon DynamoDB  
C. Amazon RDS para PostgreSQL  
D. Amazon Aurora  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Amazon Keyspaces es una base de datos administrada compatible con Cassandra
- Admite Cassandra Query Language (CQL)
- DynamoDB es NoSQL, pero no es compatible con Cassandra
- RDS y Aurora son bases de datos relacionales

**Referencias:** Amazon Keyspaces, Cassandra administrado
</details>

---

### Pregunta 22
Una institución financiera necesita una base de datos de libro mayor totalmente administrada, inmutable y verificable criptográficamente para registrar transacciones. ¿Qué servicio de AWS debería usar?

A. Amazon QLDB  
B. Amazon Aurora  
C. Amazon RDS  
D. Amazon DynamoDB  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Amazon QLDB (Quantum Ledger Database) es una base de datos de libro mayor totalmente administrada
- Proporciona un registro de transacciones inmutable y verificable criptográficamente
- Aurora, RDS y DynamoDB no son bases de datos de libro mayor

**Referencias:** Amazon QLDB, base de datos de libro mayor
</details>

---

## Resumen

**Total de preguntas**: 22  
**Temas tratados**:
- Amazon RDS (Multi-AZ, réplicas de lectura, copias de seguridad, cifrado)
- Amazon Aurora (características, réplicas de lectura, Serverless)
- Amazon DynamoDB (modos de capacidad, índices, Streams, transacciones, DAX, Global Tables)
- Amazon ElastiCache (Redis frente a Memcached)
- Amazon Redshift (almacenamiento de datos)
- Amazon DocumentDB (compatible con MongoDB)
- Amazon Neptune (base de datos de grafos)
- Amazon Timestream (series temporales)
- AWS Database Migration Service (DMS)
- Amazon Keyspaces (compatible con Cassandra)
- Amazon QLDB (base de datos de libro mayor)

**Consejos para el examen**:

**Selección de bases de datos**:
- **Relacional (OLTP)**: RDS, Aurora
- **NoSQL clave-valor**: DynamoDB
- **NoSQL documentos**: DocumentDB
- **Grafos**: Neptune
- **Almacén de datos (OLAP)**: Redshift
- **Series temporales**: Timestream
- **Caché en memoria**: ElastiCache

**RDS frente a Aurora**:
- **Aurora**: mejor rendimiento, escalado automático, más costosa
- **RDS**: motores estándar, más simple

**Alta disponibilidad**:
- **RDS Multi-AZ**: conmutación por error automática, síncrona
- **Réplicas de lectura**: escalado de lecturas, asíncronas

**DynamoDB**:
- **GSI**: consultar atributos diferentes, agregar en cualquier momento
- **LSI**: misma clave de partición, crear con la tabla
- **Streams**: rastrear cambios, activar Lambda
- **Transacciones**: cumplimiento de ACID
- **DAX**: caché con latencia de microsegundos
- **Global Tables**: replicación multirregión

**ElastiCache**:
- **Redis**: funciones avanzadas, persistencia, replicación
- **Memcached**: simple, multihilo

**Migración**:
- **AWS DMS**: migración con tiempo de inactividad mínimo
- **SCT**: conversión de esquema para migraciones heterogéneas

**Planificación de capacidad**:
- **Predecible**: capacidad aprovisionada
- **Variable**: bajo demanda o escalado automático
- **Intermitente**: sin servidor (Aurora Serverless, DynamoDB bajo demanda)

**Siguientes pasos**:
- Comprender los casos de uso de cada tipo de base de datos
- Saber cuándo usar Multi-AZ frente a réplicas de lectura
- Memorizar las características de DynamoDB y cuándo usarlas
- Practicar la selección de bases de datos según los requisitos

---

> **Nota de revisión (pregunta 2):** el enunciado pide latencia «inferior al milisegundo», pero DynamoDB ofrece latencia de milisegundos de un solo dígito. La latencia de microsegundos se consigue con DAX (opción que no figura entre las respuestas). La respuesta B sigue siendo la mejor opción disponible, pero el requisito y la explicación no coinciden.

> **Nota de revisión (pregunta 5):** la compatibilidad con MongoDB 3.6 y 4.0 y el límite de almacenamiento de 64 TB reflejan el material original. Amazon DocumentDB admite actualmente versiones posteriores de MongoDB y volúmenes de almacenamiento mayores.

> **Nota de revisión (pregunta 12):** RDS no aplica políticas de ciclo de vida a las instantáneas. Para conservar copias más de 35 días, cree instantáneas manuales y, si necesita almacenarlas en S3/Glacier, expórtelas a S3 y aplique allí la política de ciclo de vida.

> **Nota de revisión (pregunta 18):** DynamoDB Streams entrega cada registro **al menos una vez**, no exactamente una vez. Los consumidores deben ser idempotentes para tolerar posibles duplicados.

> **Nota de revisión (pregunta 19):** el punto de conexión de lectura no realiza la conmutación por error; solo distribuye las lecturas entre las réplicas. La conmutación por error la gestiona el clúster de Aurora.
