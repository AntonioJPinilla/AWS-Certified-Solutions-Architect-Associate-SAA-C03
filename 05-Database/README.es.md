# Módulo 05: Servicios de bases de datos

> 🌐 **Idioma:** Español | [English version](README.md)

## Descripción general
AWS ofrece una amplia gama de servicios de bases de datos para distintos casos de uso. Este módulo abarca servicios relacionales, NoSQL, de caché y de almacén de datos.

## Objetivos de aprendizaje
- Comprender las características de RDS y Aurora
- Dominar DynamoDB para cargas de trabajo NoSQL
- Implementar caché con ElastiCache y DAX
- Trabajar con Redshift para análisis
- Elegir la base de datos adecuada para cada caso de uso

---

## 1. Amazon RDS (Relational Database Service)

### ¿Qué es RDS?
- Servicio de **base de datos relacional administrado**
- Aprovisionamiento, aplicación de parches, copias de seguridad y recuperación automatizados
- Multi-AZ para recuperación de desastres
- Réplicas de lectura para escalabilidad
- Compatible con: **PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Aurora**

### Características de RDS

**Copias de seguridad automatizadas**
- Copia de seguridad completa diaria durante la ventana de mantenimiento
- Los registros de transacciones se respaldan cada 5 minutos
- Retención: **1 a 35 días** (7 de forma predeterminada)
- Recuperación en un punto en el tiempo (PITR)
- Las copias de seguridad se eliminan cuando se elimina la instancia de RDS (se pueden conservar)

**Instantáneas manuales**
- Activadas manualmente por el usuario
- Retención: **todo el tiempo que se desee**
- Se pueden copiar entre regiones

**Escalado automático del almacenamiento**
- Aumenta automáticamente el almacenamiento
- Se establece el umbral máximo de almacenamiento
- Útil para cargas de trabajo impredecibles

### RDS Multi-AZ (recuperación de desastres)
- **Replicación síncrona** a una instancia en espera en otra AZ
- **Un único nombre DNS**: conmutación por error automática
- Aumenta la **disponibilidad** (no el rendimiento)
- Conmutación por error en caso de:
  - Caída de una AZ
  - Fallo de la base de datos primaria
  - Cambio de tipo de instancia
  - Aplicación de parches del sistema operativo
- **Conmutación por error automática** (60-120 segundos)
- No se utiliza para escalar (use réplicas de lectura)

### Réplicas de lectura de RDS (escalado de lecturas)
- **Replicación asíncrona** (consistencia eventual)
- Hasta **15 réplicas de lectura**
  - Dentro de la AZ
  - Entre AZ
  - Entre regiones
- **Promoción a una base de datos independiente**
- Cada réplica tiene **su propio punto de conexión DNS**
- Casos de uso: generación de informes, análisis, cargas de trabajo con muchas lecturas

**Costo de red**:
- **Sin costo** para réplicas en la misma región
- **Con cargo** para la replicación entre regiones

### Seguridad de RDS
- **Cifrado en reposo**: KMS (debe habilitarse al crear la instancia)
  - Si la instancia maestra está cifrada → las réplicas también lo están
  - No se puede cifrar una base de datos existente sin cifrar (instantánea → cifrar → restaurar)
- **Cifrado en tránsito**: SSL/TLS
- **Autenticación de IAM**: para MySQL y PostgreSQL
- **Grupos de seguridad**: controlan el acceso a la red
- **Sin acceso SSH** (excepto RDS Custom)

### RDS Proxy
- Proxy de base de datos totalmente administrado
- **Agrupación de conexiones**: reduce la carga de la base de datos
- **Sin servidor, escalado automático**
- Mejora la eficiencia de la base de datos al reducir la presión
- **Reduce el tiempo de conmutación por error en un 66 %**
- Aplica **autenticación de IAM**
- Se debe acceder desde una VPC (no es público)

### RDS Custom
- Para **Oracle y SQL Server**
- Acceso al sistema operativo y a la base de datos subyacentes
- Configurar ajustes, instalar parches
- Desactivar la automatización para realizar personalizaciones
- Es mejor usar **EC2** si se necesita control total

---

## 2. Amazon Aurora

### ¿Qué es Aurora?
- Base de datos **propietaria de AWS** (optimizada para la nube)
- Compatible con **PostgreSQL y MySQL**
- **5 veces el rendimiento de MySQL**, **3 veces el rendimiento de PostgreSQL**
- El almacenamiento se escala automáticamente: **10 GB a 128 TB**
- Hasta **15 réplicas de lectura** (replicación más rápida que RDS)
- **Conmutación por error automática** en menos de 30 segundos
- 20 % más costosa que RDS

### Alta disponibilidad de Aurora
- **6 copias de los datos en 3 AZ**:
  - 4/6 copias para escrituras
  - 3/6 copias para lecturas
- Autorreparable mediante replicación entre pares
- Almacenamiento distribuido en cientos de volúmenes
- **Un maestro** para escrituras (conmutación por error en 30 s)
- **Replicación entre regiones** (retardo < 1 segundo)

### Clúster de bases de datos Aurora
- **Punto de conexión de escritura**: apunta al maestro (conmutación por error)
- **Punto de conexión de lectura**: equilibrio de carga entre las réplicas de lectura
- **Puntos de conexión personalizados**: subconjunto de instancias de Aurora

### Características de Aurora

**Réplicas de Aurora: escalado automático**
- Agrega o elimina réplicas automáticamente según las métricas
- El punto de conexión de lectura sigue automáticamente a las réplicas

**Puntos de conexión personalizados de Aurora**
- Definen un subconjunto de instancias
- Ejemplo: consultas analíticas en instancias específicas

**Aurora Serverless**
- **Creación automática de instancias de base de datos** y escalado automático
- Pago por segundo
- Adecuado para cargas de trabajo **poco frecuentes, intermitentes e impredecibles**
- Sin planificación de capacidad
- Ejemplo: entornos de desarrollo y pruebas

**Aurora Multi-Master**
- **Disponibilidad continua de escrituras**
- Todos los nodos realizan lecturas y escrituras
- Conmutación por error inmediata (alta disponibilidad para escrituras)

**Aurora Global Database**
- **1 región primaria** (lectura/escritura)
- Hasta **10 regiones secundarias** (solo lectura) *(actualizado de 5 en 2025)*
- Hasta **16 réplicas de lectura en total entre las regiones secundarias**
- Retardo de replicación **< 1 segundo**
- **< 1 minuto** para promover una región secundaria (recuperación de desastres)

**Aurora Machine Learning**
- Integración con **SageMaker** y **Comprehend**
- Predicciones mediante una interfaz SQL
- Casos de uso: detección de fraude, análisis de sentimiento, recomendaciones de productos

**Aurora Backtrack**
- **Restaura a cualquier punto en el tiempo** sin copias de seguridad
- Disponible para Aurora compatible con MySQL

---

## 3. Amazon DynamoDB

### ¿Qué es DynamoDB?
- Base de datos **NoSQL** totalmente administrada
- **Sin servidor** y con escalado automático
- **Millones de solicitudes por segundo**
- **Baja latencia** (milisegundos de un solo dígito)
- **Alta disponibilidad** (3 AZ)
- **Integrada con IAM**

### Conceptos básicos de DynamoDB

**Tablas**
- Colección de elementos
- **Clave primaria** obligatoria (se decide al crearla)
- Número ilimitado de elementos (filas)

**Elementos**
- Similares a filas
- Tamaño máximo **400 KB**

**Atributos**
- Similares a columnas
- Se pueden anidar (hasta 32 niveles)
- Se pueden agregar con el tiempo

**Claves primarias**

*Clave de partición (HASH)*:
- Debe ser única
- Debe ser diversa (distribuida de manera uniforme)
- Ejemplo: user_id

*Clave de partición + clave de ordenación (HASH + RANGE)*:
- La combinación debe ser única
- Los datos se agrupan por clave de partición
- Ejemplo: user_id + timestamp

### Modos de capacidad de lectura/escritura de DynamoDB

**Modo aprovisionado (predeterminado)**
- Se especifican RCU (Read Capacity Units) y WCU (Write Capacity Units)
- Planificar la capacidad de antemano
- Pagar por la capacidad aprovisionada
- Escalado automático disponible
- **1 RCU** = 1 lectura por segundo con consistencia fuerte (o 2 con consistencia eventual) para un elemento de hasta 4 KB
- **1 WCU** = 1 escritura por segundo para un elemento de hasta 1 KB

**Modo bajo demanda**
- Escala automáticamente
- Sin planificación de capacidad
- Pago por solicitud (más costoso)
- Adecuado para **cargas de trabajo impredecibles**
- **2,5 veces más costoso** que el aprovisionado

### Características avanzadas de DynamoDB

**DynamoDB Accelerator (DAX)**
- **Caché en memoria** para DynamoDB
- **Latencia de microsegundos**
- Sin cambios en el código de la aplicación
- TTL de 5 minutos (predeterminado)
- Multi-AZ (mínimo 3 nodos)
- Resuelve el problema de las claves activas (hot keys)

**DynamoDB Streams**
- **Flujo ordenado de modificaciones** de la tabla
- Retención: **24 horas**
- Casos de uso:
  - Reaccionar a cambios en tiempo real
  - Análisis
  - Insertar en tablas derivadas
  - Replicación entre regiones
- Puede ser leído por:
  - Lambda (asignación de origen de eventos)
  - Kinesis Data Streams (más reciente)

**Tablas globales (Global Tables)**
- Replicación **multirregión y multiactiva**
- Replicación activa-activa
- Baja latencia para usuarios globales
- **Se debe habilitar DynamoDB Streams**
- Lectura y escritura en cualquier región

**DynamoDB Time To Live (TTL)**
- Elimina automáticamente los elementos después de la marca de tiempo de expiración
- Sin costo adicional
- Caso de uso: cumplimiento normativo, reducción del almacenamiento

**Copias de seguridad de DynamoDB**

*Copias de seguridad bajo demanda*:
- Copias completas para retención a largo plazo
- Sin impacto en el rendimiento
- Restauración en una tabla nueva

*Recuperación en un punto en el tiempo (PITR)*:
- Copias de seguridad continuas de los últimos 35 días
- Restauración a cualquier punto en el tiempo
- Debe habilitarse

**Índices de DynamoDB**

*Índice secundario local (LSI)*:
- **Clave de ordenación alternativa**
- Misma clave de partición
- Debe crearse al crear la tabla
- Hasta **5 LSI** por tabla

*Índice secundario global (GSI)*:
- **Clave de partición alternativa + clave de ordenación opcional**
- Se puede crear después de crear la tabla
- Hasta **20 GSI** por tabla
- Tiene sus propias RCU/WCU

### Transacciones de DynamoDB
- Transacciones **ACID**
- Operaciones coordinadas de todo o nada
- **Modos de lectura**: eventual, fuerte, transaccional
- **Modos de escritura**: estándar, transaccional
- Consume 2 veces las RCU/WCU

### Seguridad de DynamoDB
- Puntos de conexión de VPC
- Políticas de IAM para el control de acceso
- Cifrado en reposo (KMS) y en tránsito (SSL/TLS)
- Recuperación en un punto en el tiempo
- Tablas globales
- Integración de DynamoDB Streams con Lambda

---

## 4. Amazon ElastiCache

### ¿Qué es ElastiCache?
- **Base de datos en memoria** administrada
- **Redis** o **Memcached**
- Alto rendimiento, baja latencia
- Reduce la carga de las bases de datos para cargas de trabajo con muchas lecturas
- Hace que la aplicación sea **sin estado**

### Redis frente a Memcached

| Característica | Redis | Memcached |
|---------|-------|-----------|
| **Tipos de datos** | Avanzados (conjuntos, conjuntos ordenados, listas) | Simples (cadenas) |
| **Replicación** | Multi-AZ con conmutación por error | Multinodo (fragmentación) |
| **Persistencia** | Instantáneas, AOF | Sin persistencia |
| **Copia de seguridad/restauración** | Sí | No |
| **Transacciones** | Sí | No |
| **Pub/Sub** | Sí | No |
| **Scripts Lua** | Sí | No |
| **Geoespacial** | Sí | No |
| **Multihilo** | No | Sí |

### Estrategias de ElastiCache

**Carga diferida / cache-aside**
1. La aplicación consulta la caché
2. Si no hay acierto, lee de la base de datos
3. Escribe en la caché
- Ventajas: solo se almacenan en caché los datos solicitados
- Desventajas: penalización por fallo de caché, datos obsoletos

**Escritura directa (write-through)**
1. La aplicación escribe en la base de datos
2. También escribe en la caché
- Ventajas: los datos nunca quedan obsoletos
- Desventajas: penalización de escritura, datos innecesarios almacenados en caché

**Tiempo de vida (TTL)**
- Agregar expiración a los datos en caché
- Equilibrio entre datos obsoletos y fallos de caché

### Características específicas de Redis

**Conjuntos ordenados de Redis**
- Tablas de clasificación, ranking
- Actualizaciones en tiempo real

**Replicación de Redis**
- **Modo de clúster deshabilitado**:
  - Un primario, hasta 5 réplicas
  - Replicación asíncrona
  - Multi-AZ para conmutación por error automática
- **Modo de clúster habilitado**:
  - Datos particionados en fragmentos (shards)
  - Hasta 500 nodos por clúster
  - Mejor escalabilidad de escritura

---

## 5. Amazon Redshift

### ¿Qué es Redshift?
- **Almacén de datos** (OLAP: procesamiento analítico en línea)
- **Almacenamiento columnar**
- Ejecución masivamente paralela de consultas (MPP)
- **Más rápido que Athena** para consultas complejas
- Pago por nodo aprovisionado
- Integrado con herramientas de BI (Tableau, PowerBI, QuickSight)

### Arquitectura de Redshift
- **Nodo líder**: planificación de consultas, agregación de resultados
- **Nodos de cálculo**: ejecutan consultas y envían resultados al nodo líder
- **Tipos de nodos**:
  - Dense Compute (dc2): alto rendimiento
  - Dense Storage (ds2): conjuntos de datos grandes
  - RA3: almacenamiento administrado, cálculo y almacenamiento separados

### Redshift Spectrum
- Consulta datos en **S3 sin cargarlos**
- Procesamiento masivamente paralelo
- Utiliza el clúster de Redshift existente
- Compatibilidad con datos estructurados y no estructurados

### Características de Redshift

**Instantáneas**
- Copias de seguridad en un punto en el tiempo
- Automáticas: cada 8 horas o 5 GB
- Retención: 1-35 días
- Instantáneas manuales: se conservan hasta que se eliminan
- Se pueden copiar a otra región

**Enrutamiento de VPC mejorado de Redshift**
- Fuerza todo el tráfico a través de la VPC
- Mejor seguridad y monitoreo

**Escalado de concurrencia**
- Agrega capacidad automáticamente para ráfagas de consultas
- Pago por segundo por clústeres adicionales

**Gestión de cargas de trabajo (WLM)**
- Prioriza consultas
- Gestión de colas

---

## 6. Amazon DocumentDB

### ¿Qué es DocumentDB?
- Base de datos de documentos **compatible con MongoDB**
- Totalmente administrada
- El almacenamiento se escala automáticamente hasta 64 TB
- **Replicación en 3 AZ**
- Millones de solicitudes por segundo
- Similar a Aurora para MongoDB

---

## 7. Amazon Neptune

### ¿Qué es Neptune?
- **Base de datos de grafos** totalmente administrada
- Almacena miles de millones de relaciones
- Consulta grafos con latencia de milisegundos
- **Multi-AZ**, réplicas de lectura
- Casos de uso:
  - Redes sociales
  - Grafos de conocimiento
  - Detección de fraude
  - Motores de recomendación

---

## 8. Amazon Keyspaces

### ¿Qué es Keyspaces?
- Base de datos compatible con **Apache Cassandra**
- Sin servidor
- Escalado automático
- Las tablas se replican 3 veces en varias AZ
- CQL (Cassandra Query Language)

---

## 9. Amazon QLDB (Quantum Ledger Database)

### ¿Qué es QLDB?
- **Base de datos de libro mayor (ledger)**
- **Sistema de registro inmutable**
- Verificable criptográficamente
- Rastrea todos los cambios a lo largo del tiempo
- **Autoridad central** (no descentralizada como blockchain)
- Casos de uso: transacciones financieras, cadena de suministro, registros legales

---

## 10. Amazon Timestream

### ¿Qué es Timestream?
- **Base de datos de series temporales**
- Sin servidor, escalado automático
- Almacena y analiza billones de eventos al día
- 1000 veces más rápida y 1/10 del costo que las bases de datos relacionales
- Funciones de análisis integradas
- Casos de uso: IoT, aplicaciones operativas, análisis en tiempo real

---

## Comparación de bases de datos

| Base de datos | Tipo | Caso de uso |
|----------|------|----------|
| **RDS** | Relacional (SQL) | OLTP, aplicaciones tradicionales |
| **Aurora** | Relacional (SQL) | Nativa de la nube, alto rendimiento |
| **DynamoDB** | NoSQL (clave-valor) | Sin servidor, baja latencia, móvil/web |
| **ElastiCache** | En memoria | Caché, almacenamiento de sesiones |
| **Redshift** | Almacén de datos | OLAP, análisis, BI |
| **DocumentDB** | NoSQL (documentos) | Cargas de trabajo MongoDB |
| **Neptune** | Grafos | Redes sociales, detección de fraude |
| **Keyspaces** | NoSQL (columna ancha) | Cargas de trabajo Cassandra |
| **QLDB** | Libro mayor | Historial inmutable y verificable |
| **Timestream** | Series temporales | IoT, métricas, eventos |

---

## Preguntas de práctica

1. **¿Qué servicio de base de datos proporciona conmutación por error automática en menos de 30 segundos?**
   - A. RDS MySQL
   - B. Aurora
   - C. DynamoDB
   - D. Redshift
   
   **Respuesta**: B

2. **¿Cuál es el período máximo de retención de las copias de seguridad automatizadas de RDS?**
   - A. 7 días
   - B. 30 días
   - C. 35 días
   - D. 90 días
   
   **Respuesta**: C

3. **¿Qué característica de DynamoDB proporciona latencia de microsegundos?**
   - A. DynamoDB Streams
   - B. Global Tables
   - C. DAX
   - D. PITR
   
   **Respuesta**: C

4. **¿Qué servicio de AWS es mejor para el almacenamiento en caché con capacidades de persistencia y copia de seguridad?**
   - A. ElastiCache for Memcached
   - B. ElastiCache for Redis
   - C. DynamoDB
   - D. RDS
   
   **Respuesta**: B

---

## Laboratorios prácticos

### Laboratorio 1: RDS Multi-AZ
1. Crear una instancia de RDS MySQL con Multi-AZ
2. Conectarse y crear una base de datos de ejemplo
3. Habilitar las copias de seguridad automatizadas
4. Crear una instantánea manual
5. Restaurar desde la instantánea

### Laboratorio 2: réplicas de lectura de Aurora
1. Crear un clúster de Aurora
2. Agregar réplicas de lectura
3. Conectarse a los puntos de conexión de escritura y lectura
4. Probar el equilibrio de carga

### Laboratorio 3: DynamoDB
1. Crear una tabla de DynamoDB
2. Agregar elementos mediante la consola
3. Crear un GSI
4. Consultar mediante la clave de partición y el GSI
5. Habilitar DynamoDB Streams

### Laboratorio 4: ElastiCache
1. Crear un clúster de ElastiCache Redis
2. Configurar el grupo de seguridad
3. Conectarse desde una instancia de EC2
4. Probar operaciones de establecimiento y obtención (set/get)
5. Monitorear con CloudWatch

---

## Puntos clave

✅ RDS Multi-AZ es para recuperación de desastres (síncrona); las réplicas de lectura, para escalar (asíncronas)  
✅ Aurora es 5 veces más rápida que MySQL, escala automáticamente el almacenamiento y admite hasta 15 réplicas de lectura  
✅ DynamoDB es NoSQL sin servidor, con DAX para latencia de microsegundos  
✅ ElastiCache Redis admite persistencia y replicación; Memcached es más simple  
✅ Redshift es para almacenes de datos (OLAP), no para OLTP  
✅ Use RDS Proxy para reducir la sobrecarga de conexiones a la base de datos  
✅ DynamoDB Global Tables para replicación multirregión activa-activa  
✅ Aurora Global Database tiene un retardo de replicación < 1 segundo  
✅ Elija la base de datos según: relacional frente a NoSQL, OLTP frente a OLAP y requisitos de latencia  
✅ Las copias de seguridad automatizadas de RDS se eliminan cuando se elimina la instancia (salvo que se conserven)  

---

## Recursos adicionales

- [Documentación de Amazon RDS](https://docs.aws.amazon.com/rds/)
- [Documentación de Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/)
- [Documentación de Amazon DynamoDB](https://docs.aws.amazon.com/dynamodb/)
- [Documentación de Amazon ElastiCache](https://docs.aws.amazon.com/elasticache/)
- [Guía de comparación de bases de datos](https://aws.amazon.com/products/databases/)

---

**Módulo anterior**: [Módulo 04: Servicios de almacenamiento](../04-Storage/README.md)  
**Módulo siguiente**: [Módulo 06: Redes y entrega de contenido](../06-Networking/README.md)

---

> **Nota de revisión:** la cifra de «16 réplicas de lectura en total entre las regiones secundarias» es ambigua. AWS permite hasta 16 instancias de lectura por cada clúster secundario (frente al límite habitual de 15 en un clúster de Aurora), no un total agregado de 16 entre todas las regiones secundarias.

> **Nota de revisión:** el límite de 15 réplicas de lectura de RDS depende del motor: MySQL, MariaDB y PostgreSQL permiten hasta 15; Oracle y SQL Server, hasta 5.

> **Nota de revisión:** en la tabla Redis frente a Memcached, «Multinodo (fragmentación)» describe el escalado horizontal de Memcached, no replicación. Memcached no replica datos; Redis sí puede replicarlos con Multi-AZ.

> **Nota de revisión:** la afirmación de que DAX «resuelve el problema de las claves activas» es una simplificación. DAX puede aliviar las lecturas de elementos populares, pero no resuelve una partición activa de escritura; para las escrituras calientes hay que distribuir la clave de partición.
