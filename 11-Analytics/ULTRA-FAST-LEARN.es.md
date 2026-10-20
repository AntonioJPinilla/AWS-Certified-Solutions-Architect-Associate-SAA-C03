# 11: Servicios de analítica - Aprendizaje ultrarrápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## Amazon Athena
- **Sin servidor**: consultas SQL sobre S3
- **Pago por consulta**: 5 USD por TB escaneado
- **Sin infraestructura** que gestionar
- **ANSI SQL** (usa el motor Presto)
- **Formatos**: CSV, JSON, Parquet, ORC, Avro

### Rendimiento de Athena
- **Particionar datos**: reducir el escaneo (`/year/month/day`)
- **Formatos columnares**: Parquet, ORC (gran ahorro)
- **Comprimir datos**: gzip, snappy, zstd
- **Archivos más grandes**: combinar archivos pequeños (>128 MB óptimo)
- **Consultas federadas**: consultar entre fuentes de datos (Lambda)

### Casos de uso de Athena
- Análisis ad hoc, análisis de registros
- Consultar datos de S3 sin ETL
- Integración con herramientas de BI (QuickSight)

## Amazon Kinesis

### Kinesis Data Streams
- Datos en streaming **en tiempo real**
- **Retención**: 1-365 días
- **Fragmentos**: aprovisionar caudal
  - **Escritura**: 1 MB/s o 1000 registros/s por fragmento
  - **Lectura**: 2 MB/s por fragmento
- **Consumidores**: Lambda, KCL, Kinesis Data Analytics
- **Reproducción**: volver a procesar datos

### Kinesis Data Firehose
- **Casi en tiempo real** (búfer mínimo de 60 s)
- **Cargar en**: S3, Redshift, OpenSearch, Splunk, endpoints HTTP
- **Escalado automático** (sin fragmentos)
- **Transformaciones**: Lambda
- **Compresión**: GZIP, Snappy, Zip
- **Pago por GB** ingerido

### Kinesis Data Analytics
- Consultas **SQL en tiempo real** sobre datos en streaming
- **Entrada**: Kinesis Streams o Firehose
- **Salida**: Kinesis Streams, Firehose, Lambda
- **Caso de uso**: paneles, métricas y alertas en tiempo real

### Kinesis Video Streams
- **Transmitir vídeo** desde dispositivos
- **Caso de uso**: visión artificial, ML, reproducción de vídeo

## EMR (Elastic MapReduce)
- **Procesamiento de big data** (Hadoop, Spark, HBase, Presto, Flink)
- **Clúster**: nodos maestro, core y de tarea
- **Almacenamiento**: HDFS, EMRFS (S3), almacenamiento de instancias
- **Instancias Spot**: ahorrar costes en los nodos de tarea
- **Caso de uso**: big data, ML, genómica, análisis de registros

### Tipos de nodos de EMR
- **Maestro**: gestiona el clúster, coordina las tareas
- **Core**: ejecuta tareas, almacena datos en HDFS
- **Tarea**: solo ejecuta tareas (opcional), usar Spot

## AWS Glue
- **ETL sin servidor** (Extract, Transform, Load)
- **Glue Data Catalog**: repositorio de metadatos (tablas, esquemas)
- **Glue Crawler**: descubre el esquema automáticamente
- **Glue Jobs**: scripts ETL (Spark/Python)
- **Integración**: Athena, Redshift, EMR

### Componentes de Glue
- **Data Catalog**: repositorio central de metadatos
- **Crawlers**: descubren datos y pueblan el catálogo
- **Trabajos ETL**: transforman datos
- **Desencadenadores**: programados o basados en eventos
- **Puntos de conexión de desarrollo**: probar scripts ETL

### Casos de uso de Glue
- Preparar datos para analítica
- Migrar bases de datos
- Crear un lago de datos
- Descubrimiento de datos

## Amazon Redshift
- **Almacén de datos** (OLAP, analítica)
- Almacenamiento **columnar**, consultas paralelas
- **Escala de petabytes**
- **No para OLTP** (usar RDS/Aurora)
- **Clúster**: nodo líder + nodos de cálculo

### Características de Redshift
- **Compresión**: compresión automática
- **Procesamiento masivamente paralelo (MPP)**
- **Caché de resultados**: consultas repetidas rápidas
- **Copia de seguridad**: automática (1-35 días), instantáneas manuales
- **Redshift Spectrum**: consultar S3 directamente (sin cargar datos)

### Precios de Redshift
- **Bajo demanda**: pago por hora
- **Reservado**: 1-3 años (hasta un 75 % de descuento)

## QuickSight
- **BI sin servidor** (Business Intelligence)
- **Visualizaciones**, paneles, análisis ad hoc
- **Escalado automático**, pago por sesión
- **Fuentes de datos**: Redshift, RDS, Aurora, Athena, S3, local
- **Motor SPICE**: cálculo en memoria (rápido)
- **ML Insights**: detección de anomalías, previsión

## Amazon OpenSearch (Elasticsearch)
- Motor de **búsqueda y analítica**
- **Casos de uso**: analítica de registros, búsqueda de texto completo, monitorización de aplicaciones en tiempo real
- **Servicio administrado**: antes se llamaba Elasticsearch Service
- **Kibana**: visualización (incluida)
- **Integración**: Kinesis Firehose, Lambda, CloudWatch Logs

## AWS Data Pipeline
- **Heredado** (usar Glue o Step Functions)
- Orquestar el movimiento y la transformación de datos
- Fuentes de datos **locales y de AWS**

## AWS Lake Formation
- **Crear lagos de datos** fácilmente
- **Permisos centralizados** (control de acceso detallado)
- **Basado en Glue**: usa Glue Data Catalog
- **Características**: ingesta, catalogación, transformación y seguridad de datos

## MSK (Managed Streaming for Apache Kafka)
- Servicio **Apache Kafka administrado**
- **Alternativa a Kinesis**
- **Caso de uso**: cargas de trabajo existentes de Kafka, necesidad de todas las características de Kafka

### MSK frente a Kinesis
| Característica | MSK | Kinesis |
|---------|-----|---------|
| Gestión | Más control | Totalmente administrado |
| Compatibilidad | Apache Kafka | Propietario de AWS |
| Caso de uso | Migración de Kafka | Aplicaciones nuevas en AWS |
| Coste | Generalmente más barato | Pago por fragmentos |

## AWS Batch
- **Procesamiento por lotes** a cualquier escala
- **Aprovisiona dinámicamente** EC2 o Spot
- **Trabajos**: unidades de trabajo (contenedores Docker)
- **Colas de trabajos**: basadas en prioridad
- **Caso de uso**: procesamiento de imágenes, genómica, modelización financiera

## Consejos rápidos para el examen
- **Athena**: SQL sin servidor sobre S3, 5 USD/TB
- **Kinesis Streams**: tiempo real, fragmentos, retención de 1-365 días
- **Kinesis Firehose**: casi en tiempo real, carga a S3/Redshift, sin fragmentos
- **EMR**: Hadoop/Spark, procesamiento de big data
- **Glue**: ETL sin servidor, Data Catalog
- **Redshift**: almacén de datos, OLAP, columnar
- **Redshift Spectrum**: consultar S3 sin cargar datos
- **QuickSight**: BI sin servidor, motor SPICE
- **OpenSearch**: búsqueda, analítica de registros, Kibana
- **Lake Formation**: crear lagos de datos, permisos centralizados
- **MSK**: Kafka administrado (migrar cargas de trabajo existentes)
- **AWS Batch**: trabajos por lotes, aprovisionamiento de EC2/Spot
- **Usar Parquet/ORC**: reducir significativamente los costes de Athena
