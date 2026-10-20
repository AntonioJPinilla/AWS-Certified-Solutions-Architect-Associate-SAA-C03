# Servicios de analítica - Preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales del examen** de certificación de AWS.

## Preguntas estándar del examen (SAA-C03)

---

### Pregunta 1
Una empresa almacena registros de aplicaciones en Amazon S3 en formato CSV. Un analista de datos necesita ejecutar consultas SQL ad hoc sobre estos datos sin configurar infraestructura. ¿Qué servicio de AWS se debería usar?

A. Amazon EMR  
B. Amazon Athena  
C. Amazon Redshift  
D. AWS Glue  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Athena es sin servidor y consulta datos de S3 mediante SQL
- No hay infraestructura que gestionar
- Pago por consulta (por TB escaneado)
- Perfecto para consultas ad hoc
- EMR requiere gestionar clústeres
- Redshift requiere configurar un almacén de datos
- Glue es para ETL, no para consultas

**Referencias:** Amazon Athena, analítica sin servidor
</details>

---

### Pregunta 2
Un arquitecto de soluciones quiere reducir el coste de las consultas de Athena sobre un gran conjunto de datos almacenado en S3. Los datos están actualmente en formato CSV y las consultas escanean todo el conjunto. ¿Qué se debería hacer para optimizar los costes?

A. Aumentar el tiempo de espera de las consultas de Athena  
B. Convertir los datos a formato Parquet y particionar por los campos que se consultan habitualmente  
C. Mover los datos a Amazon Redshift  
D. Habilitar el versionado de S3  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Athena cobra por TB escaneado (5 USD/TB)
- Parquet es un formato columnar y reduce los datos escaneados entre un 30 y un 90 %
- El particionado limita el escaneo a las particiones relevantes
- Ambas optimizaciones reducen significativamente los costes
- Aumentar el tiempo de espera no reduce los datos escaneados
- Redshift añade costes de infraestructura
- El versionado de S3 no afecta al rendimiento de las consultas

**Referencias:** optimización del rendimiento de Athena, formatos columnares
</details>

---

### Pregunta 3
Una aplicación de analítica en tiempo real necesita ingerir datos de clickstream de un sitio web, procesarlos con lógica de negocio personalizada y almacenar los resultados en DynamoDB. ¿Qué servicio de AWS se debería usar para la ingesta de datos?

A. Amazon Kinesis Data Streams  
B. Amazon Kinesis Data Firehose  
C. Amazon SQS  
D. AWS DataSync  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Kinesis Data Streams es para streaming en tiempo real con procesamiento personalizado
- Admite consumidores personalizados (Lambda, EC2, KCL)
- Capacidad de procesamiento en tiempo real
- Firehose es para cargar datos en destinos (S3, Redshift, etc.)
- SQS es para colas de mensajes, no para analítica en streaming
- DataSync es para transferencias de archivos

**Referencias:** Kinesis Data Streams, procesamiento en tiempo real
</details>

---

### Pregunta 4
Una empresa quiere cargar datos de sensores IoT en streaming en Amazon S3 para su análisis con la mínima sobrecarga operativa. Los datos deben entregarse cada 5 minutos y comprimirse. ¿Qué servicio es el MÁS adecuado?

A. Amazon Kinesis Data Streams con Lambda  
B. Amazon Kinesis Data Firehose  
C. Amazon SQS con Lambda  
D. AWS IoT Core con una aplicación personalizada  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Kinesis Data Firehose es totalmente administrado y no requiere infraestructura
- Carga los datos en S3 automáticamente
- Compresión integrada (GZIP, Snappy)
- El intervalo de búfer admite de 60 a 900 segundos (5 minutos = 300 segundos)
- Sobrecarga operativa mínima
- Data Streams requiere una aplicación consumidora
- SQS añade complejidad innecesaria
- Una aplicación personalizada requiere mantenimiento

**Referencias:** Kinesis Data Firehose, carga de datos sin servidor
</details>

---

### Pregunta 5
Una consulta de Athena escanea 10 TB de datos, pero solo necesita registros del último mes. La estructura del bucket de S3 está organizada por año, mes y día. ¿Cómo se puede mejorar el rendimiento y el coste de la consulta?

A. Usar S3 Select para filtrar los datos  
B. Crear una tabla particionada en Athena y consultar particiones específicas  
C. Habilitar S3 Intelligent-Tiering  
D. Usar grupos de trabajo de Athena  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- El particionado permite que las consultas escaneen solo los datos relevantes
- La cláusula WHERE con claves de partición limita el escaneo a particiones específicas
- Reduce drásticamente los datos escaneados y los costes
- Ejemplo: WHERE year='2024' AND month='01'
- S3 Select reduce la transferencia, pero no funciona con Athena
- Intelligent-Tiering es para los costes de almacenamiento
- Los grupos de trabajo organizan las consultas, pero no optimizan el escaneo

**Referencias:** particionado de Athena, optimización de consultas
</details>

---

### Pregunta 6
Una empresa necesita procesar datos en streaming en tiempo real mediante consultas SQL y enviar alertas cuando se superan ciertos umbrales. ¿Qué servicio se debería usar?

A. Amazon Athena  
B. Amazon Kinesis Data Analytics  
C. Amazon Kinesis Data Firehose  
D. AWS Glue  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Kinesis Data Analytics procesa datos en streaming con SQL
- Analítica en tiempo real sobre datos en streaming
- Puede enviar resultados a Lambda para generar alertas
- Athena consulta datos estáticos en S3
- Firehose carga datos, pero no los analiza
- Glue es para trabajos ETL

**Referencias:** Kinesis Data Analytics, procesamiento de flujos
</details>

---

### Pregunta 7
Un equipo de ingeniería de datos necesita ejecutar trabajos de Apache Spark para procesar grandes conjuntos de datos. Quiere un servicio administrado que gestione el aprovisionamiento de infraestructura. ¿Qué servicio debería usar?

A. Amazon Athena  
B. Amazon EMR  
C. AWS Glue  
D. Amazon Kinesis  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- EMR (Elastic MapReduce) es una plataforma administrada de big data
- Admite Apache Spark, Hadoop, Hive, etc.
- Gestiona el aprovisionamiento y el escalado del clúster
- Optimizado para el procesamiento de datos a gran escala
- Athena es para consultas SQL, no para Spark
- Glue admite Spark, pero EMR ofrece más control
- Kinesis es para streaming, no para procesamiento por lotes

**Referencias:** Amazon EMR, procesamiento de big data
</details>

---

### Pregunta 8
Una empresa tiene datos en streaming en Kinesis Data Streams y quiere cargarlos en Amazon Redshift para su análisis. ¿Cuál es la solución MÁS eficiente desde el punto de vista operativo?

A. Usar Lambda para leer de Kinesis y escribir en Redshift  
B. Usar Kinesis Data Firehose para cargar los datos en Redshift  
C. Usar instancias EC2 con scripts personalizados  
D. Usar EMR para procesar y cargar los datos  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Firehose puede leer de Data Streams y cargar en Redshift
- Totalmente administrado, no requiere código
- Se escala automáticamente
- Carga mediante S3 (comando COPY)
- Lambda requiere código personalizado y gestión de errores
- EC2 y EMR añaden sobrecarga operativa

**Referencias:** Kinesis Data Firehose, integración con Redshift
</details>

---

### Pregunta 9
Una organización usa AWS Glue Crawlers para descubrir esquemas de datos en S3. El crawler debería ejecutarse automáticamente cuando lleguen datos nuevos. ¿Cómo se puede configurar?

A. Ejecutar el crawler manualmente a diario  
B. Usar EventBridge para activar el crawler con eventos PutObject de S3  
C. Usar AWS Config para detectar cambios  
D. Los crawlers no se pueden activar automáticamente  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- EventBridge (antes CloudWatch Events) puede activarse con eventos de S3
- Los eventos PutObject de S3 pueden invocar un Glue Crawler
- Descubrimiento automático de esquemas cuando llegan datos nuevos
- La ejecución manual no es automática
- Config realiza un seguimiento de la configuración, no activa flujos de trabajo
- Glue admite varios tipos de desencadenadores

**Referencias:** AWS Glue, integración con EventBridge
</details>

---

### Pregunta 10
Un flujo de Kinesis Data Streams tiene 4 fragmentos. Los productores escriben 5000 registros por segundo. ¿Cuál es el problema probable y su solución?

A. Los fragmentos están por encima de su capacidad; añadir más fragmentos  
B. El período de retención es demasiado corto; aumentarlo  
C. No hay problema, está dentro de los límites  
D. Usar Kinesis Data Firehose en su lugar  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Cada fragmento admite una capacidad de escritura de 1000 registros/s
- 4 fragmentos = 4000 registros/s de capacidad
- 5000 registros/s supera la capacidad
- Se necesitan al menos 5 fragmentos (o usar el modo bajo demanda)
- Se recibirá ProvisionedThroughputExceededException
- La retención no afecta a la capacidad de escritura
- Firehose es para otros casos de uso

**Cálculo:** 4 fragmentos × 1000 registros/s = 4000 registros/s < 5000 necesarios

**Referencias:** Kinesis Data Streams, capacidad de los fragmentos
</details>

---

### Pregunta 11
Una empresa quiere visualizar datos de varias fuentes, como S3, RDS y Redshift. Necesita paneles interactivos para usuarios de negocio. ¿Qué servicio de AWS se debería usar?

A. Amazon Athena  
B. Amazon QuickSight  
C. Amazon CloudWatch  
D. Amazon Kinesis Data Analytics  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- QuickSight es un servicio de inteligencia de negocio y visualización
- Se conecta a múltiples fuentes de datos (S3, RDS, Redshift, etc.)
- Crea paneles interactivos
- Motor SPICE para analítica rápida
- Athena consulta datos, pero no los visualiza
- CloudWatch monitoriza infraestructura
- Kinesis analiza datos en streaming

**Referencias:** Amazon QuickSight, inteligencia de negocio
</details>

---

### Pregunta 12
Un arquitecto de soluciones necesita garantizar que los datos de Kinesis Data Streams se conserven durante 7 días para poder reprocesarlos. ¿Qué se debería configurar?

A. Establecer el período de retención en 168 horas (7 días)  
B. Usar Kinesis Data Firehose con un búfer de 7 días  
C. Habilitar la retención de datos ampliada en S3  
D. Kinesis no puede conservar datos más de 24 horas  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Kinesis Data Streams admite una retención de 24 horas a 365 días
- El valor predeterminado es 24 horas
- La retención ampliada tiene un coste adicional
- 7 días = 168 horas
- Firehose no tiene una opción de búfer de 7 días
- S3 es un almacenamiento separado, no la retención de Kinesis
- La retención ampliada es una característica compatible

**Referencias:** Kinesis Data Streams, retención de datos
</details>

---

### Pregunta 13
Una canalización ETL necesita transformar datos de varias fuentes, catalogar los metadatos y ejecutar los trabajos según una programación. ¿Qué servicio de AWS proporciona esta funcionalidad?

A. Amazon EMR  
B. AWS Glue  
C. AWS Data Pipeline  
D. Amazon Athena  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- AWS Glue es un servicio ETL totalmente administrado
- Glue Data Catalog almacena los metadatos
- Glue Crawlers descubren los esquemas
- Los trabajos de Glue realizan las transformaciones
- Admite programación
- EMR requiere más gestión
- Data Pipeline es un servicio más antiguo
- Athena consulta, no transforma

**Referencias:** AWS Glue, canalización ETL
</details>

---

### Pregunta 14
Una empresa recopila registros de aplicaciones en CloudWatch Logs y quiere analizarlos mediante consultas SQL. ¿Cuál es la solución MÁS rentable?

A. Mantener los registros en CloudWatch y usar Logs Insights  
B. Exportar los registros a S3 y consultarlos con Athena  
C. Enviar los registros en streaming a Kinesis y usar Data Analytics  
D. Cargar los registros en Redshift  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- El almacenamiento de CloudWatch Logs es caro para la retención a largo plazo
- Exportar a S3 reduce significativamente los costes de almacenamiento
- Athena consulta datos de S3 con SQL (5 USD/TB escaneado)
- Es la opción más rentable para análisis poco frecuentes
- Logs Insights es adecuado para registros recientes
- Kinesis añade costes de streaming
- Redshift requiere costes de clúster

**Referencias:** exportación de CloudWatch Logs, optimización de costes de Athena
</details>

> **Nota de revisión:** la pregunta 14 no especifica que el análisis sea a largo plazo ni excluye CloudWatch Logs Insights; para registros recientes, mantenerlos en CloudWatch y usar Logs Insights también puede ser una opción válida. Se conserva la respuesta del original.

---

### Pregunta 15
Un flujo de entrega de Kinesis Data Firehose debe transformar los datos JSON entrantes mediante una función Lambda antes de almacenarlos en S3. ¿Cómo se configura?

A. Firehose no admite transformaciones  
B. Habilitar la transformación de datos y especificar el ARN de la función Lambda  
C. Usar Kinesis Data Analytics para la transformación  
D. Transformar los datos antes de enviarlos a Firehose  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Kinesis Data Firehose admite transformaciones con Lambda
- Configurar la transformación en los ajustes del flujo de entrega
- Firehose invoca Lambda para cada lote
- Lambda puede modificar, filtrar o enriquecer los datos
- Es una característica integrada; no se necesita un servicio separado
- Transformar antes de Firehose es posible, pero no es lo óptimo

**Referencias:** Kinesis Data Firehose, transformación de datos
</details>

---

### Pregunta 16
Una aplicación de analítica consulta datos en S3 con Athena. Las consultas van lentas a pesar de las optimizaciones. Los datos ya están en formato Parquet y particionados. ¿Qué más puede mejorar el rendimiento?

A. Optimizar el tamaño de los archivos a 128 MB - 1 GB por archivo  
B. Cambiar al formato CSV  
C. Deshabilitar el particionado  
D. Usar archivos más pequeños (1-10 MB)  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Demasiados archivos pequeños provocan problemas de rendimiento
- El tamaño óptimo de archivo es de 128 MB - 1 GB
- Athena abre cada archivo; muchos archivos pequeños generan sobrecarga
- Combinar archivos pequeños en archivos más grandes
- CSV es menos eficiente que Parquet
- El particionado mejora el rendimiento
- Los archivos muy pequeños ralentizan las consultas

**Referencias:** rendimiento de Athena, optimización del tamaño de archivo
</details>

---

### Pregunta 17
Una empresa usa Athena con Glue Data Catalog. Quiere garantizar que cada equipo solo pueda consultar sus propios conjuntos de datos. ¿Cómo se debería controlar el acceso?

A. Usar políticas de bucket de S3  
B. Usar políticas de IAM con permisos de Glue Catalog  
C. Crear cuentas de AWS separadas  
D. Usar solo grupos de trabajo de Athena  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Las políticas de IAM controlan el acceso a las bases de datos y tablas de Glue Catalog
- Permisos detallados por equipo
- Se pueden combinar con políticas de bucket de S3
- Las cuentas separadas son demasiado complejas
- Los grupos de trabajo organizan las consultas, pero no aplican el acceso a los datos
- Los permisos de Glue Catalog son el control principal

**Referencias:** seguridad de Athena, permisos de Glue Catalog
</details>

---

### Pregunta 18
Una aplicación en tiempo real necesita un orden garantizado de los eventos de cada usuario. Los eventos deben procesarse en el orden en que llegan por usuario. ¿Qué característica de Kinesis lo garantiza?

A. Usar el mismo fragmento para todos los registros  
B. Usar el ID de usuario como clave de partición  
C. Habilitar el fan-out mejorado de Kinesis  
D. Usar varios fragmentos con distribución round-robin  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- La clave de partición determina qué fragmento recibe el registro
- La misma clave de partición siempre va al mismo fragmento
- Los registros de un fragmento se ordenan por número de secuencia
- Usar el ID de usuario garantiza que todos los eventos del usuario vayan al mismo fragmento (ordenados)
- Un solo fragmento no escala
- El fan-out mejorado es para consumidores paralelos
- Round-robin rompe el orden

**Referencias:** Kinesis Data Streams, garantías de ordenación
</details>

---

### Pregunta 19
Una empresa necesita cargar VPC Flow Logs en Amazon S3 para analizarlos con Athena. La solución debe ser totalmente administrada y requerir la mínima configuración. ¿Qué se debería configurar?

A. Usar Kinesis Data Streams con Lambda  
B. Usar Kinesis Data Firehose como destino de los Flow Logs  
C. Usar CloudWatch Logs con exportación manual  
D. Usar instancias EC2 personalizadas para recopilar registros  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- VPC Flow Logs puede entregar datos directamente a Kinesis Data Firehose
- Firehose carga automáticamente en S3
- Totalmente administrado, no requiere código
- Puede comprimir y particionar los datos
- La exportación manual no es automática
- Data Streams requiere una aplicación consumidora
- Las instancias EC2 añaden sobrecarga operativa

**Referencias:** VPC Flow Logs, Kinesis Data Firehose
</details>

---

### Pregunta 20
Un grupo de trabajo de Athena está configurado con un control de uso de datos de 1 TB al día. La consulta de un usuario escanearía 1,5 TB de datos. ¿Qué ocurre?

A. La consulta se ejecuta y escanea 1,5 TB  
B. La consulta se rechaza  
C. La consulta se ejecuta, pero solo escanea 1 TB  
D. El usuario recibe una advertencia, pero la consulta continúa  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Los controles de uso de datos de los grupos de trabajo aplican límites
- Las consultas que superan el límite se rechazan
- Evita sobrecostes
- El usuario debe optimizar la consulta o solicitar un aumento del límite
- La consulta no se ejecuta parcialmente
- La aplicación es estricta, no solo una advertencia

**Referencias:** grupos de trabajo de Athena, controles de costes
</details>

---

### Pregunta 21
Una empresa de servicios financieros necesita compartir de forma segura conjuntos de datos financieros de terceros, ya curados, con sus analistas de datos en AWS. La solución debe admitir acceso basado en suscripción y automatizar las actualizaciones de los conjuntos de datos. ¿Qué servicio de AWS se debería usar?

A. AWS Data Exchange  
B. Amazon S3  
C. AWS Glue Data Catalog  
D. Amazon Redshift Data Sharing  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS Data Exchange permite acceso seguro y basado en suscripción a conjuntos de datos de terceros
- Automatiza las actualizaciones y notificaciones de los conjuntos de datos
- Se integra con S3, Redshift y Lake Formation
- S3 es almacenamiento, no un mercado de datos
- Glue Data Catalog es para metadatos, no para compartir datos
- Redshift Data Sharing es para compartir datos entre clústeres de Redshift

**Referencias:** AWS Data Exchange, uso compartido de datos
</details>

---

### Pregunta 22
Una empresa sanitaria quiere crear un lago de datos seguro en AWS para almacenar y analizar datos sensibles de pacientes. Necesita control de acceso detallado, catalogación de datos e integración con servicios de analítica. ¿Qué servicio se debería usar para gestionar los permisos y la catalogación de datos?

A. AWS Lake Formation  
B. Amazon S3  
C. AWS Glue  
D. Amazon Athena  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Lake Formation proporciona control de acceso detallado para lagos de datos
- Gestiona permisos a nivel de tabla, columna y fila
- Se integra con Glue Data Catalog y servicios de analítica (Athena, Redshift, EMR)
- S3 es almacenamiento, no gestión de accesos
- Glue es para ETL y catalogación, pero Lake Formation amplía Glue con seguridad
- Athena es para consultas, no para gestión de accesos

**Referencias:** AWS Lake Formation, seguridad de lagos de datos
</details>

---

### Pregunta 23
Una empresa de medios necesita buscar, visualizar y analizar grandes volúmenes de registros y datos de eventos casi en tiempo real. ¿Qué servicio de AWS es el más adecuado para este caso de uso?

A. Amazon OpenSearch Service  
B. Amazon Athena  
C. Amazon Redshift  
D. AWS Glue  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- OpenSearch Service (antes Elasticsearch) está diseñado para analítica de registros, búsqueda y visualización
- Proporciona indexación y consultas casi en tiempo real
- Se integra con Kibana para paneles
- Athena es para consultas SQL ad hoc, no para búsqueda en tiempo real
- Redshift es para almacenamiento de datos
- Glue es para ETL, no para búsqueda ni visualización

**Referencias:** Amazon OpenSearch Service, analítica de registros
</details>

---

### Pregunta 24
Un equipo de ingeniería de datos necesita ingerir datos en streaming de Apache Kafka en AWS para analítica y almacenamiento. ¿Qué servicio de AWS proporciona un entorno Kafka totalmente administrado y de alta disponibilidad?

A. Amazon MSK  
B. Amazon Kinesis Data Streams  
C. Amazon SQS  
D. AWS Glue Streaming  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Amazon MSK (Managed Streaming for Apache Kafka) proporciona un servicio Kafka totalmente administrado
- Gestiona el aprovisionamiento, los parches y el escalado
- Se integra con Kinesis, Lambda, S3 y Redshift
- Kinesis es un servicio de streaming distinto, no compatible con Kafka
- SQS es para colas de mensajes, no para streaming
- Glue Streaming es para ETL, no para gestionar Kafka

**Referencias:** Amazon MSK, datos en streaming
</details>

---

## Resumen

### Conceptos clave evaluados:
1. **Amazon Athena**: consultas SQL sin servidor sobre S3, optimización del rendimiento, particionado
2. **Kinesis Data Streams**: streaming en tiempo real, capacidad de los fragmentos, ordenación, retención
3. **Kinesis Data Firehose**: carga de datos administrada, transformaciones, destinos
4. **Kinesis Data Analytics**: analítica SQL en tiempo real sobre flujos
5. **Amazon EMR**: procesamiento de big data administrado, Spark/Hadoop
6. **AWS Glue**: ETL, Data Catalog, Crawlers
7. **Amazon QuickSight**: inteligencia de negocio y visualización
8. **AWS Data Exchange**: uso compartido seguro de datos, acceso basado en suscripción
9. **AWS Lake Formation**: seguridad de lagos de datos, control de acceso, catalogación
10. **Amazon OpenSearch Service**: analítica de registros, búsqueda y visualización
11. **Amazon MSK**: servicio Apache Kafka administrado

### Consejos para el examen:
- ✅ Athena cobra 5 USD por TB escaneado; optimizar con Parquet y particiones
- ✅ Cada fragmento de Kinesis: 1 MB/s o 1000 registros/s de escritura, 2 MB/s de lectura
- ✅ Usar Firehose para la carga sencilla en S3/Redshift/OpenSearch
- ✅ Usar Data Streams para procesamiento personalizado con garantías de ordenación
- ✅ La clave de partición determina el fragmento (misma clave = mismo fragmento = orden)
- ✅ Los Glue Crawlers descubren esquemas automáticamente
- ✅ EMR para cargas de trabajo Apache Spark/Hadoop
- ✅ QuickSight para paneles y BI
- ✅ Los formatos Parquet/ORC reducen los costes entre un 30 y un 90 % frente a CSV/JSON
