# Módulo 08: Integración de aplicaciones

> 🌐 **Idioma:** Español | [English version](README.md)

## Descripción general
Los servicios de integración de aplicaciones permiten el desacoplamiento y la comunicación entre componentes distribuidos. Este módulo abarca los servicios de mensajería, colas y arquitecturas basadas en eventos.

## Objetivos de aprendizaje
- Implementar colas de mensajes con SQS
- Crear sistemas pub/sub con SNS
- Crear arquitecturas basadas en eventos con EventBridge
- Orquestar flujos de trabajo con Step Functions
- Comprender los patrones de integración de servicios

---

## 1. Amazon SQS (Simple Queue Service)

### ¿Qué es SQS?
- Servicio de **colas de mensajes** totalmente administrado
- Desacopla y escala microservicios
- **Caudal ilimitado**, mensajes ilimitados
- **Retención**: de 1 minuto a 14 días (4 días por defecto)
- **Baja latencia** (<10 ms)

### Tipos de colas de SQS

#### Cola estándar
- **Caudal ilimitado**
- **Entrega al menos una vez** (los mensajes pueden entregarse varias veces)
- **Orden de mejor esfuerzo** (los mensajes pueden llegar desordenados)
- Caso de uso: caudal alto, orden no crítico

#### Cola FIFO (First-In-First-Out)
- **Caudal limitado**: 300 msg/s (3.000 con procesamiento por lotes)
- **Procesamiento exactamente una vez**
- **Orden estricto** preservado
- **El nombre debe terminar en .fifo**
- Caso de uso: el orden es crítico (p. ej., transacciones bancarias)

### Características de SQS

**Tamaño de los mensajes**
- **256 KB como máximo** por mensaje
- Usar SQS Extended Client (Java) para almacenar cargas útiles grandes en S3

**Tiempo de visibilidad**
- Cuando un consumidor recibe un mensaje, este deja de ser visible para otros consumidores
- **Predeterminado: 30 segundos** (máximo 12 horas)
- El consumidor debe eliminar el mensaje; de lo contrario, vuelve a la cola
- Usar la API `ChangeMessageVisibility` para ampliarlo

**Sondeo largo**
- Esperar a que lleguen mensajes (1-20 segundos)
- Reduce las llamadas a la API y el costo
- **Habilitar**: establecer `ReceiveMessageWaitTimeSeconds` > 0

**Cola de mensajes fallidos (DLQ)**
- Cola para los mensajes que no se pueden procesar
- Establecer el umbral **Maximum Receives**
- Se usa para depurar mensajes fallidos

**Cola de retardo**
- Retrasar la entrega de mensajes hasta **15 minutos**
- Predeterminado: 0 segundos
- Se puede sobrescribir por mensaje con `DelaySeconds`

**Retención de mensajes**
- **De 1 minuto a 14 días**
- Predeterminado: 4 días

### Seguridad de SQS
- **Cifrado**:
  - En tránsito: HTTPS
  - En reposo: KMS
- **Políticas de IAM**: controlan el acceso a la API
- **Políticas de acceso de SQS**:
  - Acceso entre cuentas
  - Permitir que otros servicios escriban (S3, SNS)

### Patrones de SQS

**Desacoplamiento**
```
Productor → Cola de SQS → Consumidor (Auto Scaling según la profundidad de la cola)
```

**Fan-out con SNS**
```
Tema de SNS → Cola de SQS 1
            → Cola de SQS 2
            → Cola de SQS 3
```

---

## 2. Amazon SNS (Simple Notification Service)

### ¿Qué es SNS?
- Servicio de **mensajería pub/sub**
- Enviar mensajes a **varios suscriptores**
- **Tema**: punto de acceso lógico (los publicadores envían aquí)
- **Suscriptores**: reciben todos los mensajes

### Suscriptores de SNS
- **SQS**: colas de mensajes
- **Lambda**: funciones sin servidor
- **HTTP/HTTPS**: webhooks
- **Correo electrónico**: notificaciones por email
- **SMS**: mensajes de texto
- **Notificaciones push móviles**: aplicaciones iOS, Android y Amazon
- **Kinesis Data Firehose**: transmisión a S3, Redshift

### Características de SNS

**Tipos de tema**
- **Estándar**: orden de mejor esfuerzo, entrega al menos una vez
- **FIFO**: orden estricto, entrega exactamente una vez
  - Mismo caudal que SQS FIFO (300-3.000 msg/s)
  - Solo puede tener colas FIFO de SQS como suscriptores

**Filtrado de mensajes**
- Filtrar mensajes según sus atributos
- Los suscriptores reciben solo los mensajes relevantes
- Política JSON para el filtrado

Ejemplo de política de filtro:
```json
{
  "event": ["order_placed"],
  "price": [{"numeric": [">", 100]}]
}
```

**Tamaño de los mensajes**
- **256 KB como máximo**

**Patrón fan-out**
- Combinar SNS + SQS
- Un único mensaje de SNS → varias colas de SQS
- Totalmente desacoplado, sin pérdida de datos
- Cada cola puede tener consumidores diferentes

### Seguridad de SNS
- **Cifrado**:
  - En tránsito: HTTPS
  - En reposo: KMS
- **Políticas de IAM**: controlan el acceso a la API
- **Políticas de acceso de SNS**:
  - Acceso entre cuentas
  - Permitir que los servicios publiquen (S3, CloudWatch)

---

## 3. Amazon EventBridge (CloudWatch Events)

### ¿Qué es EventBridge?
- **Bus de eventos sin servidor**
- Reaccionar a eventos de servicios de AWS, aplicaciones SaaS y aplicaciones personalizadas
- **Reglas** para enrutar eventos a los destinos
- **Sucesor de CloudWatch Events**

### Orígenes de eventos
- **Servicios de AWS**: EC2, S3, RDS, CloudTrail, etc.
- **Socios SaaS**: Datadog, Zendesk, Auth0, etc.
- **Aplicaciones personalizadas**: tus propias aplicaciones

### Destinos de eventos
- **Lambda**: invocar funciones
- **Step Functions**: iniciar flujos de trabajo
- **SNS/SQS**: enviar notificaciones
- **Kinesis**: transmitir datos
- **Tareas de ECS**: ejecutar contenedores
- **CodePipeline**: iniciar canalizaciones
- **SSM**: ejecutar comandos
- **Y más de 20...**

### Componentes de EventBridge

**Buses de eventos**
- **Bus de eventos predeterminado**: eventos de servicios de AWS
- **Bus de eventos de socio**: eventos de socios SaaS
- **Bus de eventos personalizado**: eventos de tu aplicación
- Se pueden establecer **permisos** para el acceso entre cuentas

**Reglas**
- Coincidir con patrones de eventos
- Enrutar a uno o varios destinos
- Puede haber varias reglas por bus de eventos

**Ejemplo de patrón de evento**
```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": {
    "state": ["terminated"]
  }
}
```

**Programación**
- **Expresiones cron**: `cron(0 12 * * ? *)`
- **Expresiones de frecuencia**: `rate(5 minutes)`

### Registro de esquemas de EventBridge
- Descubrir, crear y administrar esquemas de eventos
- Generar enlaces de código para aplicaciones
- Esquemas versionados

### EventBridge frente a CloudWatch Events
- EventBridge = CloudWatch Events + más características
- EventBridge admite integraciones SaaS
- EventBridge tiene registro de esquemas
- La misma API, el mismo precio

---

## 4. AWS Step Functions

### ¿Qué son Step Functions?
- **Orquestación de flujos de trabajo sin servidor**
- Editor visual de flujos de trabajo
- Coordinar Lambda, ECS, Fargate, Batch, SageMaker, etc.
- Gestionar errores, reintentos y ejecución en paralelo

### Tipos de flujo de trabajo

**Flujos de trabajo Standard**
- **Duración**: hasta 1 año
- **Tasa de ejecución**: 2.000 por segundo
- **Precio**: por transición de estado
- **Caso de uso**: flujos de trabajo de larga duración

**Flujos de trabajo Express**
- **Duración**: hasta 5 minutos
- **Tasa de ejecución**: más de 100.000 por segundo
- **Precio**: por ejecución
- **Caso de uso**: gran volumen y corta duración

### Estados de Step Functions

**Task**: realizar trabajo (Lambda, ECS, etc.)
**Choice**: lógica condicional
**Parallel**: ejecutar ramas en paralelo
**Wait**: retrasar durante un período
**Succeed**: final correcto
**Fail**: final con error
**Pass**: pasar la entrada a la salida
**Map**: iterar sobre una matriz

### Ejemplo de máquina de estados
```json
{
  "StartAt": "ProcessOrder",
  "States": {
    "ProcessOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...",
      "Next": "CheckInventory"
    },
    "CheckInventory": {
      "Type": "Choice",
      "Choices": [{
        "Variable": "$.inStock",
        "BooleanEquals": true,
        "Next": "ShipOrder"
      }],
      "Default": "OrderFailed"
    },
    "ShipOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...",
      "End": true
    },
    "OrderFailed": {
      "Type": "Fail"
    }
  }
}
```

### Gestión de errores
- **Retry**: reintento automático con retroceso exponencial
- **Catch**: gestionar errores de forma controlada
- **Timeout**: evitar bucles infinitos

---

## 5. Amazon MQ

### ¿Qué es Amazon MQ?
- Servicio administrado de **broker de mensajes**
- Admite **Apache ActiveMQ** y **RabbitMQ**
- Protocolos **MQTT, AMQP, STOMP y OpenWire**
- Se usa al migrar desde brokers de mensajes locales

### Cuándo usarlo
- **Amazon MQ**: migrar aplicaciones existentes que usan protocolos abiertos
- **SQS/SNS**: aplicaciones nuevas nativas de la nube

### Características de Amazon MQ
- Multi-AZ para alta disponibilidad
- Conmutación por error automática
- Cifrado (en reposo con KMS, en tránsito con TLS)

---

## 6. Amazon Kinesis

### Familia Kinesis

#### Kinesis Data Streams
- **Transmisión de datos en tiempo real**
- Recopilar, procesar y analizar datos en streaming
- **Retención**: 1-365 días
- **Shards**: caudal aprovisionado
  - 1 MB/s de entrada por shard
  - 2 MB/s de salida por shard
- **Caso de uso**: análisis en tiempo real, procesamiento de registros

#### Kinesis Data Firehose
- **Cargar datos en streaming** en los destinos
- **Casi en tiempo real** (60 segundos como mínimo)
- **Destinos**: S3, Redshift, Elasticsearch, Splunk, HTTP
- Escalado automático, sin shards
- Puede transformar datos con Lambda
- **Caso de uso**: ETL, lagos de datos

#### Kinesis Data Analytics
- **Análisis en tiempo real** de datos en streaming
- Usar **SQL o Apache Flink**
- Analizar datos de Kinesis Data Streams o Firehose
- **Caso de uso**: paneles y métricas en tiempo real

#### Kinesis Video Streams
- Transmitir vídeo desde dispositivos a AWS
- Analizar con aprendizaje automático y procesamiento de vídeo
- **Caso de uso**: hogares inteligentes, cámaras de seguridad

### Kinesis frente a SQS
- **Kinesis**: tiempo real, varios consumidores leen los mismos datos, orden por shard
- **SQS**: eliminación del mensaje después del consumo, más sencillo

---

## 7. AWS AppSync

### ¿Qué es AppSync?
- Servicio administrado de API **GraphQL**
- Sincronización de datos en tiempo real
- Capacidades sin conexión para aplicaciones móviles
- **Orígenes de datos**: DynamoDB, Lambda, HTTP, RDS, Elasticsearch

### Características de AppSync
- **GraphQL**: un único endpoint para consultas flexibles
- **Suscripciones**: actualizaciones en tiempo real
- **Resolvedores**: transforman GraphQL en llamadas al origen de datos
- **Resolución de conflictos**: para la sincronización sin conexión

---

## Resumen de patrones de integración

### Síncronos
- **API Gateway + Lambda**: API RESTful
- **ALB + EC2/ECS**: equilibrio de carga tradicional

### Asíncronos
- **SQS**: desacoplamiento basado en colas
- **SNS**: fan-out pub/sub
- **EventBridge**: enrutamiento de eventos

### Streaming
- **Kinesis**: flujos de datos en tiempo real
- **Kafka (MSK)**: Apache Kafka administrado

### Flujos de trabajo
- **Step Functions**: orquestar servicios
- **SWF**: servicio de flujos de trabajo heredado

---

## Preguntas de práctica

**Q1.** ¿Cuál es el tamaño máximo de mensaje en SQS?
- A. 64 KB
- B. 128 KB
- C. 256 KB
- D. 1 MB

**Respuesta**: C

**Q2.** ¿Qué servicio proporciona procesamiento de mensajes exactamente una vez con orden estricto?
- A. SQS Standard
- B. SQS FIFO
- C. SNS Standard
- D. SNS FIFO

**Respuesta**: B

**Q3.** ¿Cómo se puede enviar un único mensaje a varias colas de SQS?
- A. Usar el fan-out de SQS
- B. Usar un tema de SNS con varios suscriptores de SQS
- C. Usar Lambda para reenviar mensajes
- D. No es posible

**Respuesta**: B

**Q4.** ¿Cuál es el período máximo de retención de los mensajes de SQS?
- A. 4 días
- B. 7 días
- C. 14 días
- D. 30 días

**Respuesta**: C

---

## Puntos clave

✅ SQS para desacoplar, SNS para fan-out pub/sub  
✅ SQS FIFO para procesamiento exactamente una vez y ordenado  
✅ EventBridge para arquitecturas basadas en eventos (eventos de AWS y SaaS)  
✅ Step Functions para orquestación de flujos de trabajo  
✅ Kinesis para datos en streaming en tiempo real  
✅ Usar el patrón fan-out de SNS + SQS para varios consumidores  
✅ El tiempo de visibilidad de SQS evita el procesamiento duplicado  
✅ EventBridge se integra de forma nativa con más de 20 servicios de AWS  
✅ Elegir SQS/SNS para aplicaciones nuevas y Amazon MQ para migraciones  
✅ Kinesis Data Streams para tiempo real y Firehose para casi tiempo real  

---

**Módulo anterior**: [Módulo 07: Seguridad y cumplimiento](../07-Security/README.md)  
**Módulo siguiente**: [Módulo 09: Monitorización y gestión](../09-Monitoring/README.md)

---

> **Nota de revisión:** la cuota actual de tamaño máximo de mensaje de Amazon SQS es 1 MiB (1.048.576 bytes), no 256 KB. La fuente usa 256 KB, que era el límite anterior; se conserva para reflejar el material original.

> **Nota de revisión:** algunas denominaciones de servicios han cambiado: Amazon Kinesis Data Firehose es ahora Amazon Data Firehose y Amazon Elasticsearch Service es ahora Amazon OpenSearch Service. La fuente conserva los nombres anteriores.
