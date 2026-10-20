# ⚡ Aprendizaje rápido - Servicios de analítica

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)

> **Tiempo para completar**: 45-60 minutos | **Peso en el examen**: ~8-12 %

## 🎯 Conceptos imprescindibles (5 minutos)

### Selector de servicios de analítica (AREKGLQ)
```
¿CONSULTAR DATOS EN S3? → Athena (SQL sin servidor)
¿ALMACÉN DE DATOS? → Redshift (escala de petabytes)
¿ETL? → Glue (ETL sin servidor)
¿ELASTICSEARCH? → OpenSearch (búsqueda y analítica)
¿BIG DATA? → EMR (Hadoop, Spark)
¿TIEMPO REAL? → Kinesis (analítica en streaming)
¿LAGO? → Lake Formation (lago de datos)
¿VISUALIZACIÓN RÁPIDA? → QuickSight (paneles de BI)
```

**Truco mnemotécnico**: "Athena Asks, Redshift Reduces, EMR Executes, Kinesis Keeps streaming, Glue Glues, Lake Lakes, QuickSight Shows" (Athena pregunta, Redshift reduce, EMR ejecuta, Kinesis mantiene el streaming, Glue pega, Lake hace de lago y QuickSight muestra)

## 📊 Tablas de referencia rápida

### Matriz de servicios de analítica
| Servicio | Tipo | Caso de uso | Lenguaje de consulta | Sin servidor |
|---------|------|----------|----------------|------------|
| **Athena** | Consulta interactiva | SQL ad hoc sobre S3 | SQL | ✅ |
| **Redshift** | Almacén de datos | OLAP, BI | SQL | ❌ |
| **EMR** | Framework de big data | Trabajos Hadoop/Spark | Varios | ❌ |
| **Glue** | ETL | Transformación de datos | Python/Scala | ✅ |
| **OpenSearch** | Motor de búsqueda | Búsqueda, analítica de registros | Query DSL | ❌ |
| **QuickSight** | Herramienta de BI | Paneles, visualizaciones | N/A | ✅ |

### Redshift frente a Athena frente a RDS
| Característica | Redshift | Athena | RDS |
|---------|----------|--------|-----|
| **Propósito** | Almacén de datos (OLAP) | Consultar S3 | Transaccional (OLTP) |
| **Rendimiento** | Muy rápido | Rápido | Rápido |
| **Escala** | Petabytes | Exabytes | Terabytes |
| **Coste** | $$$ (aprovisionado) | $ (pago por consulta) | $$ |
| **Carga** | Cargar datos primero | Consultar in situ | N/A |
| **Consulta** | SQL | SQL | SQL |

## 🔥 Temas frecuentes del examen

### 1. Amazon Athena
```
QUÉ ES: consultas SQL sin servidor sobre S3
PRECIOS: 5 USD por TB escaneado
FORMATOS: Parquet, ORC, JSON, CSV, Avro

CARACTERÍSTICAS CLAVE:
├── Sin infraestructura
├── Pago por consulta (TB escaneados)
├── Se integra con Glue Data Catalog
├── Controladores JDBC/ODBC
├── Admite particionado
└── Puede consultar VPC Flow Logs, CloudTrail y registros de ALB

OPTIMIZACIÓN:
├── Usar formatos columnares (Parquet, ORC): 90 % más barato
├── Comprimir datos (GZIP, Snappy)
├── Particionar datos (por fecha, región, etc.)
├── Usar archivos más grandes (> 128 MB)
└── Limitar las columnas seleccionadas (no usar SELECT *)

PATRÓN HABITUAL:
S3 → Glue Crawler → Glue Catalog → Athena → QuickSight
```

**Consejo de examen**: Athena cobra por TB escaneado, así que la compresión y los formatos columnares suponen un gran ahorro

### 2. Amazon Redshift
```
ARQUITECTURA:
├── Nodo líder (planificación de consultas, agregación)
└── Nodos de cálculo (ejecución de consultas, almacenamiento de datos)

TIPOS DE NODO:
├── Dense Compute (dc2): intensivo en cálculo
└── Dense Storage (ds2): intensivo en almacenamiento

CARACTERÍSTICAS CLAVE:
├── Almacenamiento columnar (optimizado para OLAP)
├── Procesamiento masivamente paralelo (MPP)
├── Compresión automática
├── Instantáneas en S3 (incrementales)
├── Enrutamiento de VPC mejorado
├── Redshift Spectrum (consultar S3)
└── Concurrency Scaling (automático)

REDSHIFT SPECTRUM:
├── Consultar S3 directamente sin cargar datos
├── Usar el clúster de Redshift existente
├── Se escala de forma independiente
└── Se cobra por TB escaneado

RECUPERACIÓN ANTE DESASTRES:
├── Instantáneas almacenadas en S3 (durabilidad de 11 nueves)
├── Instantáneas automáticas (retención de 1-35 días)
├── Instantáneas manuales (hasta que se eliminan)
└── Se pueden copiar a otra región
```

### 3. AWS Glue
```
COMPONENTES:
├── Glue Crawler: descubre el esquema
├── Glue Catalog: repositorio de metadatos
├── Glue ETL: transforma datos
└── Glue Jobs: programados o desencadenados

PROCESO ETL:
1. Rastrear los datos de origen → poblar el catálogo
2. Definir la transformación (Python/Scala)
3. Ejecutar el trabajo (transformar datos)
4. Cargar en el destino (S3, Redshift, etc.)

DESENCADENADORES:
├── Programados (cron)
├── Bajo demanda
└── Basados en eventos (finalización de JobRun)

CARACTERÍSTICAS:
├── Sin servidor (escalado automático)
├── Pago por segundo (tiempo de ejecución del trabajo)
├── Data Catalog (metadatos compartidos)
├── Admite Spark y Python
└── BookmarkMemory (sigue los datos procesados)
```

### 4. Amazon EMR (Elastic MapReduce)
```
QUÉ ES: framework Hadoop administrado

FRAMEWORKS COMPATIBLES:
├── Hadoop (MapReduce)
├── Spark (en memoria)
├── HBase (NoSQL)
├── Presto (consultas interactivas)
├── Flink (procesamiento de flujos)
├── Hive (SQL sobre Hadoop)
└── Más de 20

TIPOS DE CLÚSTER:
├── Transitorio (temporal, rentable)
└── De larga duración (persistente)

TIPOS DE NODO:
├── Nodo maestro (gestiona el clúster)
├── Nodos core (ejecutan tareas, almacenamiento HDFS)
└── Nodos de tarea (solo ejecutan tareas, sin almacenamiento)

OPCIONES DE ALMACENAMIENTO:
├── HDFS (en el clúster)
├── EMRFS (S3 como HDFS)
└── Almacenamiento local de instancias

CASOS DE USO:
├── Procesamiento de big data
├── Aprendizaje automático
├── Análisis de registros
└── ETL a escala
```

## 💡 Escenarios habituales del examen

### Escenario 1: consultar registros de S3 con SQL
**P**: analizar registros de CloudTrail en S3 con SQL, sin infraestructura
**✅ RESPUESTA**: Amazon Athena

### Escenario 2: analítica a escala de petabytes
**P**: inteligencia de negocio sobre petabytes de datos estructurados
**✅ RESPUESTA**: Amazon Redshift (almacén de datos)

### Escenario 3: reducir los costes de Athena
**P**: las consultas de Athena cuestan demasiado
**✅ RESPUESTA**: convertir a formato Parquet/ORC, comprimir y particionar los datos

### Escenario 4: canalización ETL
**P**: transformar datos CSV en S3 y cargarlos en Redshift cada noche
**✅ RESPUESTA**: AWS Glue (ETL sin servidor con programador)

### Escenario 5: búsqueda de registros en tiempo real
**P**: buscar registros de aplicación en tiempo real, con búsqueda de texto completo
**✅ RESPUESTA**: Amazon OpenSearch Service (antes Elasticsearch)

### Escenario 6: paneles interactivos
**P**: crear paneles de negocio a partir de datos de Athena/Redshift
**✅ RESPUESTA**: Amazon QuickSight

### Escenario 7: procesamiento con Spark
**P**: ejecutar trabajos de Apache Spark sobre grandes conjuntos de datos
**✅ RESPUESTA**: Amazon EMR con Spark

### Escenario 8: consultar S3 y Redshift a la vez
**P**: unir datos de S3 con datos de Redshift
**✅ RESPUESTA**: Redshift Spectrum

## 🎓 Consejos de aprendizaje rápido

### Particionado de Athena
```
SIN PARTICIONES:
s3://bucket/data/year2024month01day01.csv
s3://bucket/data/year2024month01day02.csv
└── Escanea todos los archivos (caro)

CON PARTICIONES:
s3://bucket/data/year=2024/month=01/day=01/data.csv
s3://bucket/data/year=2024/month=01/day=02/data.csv
└── Consulta: WHERE year=2024 AND month=01
└── Escanea solo la partición relevante (¡barato!)

PARTITION PROJECTION:
├── No es necesario ejecutar MSCK REPAIR
├── Athena descubre las particiones automáticamente
└── Ideal para particiones basadas en tiempo
```

### Buenas prácticas de Redshift
✅ Usar almacenamiento columnar (es automático)
✅ Elegir una clave de distribución adecuada
✅ Usar claves de ordenación para el rendimiento de las consultas
✅ Habilitar la compresión (automática)
✅ Usar Redshift Spectrum para datos en S3
✅ Ejecutar VACUUM y ANALYZE con regularidad
✅ Usar Concurrency Scaling para picos de demanda
✅ Usar instantáneas para copias de seguridad y DR

### Glue frente a EMR frente a Lambda
```
USAR GLUE CUANDO:
✅ Se necesita ETL sin servidor
✅ Transformaciones sencillas
✅ Catálogo de metadatos
✅ Trabajos en Python/Scala
✅ No se quiere gestionar infraestructura

USAR EMR CUANDO:
✅ Procesamiento complejo de big data
✅ Se necesitan herramientas específicas del ecosistema Hadoop
✅ Configuraciones personalizadas
✅ Optimización de costes (instancias Spot)
✅ ML a gran escala

USAR LAMBDA CUANDO:
✅ Transformaciones sencillas
✅ Ejecución en menos de 15 minutos
✅ Procesamiento basado en eventos
✅ Volúmenes de datos pequeños
```

## 📝 Datos rápidos

### Optimización de consultas en Athena
```
COMPARACIÓN DE COSTES (1 TB de datos):
├── CSV sin comprimir: 5,00 USD
├── CSV comprimido (GZIP): 1,25 USD (75 % de ahorro)
├── Parquet sin comprimir: 0,50 USD (90 % de ahorro)
└── Parquet comprimido: 0,15 USD (¡97 % de ahorro!)

RENDIMIENTO:
├── Columnar (Parquet) = 10 veces más rápido
├── Compresión = más rápido (se leen menos datos)
└── Particionado = solo se escanean los datos necesarios
```

### Estilos de distribución de Redshift
| Estilo | Cuándo usarlo | Ejemplo |
|-------|-------------|---------|
| **EVEN** | Sin patrones de unión claros | Tabla de hechos (predeterminado) |
| **KEY** | Tablas que se unen con frecuencia | Unión por customer_id |
| **ALL** | Tablas de dimensiones pequeñas | Difundir a todos los nodos |
| **AUTO** | Dejar que Redshift decida | La mayoría de los casos |

### Datos rápidos de QuickSight
```
QUÉ ES: servicio de inteligencia de negocio (BI)
PRECIOS: por usuario/sesión
USUARIOS: Standard (9 USD/usuario), Enterprise (18 USD/usuario)

FUENTES DE DATOS:
├── Athena, Redshift, RDS
├── S3
├── SaaS (Salesforce, etc.)
└── Bases de datos locales

CARACTERÍSTICAS:
├── ML Insights (detección de anomalías)
├── Analítica integrada
├── SPICE (en memoria, 10 GB gratis por usuario)
├── Actualización automática
└── Aplicaciones móviles

SPICE (Super-fast, Parallel, In-memory Calculation Engine):
└── Importar datos para consultas más rápidas
```

### Casos de uso de OpenSearch (Elasticsearch)
```
USOS PRINCIPALES:
├── Analítica de registros (stack ELK)
├── Búsqueda de texto completo
├── Monitorización de aplicaciones
├── Analítica de seguridad
└── Análisis de clickstream

CARACTERÍSTICAS:
├── Implementación Multi-AZ
├── Instantáneas automáticas en S3
├── Cifrado en reposo y en tránsito
├── Control de acceso detallado
└── Integrado con Kibana

NO ES UN SUSTITUTO DE:
❌ Base de datos relacional (usar RDS)
❌ Almacén de datos (usar Redshift)
```

## 🚀 Repaso maestro de 5 minutos

### Árbol de decisión de analítica
```
1. ¿Cuál es tu origen de datos?
   S3 → Athena (consultar in situ)
   Base de datos → Redshift (almacén de datos)
   
2. ¿Cuál es tu caso de uso?
   CONSULTAS AD HOC → Athena
   BI/INFORMES → Redshift + QuickSight
   ETL → Glue
   PROCESAMIENTO DE BIG DATA → EMR
   BÚSQUEDA → OpenSearch
   STREAMING → Kinesis Analytics
   
3. ¿Necesitas sin servidor?
   SÍ → Athena, Glue, QuickSight
   NO → Redshift, EMR, OpenSearch
   
4. ¿Tamaño de los datos?
   < 1 TB → Athena
   TB a PB → Redshift
   PB+ → EMR o Redshift
```

### Patrones de analítica habituales
```
1. PATRÓN DE LAGO DE DATOS
   S3 (lago de datos) → Glue (catálogo) → Athena (consulta) → QuickSight (visualización)
   
2. PATRÓN DE ALMACÉN DE DATOS
   Fuentes → Glue ETL → Redshift → QuickSight
   
3. PATRÓN DE ANÁLISIS DE REGISTROS
   Registros → Kinesis Firehose → S3 → Athena → OpenSearch
   
4. PROCESAMIENTO DE BIG DATA
   S3 → EMR (Spark) → Procesar → S3/Redshift
   
5. PATRÓN DE CONSULTA HÍBRIDA
   Redshift + Redshift Spectrum → Consultar S3 y Redshift juntos
```

### Comparación de formatos de datos
| Formato | Tipo | Compresión | Divisible | Rendimiento en Athena |
|--------|------|-------------|------------|-------------------|
| **CSV** | Por filas | Aceptable | Sí | Lento, caro |
| **JSON** | Por filas | Aceptable | Sí | Lento, caro |
| **Parquet** | Columnar | Excelente | Sí | ⭐ Mejor |
| **ORC** | Columnar | Excelente | Sí | ⭐ Mejor |
| **Avro** | Por filas | Buena | Sí | Buena |

### Errores comunes que hay que evitar
❌ Usar Athena con CSV sin comprimir (¡caro!)
❌ No particionar los datos de S3 para Athena
❌ Usar Redshift para OLTP (usar RDS)
❌ Usar SELECT * en Athena (escanea todas las columnas)
❌ No usar Redshift Spectrum para datos en S3
❌ Ejecutar EMR a largo plazo para ETL sencillo (usar Glue)
❌ Olvidar terminar los clústeres de EMR (¡coste!)
❌ No usar SPICE en QuickSight (consultas lentas)

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)

1. ¿Forma más barata de consultar datos en S3? __
2. ¿Mejor formato para las consultas de Athena? __
3. ¿Qué tipo de base de datos es Redshift? __
4. ¿Servicio ETL sin servidor? __
5. ¿Qué es Redshift Spectrum? __
6. ¿Puede Athena consultar datos comprimidos? __
7. ¿Servicio para Hadoop/Spark? __
8. ¿Nombre del motor en memoria de QuickSight? __

---

### AWS Lake Formation
```
QUÉ ES: crear lagos de datos seguros
SIMPLIFICA:
├── Ingesta de datos de varias fuentes
├── Catalogación de datos (usa Glue Catalog)
├── Transformación de datos
├── Control de acceso detallado
└── Seguridad a escala

CARACTERÍSTICAS:
├── Blueprints para orígenes habituales
├── Seguridad a nivel de columna/fila
├── Permisos centralizados
├── Deduplicación de datos
└── Transformaciones con aprendizaje automático

SE INTEGRA CON:
├── Athena, Redshift, EMR
├── QuickSight
└── SageMaker
```

### Kinesis Data Analytics
```
QUÉ ES: analítica en tiempo real sobre datos en streaming
ENTRADA: Kinesis Data Streams, Kinesis Firehose
CONSULTA: SQL o Apache Flink

CASOS DE USO:
├── Paneles en tiempo real
├── Métricas en tiempo real
├── Detección de anomalías
└── Analítica de series temporales

SALIDAS:
├── Kinesis Data Streams
├── Kinesis Data Firehose
├── Lambda
└── S3 (mediante Firehose)
```

## ⏱️ Próximos pasos
- Tiempo dedicado: ~45-60 min
- Práctica: ejecutar una consulta de Athena, comprender Redshift
- Listo para: preguntas de práctica de analítica
- Continuar con: Módulo 12 - Patrones de arquitectura

---

**Respuestas rápidas**:
1) Athena (pago por consulta, sin servidor)
2) Parquet u ORC (columnar, comprimido)
3) OLAP / almacén de datos (no OLTP)
4) AWS Glue
5) Consultar datos de S3 desde Redshift sin cargarlos
6) Sí (¡ahorra costes!)
7) Amazon EMR (Elastic MapReduce)
8) SPICE

---

> **Nota de revisión:** la fuente de este resumen indica 9 USD por usuario de QuickSight Standard, mientras que el README del módulo indica 12 USD al mes para los autores Standard; se conserva el valor original de cada archivo.
