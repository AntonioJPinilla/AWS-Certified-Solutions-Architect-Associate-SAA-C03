# Módulo 11: Servicios de analítica

> 🌐 **Idioma:** Español | [English version](README.md)

## Descripción general
AWS ofrece un conjunto completo de servicios de analítica para recopilar, procesar, analizar y visualizar datos a cualquier escala. Este módulo abarca los servicios de analítica clave para la certificación Solutions Architect.

## Objetivos de aprendizaje
- Consultar datos en S3 con Amazon Athena
- Procesar datos en streaming con Amazon Kinesis
- Ejecutar frameworks de big data con Amazon EMR
- Crear canalizaciones ETL con AWS Glue
- Crear visualizaciones con Amazon QuickSight
- Comprender la arquitectura de un lago de datos en AWS

---

## 1. Amazon Athena

### ¿Qué es Amazon Athena?
- **Servicio de consultas interactivas sin servidor**
- Consultar datos en S3 mediante SQL estándar
- Pago por consulta (cantidad de datos escaneados)
- Sin infraestructura que gestionar
- Integrado con AWS Glue Data Catalog

### Características clave
- **Sin servidor**: no hay servidores que aprovisionar ni gestionar
- **Pago por consulta**: se cobra según los datos escaneados (5 USD por TB)
- **SQL estándar**: compatible con ANSI SQL (usa Presto)
- **Rápido**: rendimiento de consultas interactivas
- **Versátil**: consulta datos estructurados, semiestructurados y no estructurados

### Arquitectura de Athena

```
┌────────────────────────────────────────────────────────────┐
│                     Amazon Athena                          │
│                                                            │
│  ┌──────────────┐         ┌─────────────────────────┐    │
│  │ Consulta SQL │────────►│ Motor de consultas      │    │
│  │              │         │        (Presto)         │    │
│  └──────────────┘         └─────────────────────────┘    │
│                                    │                       │
└────────────────────────────────────┼───────────────────────┘
                                     │
                    ┌────────────────┴────────────────┐
                    │                                 │
              ┌─────▼──────┐                   ┌─────▼──────┐
              │   AWS      │                   │  Amazon S3 │
              │   Glue     │                   │   Buckets  │
              │  Catálogo  │                   │  de datos  │
              └────────────┘                   └────────────┘
```

### Formatos de datos compatibles
- **CSV**
- **JSON**
- **Apache Parquet** ⭐ (columnar, mejor rendimiento)
- **Apache ORC** ⭐ (columnar, optimizado)
- **Apache Avro**
- **TSV**
- **Archivos de texto con delimitadores personalizados**

### Creación de tablas en Athena

**Mediante DDL (Data Definition Language):**
```sql
CREATE EXTERNAL TABLE IF NOT EXISTS sales (
  sale_id INT,
  product_name STRING,
  sale_date DATE,
  amount DOUBLE,
  region STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LOCATION 's3://my-bucket/sales-data/'
TBLPROPERTIES ('skip.header.line.count'='1');
```

**Mediante AWS Glue Crawler:**
- Descubre el esquema automáticamente
- Crea tablas en Glue Data Catalog
- Las consultas de Athena usan Glue Catalog

### Ejemplos de consultas

**SELECT básico:**
```sql
SELECT region, SUM(amount) as total_sales
FROM sales
WHERE sale_date >= DATE '2024-01-01'
GROUP BY region
ORDER BY total_sales DESC;
```

**Consulta de datos particionados:**
```sql
SELECT *
FROM sales
WHERE year='2024' AND month='01'
LIMIT 100;
```

**Combinar varias tablas:**
```sql
SELECT s.product_name, p.category, SUM(s.amount) as revenue
FROM sales s
JOIN products p ON s.product_id = p.product_id
GROUP BY s.product_name, p.category;
```

### Particionado para mejorar el rendimiento

**¿Por qué particionar?**
- Reducir los datos escaneados por consulta
- Reducir costes (pago por TB escaneado)
- Mejorar el rendimiento de las consultas

**Estrategia de particionado:**
```
s3://my-bucket/sales-data/
  ├── year=2024/
  │   ├── month=01/
  │   │   ├── day=01/
  │   │   │   └── data.parquet
  │   │   └── day=02/
  │   │       └── data.parquet
  │   └── month=02/
  │       └── day=01/
  │           └── data.parquet
```

**Crear una tabla particionada:**
```sql
CREATE EXTERNAL TABLE sales_partitioned (
  sale_id INT,
  product_name STRING,
  amount DOUBLE
)
PARTITIONED BY (year STRING, month STRING, day STRING)
STORED AS PARQUET
LOCATION 's3://my-bucket/sales-data/';
```

**Añadir particiones:**
```sql
-- Add single partition
ALTER TABLE sales_partitioned 
ADD PARTITION (year='2024', month='01', day='01')
LOCATION 's3://my-bucket/sales-data/year=2024/month=01/day=01/';

-- Or use MSCK REPAIR to auto-discover partitions
MSCK REPAIR TABLE sales_partitioned;
```

### Optimización del rendimiento

**1. Usar formatos columnares:**
- Parquet u ORC en lugar de CSV/JSON
- Entre un 30 y un 90 % menos de datos escaneados
- Mejor compresión

**2. Comprimir los datos:**
- Compresión Gzip, Snappy o LZO
- Reducir los costes de almacenamiento y de escaneo

**3. Particionar los datos:**
- Organizar por los campos que se consultan con más frecuencia
- year, month, day, region, etc.

**4. Optimizar el tamaño de los archivos:**
- Objetivo: entre 128 MB y 1 GB por archivo
- Evitar muchos archivos pequeños

**5. Usar proyección de columnas:**
```sql
-- Good: Select only needed columns
SELECT product_name, amount FROM sales;

-- Bad: Select all columns
SELECT * FROM sales;
```

**6. Filtrar cuanto antes:**
```sql
-- Use WHERE clause to limit data scanned
SELECT * FROM sales 
WHERE year='2024' AND month='01';
```

### Grupos de trabajo de Athena
- **Aislar consultas y costes** por equipo o proyecto
- Establecer límites y umbrales de uso de datos
- Aplicar el cifrado de los resultados de las consultas
- Seguir métricas de consultas por grupo de trabajo

**Crear un grupo de trabajo:**
- Especificar la ubicación de salida en S3
- Habilitar el cifrado de los resultados de las consultas
- Establecer límites de datos escaneados
- Configurar métricas de CloudWatch

### Almacenamiento de los resultados de las consultas
- Los resultados se almacenan en un bucket de S3
- Especificar la ubicación de salida por grupo de trabajo
- Se pueden cifrar (SSE-S3, SSE-KMS)
- Se conservan automáticamente durante 45 días (configurable)

### Integración con AWS Glue
- **Glue Data Catalog**: repositorio centralizado de metadatos
- **Glue Crawlers**: descubren el esquema automáticamente
- **Glue ETL**: prepara los datos para las consultas de Athena

### Casos de uso
1. **Consultas ad hoc**: inteligencia de negocio, análisis de registros
2. **Analítica de lagos de datos**: consultar datos en un lago de datos de S3
3. **Análisis de registros**: VPC Flow Logs, registros de CloudTrail, registros de ALB
4. **Informes de negocio**: generar informes a partir de datos de S3
5. **Análisis de costes**: consultar AWS Cost and Usage Reports

### Precios
- **5,00 USD por TB de datos escaneados**
- Sin cargo por las sentencias DDL (CREATE, ALTER, DROP)
- Coste reducido con compresión y formatos columnares
- Las consultas canceladas se cobran según los datos escaneados

### Consejos para el examen
✅ **Sin servidor y basado en SQL**: sin infraestructura, consultas SQL estándar

✅ **Pago por TB escaneado**: optimizar con particiones, compresión y formatos columnares

✅ **Origen de datos S3**: consulta datos directamente en S3

✅ **Integración con Glue**: usar Glue Catalog para los metadatos

✅ **Formatos compatibles**: CSV, JSON, Parquet, ORC, Avro

---

## 2. Amazon Kinesis

### ¿Qué es Amazon Kinesis?
- **Plataforma de streaming de datos en tiempo real**
- Recopilar, procesar y analizar datos en streaming
- Escalable y duradero
- Varios servicios para distintos casos de uso

### Descripción general de los servicios de Kinesis

| Servicio | Propósito | Caso de uso |
|---------|---------|----------|
| **Kinesis Data Streams** | Streaming de datos en tiempo real | Aplicaciones de procesamiento personalizadas |
| **Kinesis Data Firehose** | Cargar datos en streaming en AWS | Entrega sencilla a S3, Redshift, OpenSearch |
| **Kinesis Data Analytics** | Analítica en tiempo real con SQL | Paneles y métricas en tiempo real |
| **Kinesis Video Streams** | Transmitir datos de vídeo | Analítica de vídeo, ML |

---

### 2.1 Amazon Kinesis Data Streams

**¿Qué es?**
- **Servicio de streaming de datos en tiempo real**
- Capturar y almacenar datos en streaming
- Crear aplicaciones de procesamiento personalizadas
- Duradero, escalable y elástico

**Arquitectura:**
```
┌──────────────┐         ┌─────────────────────┐         ┌──────────────┐
│ Productores  │────────►│  Kinesis Data       │────────►│ Consumidores │
│              │         │  Stream (fragmentos)│         │              │
│ - Apps       │         │                     │         │ - Lambda     │
│ - IoT        │         │  Shard 1 │ Shard 2 │         │ - EC2        │
│ - Logs       │         │  Shard 3 │ Shard 4 │         │ - KCL Apps   │
└──────────────┘         └─────────────────────┘         └──────────────┘
```

**Conceptos clave:**

**Fragmentos (shards):**
- Unidad básica de capacidad
- Cada fragmento proporciona:
  - **Escritura**: 1 MB/s o 1000 registros/s
  - **Lectura**: 2 MB/s o 5 transacciones/s (con GetRecords)
- Se escala añadiendo o eliminando fragmentos

**Registros:**
- Blob de datos (hasta 1 MB)
- Clave de partición (determina el fragmento)
- Número de secuencia (identificador único)

**Retención:**
- Predeterminada: 24 horas
- Se puede ampliar a 365 días (con coste adicional)

**Productores (orígenes de datos):**
- SDK de AWS
- Kinesis Producer Library (KPL)
- Kinesis Agent
- CloudWatch Logs
- Dispositivos IoT
- Bibliotecas de terceros

**Consumidores (procesamiento de datos):**
- AWS Lambda
- Kinesis Data Analytics
- Kinesis Data Firehose
- Instancias EC2 con KCL (Kinesis Client Library)
- Aplicaciones personalizadas

**Claves de partición:**
- Determinan qué fragmento recibe el registro
- La misma clave de partición → el mismo fragmento (orden)
- Usar claves de alta cardinalidad para distribuir la carga

**Modos de capacidad:**

**Modo aprovisionado:**
- Gestionar manualmente el número de fragmentos
- Coste predecible
- Pago por fragmento-hora

**Modo bajo demanda:**
- Escalado automático
- Pago por GB de datos de entrada y salida
- Adecuado para cargas de trabajo impredecibles

**Casos de uso:**
- Procesamiento de registros y eventos en tiempo real
- Ingesta de datos de IoT
- Análisis de clickstream
- Métricas y monitorización en tiempo real

---

### 2.2 Amazon Kinesis Data Firehose

**¿Qué es?**
- **Servicio totalmente administrado para cargar datos en streaming**
- No requiere código
- Escalado automático
- Entrega casi en tiempo real (latencia mínima de 60 segundos)

**Arquitectura:**
```
┌──────────────┐       ┌────────────────────┐       ┌─────────────────┐
│ Productores  │──────►│ Kinesis Firehose   │──────►│   Destinos      │
│              │       │                    │       │                 │
│ - Apps       │       │ - Transformar (op) │       │ - S3            │
│ - IoT        │       │ - Búfer            │       │ - Redshift      │
│ - Logs       │       │ - Comprimir        │       │ - OpenSearch    │
│ - Kinesis    │       │ - Cifrar           │       │ - Splunk        │
└──────────────┘       └────────────────────┘       │ - Endpoint HTTP │
                                                     └─────────────────┘
```

**Características clave:**

**Escalado automático:**
- Sin aprovisionamiento de capacidad
- Se escala automáticamente con el caudal

**Transformación de datos:**
- Usar Lambda para transformar los datos antes de la entrega
- Conversión de formato (JSON a Parquet/ORC)
- Enriquecimiento y filtrado

**Almacenamiento en búfer:**
- Tamaño del búfer: 1 MB - 128 MB
- Intervalo del búfer: 60 - 900 segundos
- Entrega cuando se cumple cualquiera de los dos umbrales

**Compresión:**
- GZIP, ZIP, Snappy o Snappy compatible con Hadoop
- Reduce los costes de almacenamiento

**Destinos compatibles:**
- **Amazon S3**
- **Amazon Redshift** (mediante S3 COPY)
- **Amazon OpenSearch Service**
- **Splunk**
- **Endpoints HTTP**
- **Servicios de terceros** (Datadog, New Relic, MongoDB)

**Ejemplo de transformación de datos:**
```python
import base64
import json

def lambda_handler(event, context):
    output = []
    for record in event['records']:
        # Decode data
        payload = base64.b64decode(record['data'])
        data = json.loads(payload)
        
        # Transform data
        transformed = {
            'timestamp': data['timestamp'],
            'value': data['value'] * 2  # Example transformation
        }
        
        # Encode result
        output_record = {
            'recordId': record['recordId'],
            'result': 'Ok',
            'data': base64.b64encode(json.dumps(transformed).encode())
        }
        output.append(output_record)
    
    return {'records': output}
```

**Firehose frente a Data Streams:**

| Característica | Data Streams | Firehose |
|---------|-------------|----------|
| **Complejidad** | Más control, código personalizado | Totalmente administrado, sin código |
| **Latencia** | Tiempo real (70-200 ms) | Casi en tiempo real (mínimo 60 s) |
| **Escalado** | Manual o bajo demanda | Automático |
| **Retención** | 24 horas - 365 días | Sin retención |
| **Consumidores** | Aplicaciones personalizadas | Destinos predefinidos |
| **Coste** | Por fragmento-hora | Por GB ingerido |

**Casos de uso:**
- Enviar datos en streaming a lagos de datos en S3
- Cargar datos en Redshift u OpenSearch
- Enviar registros a Splunk
- Transformar y entregar datos en streaming

---

### 2.3 Amazon Kinesis Data Analytics

**¿Qué es?**
- **Analítica en tiempo real sobre datos en streaming**
- Usar SQL o Apache Flink
- Sin servidor, escalado automático
- Analizar datos de Kinesis Data Streams o Firehose

**Arquitectura:**
```
┌─────────────────┐      ┌──────────────────────┐      ┌──────────────┐
│ Flujo de entrada│─────►│ Kinesis Analytics    │─────►│   Salida     │
│                 │      │                      │      │              │
│ - Data Streams  │      │  - Consultas SQL     │      │ - Lambda     │
│ - Firehose      │      │  - Aplicaciones Flink│      │ - S3         │
│                 │      │  - Ventanas          │      │ - Kinesis    │
└─────────────────┘      └──────────────────────┘      │ - Firehose   │
                                                        └──────────────┘
```

**Dos motores:**

**1. Aplicaciones SQL:**
- Usar SQL estándar para consultar datos en streaming
- Funciones de ventana (tumbling, sliding, session)
- Agregaciones, filtrado y uniones
- Fácil de usar para analítica sencilla

**2. Aplicaciones Apache Flink:**
- Procesamiento avanzado de flujos
- Código Java o Scala
- Cálculos con estado
- Procesamiento complejo de eventos

**Ejemplo de SQL:**
```sql
-- Create input stream
CREATE OR REPLACE STREAM "DESTINATION_SQL_STREAM" (
    ticker_symbol VARCHAR(4),
    avg_price DOUBLE,
    event_time TIMESTAMP
);

-- Compute average price per ticker in 1-minute windows
CREATE OR REPLACE PUMP "STREAM_PUMP" AS 
INSERT INTO "DESTINATION_SQL_STREAM"
SELECT STREAM 
    ticker_symbol,
    AVG(price) AS avg_price,
    ROWTIME AS event_time
FROM "SOURCE_SQL_STREAM_001"
GROUP BY 
    ticker_symbol,
    STEP("SOURCE_SQL_STREAM_001".ROWTIME BY INTERVAL '1' MINUTE);
```

**Conceptos de ventanas:**

**Ventana tumbling:**
- Tamaño fijo, sin solapamiento
- Ejemplo: ventanas de 1 minuto

**Ventana sliding:**
- Tamaño fijo, con solapamiento
- Ejemplo: ventana de 1 minuto que avanza cada 30 segundos

**Ventana de sesión:**
- Tamaño variable según la actividad
- Los huecos de actividad crean ventanas nuevas

**Casos de uso:**
- Paneles en tiempo real
- Métricas y KPI en tiempo real
- Detección de anomalías en tiempo real
- Clasificaciones en directo (videojuegos)
- ETL en tiempo real

---

### 2.4 Amazon Kinesis Video Streams

**¿Qué es?**
- **Capturar, procesar y almacenar flujos de vídeo**
- Ingesta segura de vídeo desde millones de dispositivos
- Aprendizaje automático y procesamiento de vídeo

**Casos de uso:**
- Cámaras de seguridad para el hogar inteligente
- Automatización industrial
- Aplicaciones de visión artificial
- Analítica de vídeo basada en ML

---

## 3. Amazon EMR (Elastic MapReduce)

### ¿Qué es Amazon EMR?
- **Framework Hadoop administrado**
- Procesar grandes cantidades de datos
- Ejecutar frameworks de big data (Spark, Hadoop, HBase, Presto, Flink)
- Rentable y escalable

### Características clave
- **Clúster administrado**: aprovisionamiento y configuración automáticos
- **Escalable**: añadir o eliminar instancias de forma dinámica
- **Flexible**: ejecutar en EC2, EKS u Outposts
- **Rentable**: usar Spot Instances para los nodos de tarea
- **Integrado**: funciona con S3, DynamoDB y Redshift

### Arquitectura de EMR

```
┌──────────────────────────────────────────────────────┐
│                   Clúster de EMR                     │
│                                                      │
│  ┌────────────────┐                                 │
│  │ Nodo maestro   │  (Gestiona el clúster, YARN)    │
│  └────────────────┘                                 │
│          │                                           │
│  ┌───────┴────────┐                                 │
│  │                │                                  │
│  ▼                ▼                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐          │
│  │  Nodo    │  │  Nodo    │  │  Nodo    │          │
│  │  core    │  │  core    │  │  core    │          │
│  └──────────┘  └──────────┘  └──────────┘          │
│  (HDFS + cálculo)                                   │
│                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐          │
│  │  Nodo    │  │  Nodo    │  │  Nodo    │          │
│  │  de      │  │  de      │  │  de      │          │
│  │  tarea   │  │  tarea   │  │  tarea   │          │
│  └──────────┘  └──────────┘  └──────────┘          │
│  (solo cálculo - opcional)                          │
└──────────────────────────────────────────────────────┘
```

### Tipos de nodos

**Nodo maestro:**
- Gestiona el clúster
- Coordina la distribución de datos y tareas
- Sigue el estado de las tareas
- Monitoriza el estado del clúster
- **Crítico**: punto único de fallo (usar varios nodos maestros para alta disponibilidad)

**Nodos core:**
- Ejecutan tareas y almacenan datos en HDFS
- Se pueden escalar hacia arriba (no es fácil reducirlos)
- Tanto cálculo como almacenamiento

**Nodos de tarea (opcionales):**
- Solo ejecutan tareas (sin HDFS)
- Se pueden añadir o eliminar para obtener capacidad adicional
- Perfectos para Spot Instances
- Optimización de costes

### Frameworks compatibles

**Apache Spark:**
- Procesamiento rápido en memoria
- Por lotes y en streaming
- SQL, ML y procesamiento de grafos

**Apache Hadoop:**
- MapReduce para procesamiento por lotes
- HDFS para almacenamiento distribuido

**Apache HBase:**
- Base de datos NoSQL
- Acceso de lectura y escritura en tiempo real

**Presto:**
- Motor de consultas SQL distribuido
- Consultas interactivas

**Apache Flink:**
- Procesamiento de flujos
- Analítica en tiempo real

**Apache Hive:**
- Almacén de datos
- Consultas similares a SQL

**Otros:**
- Pig, Hue, Zeppelin, Livy, Sqoop, Oozie

### Opciones de almacenamiento

**HDFS (Hadoop Distributed File System):**
- Distribuido entre los nodos core
- Alto caudal
- Los datos se pierden si el clúster finaliza

**EMRFS:**
- EMR File System
- Accede a S3 como si fuera HDFS
- Los datos persisten después de finalizar el clúster
- **Recomendado para la mayoría de los casos de uso**

**Sistema de archivos local:**
- Volúmenes de almacenamiento de instancias
- Almacenamiento temporal

### Tipos de clúster

**Clústeres transitorios:**
- De corta duración (de horas a días)
- Se terminan al completar el trabajo
- Ahorran costes
- Datos almacenados en S3

**Clústeres de larga duración:**
- Semanas, meses o años
- Cargas de trabajo interactivas
- Procesamiento en tiempo real
- Costes más altos

### Tipos de instancias

**Nodo maestro:**
- m5.xlarge (uso general)
- No requiere gran capacidad de cálculo

**Nodos core:**
- r5 (optimizadas para memoria) para Spark
- m5 (uso general) para cargas equilibradas

**Nodos de tarea:**
- Spot Instances para ahorrar costes
- El mismo tipo de instancia que los nodos core

### Opciones de compra

**Instancias bajo demanda:**
- Coste predecible
- Sin interrupciones
- Usar para nodos maestros y core

**Instancias reservadas:**
- Clústeres de larga duración
- Hasta un 75 % de descuento
- Compromiso de 1 o 3 años

**Spot Instances:**
- Hasta un 90 % de descuento
- Se pueden interrumpir
- **Buena práctica**: usar solo para nodos de tarea
- Spot Block: de 1 a 6 horas sin interrupciones

### Escalado automático
- Añadir o eliminar instancias según las métricas
- Escalar nodos core o de tarea
- Políticas de escalado personalizadas
- Basado en métricas de YARN (ContainerPending, YARNMemoryAvailablePercentage)

### Seguridad de EMR

**Cifrado:**
- En reposo: S3, EBS, disco local
- En tránsito: TLS entre nodos

**Roles de IAM:**
- Rol de servicio de EMR
- Perfil de instancia EC2
- Rol de escalado automático

**Grupos de seguridad:**
- Grupos de seguridad de nodos maestros, core y de tarea
- Controlan el tráfico de entrada y salida

**Kerberos:**
- Autenticación fuerte
- Integración empresarial

**Integración con Lake Formation:**
- Control de acceso detallado
- Seguridad a nivel de columna

### EMR Notebooks
- Interfaz de cuaderno Jupyter
- Desarrollo interactivo
- Funciona con clústeres de Spark
- Almacenado en S3

### EMR Studio
- Entorno de desarrollo integrado (IDE)
- Crear, visualizar y depurar aplicaciones
- Espacio de trabajo colaborativo

### Casos de uso
1. **Procesamiento y análisis de registros**
2. **Análisis de clickstream**
3. **Aprendizaje automático**
4. **Procesamiento de datos genómicos**
5. **Modelización de riesgos financieros**
6. **Canalizaciones ETL**

### Precios
- **Costes de las instancias EC2** (bajo demanda, reservadas, Spot)
- **Coste de EMR**: cargo adicional por hora de instancia
- **Transferencia de datos**: tarifas estándar

### Consejos para el examen
✅ **Hadoop administrado**: usar EMR para frameworks de big data (Spark, Hadoop)

✅ **Tipos de nodos**: maestro (gestiona), core (HDFS + cálculo), tarea (solo cálculo)

✅ **Spot Instances**: usar para nodos de tarea para reducir costes

✅ **EMRFS**: almacenar datos en S3 para que persistan

✅ **Clústeres transitorios**: terminarlos al completar el trabajo para ahorrar costes

---

## 4. AWS Glue

### ¿Qué es AWS Glue?
- **Servicio ETL sin servidor**
- Descubrir, preparar y transformar datos
- Catálogo de datos para la gestión de metadatos
- Sin infraestructura que gestionar

### Características clave
- **Sin servidor**: no hay servidores que aprovisionar
- **Data Catalog**: repositorio centralizado de metadatos
- **Crawlers**: descubren esquemas automáticamente
- **Trabajos ETL**: transforman datos con Spark o Python
- **ETL visual**: interfaz de arrastrar y soltar (AWS Glue Studio)

### Arquitectura de AWS Glue

```
┌────────────────────────────────────────────────────────────┐
│                      AWS Glue                              │
│                                                            │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────┐  │
│  │ Rastreador  │───►│     Data     │◄───│ Trabajos ETL│  │
│  │             │    │   Catalog    │    │             │  │
│  └─────────────┘    └──────────────┘    └─────────────┘  │
│         │                   │                   │          │
└─────────┼───────────────────┼───────────────────┼──────────┘
          │                   │                   │
          ▼                   ▼                   ▼
   ┌────────────┐      ┌──────────┐       ┌──────────┐
   │  Orígenes  │      │Herramientas│     │  Datos   │
   │  de datos  │      │ de consulta│     │ de salida│
   │  (S3, RDS) │      │ (Athena)   │     │  (S3)    │
   └────────────┘      └──────────┘       └──────────┘
```

### Componentes

**1. AWS Glue Data Catalog:**
- Repositorio centralizado de metadatos
- Almacena definiciones de tablas, esquemas y ubicaciones
- Lo usan Athena, EMR y Redshift Spectrum
- Esquemas versionados
- Compatible con Apache Hive Metastore

**2. AWS Glue Crawlers:**
- Descubren datos automáticamente
- Infieren esquemas
- Crean o actualizan tablas en Data Catalog
- Programan crawlers para que se ejecuten periódicamente

**3. Trabajos ETL de AWS Glue:**
- Transforman datos con Spark o Python
- Generan código o permiten escribir scripts personalizados
- Transformaciones integradas
- Marcadores de trabajo (job bookmarks) para seguir los datos procesados

**4. AWS Glue Studio:**
- Interfaz visual para crear trabajos ETL
- Transformaciones de arrastrar y soltar
- No requiere código

**5. AWS Glue DataBrew:**
- Herramienta visual de preparación de datos
- Limpiar y normalizar datos
- Más de 250 transformaciones predefinidas

### Data Catalog

**Propósito:**
- Almacenar metadatos sobre las fuentes de datos
- Definiciones de tablas, esquemas y particiones
- Se comparte entre los servicios de analítica de AWS

**Estructura del catálogo:**
```
Base de datos
  ├── Tabla 1
  │   ├── Esquema
  │   ├── Ubicación (S3)
  │   ├── Formato (Parquet, CSV, JSON)
  │   └── Particiones
  └── Tabla 2
      ├── Esquema
      ├── Ubicación (S3)
      └── Formato
```

**Poblar el catálogo:**
1. **Crawlers**: descubren y catalogan automáticamente
2. **Manual**: definir tablas con la consola de AWS o la API
3. **Trabajos ETL**: crear tablas como salida

### Glue Crawlers

**Qué hacen los crawlers:**
- Conectarse al almacén de datos (S3, RDS, DynamoDB, JDBC)
- Determinar el esquema
- Crear o actualizar tablas en Data Catalog
- Detectar particiones

**Configuración del crawler:**
- **Origen de datos**: ruta de S3, conexión a base de datos
- **Rol de IAM**: permisos para acceder a los datos
- **Programación**: ejecución bajo demanda o programada
- **Base de datos de salida**: dónde almacenar las tablas

**Ejemplo:**
```
Origen de datos: s3://my-bucket/sales-data/
El rastreador descubre:
  - Formato: Parquet
  - Esquema: sale_id, product, amount, date
  - Particiones: year, month
  
Crea la tabla: sales_data en la base de datos: analytics_db
```

### Trabajos ETL de Glue

**Tipos de trabajos:**

**1. Trabajos de Spark:**
- Scala o Python (PySpark)
- Procesamiento distribuido
- Grandes conjuntos de datos

**2. Trabajos de Python Shell:**
- Scripts de Python puro
- Conjuntos de datos más pequeños
- Transformaciones sencillas

**Componentes de un trabajo:**
- **Origen de datos**: desde Data Catalog o directamente desde S3
- **Transformaciones**: map, filter, join, aggregate
- **Destino de datos**: S3, base de datos, Data Catalog

**Script PySpark de ejemplo:**
```python
import sys
from awsglue.transforms import *
from awsglue.utils import getResolvedOptions
from pyspark.context import SparkContext
from awsglue.context import GlueContext
from awsglue.job import Job

# Initialize
args = getResolvedOptions(sys.argv, ['JOB_NAME'])
sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session
job = Job(glueContext)
job.init(args['JOB_NAME'], args)

# Read from Data Catalog
datasource = glueContext.create_dynamic_frame.from_catalog(
    database = "analytics_db",
    table_name = "sales_data"
)

# Transform
filtered = Filter.apply(frame = datasource, 
                       f = lambda x: x["amount"] > 100)

# Write to S3
glueContext.write_dynamic_frame.from_options(
    frame = filtered,
    connection_type = "s3",
    connection_options = {"path": "s3://output-bucket/filtered-sales/"},
    format = "parquet"
)

job.commit()
```

**Transformaciones integradas:**
- **ApplyMapping**: renombrar o eliminar campos
- **Filter**: filtrar registros
- **Join**: unir conjuntos de datos
- **DropFields**: eliminar columnas
- **SelectFields**: conservar columnas específicas
- **SplitFields**: dividir en varios frames
- **Relationalize**: aplanar datos anidados

### Marcadores de trabajo (job bookmarks)
- Siguen los datos que ya se han procesado
- Evitan el procesamiento duplicado
- La información de estado se conserva entre ejecuciones
- Útiles para ETL incremental

### Puntos de conexión de desarrollo
- Probar y depurar scripts ETL
- Desarrollo interactivo
- Conectar con cuadernos (Zeppelin, Jupyter)

### Glue DataBrew
- **Preparación visual de datos**
- Perfilar la calidad de los datos
- Más de 250 transformaciones
- Limpieza de datos sin código

**Casos de uso:**
- Eliminar duplicados
- Rellenar valores faltantes
- Normalizar formatos de datos
- Filtrar valores atípicos

### Desencadenadores de Glue
- **Automatizar la ejecución de trabajos**
- Basados en programación o en eventos
- Bajo demanda, programados o condicionales
- Encadenar varios trabajos

**Tipos de desencadenadores:**
- **Programado**: expresión cron
- **Bajo demanda**: activación manual
- **Condicional**: según la finalización de un trabajo

### Ejemplo de flujo de trabajo
```
Rastreador (S3) → Desencadenador → Trabajo ETL 1 → Desencadenador → Trabajo ETL 2 → Desencadenador → Rastreador (salida)
```

### Glue frente a EMR

| Característica | AWS Glue | Amazon EMR |
|---------|----------|------------|
| **Gestión** | Totalmente sin servidor | Clústeres administrados |
| **Caso de uso** | ETL, catálogo de datos | Frameworks de big data |
| **Escalado** | Automático | Manual o escalado automático |
| **Coste** | Pago por hora de DPU | Pago por hora de instancia |
| **Frameworks** | Spark, Python | Spark, Hadoop, Presto, etc. |
| **Complejidad** | Sencillo, menos control | Más control, complejo |

### Casos de uso
1. **ETL de lagos de datos**: transformar datos en S3
2. **Gestión de metadatos**: catálogo centralizado
3. **Descubrimiento de esquemas**: automático con crawlers
4. **Preparación de datos**: limpiar y normalizar datos
5. **Integración entre servicios**: Athena, EMR, Redshift

### Precios
- **Crawler**: 0,44 USD por hora de DPU
- **Trabajo ETL**: 0,44 USD por hora de DPU
- **Data Catalog**: el primer millón de objetos es gratuito; después, 1 USD por cada 100 000 objetos al mes
- **Punto de conexión de desarrollo**: 0,44 USD por hora de DPU

### Consejos para el examen
✅ **ETL sin servidor**: sin gestión de infraestructura

✅ **Data Catalog**: metadatos compartidos para Athena, EMR y Redshift Spectrum

✅ **Crawlers**: descubrimiento automático de esquemas

✅ **Job Bookmarks**: siguen los datos procesados y evitan duplicados

✅ **Glue frente a EMR**: Glue para ETL sencillo, EMR para procesamiento complejo de big data

---

## 5. Amazon QuickSight

### ¿Qué es Amazon QuickSight?
- **Servicio de inteligencia de negocio (BI) sin servidor**
- Crear paneles y visualizaciones interactivas
- Información basada en aprendizaje automático
- Precio por sesión

### Características clave
- **Rápido**: motor en memoria SPICE
- **Sin servidor**: sin gestión de infraestructura
- **ML Insights**: detección de anomalías y previsión
- **Integrado**: insertar paneles en aplicaciones
- **Móvil**: aplicaciones para iOS y Android

### Arquitectura de QuickSight

```
┌──────────────────────────────────────────────────────────┐
│                  Amazon QuickSight                       │
│                                                          │
│  ┌──────────────┐    ┌──────────┐    ┌──────────────┐  │
│  │ Fuentes de   │───►│  Motor   │───►│   Paneles    │  │
│  │   datos      │    │  SPICE   │    │              │  │
│  └──────────────┘    └──────────┘    └──────────────┘  │
│                                              │           │
└──────────────────────────────────────────────┼───────────┘
                                               │
                                               ▼
                                        ┌──────────────┐
                                        │   Usuarios   │
                                        │  - Lectores  │
                                        │  - Autores   │
                                        │  - Admin     │
                                        └──────────────┘
```

### Fuentes de datos

**Fuentes de datos de AWS:**
- Amazon RDS
- Amazon Aurora
- Amazon Redshift
- Amazon Athena
- Amazon S3
- Amazon OpenSearch Service
- AWS IoT Analytics

**Fuentes de terceros:**
- Salesforce
- Jira
- GitHub
- ServiceNow
- Adobe Analytics
- Twitter

**Cargas de archivos:**
- CSV, TSV, Excel
- JSON, XML
- ELF, CLF (formatos de registro)

**Bases de datos mediante JDBC:**
- MySQL, PostgreSQL
- SQL Server, Oracle
- Teradata, Presto

### SPICE (Super-fast, Parallel, In-memory Calculation Engine)

**¿Qué es SPICE?**
- Motor de datos en memoria
- Rendimiento rápido en las consultas
- Se replica automáticamente para alta disponibilidad
- Se paga por la capacidad utilizada

**Beneficios:**
- **Rápido**: respuesta de consultas en menos de un segundo
- **Escalable**: se escala automáticamente
- **Duradero**: datos replicados entre zonas de disponibilidad

**Capacidad de SPICE:**
- 10 GB por usuario (Enterprise)
- 1 GB por usuario (Standard)
- Se puede comprar capacidad adicional

### Tipos de usuarios

**Lectores:**
- Ven e interactúan con los paneles
- No pueden crear análisis ni paneles
- Menor coste

**Autores:**
- Crean análisis y paneles
- Se conectan a fuentes de datos
- Comparten paneles
- Mayor coste

**Administradores:**
- Gestionan usuarios y suscripciones
- Tienen todos los permisos de autor

### Visualizaciones

**Tipos de gráficos:**
- **Gráficos de barras**: comparación
- **Gráficos de líneas**: tendencias a lo largo del tiempo
- **Gráficos circulares**: proporciones
- **Diagramas de dispersión**: correlaciones
- **Mapas de calor**: patrones en los datos
- **Tablas dinámicas**: resumir datos
- **KPI**: métricas clave
- **Mapas geográficos**: datos basados en ubicación
- **Treemaps**: datos jerárquicos
- **Cascada**: efecto acumulativo

### ML Insights

**Detección de anomalías:**
- Encuentra valores atípicos automáticamente
- Detecta patrones inusuales
- Análisis de la causa raíz

**Previsión:**
- Predice tendencias futuras
- Basada en datos históricos
- Intervalos de confianza

**Narrativas automáticas:**
- Resúmenes en lenguaje natural
- Información clave en lenguaje sencillo

**Información sugerida:**
- Recomendaciones basadas en ML
- Descubre patrones ocultos

### Paneles y análisis

**Análisis:**
- Área de trabajo para crear visualizaciones
- Explorar y preparar datos
- No se comparte con otros

**Panel:**
- Instantánea de solo lectura de un análisis
- Se comparte con los usuarios
- Filtrado interactivo

**Publicación:**
1. Crear un análisis
2. Añadir visualizaciones
3. Publicar como panel
4. Compartir con usuarios o grupos

### Uso compartido y permisos

**Compartir paneles:**
- Compartir con usuarios individuales
- Compartir con grupos
- Programar informes por correo electrónico

**Seguridad a nivel de fila (RLS):**
- Restringir los datos según el usuario
- Distintos usuarios ven datos distintos
- Definir reglas en el conjunto de datos

**Ejemplo de RLS:**
```
Usuario: john@example.com → Región: US-East
Usuario: jane@example.com → Región: US-West

El panel muestra solo los datos de la región correspondiente a cada usuario
```

### Analítica integrada
- Insertar paneles en aplicaciones
- BI de marca blanca
- Integración mediante API
- Compatibilidad con SSO

### Informes paginados
- Informes imprimibles y con formato
- Diseños con precisión de píxeles
- Envío programado por correo electrónico
- Exportación a PDF y Excel

### QuickSight Q
- **Consultas en lenguaje natural**
- Formular preguntas en lenguaje sencillo
- Basado en ML
- «¿Cuáles fueron las ventas el trimestre pasado?»

### Precios

**Edición Standard:**
- **Autores**: 12 USD al mes por usuario
- **Lectores**: 0,30 USD por sesión (máximo 5 USD al mes)
- **SPICE**: 0,25 USD por GB al mes

**Edición Enterprise:**
- **Autores**: 18 USD al mes por usuario
- **Lectores**: 0,30 USD por sesión (máximo 5 USD al mes)
- **SPICE**: 0,38 USD por GB al mes
- Características adicionales: cifrado, integración con AD, actualización cada hora

**Pago por sesión:**
- Los lectores pagan solo cuando acceden a los paneles
- Máximo de 5 USD por lector al mes
- Rentable para usuarios ocasionales

### Casos de uso
1. **Paneles de negocio**: ventas, marketing, operaciones
2. **Analítica integrada**: aplicaciones SaaS
3. **Análisis ad hoc**: BI de autoservicio
4. **Informes ejecutivos**: KPI y métricas
5. **Exploración de datos**: visualizaciones interactivas

### Consejos para el examen
✅ **BI sin servidor**: sin infraestructura, pago por sesión

✅ **Motor SPICE**: en memoria para un rendimiento rápido

✅ **ML Insights**: detección de anomalías y previsión

✅ **Fuentes de datos**: conexión con RDS, Redshift, Athena y S3

✅ **Integrado**: insertar paneles en aplicaciones

---

## 6. Otros servicios de analítica

### Amazon OpenSearch Service (antes Elasticsearch)
- **Motor de búsqueda y analítica**
- Búsqueda de texto completo
- Analítica de registros
- Monitorización de aplicaciones en tiempo real

**Casos de uso:**
- Análisis de registros y datos de eventos
- Búsqueda de texto completo
- Analítica de clickstream
- Gestión de información y eventos de seguridad (SIEM)

### Amazon Redshift
- Tratado en el módulo de bases de datos
- **Almacén de datos**
- Analítica a escala de petabytes
- Almacenamiento columnar

### AWS Data Pipeline
- **Orquestar flujos de trabajo de datos**
- Mover datos entre servicios de AWS
- Programar y monitorizar canalizaciones
- **Nota**: está siendo sustituido por los flujos de trabajo de AWS Glue

### AWS Lake Formation
- **Crear y gestionar lagos de datos**
- Seguridad y gobernanza centralizadas
- Control de acceso detallado
- Blueprint para patrones de ingesta habituales

**Características:**
- Importar datos de varias fuentes
- Control de acceso basado en etiquetas
- Seguridad a nivel de columna
- Auditoría y cumplimiento

### Amazon Managed Streaming for Apache Kafka (MSK)
- **Apache Kafka totalmente administrado**
- Crear canalizaciones de datos en streaming
- Alternativa a Kinesis

**MSK frente a Kinesis:**
- MSK: para usuarios existentes de Kafka, más control
- Kinesis: totalmente administrado, nativo de AWS, más sencillo

---

## 7. Arquitectura de lago de datos en AWS

### ¿Qué es un lago de datos?
- **Repositorio centralizado** para todos los datos estructurados y no estructurados
- Almacenar datos a cualquier escala
- Ejecutar analítica sin mover los datos

### Lago de datos en AWS

```
┌─────────────────────────────────────────────────────────────┐
│                    Lago de datos (S3)                       │
│                                                             │
│  Zona sin     │    Zona procesada     │   Zona curada       │
│  procesar     │    (transformada)     │   (lista para      │
│  (entrada)    │                       │    analítica)      │
└─────────────────────────────────────────────────────────────┘
      │                    │                       │
      ▼                    ▼                       ▼
┌──────────┐        ┌───────────┐          ┌──────────────┐
│  Glue    │───────►│   Glue    │─────────►│   Athena     │
│Rastreador│        │Trabajo ETL│          │   EMR        │
└──────────┘        └───────────┘          │   Redshift   │
                                           │   QuickSight │
                                           └──────────────┘
```

### Buenas prácticas

**1. Organizar por zonas:**
- **Sin procesar**: datos originales
- **Procesados**: limpiados y transformados
- **Curados**: listos para el negocio, agregados

**2. Usar particionado:**
- Organizar por fecha, región, etc.
- Mejorar el rendimiento de las consultas
- Reducir costes

**3. Elegir el formato adecuado:**
- **CSV/JSON**: legibles por humanos, mayor tamaño
- **Parquet/ORC**: columnares, comprimidos, mejores para analítica

**4. Implementar catalogación:**
- Usar AWS Glue Data Catalog
- Metadatos centralizados

**5. Seguridad:**
- Cifrado en reposo (S3)
- Cifrado en tránsito (TLS)
- Políticas de IAM y de bucket
- Lake Formation para acceso detallado

---

## 8. Resumen de consejos para el examen

### Conceptos clave

✅ **Athena**
- Consultas SQL sin servidor sobre S3
- Pago por TB escaneado
- Usar Parquet/ORC y particiones para ahorrar costes
- Se integra con Glue Data Catalog

✅ **Kinesis Data Streams**
- Streaming en tiempo real, procesamiento personalizado
- Fragmentos para la capacidad (1 MB/s de escritura, 2 MB/s de lectura por fragmento)
- Retención: de 24 horas a 365 días

✅ **Kinesis Firehose**
- Totalmente administrado, entrega casi en tiempo real
- Sin código, escalado automático
- Destinos: S3, Redshift, OpenSearch, Splunk
- Latencia mínima de 60 segundos

✅ **Kinesis Data Analytics**
- Analítica en tiempo real con SQL o Flink
- Procesamiento de datos en streaming

✅ **EMR**
- Clústeres Hadoop/Spark administrados
- Tipos de nodos: maestro, core (HDFS + cálculo), tarea (solo cálculo)
- Usar Spot Instances para nodos de tarea
- Almacenar datos en S3 (EMRFS) para que persistan

✅ **Glue**
- ETL sin servidor
- Data Catalog para metadatos
- Crawlers para el descubrimiento de esquemas
- Job Bookmarks para seguir los datos procesados

✅ **QuickSight**
- BI y paneles sin servidor
- Motor en memoria SPICE
- Precio por sesión
- ML Insights (detección de anomalías y previsión)

### Escenarios habituales

**Escenario 1: consultas SQL ad hoc sobre datos en S3**
- **Solución**: Amazon Athena + Glue Data Catalog
- Usar formato Parquet y particionado

**Escenario 2: ingesta y almacenamiento de registros en tiempo real**
- **Solución**: Kinesis Firehose → S3
- Transformar con Lambda si es necesario

**Escenario 3: analítica en tiempo real sobre datos en streaming**
- **Solución**: Kinesis Data Streams → Kinesis Data Analytics → salida

**Escenario 4: transformación de datos a gran escala (Spark)**
- **Solución**: AWS Glue (sin servidor) o EMR (clúster administrado)
- Glue para ETL más sencillo, EMR para procesamiento complejo

**Escenario 5: paneles de inteligencia de negocio**
- **Solución**: QuickSight
- Conectar con Athena, Redshift o RDS

**Escenario 6: crear un lago de datos**
- **Solución**: S3 + Glue + Lake Formation
- Athena para consultas, QuickSight para visualización

---

## 9. Prácticas

### Laboratorio 1: Athena + Glue
1. Crear un bucket de S3 y subir datos CSV
2. Ejecutar Glue Crawler para descubrir el esquema
3. Consultar los datos con Athena
4. Crear una tabla particionada
5. Optimizar con el formato Parquet

### Laboratorio 2: Kinesis Firehose
1. Crear un flujo de entrega de Firehose
2. Configurar el destino S3
3. Enviar datos con el SDK de AWS o la CLI
4. Añadir una transformación con Lambda
5. Verificar los datos en S3

### Laboratorio 3: trabajo ETL de Glue
1. Crear una base de datos de Glue
2. Ejecutar el crawler sobre los datos de origen
3. Crear un trabajo ETL en Glue Studio
4. Añadir transformaciones
5. Ejecutar el trabajo y verificar la salida

### Laboratorio 4: panel de QuickSight
1. Registrarse en QuickSight
2. Conectar con Athena o S3
3. Crear un conjunto de datos
4. Crear visualizaciones
5. Publicar el panel

---

## 10. Recursos adicionales

### Documentación de AWS
- [Amazon Athena](https://docs.aws.amazon.com/athena/)
- [Amazon Kinesis](https://docs.aws.amazon.com/kinesis/)
- [Amazon EMR](https://docs.aws.amazon.com/emr/)
- [AWS Glue](https://docs.aws.amazon.com/glue/)
- [Amazon QuickSight](https://docs.aws.amazon.com/quicksight/)

### Documentos técnicos
- Big Data Analytics Options on AWS
- AWS Glue Best Practices
- Building Data Lakes on AWS

---

**Módulo siguiente:** [12-Architecture-Patterns →](../12-Architecture-Patterns/README.md)

**Módulo anterior:** [← 10-Migration](../10-Migration/README.es.md)

---

> **Nota de revisión:** la fuente de este módulo indica 12 USD al mes para los autores de QuickSight Standard, mientras que `FAST-LEARN.md` indica 9 USD por usuario Standard; se conservan ambos valores tal como aparecen en sus respectivos archivos.
