# Integración de aplicaciones - Preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales del examen** de certificación de AWS.

## Preguntas estándar del examen (SAA-C03)

---

### Pregunta 1
Una arquitectura de microservicios necesita comunicación asíncrona en la que varios servicios deben procesar el mismo mensaje de forma independiente. ¿Qué servicio de AWS es MÁS apropiado?

A. Cola estándar de Amazon SQS  
B. Amazon SNS  
C. Amazon Kinesis Data Streams  
D. AWS Step Functions  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Amazon SNS** (Simple Notification Service) proporciona el patrón de mensajería pub/sub
- Un mensaje publicado → varios suscriptores reciben una copia
- Entrega basada en push (proactiva)
- Perfecto para escenarios fan-out

**Arquitectura de SNS**:
```
Publicador (Microservicio A)
      ↓
   Tema de SNS
      ↓
   ┌──┴──┬──────┬──────┐
   ↓     ↓      ↓      ↓
Servicio B  C    D    Lambda
```

**Características de SNS**:
- **Filtrado de mensajes**: los suscriptores reciben solo los mensajes relevantes
- **Varios protocolos**: SQS, Lambda, HTTP/HTTPS, correo electrónico, SMS, push móvil
- **Atributos de mensaje**: metadatos para el filtrado
- **Fan-out**: entrega de 1 a muchos
- **Temas FIFO**: entrega ordenada y exactamente una vez

**SNS frente a SQS**:

| Característica | SNS | SQS |
|---------|-----|-----|
| **Patrón** | Pub/Sub (1 a muchos) | Cola (1 a 1) |
| **Entrega** | Push | Pull |
| **Suscriptores** | Varios (fan-out) | Un consumidor por mensaje |
| **Retención** | Sin retención | Hasta 14 días |
| **Caso de uso** | Notificaciones, fan-out | Desacoplamiento, almacenamiento en búfer |

**Ejemplo de caso de uso**:
```
Evento de pedido realizado → Tema de SNS
  ├→ Servicio de inventario (actualizar existencias)
  ├→ Servicio de pagos (cobrar al cliente)
  ├→ Servicio de envíos (crear envío)
  ├→ Servicio de correo electrónico (enviar confirmación)
  └→ Servicio de analítica (registrar métricas)
```

**Ejemplo de filtrado de mensajes**:
```json
{
  "FilterPolicy": {
    "order_type": ["premium", "express"],
    "amount": [{"numeric": [">=", 100]}]
  }
}
```

**Referencias:** Amazon SNS, mensajería pub/sub, patrón fan-out
</details>

---

### Pregunta 2
Una aplicación necesita desacoplar componentes con almacenamiento en búfer de mensajes. Los mensajes deben procesarse exactamente una vez y en orden estricto. ¿Qué servicio se debería usar?

A. Cola estándar de Amazon SQS  
B. Cola FIFO de Amazon SQS  
C. Amazon SNS  
D. Amazon Kinesis Data Streams  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **La cola FIFO de Amazon SQS** proporciona procesamiento exactamente una vez con orden estricto
- Los mensajes se procesan en el orden en que se reciben
- La deduplicación basada en contenido evita duplicados
- Los grupos de mensajes permiten el procesamiento en paralelo

**SQS Standard frente a FIFO**:

| Característica | Estándar | FIFO |
|---------|----------|------|
| **Orden** | De mejor esfuerzo | Garantizado (FIFO) |
| **Entrega** | Al menos una vez | Exactamente una vez |
| **Caudal** | Ilimitado | 300 msg/s (3.000 por lotes) |
| **Deduplicación** | No | Sí (ventana de 5 min) |
| **Caso de uso** | Caudal alto | Orden crítico |

**Características de la cola FIFO**:

**1. Orden de los mensajes**:
```
Enviar: A → B → C
Recibir: A → B → C (siempre)
```

**2. Grupos de mensajes**:
- Varios grupos para procesamiento en paralelo
- El orden se mantiene dentro de cada grupo
- Los distintos grupos pueden procesarse simultáneamente

```python
# Send with message group
sqs.send_message(
    QueueUrl='https://sqs.../MyQueue.fifo',
    MessageBody='Order payment processed',
    MessageGroupId='order-12345',  # Group by order ID
    MessageDeduplicationId='payment-abc-123'
)
```

**3. Deduplicación basada en contenido**:
- Hash SHA-256 del cuerpo del mensaje
- Detección automática de duplicados (5 minutos)
- O usar MessageDeduplicationId

**4. Modo de alto caudal**:
- 3.000 mensajes por segundo con procesamiento por lotes
- 9.000 TPS por grupo (con procesamiento por lotes)

**Nomenclatura de la cola FIFO**:
- Debe terminar con el sufijo `.fifo`
- Ejemplo: `OrderQueue.fifo`

**Casos de uso**:
- **Transacciones financieras**: sin cargos duplicados
- **Procesamiento de pedidos**: secuencia correcta
- **Ejecución de comandos**: operaciones secuenciales
- **Event sourcing**: el orden importa

**Ejemplo de grupos de mensajes**:
```
Order Processing Queue.fifo
├─ Grupo: order-001 → Pago → Envío → Confirmación
├─ Grupo: order-002 → Pago → Envío → Confirmación
└─ Grupo: order-003 → Pago → Envío → Confirmación

Cada grupo procesa en orden; los grupos procesan en paralelo
```

**Prácticas recomendadas**:
1. Usar grupos de mensajes para el paralelismo
2. Habilitar la deduplicación basada en contenido
3. Establecer un tiempo de visibilidad adecuado
4. Usar operaciones por lotes (10 mensajes por lote)
5. Monitorizar `ApproximateAgeOfOldestMessage`

**Referencias:** Amazon SQS FIFO, procesamiento exactamente una vez, orden de mensajes
</details>

> **Nota de revisión:** las cuotas de SQS FIFO en modo de alta velocidad dependen de la región; 9.000 TPS por grupo es una cifra orientativa, no un límite universal.

---

### Pregunta 3
Una aplicación sin servidor necesita procesar datos en streaming en tiempo real procedentes de miles de dispositivos IoT. Cada dispositivo envía datos cada segundo. ¿Qué servicio es MÁS apropiado?

A. Amazon SQS  
B. Amazon SNS  
C. Amazon Kinesis Data Streams  
D. Amazon MQ  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Amazon Kinesis Data Streams** está diseñado para datos en streaming en tiempo real
- Gestiona la ingesta masiva de datos de miles de productores
- Varios consumidores pueden leer el mismo flujo de datos
- Retención de datos (de 24 horas a 365 días)
- Registros ordenados por shard

**Arquitectura de Kinesis Data Streams**:
```
Dispositivos IoT (productores)
   ↓
Flujo de Kinesis (shards)
   ├→ Lambda (procesamiento en tiempo real)
   ├→ Kinesis Data Analytics (consultas SQL)
   ├→ Kinesis Data Firehose (S3/Redshift)
   └→ Consumidores personalizados (EC2, contenedores)
```

**Conceptos clave de Kinesis**:

**1. Shards**:
- Unidad de caudal
- 1 MB/s de escritura y 2 MB/s de lectura por shard
- 1.000 registros/s de escritura por shard
- Ordenado dentro del shard

**2. Registros**:
- Clave de partición (determina el shard)
- Número de secuencia (orden dentro del shard)
- Blob de datos (hasta 1 MB)

**3. Consumidores**:
- Varios consumidores pueden leer el mismo flujo
- Fan-out mejorado (2 MB/s dedicados por consumidor)
- Modo de caudal compartido (2 MB/s en total)

**Características de Kinesis**:

| Característica | Descripción |
|---------|-------------|
| **Retención** | 24 horas por defecto, hasta 365 días |
| **Orden** | Por clave de partición/shard |
| **Reproducción** | Se pueden reprocesar los datos |
| **Escalado** | Añadir o quitar shards |
| **Cifrado** | En reposo (KMS), en tránsito (HTTPS) |

**Planificación de capacidad**:
```
Datos de entrada: 1.000 dispositivos × 1 KB/s = 1 MB/s
Shards necesarios: 1 MB/s ÷ 1 MB/s por shard = 1 shard

Datos de entrada: 5.000 dispositivos × 1 KB/s = 5 MB/s
Shards necesarios: 5 MB/s ÷ 1 MB/s por shard = 5 shards
```

**Productor de Kinesis** (Python):
```python
import boto3
import json

kinesis = boto3.client('kinesis')

def send_iot_data(device_id, temperature, humidity):
    data = {
        'device_id': device_id,
        'temperature': temperature,
        'humidity': humidity,
        'timestamp': int(time.time())
    }
    
    kinesis.put_record(
        StreamName='IoTDataStream',
        Data=json.dumps(data),
        PartitionKey=device_id  # Routes to specific shard
    )
```

**Consumidor de Kinesis** (Lambda):
```python
def lambda_handler(event, context):
    for record in event['Records']:
        # Kinesis data is base64 encoded
        payload = base64.b64decode(record['kinesis']['data'])
        data = json.loads(payload)
        
        # Process IoT data
        device_id = data['device_id']
        temperature = data['temperature']
        
        # Alert if temperature too high
        if temperature > 80:
            send_alert(device_id, temperature)
```

**Familia Kinesis**:

| Servicio | Caso de uso |
|---------|----------|
| **Data Streams** | Procesamiento personalizado en tiempo real |
| **Data Firehose** | Cargar a S3, Redshift, ES (más sencillo) |
| **Data Analytics** | SQL sobre datos en streaming |
| **Video Streams** | Ingesta y procesamiento de vídeo |

**Kinesis frente a SQS**:

| Característica | Kinesis | SQS |
|---------|---------|-----|
| **Orden** | Por shard | Solo cola FIFO |
| **Varios consumidores** | Sí | No (fan-out mediante SNS) |
| **Retención** | Hasta 365 días | Hasta 14 días |
| **Reproducción** | Sí | No |
| **Caso de uso** | Streaming, analítica | Desacoplamiento, almacenamiento en búfer |

**Cuándo usar Kinesis**:
- Analítica en tiempo real
- Recopilación de logs y datos de eventos
- Ingesta de datos IoT
- Varios consumidores necesitan los mismos datos
- Necesidad de reproducir datos
- ETL en streaming

**Referencias:** Amazon Kinesis Data Streams, streaming en tiempo real, ingesta de datos IoT
</details>

---

### Pregunta 4
Una empresa quiere implementar un patrón fan-out en el que un mensaje de SNS active varias colas de SQS para distintos servicios. ¿Cómo se llama esta arquitectura?

A. Encadenamiento de mensajes de SQS  
B. Fan-out de SNS a SQS  
C. Fan-out de Kinesis  
D. Enrutamiento de EventBridge  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **El fan-out de SNS a SQS** es un patrón habitual para el procesamiento paralelo y asíncrono
- Un único mensaje a SNS activa varias colas de SQS
- Cada servicio consume de su propia cola
- Arquitectura desacoplada y resistente

**Arquitectura fan-out de SNS-SQS**:
```
Origen del evento
     ↓
  Tema de SNS
     ↓
  ┌──┴──┬────────┬────────┐
  ↓     ↓        ↓        ↓
SQS-1  SQS-2   SQS-3    SQS-4
  ↓     ↓        ↓        ↓
Serv-A Serv-B  Serv-C   Serv-D
```

**Ventajas**:

**1. Procesamiento en paralelo**:
- Los servicios procesan de forma independiente
- No hay bloqueo entre servicios

**2. Fiabilidad**:
- SQS proporciona persistencia de mensajes
- Reintentos en caso de fallo
- Cola de mensajes fallidos para los mensajes que fallan

**3. Escalabilidad**:
- Cada servicio escala de forma independiente
- Se añaden nuevos suscriptores sin cambios

**4. Desacoplamiento**:
- Los servicios no se conocen entre sí
- Se añaden o eliminan servicios fácilmente

**Configuración**:

**Paso 1: crear un tema de SNS**:
```bash
aws sns create-topic --name OrderEvents
```

**Paso 2: crear colas de SQS**:
```bash
aws sqs create-queue --queue-name InventoryQueue
aws sqs create-queue --queue-name PaymentQueue
aws sqs create-queue --queue-name ShippingQueue
```

**Paso 3: suscribir las colas al tema**:
```bash
aws sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:123456789012:OrderEvents \
  --protocol sqs \
  --notification-endpoint arn:aws:sqs:us-east-1:123456789012:InventoryQueue
```

**Paso 4: actualizar la política de SQS** (permitir que SNS envíe):
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "sns.amazonaws.com"},
    "Action": "SQS:SendMessage",
    "Resource": "arn:aws:sqs:us-east-1:123456789012:InventoryQueue",
    "Condition": {
      "ArnEquals": {
        "aws:SourceArn": "arn:aws:sns:us-east-1:123456789012:OrderEvents"
      }
    }
  }]
}
```

**Ejemplo real: pedido de comercio electrónico**:

```
Cliente realiza pedido
        ↓
  SNS: OrderPlaced
        ↓
  ┌─────┴─────┬──────────┬──────────┐
  ↓           ↓          ↓          ↓
Inventario  Pago      Envío      Email
  Cola      Cola      Cola       Cola
  ↓           ↓          ↓          ↓
Actualizar  Procesar  Crear      Enviar
Existencias Pago      Envío      Confirmación
```

**Filtrado de mensajes** (cada servicio recibe solo los mensajes relevantes):
```json
{
  "InventoryQueue": {
    "FilterPolicy": {
      "order_type": ["physical_goods"]
    }
  },
  "EmailQueue": {
    "FilterPolicy": {
      "notification_type": ["order_confirmation"]
    }
  }
}
```

**Gestión de errores: cola de mensajes fallidos**:
```
Cola de SQS → Procesar → Fallo (tras los reintentos)
                            ↓
                     Cola de mensajes fallidos
                            ↓
                     Alerta/revisión manual
```

**Prácticas recomendadas**:
1. Usar filtrado de mensajes para reducir el procesamiento innecesario
2. Configurar colas de mensajes fallidos para los mensajes que fallan
3. Establecer un tiempo de visibilidad adecuado
4. Usar procesamiento por lotes para optimizar costos
5. Monitorizar la profundidad de la cola (CloudWatch)
6. Implementar idempotencia en los consumidores

**SNS-SQS frente a Kinesis**:
- **SNS-SQS**: procesamiento diferente por servicio
- **Kinesis**: los mismos datos, distintos consumidores

**Referencias:** fan-out de SNS a SQS, procesamiento asíncrono, patrones de desacoplamiento
</details>

---

### Pregunta 5
Un flujo de trabajo sin servidor necesita coordinar varias funciones Lambda con lógica condicional, ejecución en paralelo y gestión de errores. ¿Qué servicio se debería usar?

A. Amazon SQS con varias colas  
B. Amazon SNS con filtrado de mensajes  
C. AWS Step Functions  
D. Amazon EventBridge  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **AWS Step Functions** orquesta flujos de trabajo sin servidor
- Diseñador visual de flujos de trabajo
- Gestión de errores y reintentos integrados
- Ejecución en paralelo, lógica condicional y estados de espera
- Integración con más de 200 servicios de AWS

**Ejemplo de máquina de estados de Step Functions**:
```json
{
  "Comment": "Order Processing Workflow",
  "StartAt": "ValidateOrder",
  "States": {
    "ValidateOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ValidateOrder",
      "Next": "CheckInventory",
      "Catch": [{
        "ErrorEquals": ["ValidationError"],
        "Next": "OrderFailed"
      }]
    },
    "CheckInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:CheckInventory",
      "Next": "InventoryAvailable?"
    },
    "InventoryAvailable?": {
      "Type": "Choice",
      "Choices": [{
        "Variable": "$.inventoryAvailable",
        "BooleanEquals": true,
        "Next": "ParallelProcessing"
      }],
      "Default": "OutOfStock"
    },
    "ParallelProcessing": {
      "Type": "Parallel",
      "Branches": [
        {
          "StartAt": "ProcessPayment",
          "States": {
            "ProcessPayment": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:...:function:ProcessPayment",
              "End": true
            }
          }
        },
        {
          "StartAt": "ReserveInventory",
          "States": {
            "ReserveInventory": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:...:function:ReserveInventory",
              "End": true
            }
          }
        },
        {
          "StartAt": "SendConfirmation",
          "States": {
            "SendConfirmation": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:...:function:SendEmail",
              "End": true
            }
          }
        }
      ],
      "Next": "CreateShipment"
    },
    "CreateShipment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:CreateShipment",
      "End": true
    },
    "OutOfStock": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:NotifyOutOfStock",
      "End": true
    },
    "OrderFailed": {
      "Type": "Fail",
      "Error": "OrderValidationFailed",
      "Cause": "Order validation failed"
    }
  }
}
```

**Tipos de estado de Step Functions**:

| Tipo de estado | Propósito | Ejemplo |
|------------|---------|---------|
| **Task** | Ejecutar trabajo (Lambda, ECS, SNS, etc.) | Llamar a una API, procesar datos |
| **Choice** | Lógica condicional (if/else) | Comprobar el estado del inventario |
| **Parallel** | Ejecutar ramas simultáneamente | Pago + inventario + correo |
| **Wait** | Retraso (segundos, marca de tiempo) | Esperar una aprobación |
| **Pass** | Pasar la entrada a la salida, transformar | Transformación de datos |
| **Map** | Iterar sobre una matriz | Procesar elementos por lotes |
| **Succeed** | Finalización correcta | Pedido completado |
| **Fail** | Finalización con error | Validación fallida |

**Gestión de errores**:

**1. Reintento**:
```json
{
  "Retry": [{
    "ErrorEquals": ["States.TaskFailed"],
    "IntervalSeconds": 2,
    "MaxAttempts": 3,
    "BackoffRate": 2.0
  }]
}
```

**2. Captura**:
```json
{
  "Catch": [{
    "ErrorEquals": ["PaymentFailed"],
    "Next": "RefundAndCancel"
  }]
}
```

**Tipos de flujo de trabajo de Step Functions**:

| Tipo | Duración | Tasa de ejecución | Caso de uso |
|------|----------|----------------|----------|
| **Standard** | Hasta 1 año | 2.000/s | Larga duración, exactamente una vez |
| **Express** | Hasta 5 min | 100.000/s | Gran volumen, al menos una vez |

**Integración con servicios de AWS**:
- **Lambda**: ejecutar funciones
- **ECS/Fargate**: ejecutar contenedores
- **DynamoDB**: leer y escribir datos
- **SNS/SQS**: enviar mensajes
- **Glue**: ejecutar trabajos ETL
- **SageMaker**: entrenamiento e inferencia de ML
- **Batch**: ejecutar trabajos por lotes

**Step Functions frente a alternativas**:

| Herramienta | Mejor para |
|------|----------|
| **Step Functions** | Flujos de trabajo complejos, orquestación |
| **Lambda** | Tareas individuales |
| **SQS** | Procesamiento basado en colas |
| **EventBridge** | Enrutamiento de eventos |

**Casos de uso reales**:
1. **Canalizaciones ETL**: extraer → transformar → cargar
2. **Procesamiento de pedidos**: validar → pago → cumplimiento
3. **Procesamiento de vídeo**: cargar → transcodificar → miniatura → entrega
4. **Aprendizaje automático**: preparación de datos → entrenamiento → despliegue → monitorización
5. **Flujos de aprobación**: enviar → revisar → aprobar/rechazar → ejecutar

**Ventajas del flujo de trabajo visual**:
- Facilita la comprensión de lógica compleja
- Depuración con el historial de ejecuciones
- Ver exactamente dónde se producen los fallos
- Modificar sin cambios de código (arrastrar y soltar)

**Prácticas recomendadas**:
1. Usar flujos de trabajo Express para gran volumen y corta duración
2. Implementar gestión de errores en cada paso
3. Usar estados Parallel para tareas independientes
4. Monitorizar con métricas de CloudWatch
5. Usar filtrado de entrada/salida para gestionar el tamaño de los datos
6. Implementar idempotencia en las funciones Lambda

**Referencias:** AWS Step Functions, orquestación sin servidor, gestión de flujos de trabajo
</details>

---

### Pregunta 6
Una aplicación necesita cargar datos en streaming en S3, Redshift y Elasticsearch con un código mínimo. ¿Qué servicio es MÁS apropiado?

A. Amazon Kinesis Data Streams con consumidores personalizados  
B. Amazon Kinesis Data Firehose  
C. AWS Lambda activado por Kinesis  
D. Amazon SQS con consumidores Lambda  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Amazon Kinesis Data Firehose** es un servicio totalmente administrado para cargar datos en streaming
- No requiere código (a diferencia de Data Streams, que necesita consumidores personalizados)
- Escalado automático
- Transformación de datos integrada (Lambda)
- Entrega directa a S3, Redshift, Elasticsearch y endpoints HTTP

**Arquitectura de Kinesis Data Firehose**:
```
Productores de datos
  ├─ Aplicaciones
  ├─ Dispositivos IoT
  ├─ Clickstream
  └─ Logs
       ↓
Kinesis Data Firehose
  ├─ Opcional: transformación con Lambda
  ├─ Opcional: conversión de formato (Parquet, ORC)
  └─ Almacenamiento en búfer (tamaño/tiempo)
       ↓
Destinos
  ├─ Amazon S3
  ├─ Amazon Redshift (mediante S3)
  ├─ Amazon Elasticsearch
  ├─ Splunk
  └─ Endpoints HTTP
```

**Características de Firehose**:

**1. Escalado automático**:
- Sin planificación de capacidad
- Escala a gigabytes por segundo
- Se paga por volumen de datos

**2. Almacenamiento en búfer**:
- Búfer por tamaño (1-128 MB)
- Búfer por tiempo (60-900 segundos)
- Entrega cuando se alcanza cualquiera de los dos umbrales

**3. Transformación de datos**:
- Una función Lambda procesa cada registro
- Conversión de formato (JSON a Parquet/ORC)
- Compresión (GZIP, ZIP, Snappy)

**4. Copia de seguridad**:
- Copia de seguridad de los datos de origen en S3
- Registros fallidos en un prefijo de S3 separado

**Configuración de entrega de Firehose**:
```json
{
  "DeliveryStreamName": "WebLogsToS3",
  "S3DestinationConfiguration": {
    "RoleARN": "arn:aws:iam::123456789012:role/FirehoseRole",
    "BucketARN": "arn:aws:s3:::my-logs-bucket",
    "Prefix": "logs/year=!{timestamp:yyyy}/month=!{timestamp:MM}/day=!{timestamp:dd}/",
    "BufferingHints": {
      "SizeInMBs": 5,
      "IntervalInSeconds": 300
    },
    "CompressionFormat": "GZIP",
    "CloudWatchLoggingOptions": {
      "Enabled": true,
      "LogGroupName": "/aws/kinesisfirehose/WebLogs"
    }
  },
  "ProcessingConfiguration": {
    "Enabled": true,
    "Processors": [{
      "Type": "Lambda",
      "Parameters": [{
        "ParameterName": "LambdaArn",
        "ParameterValue": "arn:aws:lambda:...:function:TransformLogs"
      }]
    }]
  }
}
```

**Ejemplo de transformación de datos** (Lambda):
```python
import base64
import json

def lambda_handler(event, context):
    output = []
    
    for record in event['records']:
        # Decode input data
        payload = base64.b64decode(record['data']).decode('utf-8')
        data = json.loads(payload)
        
        # Transform data
        transformed = {
            'timestamp': data['timestamp'],
            'user_id': data['user_id'],
            'event_type': data['event_type'],
            'country': data.get('country', 'UNKNOWN')
        }
        
        # Encode output
        output_record = {
            'recordId': record['recordId'],
            'result': 'Ok',
            'data': base64.b64encode(
                json.dumps(transformed).encode('utf-8')
            ).decode('utf-8')
        }
        output.append(output_record)
    
    return {'records': output}
```

**Destinos de entrega**:

**1. Amazon S3**:
- Almacenamiento de objetos
- Lago de datos
- Archivo
- Particionado por tiempo

**2. Amazon Redshift**:
- Almacén de datos
- Analítica
- Datos mediante el comando COPY de S3

**3. Amazon Elasticsearch**:
- Búsqueda y analítica
- Análisis de logs
- Paneles en tiempo real

**4. Splunk**:
- Monitorización de seguridad
- Inteligencia operativa

**5. Endpoints HTTP**:
- Destinos personalizados
- Servicios de terceros

**Firehose frente a Data Streams**:

| Característica | Data Firehose | Data Streams |
|---------|---------------|--------------|
| **Administración** | Totalmente administrado | Administrar shards |
| **Destinos** | Integrados (S3, Redshift, ES) | Código personalizado |
| **Escalado** | Automático | Gestión manual de shards |
| **Retención** | Sin retención | De 24 h a 365 días |
| **Consumidores** | Uno (entrega) | Varios posibles |
| **Caso de uso** | Cargar a destinos | Procesamiento personalizado |

**Comparación de costos**:
```
Data Firehose: 0,029 USD/GB + costos de destino
Data Streams: 0,015 USD/shard/hora + 0,014 USD/millón de unidades PUT
```

**Cuándo usar Firehose**:
- Cargar datos a S3, Redshift, ES o Splunk
- No se necesitan varios consumidores
- Se quiere una solución totalmente administrada
- Casi en tiempo real (latencia de 60 s o más)
- Transformaciones sencillas

**Cuándo usar Data Streams**:
- Se necesita procesamiento en tiempo real (< 1 segundo)
- Varios consumidores
- Lógica de procesamiento personalizada
- Necesidad de reproducir datos
- El orden importa dentro del shard

**Ejemplos reales**:

**1. Analítica de clickstream**:
```
Sitio web → Firehose → S3 (Parquet) → Athena/QuickSight
```

**2. Agregación de logs**:
```
Aplicaciones → Firehose → Elasticsearch → Kibana
```

**3. Lago de datos**:
```
Dispositivos IoT → Firehose → S3 (particionado) → Glue → Athena
```

**Prácticas recomendadas**:
1. Usar almacenamiento en búfer para optimizar costos (escrituras por lotes)
2. Habilitar la copia de seguridad en S3 de los registros de origen
3. Usar compresión (GZIP) para reducir los costos de almacenamiento
4. Convertir a formatos columnares (Parquet/ORC) para analítica
5. Particionar los datos de S3 por tiempo para mejorar el rendimiento de las consultas
6. Monitorizar la entrega en CloudWatch

**Referencias:** Amazon Kinesis Data Firehose, entrega de datos en streaming, lago de datos
</details>

> **Nota de revisión:** Amazon Elasticsearch Service pasó a llamarse Amazon OpenSearch Service, y Amazon Kinesis Data Firehose es ahora Amazon Data Firehose. La fuente conserva los nombres anteriores.

---

### Pregunta 7
Una empresa quiere enrutar eventos de varios servicios de AWS a distintos destinos según el contenido del evento. ¿Qué servicio proporciona enrutamiento centralizado de eventos?

A. Amazon SNS  
B. Amazon SQS  
C. Amazon EventBridge  
D. AWS Step Functions  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Amazon EventBridge** es un bus de eventos sin servidor para eventos de aplicaciones y servicios de AWS
- Enrutamiento basado en contenido mediante patrones de eventos
- Más de 100 integraciones de servicios de AWS como orígenes de eventos
- Más de 20 servicios de AWS como destinos

**Arquitectura de EventBridge**:
```
Orígenes de eventos
├─ Servicios de AWS (EC2, S3, Lambda, etc.)
├─ Aplicaciones personalizadas
├─ Socios SaaS (Salesforce, Datadog, etc.)
       ↓
   Bus de EventBridge
       ↓
   Reglas de eventos (filtrado)
       ↓
   Destinos
   ├─ Lambda
   ├─ Step Functions
   ├─ SQS
   ├─ SNS
   ├─ Kinesis
   └─ API Gateway
```

**Componentes de EventBridge**:

**1. Eventos**:
```json
{
  "version": "0",
  "id": "event-id",
  "detail-type": "EC2 Instance State-change Notification",
  "source": "aws.ec2",
  "account": "123456789012",
  "time": "2026-01-03T12:00:00Z",
  "region": "us-east-1",
  "resources": ["arn:aws:ec2:us-east-1:123456789012:instance/i-0123456789"],
  "detail": {
    "instance-id": "i-0123456789",
    "state": "running"
  }
}
```

**2. Reglas de eventos** (coincidencia de patrones):
```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": {
    "state": ["terminated"]
  }
}
```

**3. Buses de eventos**:
- **Predeterminado**: eventos de servicios de AWS
- **Personalizado**: eventos de aplicaciones
- **De socio**: eventos de proveedores SaaS

**4. Destinos**:
- Varios destinos por regla (hasta 5)
- Transformación de entrada
- Políticas de reintento

**Ejemplos reales**:

**Ejemplo 1: automatización de seguridad**
```json
{
  "EventPattern": {
    "source": ["aws.guardduty"],
    "detail-type": ["GuardDuty Finding"],
    "detail": {
      "severity": [7, 8, 9]  // High and Critical
    }
  },
  "Targets": [
    {
      "Arn": "arn:aws:lambda:...:function:IsolateInstance",
      "Id": "1"
    },
    {
      "Arn": "arn:aws:sns:...:SecurityAlerts",
      "Id": "2"
    }
  ]
}
```

**Ejemplo 2: agregación de eventos entre cuentas**
```
Eventos de la cuenta de producción
       ↓
 Regla de EventBridge
       ↓
 Bus de eventos entre cuentas (cuenta de seguridad)
       ↓
 Monitorización/alertas centralizadas
```

**Ejemplo 3: eventos programados** (cron/frecuencia):
```json
{
  "ScheduleExpression": "rate(5 minutes)",
  "Targets": [{
    "Arn": "arn:aws:lambda:...:function:HealthCheck",
    "Id": "1"
  }]
}

// Or cron syntax
{
  "ScheduleExpression": "cron(0 12 * * ? *)",  // Noon daily
  "Targets": [{
    "Arn": "arn:aws:lambda:...:function:DailyReport",
    "Id": "1"
  }]
}
```

**Características de EventBridge**:

**1. Filtrado basado en contenido**:
- Coincidir con atributos específicos del evento
- Coincidencia numérica (>, <, >=, <=, rango)
- Coincidencia de prefijos
- Comprobación de existencia
- Coincidencia de direcciones IP

**2. Transformación de entrada**:
```json
{
  "InputTransformer": {
    "InputPathsMap": {
      "instance": "$.detail.instance-id",
      "state": "$.detail.state"
    },
    "InputTemplate": "\"Instance <instance> is now <state>\""
  }
}
```

**3. Cola de mensajes fallidos**:
- Invocaciones fallidas enviadas a la DLQ
- Configuración de reintentos
- Antigüedad máxima e intentos de reintento

**4. Archivo y reproducción**:
- Archivar eventos para su retención
- Reproducir eventos para pruebas o recuperación

**EventBridge frente a SNS frente a SQS**:

| Característica | EventBridge | SNS | SQS |
|---------|-------------|-----|-----|
| **Patrón** | Enrutamiento de eventos | Pub/Sub | Cola |
| **Filtrado** | Avanzado (basado en contenido) | Básico (atributos) | Sin filtrado |
| **Orígenes** | Más de 100 servicios de AWS | Aplicaciones | Aplicaciones |
| **Destinos** | Más de 20 servicios de AWS | Limitados | Consumidores |
| **Programación** | Integrada (cron) | No | No |
| **Caso de uso** | Arquitectura basada en eventos | Notificaciones fan-out | Desacoplamiento |

**Ejemplos de patrones avanzados**:

**Coincidencia de direcciones IP**:
```json
{
  "detail": {
    "sourceIPAddress": [{
      "cidr": "10.0.0.0/8"
    }]
  }
}
```

**Coincidencia numérica**:
```json
{
  "detail": {
    "temperature": [{
      "numeric": [">", 80]
    }]
  }
}
```

**Cualquier cosa excepto**:
```json
{
  "detail": {
    "state": [{
      "anything-but": ["running", "stopped"]
    }]
  }
}
```

**Casos de uso habituales**:
1. **Automatización de seguridad**:
- Hallazgos de GuardDuty → Lambda → aislar instancia
- Incumplimiento de Config → SNS → alerta

2. **Integración de aplicaciones**:
- Eventos de aplicaciones personalizadas → EventBridge → activar flujos de trabajo
- Webhooks de SaaS → EventBridge → procesar datos

3. **Tareas programadas**:
- Informes diarios
- Limpieza periódica
- Comprobaciones de estado

4. **Agregación de eventos entre cuentas**:
- Varias cuentas → bus de eventos central
- Monitorización centralizada

5. **Reproducción de eventos**:
- Archivar eventos de producción
- Reproducir para pruebas
- Recuperación ante desastres

**Prácticas recomendadas**:
1. Usar filtrado basado en contenido para reducir las invocaciones de destino
2. Implementar colas de mensajes fallidos para los eventos que fallan
3. Archivar eventos críticos para su reproducción
4. Usar buses de eventos entre cuentas para arquitecturas multicuenta
5. Monitorizar las métricas de las reglas en CloudWatch
6. Usar transformadores de entrada para enviar solo los datos necesarios

**Referencias:** Amazon EventBridge, arquitectura basada en eventos, integración sin servidor
</details>

---

### Pregunta 8
Una aplicación heredada usa la API Java Message Service (JMS). ¿Cuál es la MEJOR ruta de migración a AWS con cambios mínimos en el código?

A. Migrar a Amazon SQS  
B. Migrar a Amazon SNS  
C. Migrar a Amazon MQ  
D. Reescribir usando Kinesis  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Amazon MQ** es un broker de mensajes administrado para Apache ActiveMQ y RabbitMQ
- Protocolos JMS, AMQP, MQTT, OpenWire y STOMP
- Cambios mínimos en el código para lift-and-shift
- Compatible con las API de mensajería existentes

**Amazon MQ frente a SQS/SNS**:

| Característica | Amazon MQ | SQS/SNS |
|---------|-----------|---------|
| **Protocolos** | JMS, AMQP, MQTT, STOMP | Solo API de AWS |
| **Migración** | Cambios mínimos en el código | Requiere cambios en el código |
| **Caso de uso** | Migración de aplicaciones heredadas | Aplicaciones nativas de la nube |
| **Escalado** | Limitado | Muy escalable |
| **Administración** | Broker administrado | Totalmente sin servidor |
| **Costo** | Basado en instancias | Pago por uso |

**Despliegue de Amazon MQ**:
```
Aplicaciones (JMS/AMQP)
      ↓
Broker de Amazon MQ
├─ Activo/en espera (Multi-AZ)
├─ Apache ActiveMQ o RabbitMQ
├─ Almacenamiento persistente (EBS/EFS)
└─ Monitorización integrada
```

**Características de Amazon MQ**:

**1. Motores de broker**:
- **ActiveMQ**: JMS, OpenWire, STOMP, MQTT, WSS
- **RabbitMQ**: AMQP 0-9-1, MQTT, STOMP

**2. Alta disponibilidad**:
- Despliegue activo/en espera (Multi-AZ)
- Conmutación por error automática
- Almacenamiento duradero de mensajes

**3. Conectividad de red**:
- Despliegue en VPC
- Conectividad privada
- Grupos de seguridad

**4. Autenticación**:
- Autenticación simple
- Integración con LDAP

**Estrategia de migración**:

**Antes (en las instalaciones)**:
```java
// Existing JMS code
ConnectionFactory factory = new ActiveMQConnectionFactory(
    "tcp://on-prem-broker:61616"
);
Connection connection = factory.createConnection();
Session session = connection.createSession(false, Session.AUTO_ACKNOWLEDGE);
Queue queue = session.createQueue("OrderQueue");
MessageProducer producer = session.createProducer(queue);
```

**Después (Amazon MQ)**: cambios mínimos:
```java
// Just change broker endpoint
ConnectionFactory factory = new ActiveMQConnectionFactory(
    "ssl://b-xxx-yyy.mq.us-east-1.amazonaws.com:61617"
);
// Rest of the code remains the same
Connection connection = factory.createConnection("username", "password");
Session session = connection.createSession(false, Session.AUTO_ACKNOWLEDGE);
Queue queue = session.createQueue("OrderQueue");
MessageProducer producer = session.createProducer(queue);
```

**Cuándo usar Amazon MQ**:
- Al migrar desde brokers de mensajes locales
- Aplicaciones existentes que usan JMS o AMQP
- Necesidad de compatibilidad de protocolos
- Enrutamiento complejo de mensajes
- Selectores y filtros de mensajes

**Cuándo usar SQS/SNS**:
- Aplicaciones nativas de la nube
- Necesidad de escala masiva
- Arquitectura sin servidor
- Optimización de costos
- Posibilidad de reescribir el código

**Configuración de Amazon MQ**:
```json
{
  "BrokerName": "ProductionBroker",
  "EngineType": "ActiveMQ",
  "EngineVersion": "5.16.5",
  "DeploymentMode": "ACTIVE_STANDBY_MULTI_AZ",
  "HostInstanceType": "mq.m5.large",
  "PubliclyAccessible": false,
  "SecurityGroups": ["sg-12345"],
  "SubnetIds": ["subnet-1", "subnet-2"],
  "Users": [{
    "Username": "admin",
    "Password": "SecurePassword123!",
    "ConsoleAccess": true
  }],
  "MaintenanceWindowStartTime": {
    "DayOfWeek": "MONDAY",
    "TimeOfDay": "03:00",
    "TimeZone": "America/New_York"
  }
}
```

**Comparación de costos**:

**Amazon MQ**:
- Costos de instancia (por hora)
- Costos de almacenamiento (EBS/EFS)
- Transferencia de datos

**SQS/SNS**:
- Por solicitud
- Sin costos de instancia
- Generalmente más barato a escala

**Prácticas recomendadas**:
1. Usar Multi-AZ en producción
2. Configurar actualizaciones automáticas de versiones secundarias
3. Habilitar el registro en CloudWatch
4. Usar endpoints de VPC para un acceso seguro
5. Implementar selectores de mensajes para el filtrado
6. Monitorizar las métricas del broker

**Referencias:** Amazon MQ, brokers de mensajes, migración de JMS
</details>

---

### Pregunta 9
Una aplicación publica métricas personalizadas en CloudWatch. Estas métricas deben activar respuestas automatizadas. ¿Cuál es el MEJOR enfoque?

A. Sondear la API de CloudWatch periódicamente  
B. Usar alarmas de CloudWatch con SNS  
C. Usar una regla de EventBridge para eventos de CloudWatch  
D. Usar Lambda para comprobar las métricas  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Las alarmas de CloudWatch** monitorizan métricas y activan acciones automáticamente
- Integración con SNS para notificaciones y respuestas automatizadas
- Pueden activar Auto Scaling, acciones de EC2, SNS y Systems Manager

**Arquitectura de las alarmas de CloudWatch**:
```
Aplicación personalizada
       ↓
Métricas personalizadas de CloudWatch
       ↓
Alarma de CloudWatch (umbral)
       ↓
Tema de SNS
  ├→ Notificaciones por correo electrónico
  ├→ Lambda (remediación automatizada)
  ├→ SQS (cola para procesamiento)
  └→ Auto Scaling (escalar hacia arriba/abajo)
```

**Estados de las alarmas de CloudWatch**:
- **OK**: la métrica está dentro del umbral
- **ALARM**: la métrica ha superado el umbral
- **INSUFFICIENT_DATA**: no hay datos suficientes

**Configuración de la alarma**:
```python
import boto3

cloudwatch = boto3.client('cloudwatch')

# Create alarm
cloudwatch.put_metric_alarm(
    AlarmName='HighCPUUtilization',
    ComparisonOperator='GreaterThanThreshold',
    EvaluationPeriods=2,
    MetricName='CPUUtilization',
    Namespace='AWS/EC2',
    Period=300,  # 5 minutes
    Statistic='Average',
    Threshold=80.0,
    ActionsEnabled=True,
    AlarmActions=[
        'arn:aws:sns:us-east-1:123456789012:AlertTopic',
        'arn:aws:autoscaling:us-east-1:123456789012:scalingPolicy:...'
    ],
    AlarmDescription='Alert when CPU exceeds 80%',
    Dimensions=[{
        'Name': 'InstanceId',
        'Value': 'i-1234567890abcdef0'
    }]
)
```

**Ejemplo de métricas personalizadas**:
```python
# Publish custom metric
cloudwatch.put_metric_data(
    Namespace='MyApp/Orders',
    MetricData=[{
        'MetricName': 'OrdersProcessed',
        'Value': 150,
        'Unit': 'Count',
        'Timestamp': datetime.datetime.utcnow(),
        'Dimensions': [{
            'Name': 'Environment',
            'Value': 'Production'
        }]
    }]
)

# Create alarm on custom metric
cloudwatch.put_metric_alarm(
    AlarmName='LowOrderProcessing',
    ComparisonOperator='LessThanThreshold',
    EvaluationPeriods=1,
    MetricName='OrdersProcessed',
    Namespace='MyApp/Orders',
    Period=60,
    Statistic='Sum',
    Threshold=100.0,
    ActionsEnabled=True,
    AlarmActions=['arn:aws:sns:...'],
    Dimensions=[{
        'Name': 'Environment',
        'Value': 'Production'
    }]
)
```

**Acciones de las alarmas**:

**1. Notificaciones de SNS**:
```
Alarma → SNS → correo electrónico/SMS/Lambda/HTTP
```

**2. Auto Scaling**:
```
Alarma → política de Auto Scaling → escalar EC2/ECS
```

**3. Acciones de EC2**:
```
Alarma → detener/terminar/reiniciar instancia
```

**4. Acciones de Systems Manager**:
```
Alarma → automatización de SSM → ejecutar playbook
```

**Ejemplo de respuesta automatizada** (Lambda):
```python
def lambda_handler(event, context):
    message = json.loads(event['Records'][0]['Sns']['Message'])
    
    alarm_name = message['AlarmName']
    new_state = message['NewStateValue']
    reason = message['NewStateReason']
    
    if new_state == 'ALARM':
        # Automated remediation
        if 'HighCPU' in alarm_name:
            scale_up_instances()
        elif 'LowOrders' in alarm_name:
            investigate_issue()
            send_alert_to_team()
```

**Alarmas compuestas** (varias condiciones):
```python
cloudwatch.put_composite_alarm(
    AlarmName='CriticalSystemHealth',
    AlarmRule='(ALARM(HighCPU) OR ALARM(HighMemory)) AND ALARM(HighErrorRate)',
    ActionsEnabled=True,
    AlarmActions=['arn:aws:sns:...']
)
```

**Estadísticas de las alarmas**:
- **Average**: valor medio
- **Sum**: total
- **Minimum**: valor mínimo
- **Maximum**: valor máximo
- **SampleCount**: número de puntos de datos
- **p99**: percentil 99

**Prácticas recomendadas**:
1. Usar nombres de alarma significativos
2. Establecer períodos de evaluación adecuados (evitar oscilaciones)
3. Usar alarmas compuestas para condiciones complejas
4. Probar las alarmas con CloudWatch Alarm Testing
5. Documentar los umbrales de las alarmas
6. Revisar y ajustar los umbrales con regularidad

**Alarmas de CloudWatch frente a EventBridge**:
- **Alarmas**: umbrales basados en métricas
- **EventBridge**: basado en eventos (cambios de estado, llamadas a la API)

**Referencias:** alarmas de CloudWatch, monitorización automatizada, acciones basadas en métricas
</details>

---

### Pregunta 10
Una empresa quiere implementar API Gateway para activar distintas funciones Lambda según la ruta de la API. ¿Qué característica permite esto?

A. Etapas de API Gateway  
B. Métodos de API Gateway  
C. Recursos de API Gateway con integración con Lambda  
D. Autorizadores de API Gateway  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Los recursos de API Gateway** definen las rutas de la API
- Cada recurso/método puede integrarse con funciones Lambda diferentes
- Permite el enrutamiento de API REST hacia microservicios

**Integración de API Gateway con Lambda**:
```
GET /users → Lambda: ListUsers
POST /users → Lambda: CreateUser
GET /users/{id} → Lambda: GetUser
PUT /users/{id} → Lambda: UpdateUser
DELETE /users/{id} → Lambda: DeleteUser
```

**Estructura de API Gateway**:
```
API REST: UserService
├─ /users (recurso)
│  ├─ GET (método) → Lambda: ListUsers
│  ├─ POST (método) → Lambda: CreateUser
│  └─ /{id} (recurso)
│     ├─ GET (método) → Lambda: GetUser
│     ├─ PUT (método) → Lambda: UpdateUser
│     └─ DELETE (método) → Lambda: DeleteUser
└─ /orders (recurso)
   ├─ GET → Lambda: ListOrders
   └─ POST → Lambda: CreateOrder
```

**Tipos de integración de API Gateway**:

| Tipo | Caso de uso |
|------|----------|
| **Lambda** | Backend sin servidor |
| **HTTP** | Endpoints HTTP |
| **Servicio de AWS** | Integración directa con servicios de AWS |
| **Mock** | Pruebas, devolver una respuesta fija |
| **VPC Link** | Recursos privados de VPC |

**Configuración de la integración con Lambda**:
```json
{
  "httpMethod": "POST",
  "type": "AWS_PROXY",  // Lambda proxy integration
  "uri": "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:123456789012:function:CreateUser/invocations",
  "credentials": "arn:aws:iam::123456789012:role/APIGatewayLambdaRole",
  "requestTemplates": {
    "application/json": "{\"body\": $input.json('$')}"
  }
}
```

**Integración de proxy de Lambda** (recomendada):
```python
def lambda_handler(event, context):
    # event contains full request details
    path = event['path']  # /users/123
    method = event['httpMethod']  # GET
    headers = event['headers']
    query_params = event['queryStringParameters']
    body = json.loads(event['body']) if event['body'] else {}
    
    # Process request
    if path == '/users' and method == 'GET':
        users = get_all_users()
        return {
            'statusCode': 200,
            'headers': {'Content-Type': 'application/json'},
            'body': json.dumps(users)
        }
```

**Características de API Gateway**:

**1. Validación de solicitudes**:
- Validar los parámetros de la solicitud
- Validar el cuerpo de la solicitud contra un esquema JSON
- Rechazar solicitudes inválidas antes de invocar Lambda

**2. Transformación de solicitudes/respuestas**:
- Transformar los datos de la solicitud
- Asignar la respuesta de Lambda
- Cambiar los tipos de contenido

**3. Limitación de solicitudes**:
- Limitación de tasa (solicitudes por segundo)
- Capacidad de ráfaga
- Limitación por cliente (claves de API)

**4. Almacenamiento en caché**:
- Almacenar en caché las respuestas en API Gateway
- Reducir las invocaciones de Lambda
- TTL configurable

**5. Compatibilidad con CORS**:
- Habilitar solicitudes de origen cruzado
- Configurar orígenes, cabeceras y métodos permitidos

**6. Autenticación/autorización**:
- AWS IAM
- Grupos de usuarios de Cognito
- Autorizadores Lambda
- Claves de API

**Etapas de API Gateway**:
```
API: UserService
├─ dev (etapa)
│  └─ https://api.example.com/dev/users
├─ test (etapa)
│  └─ https://api.example.com/test/users
└─ prod (etapa)
   └─ https://api.example.com/prod/users
```

**Variables de etapa** (específicas del entorno):
```json
{
  "stageVariables": {
    "lambdaAlias": "prod",
    "dbEndpoint": "prod-db.example.com"
  }
}

// Use in integration
{
  "uri": "arn:aws:lambda:...:function:MyFunction:${stageVariables.lambdaAlias}"
}
```

**Despliegue de API Gateway**:
```bash
# Deploy to stage
aws apigateway create-deployment \
  --rest-api-id abc123 \
  --stage-name prod \
  --stage-description 'Production deployment' \
  --description 'Release v1.2.3'
```

**Prácticas recomendadas**:
1. Usar la integración de proxy de Lambda por simplicidad
2. Habilitar la validación de solicitudes
3. Usar etapas para los entornos (dev/test/prod)
4. Habilitar el almacenamiento en caché para API con muchas lecturas
5. Implementar autenticación/autorización
6. Habilitar el registro en CloudWatch
7. Usar nombres de dominio personalizados
8. Implementar limitación de tasas
9. Versionar las API
10. Monitorizar con X-Ray

**Precios de API Gateway**:
- API REST: 3,50 USD por millón de solicitudes
- API HTTP: 1,00 USD por millón de solicitudes (más barata)
- API WebSocket: 1,00 USD por millón de mensajes
- Transferencia de datos de salida

**API HTTP frente a API REST**:
- **API HTTP**: más sencilla, más barata, más rápida
- **API REST**: más características (validación de solicitudes, almacenamiento en caché, claves de API)

**Referencias:** API Gateway, integración con Lambda, enrutamiento de API REST
</details>

---

### Pregunta 41
Una empresa de SaaS necesita automatizar la transferencia de datos de clientes desde Salesforce a Amazon S3 para analítica. La solución debe ser totalmente administrada y requerir un código mínimo. ¿Qué servicio de AWS se debería usar?

A. Amazon AppFlow  
B. AWS Glue  
C. Amazon Kinesis Data Firehose  
D. AWS DataSync  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Amazon AppFlow es un servicio de integración totalmente administrado
- Automatiza la transferencia de datos entre aplicaciones SaaS (p. ej., Salesforce) y AWS
- No requiere código, admite programación y transformación
- Glue es para ETL, no para integración directa con SaaS
- Firehose es para streaming, no para conectores SaaS
- DataSync es para transferencias de archivos, no para datos SaaS

**Referencias:** Amazon AppFlow, integración SaaS
</details>

---

### Pregunta 42
Un equipo de desarrollo está creando una API GraphQL para una aplicación móvil y quiere minimizar la administración del backend. ¿Qué servicio de AWS deberían usar?

A. AWS AppSync  
B. Amazon API Gateway  
C. AWS Lambda  
D. Amazon Cognito  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS AppSync es un servicio administrado de API GraphQL
- Gestiona la sincronización de datos en tiempo real, las suscripciones y el acceso sin conexión
- API Gateway es para API REST/HTTP
- Lambda es computación, no gestión de API
- Cognito es para autenticación, no para API

**Referencias:** AWS AppSync, API GraphQL
</details>

---

### Pregunta 43
Una empresa necesita desplegar cargas de trabajo en contenedores en servidores locales y administrarlas mediante servicios de AWS. ¿Qué solución debería usar?

A. Amazon ECS Anywhere  
B. Amazon EKS Anywhere  
C. AWS Outposts  
D. AWS Fargate  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- ECS Anywhere extiende ECS a servidores locales
- Administración centralizada desde la consola de AWS
- EKS Anywhere es para Kubernetes, no para ECS
- Outposts es para ejecutar infraestructura de AWS en las instalaciones
- Fargate es para contenedores sin servidor solo en AWS

**Referencias:** Amazon ECS Anywhere, despliegues híbridos
</details>

---

### Pregunta 44
Un equipo de desarrollo móvil quiere probar su aplicación en una amplia gama de dispositivos reales en la nube. ¿Qué servicio de AWS deberían usar?

A. AWS Device Farm  
B. AWS Amplify  
C. Amazon Pinpoint  
D. Amazon API Gateway  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS Device Farm proporciona pruebas basadas en la nube en dispositivos móviles reales
- Admite Android e iOS
- Automatiza las pruebas y proporciona informes detallados
- Amplify es para el desarrollo y alojamiento de aplicaciones
- Pinpoint es para la interacción con usuarios, no para pruebas
- API Gateway es para API, no para pruebas de dispositivos

**Referencias:** AWS Device Farm, pruebas móviles
</details>

---

### Pregunta 45
Un equipo de marketing quiere enviar notificaciones push, correos electrónicos y mensajes SMS segmentados a los usuarios según su comportamiento en una aplicación móvil. ¿Qué servicio de AWS se debería usar?

A. Amazon Pinpoint  
B. Amazon SNS  
C. AWS Amplify  
D. Amazon SQS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Amazon Pinpoint es un servicio multicanal de marketing y analítica
- Admite push, correo electrónico, SMS y mensajería en la aplicación
- Proporciona segmentación, analítica y gestión de campañas
- SNS es para notificaciones básicas, no para campañas segmentadas
- Amplify es para desarrollo de aplicaciones, no para marketing
- SQS es para colas, no para enviar mensajes a usuarios

**Referencias:** Amazon Pinpoint, interacción con usuarios
</details>

---

### Pregunta 46
Una empresa necesita integrar sus cargas de trabajo de Apache Kafka locales con los servicios de analítica y almacenamiento de AWS. ¿Qué servicio de AWS proporciona un entorno Kafka totalmente administrado y de alta disponibilidad?

A. Amazon MSK  
B. Amazon Kinesis Data Streams  
C. Amazon SQS  
D. AWS Glue Streaming  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Amazon MSK (Managed Streaming for Apache Kafka) proporciona un servicio Kafka totalmente administrado
- Gestiona el aprovisionamiento, la aplicación de parches y el escalado
- Se integra con Kinesis, Lambda, S3 y Redshift
- Kinesis es un servicio de streaming independiente, no compatible con Kafka
- SQS es para colas de mensajes, no para streaming
- Glue Streaming es para ETL, no para administrar Kafka

**Referencias:** Amazon MSK, datos en streaming
</details>

---

## Resumen

**Total de preguntas**: 46  
**Temas cubiertos**:
- Amazon SNS (pub/sub, fan-out)
- Amazon SQS (colas Standard frente a FIFO)
- Amazon Kinesis (Data Streams, Data Firehose)
- Patrón fan-out de SNS-SQS
- AWS Step Functions (orquestación de flujos de trabajo)
- Amazon EventBridge (enrutamiento de eventos)
- Amazon MQ (migración de brokers de mensajes)
- Alarmas de CloudWatch (activadores basados en métricas)
- API Gateway (integración con Lambda)
- Amazon AppFlow (integración SaaS)
- AWS AppSync (API GraphQL)
- Amazon ECS Anywhere (despliegue híbrido de contenedores)
- AWS Device Farm (pruebas móviles)
- Amazon Pinpoint (interacción con usuarios)
- Amazon MSK (Kafka administrado)

**Consejos para el examen**:

**Patrones de mensajería**:
- **1 a muchos (fan-out)**: SNS o EventBridge
- **1 a 1 (cola)**: SQS
- **Exactamente una vez, ordenado**: SQS FIFO
- **Streaming en tiempo real**: Kinesis Data Streams
- **Cargar a destinos**: Kinesis Data Firehose

**SQS**:
- **Standard**: caudal ilimitado, al menos una vez, orden de mejor esfuerzo
- **FIFO**: 300 msg/s (3.000 por lotes), exactamente una vez, ordenado

**Fan-out de SNS-SQS**:
- Varios servicios procesan el mismo evento de forma independiente
- Fiable, escalable y desacoplado

**Kinesis**:
- **Data Streams**: procesamiento personalizado, varios consumidores, reproducción
- **Data Firehose**: entrega administrada a S3, Redshift, ES

**Step Functions**:
- Orquestar flujos de trabajo complejos
- Diseñador visual
- Gestión de errores, reintentos, ejecución en paralelo

**EventBridge**:
- Arquitectura basada en eventos
- Enrutamiento basado en contenido
- Más de 100 servicios de AWS como orígenes
- Eventos programados (cron)

**Amazon MQ**:
- Migración de JMS/AMQP
- Cambios mínimos en el código
- No para proyectos nuevos (usar SQS/SNS en su lugar)

**Alarmas de CloudWatch**:
- Activadores basados en métricas
- Integración con SNS para notificaciones
- Integración con Auto Scaling

**API Gateway**:
- API REST, HTTP y WebSocket
- Integración de proxy de Lambda (recomendada)
- Etapas para entornos
- Autenticación, limitación de solicitudes y almacenamiento en caché integrados

**AppFlow**:
- Integración de datos SaaS (p. ej., Salesforce a S3)
- Totalmente administrado, sin código

**AppSync**:
- API GraphQL administradas
- Sincronización de datos en tiempo real, suscripciones

**ECS Anywhere**:
- Desplegar contenedores en las instalaciones
- Administrar con servicios de AWS

**Device Farm**:
- Probar aplicaciones móviles en dispositivos reales
- Basado en la nube, amplia gama de dispositivos

**Pinpoint**:
- Notificaciones push, correos electrónicos y SMS segmentados
- Analítica del comportamiento de los usuarios

**MSK**:
- Servicio Kafka administrado
- Se integra con la analítica y el almacenamiento de AWS

**Selección de servicios**:
```
Necesidad                              → Usar
─────────────────────────────────────────
Fan-out (mismo mensaje, muchos servicios) → SNS
Cola (desacoplar, amortiguar)             → SQS
Exactamente una vez, ordenado             → SQS FIFO
Procesamiento de flujos en tiempo real    → Kinesis Data Streams
Cargar flujo a S3/Redshift/ES             → Kinesis Data Firehose
Flujos de trabajo complejos               → Step Functions
Enrutamiento de eventos (servicios AWS)   → EventBridge
Migración JMS/AMQP                        → Amazon MQ
Automatización basada en métricas         → Alarmas de CloudWatch
API REST para Lambda                      → API Gateway
Integración de datos SaaS                 → AppFlow
API GraphQL                               → AppSync
Despliegue híbrido de contenedores        → ECS Anywhere
Pruebas de aplicaciones móviles           → Device Farm
Mensajería segmentada a usuarios          → Pinpoint
Kafka administrado                        → MSK
```

**Próximos pasos**:
- Comprender cuándo usar cada servicio de mensajería
- Practicar la creación de patrones fan-out de SNS-SQS
- Aprender los tipos de estado de Step Functions
- Conocer las diferencias entre EventBridge y SNS
- Comprender las ventajas y desventajas de SQS Standard frente a FIFO

---

> **Nota de revisión:** el archivo indica «46 preguntas» y la numeración salta de la pregunta 10 a la 41, pero solo contiene 16 preguntas (1-10 y 41-46). Se conserva la numeración original; no se reconstruyeron las preguntas ausentes.

