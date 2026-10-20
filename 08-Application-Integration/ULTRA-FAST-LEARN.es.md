# 08: Integración de aplicaciones - Aprendizaje ultrarrápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## SQS (Simple Queue Service)

### Fundamentos de SQS
- **Cola de mensajes** para desacoplar
- Caudal y número de mensajes **ilimitados**
- **Retención**: de 1 min a 14 días (4 días por defecto)
- **Baja latencia**: <10 ms
- **Tamaño máximo de mensaje**: 256 KB

### Tipos de cola
| Característica | Estándar | FIFO |
|---------|----------|------|
| Caudal | Ilimitado | 300 msg/s (3.000 con lotes) |
| Orden | De mejor esfuerzo | Orden estricto |
| Entrega | Al menos una vez | Exactamente una vez |
| Nombre | Cualquiera | Debe terminar en `.fifo` |

### Características de SQS
- **Tiempo de visibilidad**: 30 s por defecto (máximo 12 h), el mensaje deja de ser visible tras recibirse
- **Sondeo largo**: esperar mensajes (1-20 s), reduce las llamadas a la API
- **DLQ (cola de mensajes fallidos)**: enviar mensajes fallidos tras el máximo de recepciones
- **Retardo de mensajes**: 0-15 min (cola de retardo o por mensaje)

## SNS (Simple Notification Service)

### Fundamentos de SNS
- Mensajería **pub/sub**
- **1 tema** → **muchos suscriptores**
- **Basado en push** (no en pull)
- **100.000 temas** por cuenta

### Suscriptores de SNS
- SQS, Lambda, HTTP/HTTPS, correo electrónico, SMS, notificaciones push móviles
- **Kinesis Data Firehose**

### Características de SNS
- **Fan-out**: SNS → varias colas de SQS
- **Filtrado de mensajes**: los suscriptores filtran por atributos
- **Atributos de mensaje**: metadatos (no forman parte del cuerpo)
- **Temas FIFO**: orden + deduplicación (con SQS FIFO)

## Patrón fan-out de SNS + SQS
```
Aplicación → Tema de SNS → [Cola de SQS 1, Cola de SQS 2, Lambda]
```
- **Caso de uso**: el mismo mensaje para varios servicios
- **Ventajas**: desacoplamiento, procesamiento en paralelo

## EventBridge (CloudWatch Events)

### Fundamentos de EventBridge
- **Bus de eventos sin servidor**
- Reaccionar a eventos de servicios de AWS
- **Programación**: expresiones cron o de frecuencia
- **Patrones de eventos**: coincidir con eventos específicos

### Componentes de EventBridge
- **Bus de eventos**: predeterminado (servicios de AWS), de socio, personalizado
- **Reglas**: coincidir con eventos y enrutarlos a los destinos
- **Destinos**: Lambda, SQS, SNS, Step Functions, Kinesis, etc. (más de 20 servicios)

### EventBridge frente a CloudWatch Events
- EventBridge = CloudWatch Events (mejorado)
- EventBridge añade: registro de esquemas, integraciones de socios, buses personalizados

## Step Functions

### Fundamentos de Step Functions
- **Orquestar flujos de trabajo** (máquinas de estados)
- **Flujo de trabajo visual**
- **Sin servidor**
- Coordinar: Lambda, ECS, Fargate, SNS, SQS, DynamoDB, etc.

### Tipos de flujo de trabajo
- **Standard**: máximo 1 año, exactamente una vez, registro de auditoría
- **Express**: máximo 5 min, al menos una vez, gran volumen (IoT, streaming)

### Tipos de estado
- **Task**: realizar trabajo (Lambda, actividad)
- **Choice**: lógica condicional
- **Parallel**: ejecutar ramas en paralelo
- **Wait**: retraso
- **Succeed/Fail**: estados terminales
- **Pass**: pasar la entrada a la salida
- **Map**: iterar sobre elementos

## SWF (Simple Workflow Service)
- **Heredado** (usar Step Functions en su lugar)
- Flujos de trabajo con intervención humana
- **Trabajadores de actividad** y **decididores**

## AppSync
- API **GraphQL administrada**
- Sincronización de datos en tiempo real y sin conexión
- **Orígenes de datos**: DynamoDB, Lambda, HTTP, RDS
- **Caso de uso**: aplicaciones móviles/web que necesitan tiempo real

## AppFlow
- **Integración SaaS** (sin código)
- Transferir datos: Salesforce, SAP, Slack → S3, Redshift
- **Bidireccional**, programada o basada en eventos

## MQ (Amazon MQ)
- **Broker de mensajes administrado**
- **RabbitMQ, ActiveMQ**
- **Caso de uso**: migrar aplicaciones existentes (lift-and-shift)
- Si se construye algo nuevo, usar SQS/SNS en su lugar

## Kinesis (transmisión de datos)

### Kinesis Data Streams
- Transmisión de datos en **tiempo real**
- **Shards**: 1 MB/s o 1.000 registros/s de escritura, 2 MB/s de lectura
- **Retención**: 1-365 días
- **Consumidores**: Lambda, Kinesis Data Analytics, EC2

### Kinesis Data Firehose
- **Cargar datos en streaming** a los destinos
- **Casi en tiempo real** (búfer de 60 s)
- **Destinos**: S3, Redshift, OpenSearch, Splunk, HTTP
- **Escalado automático**, sin shards que administrar
- **Transformaciones**: Lambda

### Kinesis Data Analytics
- **Consultas SQL** sobre datos en streaming
- Análisis en tiempo real
- **Entrada**: Kinesis Data Streams, Firehose
- **Salida**: S3, Redshift, OpenSearch, Streams

### Kinesis frente a SQS
| Característica | Kinesis | SQS |
|---------|---------|-----|
| Caso de uso | Streaming en tiempo real | Cola de mensajes |
| Retención | 1-365 días | 1-14 días |
| Consumidores | Varios (mismos datos) | Uno por mensaje |
| Orden | Por shard | Cola FIFO |
| Caudal | Basado en shards | Ilimitado |

## Consejos rápidos para el examen
- **SQS**: desacoplar, cola, 256 KB como máximo
- **SQS Standard**: caudal ilimitado, al menos una vez, orden de mejor esfuerzo
- **SQS FIFO**: 300 msg/s, exactamente una vez, orden estricto, el nombre termina en `.fifo`
- **SNS**: pub/sub, push, fan-out
- **SNS + SQS**: patrón fan-out (1 mensaje → muchas colas)
- **EventBridge**: basado en eventos, programación, más de 20 destinos
- **Step Functions**: orquestar flujos de trabajo, visual, sin servidor
- **Kinesis Streams**: streaming en tiempo real, shards, varios consumidores
- **Kinesis Firehose**: cargar a S3/Redshift, casi en tiempo real, sin shards
- **MQ**: RabbitMQ/ActiveMQ administrado (migraciones heredadas)
- **AppSync**: API GraphQL, tiempo real, sincronización sin conexión

---

> **Nota de revisión:** la cuota actual de tamaño máximo de mensaje de Amazon SQS es 1 MiB (1.048.576 bytes), no 256 KB. La fuente usa 256 KB, que era el límite anterior; se conserva para reflejar el material original.

> **Nota de revisión:** Amazon Kinesis Data Firehose es ahora Amazon Data Firehose. La fuente conserva el nombre anterior.
