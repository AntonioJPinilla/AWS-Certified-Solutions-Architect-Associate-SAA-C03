# ⚡ Aprendizaje rápido - Integración de aplicaciones

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)

> **Tiempo para completar**: 45-60 minutos | **Peso en el examen**: ~10-15 %

## 🎯 Conceptos imprescindibles (5 minutos)

### Selector de servicios de integración (SSKE-AS)
```
¿COLA DE MENSAJES? → SQS (Simple Queue Service)
¿PUB/SUB? → SNS (Simple Notification Service)
¿BUS DE EVENTOS? → EventBridge
¿ORQUESTACIÓN? → Step Functions
¿API GATEWAY? → API Gateway
¿STREAMING? → Kinesis
¿FLUJO DE TRABAJO DE APLICACIÓN? → SWF (heredado, usar Step Functions)
```

**Truco mnemotécnico**: "SQS envía, SNS notifica, Kinesis transmite, EventBridge actúa, Step Functions secuencia"

## 📊 Tablas de referencia rápida

### SQS frente a SNS frente a EventBridge
| Característica | SQS | SNS | EventBridge |
|---------|-----|-----|-------------|
| **Tipo** | Cola (pull) | Pub/Sub (push) | Bus de eventos |
| **Patrón** | Punto a punto | Fan-out (1 a muchos) | Enrutamiento de eventos |
| **Persistencia** | Sí (4-14 días) | No (entrega inmediata) | No |
| **Consumidores** | Sondean mensajes | Push a los suscriptores | Las reglas enrutan eventos |
| **Caso de uso** | Desacoplar aplicaciones | Notificaciones | Arquitectura basada en eventos |
| **Tamaño máximo** | 256 KB | 256 KB | 256 KB |

### Tipos de cola de SQS
| Característica | Estándar | FIFO |
|---------|----------|------|
| **Orden** | De mejor esfuerzo | Garantizado |
| **Duplicados** | Posibles | Exactamente una vez |
| **Caudal** | Ilimitado | 300 msg/s (lotes: 3.000) |
| **Caso de uso** | Caudal alto | El orden importa |
| **Nomenclatura** | Cualquier nombre | Debe terminar en .fifo |

**Truco mnemotécnico**: "FIFO = First In First Out, ordenado, Fewer messages (menos mensajes)"

## 🔥 Temas frecuentes del examen

### 1. SQS en profundidad
```
CONCEPTOS CLAVE:
├── Tiempo de visibilidad (30 s por defecto, máximo 12 h)
│   └── El mensaje deja de ser visible para otros consumidores tras el sondeo
├── Retención de mensajes (4 días por defecto, máximo 14 días)
│   └── Cuánto tiempo permanecen los mensajes en la cola
├── Sondeo largo (0-20 s)
│   └── Esperar mensajes (reduce costos, preferido)
├── Sondeo corto (predeterminado)
│   └── Retorno inmediato (puede devolver vacío)
└── Cola de mensajes fallidos (DLQ)
    └── Mensajes fallidos tras el máximo de recepciones

LÍMITES:
├── Tamaño de mensaje: 256 KB (máximo)
├── Retención máxima: 14 días
├── Tiempo de visibilidad: 12 horas (máximo)
└── Retardo: 0-900 segundos (15 min)
```

**Patrón habitual**: Productor → SQS → Consumidor (Auto Scaling según la profundidad de la cola)

### 2. Características de SNS
```
SUSCRIPTORES:
├── Endpoints HTTP/HTTPS
├── Correo electrónico/Email-JSON
├── SMS (mensajes de texto)
├── Colas de SQS
├── Funciones Lambda
├── Push móvil (APNS, GCM, etc.)
└── Kinesis Data Firehose

CARACTERÍSTICAS:
├── Filtrado de mensajes (los suscriptores eligen)
├── Temas FIFO (orden + deduplicación)
├── Cifrado (en reposo con KMS)
├── Políticas de acceso
└── Atributos de mensaje

CASOS DE USO:
├── Patrón fan-out (SNS → varias colas de SQS)
├── Alertas y notificaciones
├── Notificaciones push móviles
└── Campañas de correo electrónico
```

### 3. Patrón fan-out de SNS + SQS
```
        [Tema de SNS]
             |
     ________|________
     |       |       |
   [SQS]   [SQS]   [SQS]
     |       |       |
 [App1]  [App2]  [App3]

VENTAJAS:
✅ Totalmente desacoplado
✅ Sin pérdida de datos
✅ Procesamiento asíncrono en paralelo
✅ Añadir suscriptores fácilmente
```

### 4. Familia Kinesis
| Servicio | Propósito | Caso de uso | Retención de datos |
|---------|---------|----------|----------------|
| **Data Streams** | Streaming en tiempo real | Procesar datos en streaming | 1-365 días |
| **Data Firehose** | Cargar flujos al almacenamiento | ETL a S3/Redshift | Ninguna (inmediata) |
| **Data Analytics** | SQL sobre flujos | Análisis en tiempo real | N/A |
| **Video Streams** | Streaming de vídeo | Cámaras de seguridad, vídeo | 1-7 días |

**Truco mnemotécnico**: "DFAV" = Data streams (datos sin procesar), Firehose (carga), Analytics (análisis), Video

## 💡 Escenarios habituales del examen

### Escenario 1: desacoplar capas de la aplicación
**P**: La capa web y la capa de procesamiento deben ser independientes
**✅ RESPUESTA**: cola de SQS entre las capas

### Escenario 2: enviar el mismo mensaje a varios servicios
**P**: Un evento debe activar 3 funciones Lambda diferentes
**✅ RESPUESTA**: tema de SNS con 3 suscripciones Lambda

### Escenario 3: procesar mensajes en orden
**P**: Los pedidos deben procesarse en secuencia exacta
**✅ RESPUESTA**: cola FIFO de SQS (no Standard)

### Escenario 4: gestionar picos de tráfico
**P**: La aplicación recibe 10.000 solicitudes en 1 minuto y debe procesarlas durante 1 hora
**✅ RESPUESTA**: cola estándar de SQS + Auto Scaling según la profundidad de la cola

### Escenario 5: procesamiento de registros en tiempo real
**P**: Procesar millones de registros de log por segundo en tiempo real
**✅ RESPUESTA**: Kinesis Data Streams

### Escenario 6: enviar a S3 y a varias colas de SQS
**P**: Un evento de carga a S3 debe activar 3 flujos de procesamiento diferentes
**✅ RESPUESTA**: S3 → SNS → 3 colas de SQS (patrón fan-out)

### Escenario 7: coordinar microservicios
**P**: Flujo de trabajo de varios pasos con gestión de errores y reintentos
**✅ RESPUESTA**: AWS Step Functions (máquina de estados)

### Escenario 8: enrutar eventos a destinos diferentes
**P**: Distintos cambios de estado de EC2 van a funciones Lambda diferentes
**✅ RESPUESTA**: EventBridge con reglas

## 🎓 Consejos de aprendizaje rápido

### Datos rápidos de API Gateway
```
TIPOS:
├── REST API (con muchas funciones)
├── HTTP API (más barata, más sencilla)
└── WebSocket API (bidireccional)

CARACTERÍSTICAS:
├── Almacenamiento en caché
├── Transformación de solicitudes/respuestas
├── Autenticación (IAM, Cognito, Lambda)
├── Limitación de solicitudes (rate limiting)
├── Versionado de API
└── Compatibilidad con CORS

DESTINOS DE INTEGRACIÓN:
├── Lambda (sin servidor)
├── Endpoints HTTP
├── Servicios de AWS (S3, DynamoDB)
├── VPC Link (recursos privados)
└── Respuestas simuladas
```

### Fundamentos de Step Functions
```
QUÉ: Orquestación sin servidor
CÓMO: Flujos de trabajo visuales (máquinas de estados)

TIPOS DE ESTADO:
├── Task - Realizar trabajo (Lambda, etc.)
├── Choice - Lógica de ramificación
├── Parallel - Ejecutar en paralelo
├── Wait - Retraso
├── Succeed/Fail - Estados finales
└── Map - Iterar sobre elementos

TIPOS DE FLUJO DE TRABAJO:
├── Standard (máximo 1 año, exactamente una vez)
└── Express (máximo 5 min, al menos una vez)

CASOS DE USO:
├── Aplicaciones de varios pasos
├── Procesos ETL
├── Procesamiento de pedidos
└── Flujos de trabajo con aprobación humana
```

### Conceptos clave de EventBridge
```
COMPONENTES:
├── Bus de eventos (recibe eventos)
├── Reglas (filtran y enrutan)
├── Destinos (dónde enviar)
└── Registro de esquemas (estructura)

ORÍGENES DE EVENTOS:
├── Servicios de AWS (más de 100)
├── Aplicaciones personalizadas
├── Socios SaaS (Zendesk, etc.)
└── Programados (cron)

DESTINOS:
├── Funciones Lambda
├── Colas de SQS
├── Temas de SNS
├── Step Functions
├── Acciones de EC2
└── Más de 20 servicios de AWS

FRENTE A CLOUDWATCH EVENTS:
└── EventBridge = CloudWatch Events + SaaS + aplicaciones personalizadas
```

## 📝 Datos rápidos

### Configuraciones importantes de SQS
```
TIEMPO DE VISIBILIDAD
├── Predeterminado: 30 segundos
├── Máximo: 12 horas
├── Propósito: evitar el procesamiento duplicado
└── API ChangeMessageVisibility para ampliarlo

TIEMPO DE ESPERA DE RECEPCIÓN DE MENSAJES (sondeo largo)
├── Predeterminado: 0 (sondeo corto)
├── Máximo: 20 segundos
├── Ventaja: reducir costos, menos respuestas vacías
└── Recomendado: habilitar el sondeo largo

COLAS DE RETARDO
├── Predeterminado: 0 segundos
├── Máximo: 15 minutos (900 segundos)
├── Propósito: posponer la entrega de mensajes
└── Uso: implementar retardos en el procesamiento
```

### Decisión entre SNS y SQS
```
Usar SNS cuando:
✅ Hay varios suscriptores
✅ Se necesita entrega basada en push
✅ Se necesitan notificaciones en tiempo real
✅ Se necesita push móvil
✅ Se necesita correo electrónico/SMS

Usar SQS cuando:
✅ Se desacoplan aplicaciones
✅ Se amortiguan solicitudes
✅ Se necesita procesamiento basado en pull
✅ Se persisten mensajes
✅ Se controla la tasa de procesamiento
```

### Kinesis Data Streams
- **Shards**: unidad de caudal (1 MB/s de entrada, 2 MB/s de salida)
- **Retención**: 1-365 días (24 horas por defecto)
- **Clave de partición**: determina el shard
- **Consumidores**: varios pueden leer los mismos datos
- **Uso**: análisis en tiempo real, procesamiento de registros

### Kinesis Firehose
- **Sin shards**: escalado totalmente administrado
- **Destinos**: S3, Redshift, Elasticsearch, Splunk
- **Transformaciones**: Lambda puede transformar los datos
- **Almacenamiento en búfer**: por tamaño (1-128 MB) o por tiempo (60-900 s)
- **Uso**: cargar datos en streaming al almacenamiento

## 🚀 Repaso maestro de 5 minutos

### Árbol de decisión de integración
```
1. ¿Cuál es tu patrón?
   COLA (pull) → SQS
   PUB/SUB (push) → SNS
   STREAMING → Kinesis
   ORQUESTACIÓN → Step Functions
   API → API Gateway
   ENRUTAMIENTO DE EVENTOS → EventBridge
   
2. Para colas, ¿necesitas orden?
   SÍ → SQS FIFO
   NO → SQS Standard
   
3. Para streaming, ¿necesitas procesamiento?
   STREAMING SIN PROCESAR → Data Streams
   CARGAR AL ALMACENAMIENTO → Firehose
   ANALÍTICA → Data Analytics
   
4. ¿Varios consumidores para el mismo mensaje?
   SÍ → SNS (pub/sub)
   NO → SQS (cola)
```

### Patrones habituales
```
1. PATRÓN DE DESACOPLAMIENTO
   App1 → SQS → App2
   
2. PATRÓN FAN-OUT
   S3 → SNS → [SQS, SQS, SQS] → [Lambda, Lambda, Lambda]
   
3. NIVELACIÓN DE CARGA
   Solicitudes → SQS → Auto Scaling Group (procesar a su ritmo)
   
4. COLA DE PRIORIDAD
   Alta prioridad → SQS1
   Baja prioridad → SQS2
   
5. BASADO EN EVENTOS
   Servicio de AWS → EventBridge → Lambda
```

### Errores comunes que hay que evitar
❌ Usar SNS cuando se necesita persistencia de mensajes (usar SQS)
❌ No establecer un tiempo de visibilidad adecuado (los mensajes se reprocesan)
❌ Usar SQS Standard cuando el orden importa (usar FIFO)
❌ Olvidar habilitar el sondeo largo (mayores costos)
❌ No usar una cola de mensajes fallidos para los mensajes fallidos
❌ Sondear con frecuencia colas de SQS vacías (usar sondeo largo)
❌ No implementar retroceso exponencial en los reintentos
❌ Usar Step Functions para tareas simples (usar Lambda)

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)

1. ¿Tamaño máximo de mensaje de SQS? __
2. ¿Período máximo de retención de SQS? __
3. ¿Qué garantiza el orden de los mensajes en SQS? __
4. ¿A cuántos tipos de endpoints entrega SNS? __
5. ¿Qué permite el patrón fan-out? __
6. ¿Qué servicio de Kinesis carga a S3? __
7. ¿Tiempo máximo de visibilidad de SQS? __
8. ¿Con qué puede integrarse API Gateway? __

---

### AppSync (GraphQL)
```
QUÉ: Servicio GraphQL administrado
USO: Aplicaciones móviles/web con datos en tiempo real

CARACTERÍSTICAS:
├── Suscripciones en tiempo real
├── Sincronización sin conexión
├── Varios orígenes de datos
├── Escalado automático
└── Seguridad integrada

ORÍGENES DE DATOS:
├── DynamoDB
├── Lambda
├── Endpoints HTTP
├── RDS (mediante Lambda)
└── Elasticsearch
```

### Amazon MQ
```
QUÉ: Broker de mensajes administrado
PROTOCOLOS: AMQP, MQTT, OpenWire, STOMP, WebSocket
MOTORES: ActiveMQ, RabbitMQ

CUÁNDO USARLO:
✅ Al migrar desde brokers de mensajes locales
✅ Cuando se necesitan protocolos estándar del sector
✅ Aplicaciones existentes que usan JMS, AMQP

CUÁNDO NO USARLO:
❌ Aplicaciones nuevas nativas de la nube (usar SQS/SNS)
```

## ⏱️ Próximos pasos
- Tiempo dedicado: ~45-60 min
- Práctica: crear una cola de SQS, un tema de SNS y un patrón fan-out
- Listo para: preguntas de práctica de Integración de aplicaciones
- Continuar con: [Módulo 09 - Monitorización](../09-Monitoring/FAST-LEARN.md)

---

**Respuestas rápidas**:
1) 256 KB
2) 14 días
3) Cola FIFO
4) 6+ (HTTP, correo electrónico, SMS, SQS, Lambda, Kinesis, etc.)
5) SNS → varias colas de SQS
6) Kinesis Data Firehose
7) 12 horas
8) Lambda, HTTP, servicios de AWS, VPC Link

---

> **Nota de revisión:** la cuota actual de tamaño máximo de mensaje de Amazon SQS es 1 MiB (1.048.576 bytes), no 256 KB. La fuente usa 256 KB, que era el límite anterior; se conserva para reflejar el material original.

> **Nota de revisión:** Amazon Kinesis Data Firehose es ahora Amazon Data Firehose y Amazon Elasticsearch Service es ahora Amazon OpenSearch Service. La fuente conserva los nombres anteriores.
