# ⚡ Aprendizaje rápido - Patrones de arquitectura

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)

> **Tiempo para completar**: 60-75 minutos | **Peso en el examen**: ~25-30 %

## 🎯 Conceptos imprescindibles (5 minutos)

### Selector de patrones de arquitectura (WMSEDCS)
```
¿APLICACIÓN WEB CLÁSICA?        → 3 capas (ALB + EC2 Auto Scaling + RDS Multi-AZ)
¿SIN SERVIDORES, CARGA CON PICOS? → Sin servidor (API Gateway + Lambda + DynamoDB)
¿ACOPLAMIENTO DÉBIL?             → Basado en eventos / colas (SQS, SNS, EventBridge)
¿EQUIPOS INDEPENDIENTES?         → Microservicios (ECS/EKS/Lambda + Cloud Map)
¿SOBREVIVIR AL FALLO DE UNA AZ?  → Multi-AZ (RDS Multi-AZ, ELB, Auto Scaling)
¿SOBREVIVIR AL FALLO DE UNA REGIÓN? → Varias regiones + estrategia de DR (Route 53 failover)
¿LECTURAS LENTAS O PESADAS?      → Caché (CloudFront, ElastiCache, DAX)
¿SEGURIDAD?                      → Defensa en profundidad (WAF > SG/NACL > IAM > KMS)
```

**Regla mnemotécnica**: "Capas web, microservicios divididos, sin servidor escala, eventos desacoplan, duplica para DR, caché para velocidad, protege cada capa"

### Las reglas de oro de las preguntas de arquitectura
```
1. Busca la PALABRA CLAVE en el requisito:
   "least operational overhead" → administrado / sin servidor
   "highly available"           → Multi-AZ + Auto Scaling + ELB
   "decouple" / "buffer"        → SQS (o SNS / EventBridge)
   "lowest cost"                → Spot, Reserved, Savings Plans, ciclo de vida
   "lowest latency globally"    → CloudFront / Global Accelerator / Global DB
   "minimal downtime DR"        → Warm Standby / Multi-Site
2. Elimina las respuestas con un punto único de fallo
3. Elimina las respuestas que requieren pasos manuales cuando existe automatización
4. Elige la opción MÁS administrada que siga cumpliendo el requisito
```

## 📊 Tablas de referencia rápida

### Los seis pilares del Marco de AWS Well-Architected
| Pilar | Idea central | Servicios clave |
|--------|-----------|--------------|
| **Excelencia operativa** | Ejecutar y monitorizar, mejorar continuamente | CloudFormation, CDK, CloudWatch, CI/CD |
| **Seguridad** | Proteger datos y sistemas | IAM, KMS, GuardDuty, CloudTrail, Config |
| **Fiabilidad** | Recuperarse de fallos y satisfacer la demanda | Multi-AZ, Auto Scaling, Route 53, copias de seguridad |
| **Eficiencia del rendimiento** | Recurso adecuado para cada tarea | Tipos de instancia adecuados, CloudFront, sin servidor |
| **Optimización de costes** | Evitar gastos innecesarios | Cost Explorer, Budgets, Savings Plans, Spot |
| **Sostenibilidad** | Minimizar el impacto ambiental | Servicios administrados, Auto Scaling, menos recursos inactivos |

**Regla mnemotécnica**: "**O**ften **S**ecure **R**eliable **P**ipelines **C**ost **S**ustainably" (O-S-R-P-C-S) — «a menudo, seguro, fiable, canalizaciones, coste, sostenible»

### Elección de computación / base de datos / almacenamiento / integración
| Necesidad | Opción | Por qué |
|------|------|-----|
| Control total del SO | **EC2** | SO personalizado, licencias, hardware especial |
| Basado en eventos, tareas cortas (< 15 min) | **Lambda** | Sin servidores, pago por uso |
| Contenedores que gestionas | **ECS / EKS** | Microservicios, portabilidad (EKS = Kubernetes) |
| Contenedores sin servidores | **Fargate** | Contenedores sin servidor |
| Relacional + ACID | **RDS / Aurora** | SQL, transacciones |
| NoSQL, sin servidor, gran escala | **DynamoDB** | Latencia de un solo dígito de ms, escala automáticamente |
| Caché en memoria | **ElastiCache** | Descargar lecturas de la base de datos |
| Analítica / almacén de datos | **Redshift** | OLAP |
| Objetos / contenido estático | **S3** | Duradero, barato, alojamiento de sitios web estáticos |
| Almacenamiento en bloques para una EC2 | **EBS** | Volúmenes de arranque / datos |
| Sistema de archivos compartido | **EFS** | Muchas instancias, Linux |
| Sistema de archivos Windows / HPC | **FSx** | SMB / Lustre |
| Llamada síncrona | **API Gateway / ALB** | Solicitud-respuesta |
| Asíncrona | **SQS / SNS / EventBridge** | Desacoplado |
| Streaming | **Kinesis / MSK** | Datos en tiempo real |

### SQS frente a SNS, EventBridge y Kinesis
| Servicio | Modelo | Consumidores | Uso típico |
|---------|-------|-----------|-------------|
| **SQS** | Cola (pull) | Un grupo de consumidores por mensaje | Búfer / desacoplamiento, flotas de trabajadores |
| **SNS** | Publicación/suscripción (push) | Muchos suscriptores (fan-out) | Notificar a varios sistemas a la vez |
| **EventBridge** | Bus de eventos con reglas | Muchos destinos, filtros | Eventos de AWS / SaaS / personalizados, automatización |
| **Kinesis** | Flujo | Muchos consumidores que releen los mismos datos | Tiempo real, ordenado por shard/partición |

## 🔥 Temas frecuentes del examen

### 1. Arquitectura clásica de tres capas
```
Usuarios → Route 53 → CloudFront
              ↓
        ALB (subredes PÚBLICAS)
              ↓
   Grupo de Auto Scaling de EC2 (subredes PRIVADAS, 2+ AZ)
              ↓
   RDS Multi-AZ + réplicas de lectura (subredes PRIVADAS)
   + ElastiCache para reducir la carga de la BD

CAPAS:
├── Presentación: Route 53, CloudFront, ALB
├── Aplicación:  EC2 Auto Scaling (privada)
└── Datos:        RDS / Aurora (privada)

BUENAS PRÁCTICAS:
├── Desplegar en varias AZ
├── Auto Scaling para elasticidad
├── Capa de caché delante de la base de datos
├── Solo el ALB está expuesto a Internet
└── Los grupos de seguridad se referencian entre sí (SG ALB → SG Aplicación → SG BD)
```

**Consejo para el examen**: los servidores web y las bases de datos pertenecen a subredes PRIVADAS; solo el equilibrador de carga es público. Réplicas de lectura = ESCALADO de lectura; Multi-AZ = disponibilidad.

### 2. Arquitectura sin servidor
```
Usuarios → CloudFront + S3 (sitio estático)
              ↓
        API Gateway (REST / WebSocket)
              ↓
          Lambda
         ↙      ↘
   DynamoDB       S3

EXTRAS:
├── Cognito: registro / autenticación de usuarios
├── Step Functions: orquestar flujos de trabajo de varios pasos
├── X-Ray: trazabilidad
└── CloudWatch: registros y métricas

BENEFICIOS:
├── Sin gestión de servidores
├── Escalado automático
├── Pago por uso (sin coste en reposo)
├── Alta disponibilidad integrada
└── Menor sobrecarga operativa

CASOS DE USO: aplicaciones web, backends móviles, API, procesamiento de archivos, procesamiento de flujos
```

**Consejo para el examen**: "tráfico impredecible" + "least operational overhead" + "pago por uso" = sin servidor (API Gateway + Lambda + DynamoDB).

### 3. Arquitectura basada en eventos
```
PRODUCTORES (S3, DynamoDB, IoT, aplicaciones personalizadas)
        ↓
BUS DE EVENTOS / COLA / FLUJO (EventBridge, SNS, SQS, Kinesis)
        ↓
CONSUMIDORES (Lambda, ECS, EC2)

TRES PATRONES PRINCIPALES:
├── Pub/Sub (SNS):   1 mensaje → muchos suscriptores (fan-out)
├── Cola (SQS):      productor → cola → el consumidor sondea (búfer)
└── Flujo (Kinesis): registros ordenados, muchos consumidores leen el mismo flujo

ORÍGENES DE EVENTOS HABITUALES:
├── Eventos de S3 (objeto creado / eliminado)
├── DynamoDB Streams (cambios en la tabla)
├── Kinesis (flujos en tiempo real)
└── EventBridge (servicios de AWS, SaaS, aplicaciones personalizadas)
```

**Patrón fan-out (muy habitual)**:
```
Aplicación → Tema SNS → [Cola SQS 1, Cola SQS 2, Lambda]
```

**Consejo para el examen**: "enviar un evento a varios consumidores" = fan-out de SNS a SQS. "Gestionar picos sin perder trabajo" = SQS delante de los consumidores.

### 4. Arquitectura de microservicios
```
API Gateway / ALB
   ↓       ↓       ↓
 Usuario Pedido  Pago      ← cada servicio: su propia computación + su propio almacén de datos
 (Lambda) (ECS)  (Lambda)
   ↓       ↓       ↓
 DynamoDB  Aurora DynamoDB

HERRAMIENTAS:
├── Computación: Lambda, ECS, EKS, Fargate
├── API: API Gateway, ALB
├── Descubrimiento: AWS Cloud Map, ECS Service Discovery
├── Comunicación: SQS, SNS, EventBridge
├── Orquestación: Step Functions
└── Monitorización: CloudWatch, X-Ray

BENEFICIOS: despliegue independiente, aislamiento de fallos, escalado por servicio, autonomía de equipos
```

### 5. Alta disponibilidad (Multi-AZ frente a varias regiones)
```
MULTI-AZ (sobrevivir al fallo de un centro de datos):
├── RDS Multi-AZ: conmutación por error automática a la instancia en espera
├── ELB: reparte el tráfico entre AZ, comprobaciones de estado
├── Auto Scaling: lanza / reemplaza instancias en varias AZ
└── S3: 11 nueves de durabilidad, datos almacenados en varias AZ

VARIAS REGIONES (sobrevivir al fallo de una región / presencia global):
├── Route 53: conmutación por error, latencia, enrutamiento ponderado
├── Global Accelerator: IP anycast estáticas
├── DynamoDB Global Tables: activo-activo en varias regiones
├── Aurora Global Database: retardo de replicación < 1 segundo
└── CloudFront: ubicaciones de borde en todo el mundo

ACTIVO-ACTIVO: todos los sitios sirven tráfico (Route 53 ponderado / latencia)
ACTIVO-PASIVO: el sitio en espera aguarda (enrutamiento de conmutación por error de Route 53)
```

**Consejo para el examen**: Multi-AZ = alta disponibilidad dentro de una región. Varias regiones = recuperación ante desastres o usuarios globales.

### 6. Estrategias de recuperación ante desastres
```
ESCALA DE COSTE / VELOCIDAD (barata + lenta → cara + rápida):

COPIA DE SEGURIDAD Y RESTAURACIÓN → RPO horas,   RTO horas-días | $
PILOT LIGHT                        → RPO minutos, RTO horas      | $$
WARM STANDBY                       → RPO segundos, RTO minutos   | $$$
ACTIVO-ACTIVO MULTISITIO           → RPO ~cero,   RTO ~cero      | $$$$

QUÉ SE EJECUTA EN LA REGIÓN DE DR:
├── Copia de seguridad y restauración: nada; copias en S3 / Glacier
├── Pilot Light: solo el núcleo (p. ej., base de datos replicada), computación APAGADA
├── Warm Standby: pila completa a capacidad REDUCIDA, lista para escalar
└── Multisitio: capacidad de producción completa, sirviendo tráfico

HERRAMIENTAS DE DR:
├── AWS Backup: copias de seguridad centralizadas
├── Replicación entre regiones de S3
├── RDS Read Replicas (se pueden promover)
├── Aurora Global Database (retardo < 1 s)
├── DynamoDB Global Tables
├── Enrutamiento de conmutación por error de Route 53
└── CloudFormation: reconstruir la infraestructura rápidamente
```

**Regla mnemotécnica**: "**B**ig **P**anic? **W**ait, **M**ove!" → Backup, Pilot, Warm, Multi-site (izquierda = más barato/lento, derecha = más caro/rápido)

**RPO frente a RTO**:
```
RPO = cuántos DATOS puedes perder (tiempo entre la última copia y el fallo)
RTO = cuánto TIEMPO tardas en recuperarte (tiempo desde el fallo hasta la recuperación)
```

### 7. Capas de caché
```
Usuario → CloudFront (borde) → API Gateway (caché de API) → Aplicación
     → ElastiCache / DAX (en memoria) → Base de datos

CAPA 1: CloudFront     → contenido estático en el borde, TTL predeterminado 24 horas
CAPA 2: API Gateway    → cachear respuestas de API
CAPA 3: ElastiCache    → cachear resultados de consultas a la BD, submilisegundo
CAPA 4: DAX            → caché solo para DynamoDB, lecturas en microsegundos

BUENAS PRÁCTICAS:
├── Cachear en varias capas
├── Establecer TTL razonables
├── Planificar la invalidación
├── Patrón cache-aside (carga diferida)
└── Monitorizar la tasa de aciertos de caché
```

**Consejo para el examen**: ¿lecturas lentas en DynamoDB? DAX. ¿Lecturas lentas en una base de datos relacional? ElastiCache. ¿Contenido estático global? CloudFront.

### 8. Defensa en profundidad
```
BORDE:       CloudFront, WAF, Shield
RED:         VPC, subredes públicas/privadas, NACL, grupos de seguridad
APLICACIÓN:  IAM, Cognito
DATOS:       cifrado en reposo con KMS, TLS en tránsito

PRINCIPIOS:
├── Mínimo privilegio (IAM)
├── Cifrar en reposo y en tránsito
├── Aislar con subredes privadas
├── Monitorizar: CloudTrail, GuardDuty, Config
└── Automatizar la respuesta: EventBridge + Lambda
```

## 💡 Escenarios habituales del examen

### Escenario 1: sitio web estático global
**P**: sitio estático de baja latencia para usuarios de todo el mundo, con el mínimo de operaciones
**✅ RESPUESTA**: alojamiento estático en S3 + CloudFront

### Escenario 2: tráfico de API impredecible
**P**: tráfico de API con picos, pagar solo por uso, sin servidores
**✅ RESPUESTA**: API Gateway + Lambda + DynamoDB

### Escenario 3: absorber picos de tráfico
**P**: la capa web satura la capa de procesamiento de pedidos durante las rebajas
**✅ RESPUESTA**: poner una cola SQS entre las capas; los consumidores de Auto Scaling escalan según la profundidad de la cola

### Escenario 4: notificar a muchos sistemas
**P**: un evento de pedido debe activar de forma independiente la facturación, el envío y la analítica
**✅ RESPUESTA**: un tema SNS que distribuye a colas SQS (o Lambda) por consumidor

### Escenario 5: sobrevivir a una caída de AZ
**P**: la aplicación web debe seguir funcionando si falla una zona de disponibilidad
**✅ RESPUESTA**: ALB + grupo de Auto Scaling en 2 o más AZ + RDS Multi-AZ

### Escenario 6: DR barato
**P**: aplicación no crítica, la DR debe ser lo más barata posible, se toleran horas de inactividad
**✅ RESPUESTA**: copia de seguridad y restauración (copias en S3, restauración bajo demanda)

### Escenario 7: DR con tiempo de inactividad casi nulo
**P**: aplicación crítica, RTO y RPO cercanos a cero
**✅ RESPUESTA**: activo-activo multisitio (Route 53 + Aurora Global / DynamoDB Global Tables)

### Escenario 8: latencia de lectura de DynamoDB
**P**: una tabla DynamoDB con muchas lecturas necesita latencia de microsegundos
**✅ RESPUESTA**: DynamoDB Accelerator (DAX)

### Escenario 9: procesamiento por lotes nocturno barato
**P**: procesamiento de datos nocturno tolerante a fallos, minimizar el coste
**✅ RESPUESTA**: instancias Spot (hasta un 90 % de ahorro), almacenamiento en S3, Step Functions para el flujo de trabajo

## 🎓 Consejos de aprendizaje rápido

### Árbol de decisiones: ¿qué arquitectura?
```
1. ¿Quieres gestionar servidores?
   NO  → Sin servidor (Lambda, Fargate, DynamoDB)
   SÍ  → EC2 Auto Scaling detrás de ALB

2. ¿Los componentes deben escalar de forma independiente?
   SÍ  → Desacoplar con SQS / SNS / EventBridge
         (o microservicios)

3. ¿Requisito de disponibilidad?
   Fallo de una AZ      → Multi-AZ
   Fallo de una región  → Varias regiones + estrategia de DR

4. ¿Presupuesto de DR frente a tiempo de recuperación?
   Más barato, lento     → Copia de seguridad y restauración
   Núcleo siempre activo → Pilot Light
   Minutos, reducido     → Warm Standby
   Instantáneo, completo → Multisitio

5. ¿Lecturas demasiado lentas?
   DynamoDB              → DAX
   RDS / Aurora          → ElastiCache o réplicas de lectura
   Estático / global     → CloudFront
```

### Réplicas de lectura frente a Multi-AZ
```
RDS MULTI-AZ:
├── Propósito: ALTA DISPONIBILIDAD
├── La instancia en espera NO se usa para lecturas (en una instancia Multi-AZ estándar)
├── Conmutación por error automática
└── Replicación síncrona

RDS READ REPLICA:
├── Propósito: ESCALADO DE LECTURA (y DR mediante promoción)
├── Atiende tráfico de lectura
├── Replicación asíncrona
└── Puede ser entre regiones
```

## 📝 Datos rápidos

### Principios de diseño de Well-Architected
```
├── Dejar de adivinar la capacidad (Auto Scaling)
├── Probar a escala de producción (barato en la nube)
├── Automatizar (IaC, CI/CD)
├── Permitir arquitecturas evolutivas
├── Guiar las arquitecturas con datos
├── Mejorar mediante game days
└── Diseñar para el fallo ("todo falla, todo el tiempo")
```

### Cifras clave
```
Tiempo máximo de ejecución de Lambda: 15 minutos
Durabilidad de S3:                    99,999999999 % (11 nueves)
Retardo de Aurora Global DB:          normalmente < 1 segundo
TTL predeterminado de CloudFront:     24 horas
Ahorro con Spot:                      hasta ~90 %
Latencia de ElastiCache:              submilisegundo
Latencia de DAX:                      microsegundos
```

### Chuleta de patrones
| Patrón | Servicios principales | Recordar |
|---------|---------------|----------|
| 3 capas | Route 53, ALB, EC2 ASG, RDS | ALB público, aplicación y datos privados |
| Sin servidor | S3, API Gateway, Lambda, DynamoDB | Sin servidores, pago por uso |
| Fan-out | SNS → SQS | Un evento, muchos consumidores |
| Almacenamiento en búfer | SQS + Auto Scaling | La profundidad de la cola impulsa el escalado |
| Microservicios | ECS/EKS/Lambda + Cloud Map | Despliegue y escalado independientes |
| Activo-Pasivo | Route 53 failover | La región en espera aguarda |
| Activo-Activo | Route 53 ponderado/latencia | Ambas regiones sirven tráfico |
| Canalización de big data | Kinesis → Lambda/Analytics → S3 → Athena → QuickSight | Ingesta, procesa, almacena, consulta, visualiza |
| Streaming de vídeo | S3 + CloudFront + MediaConvert + Cognito | Las URL firmadas restringen el acceso |
| Comercio electrónico | CloudFront/S3, API Gateway/Lambda, DynamoDB + RDS, OpenSearch, ElastiCache | La base de datos adecuada para cada tarea |

## 🚀 Repaso maestro de 5 minutos

### Las 6 cosas que hay que recordar
```
1. 6 PILARES: Excelencia operativa, Seguridad, Fiabilidad, Rendimiento,
              Coste, Sostenibilidad
2. 3 CAPAS: ALB público → ASG de EC2 privado → RDS Multi-AZ privado
3. SIN SERVIDOR: API Gateway + Lambda + DynamoDB (mínima operación)
4. DESACOPLAR: SQS (cola), SNS (fan-out), EventBridge (reglas de eventos),
             Kinesis (flujo)
5. ESCALA DE DR: Copia de seguridad y restauración → Pilot Light → Warm Standby → Multisitio
6. CACHÉ: CloudFront (borde) → ElastiCache (app/BD) → DAX (DynamoDB)
```

### Errores comunes que hay que evitar
❌ Elegir Multi-AZ cuando la pregunta necesita varias regiones (o al revés)
❌ Usar réplicas de lectura para alta disponibilidad (eso es Multi-AZ)
❌ Elegir DR multisitio cuando el requisito es "rentable"
❌ Poner EC2 o bases de datos en subredes públicas
❌ Acoplar fuertemente las capas en lugar de usar una cola
❌ Usar ElastiCache cuando la pregunta dice DynamoDB y microsegundos (DAX)
❌ Ejecutar Lambda para trabajos que superan los 15 minutos
❌ Ignorar las palabras "least operational overhead" (elegir administrado/sin servidor)

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)

1. ¿Qué pilar cubre IaC y el aprendizaje posterior a incidentes? __
2. ¿Qué estrategia de DR mantiene en ejecución solo los servicios principales, como una base de datos replicada? __
3. ¿Qué servicio distribuye un mensaje a muchos suscriptores? __
4. ¿Qué caché está diseñada específicamente para DynamoDB? __
5. ¿Dónde deben ubicarse los servidores de aplicaciones EC2 en un diseño de 3 capas? __
6. ¿Qué característica de RDS proporciona conmutación por error automática, Multi-AZ o una réplica de lectura? __
7. ¿Cuál es la estrategia de DR más barata? __
8. ¿Cuál es el tiempo máximo de ejecución de Lambda? __
9. ¿Qué herramienta sirve para el descubrimiento de servicios entre microservicios? __
10. ¿Qué base de datos ofrece un retardo de replicación entre regiones inferior a 1 segundo? __

## ⏱️ Próximos pasos
- Tiempo dedicado: ~60-75 min
- Práctica: dibujar de memoria un diseño de 3 capas y otro sin servidor, y etiquetar la escala de DR
- Listo para: [preguntas de práctica de Patrones de arquitectura](./PRACTICE-QUESTIONS.es.md)
- Repasar visualmente: [diagramas de Patrones de arquitectura](./DIAGRAMS.md)
- Continuar con: [Módulo 13 - Optimización de costes](../13-Cost-Optimization/README.md)

---

**Respuestas rápidas**: 
1) Excelencia operativa
2) Pilot Light
3) Amazon SNS (fan-out de publicación/suscripción)
4) DAX (DynamoDB Accelerator)
5) Subredes privadas, en un grupo de Auto Scaling en varias AZ
6) Multi-AZ (las réplicas de lectura son para escalado de lectura)
7) Copia de seguridad y restauración
8) 15 minutos
9) AWS Cloud Map (o ECS Service Discovery)
10) Aurora Global Database

---

> **Nota de revisión:** en la tabla comparativa se describe SQS como «un grupo de consumidores por mensaje»; SQS no utiliza grupos de consumidores (a diferencia de Kinesis), sino que cada mensaje se entrega a un consumidor, con posibles duplicados en colas estándar, aunque varios consumidores pueden sondear la misma cola. Además, el retardo de Aurora Global Database se presenta como «< 1 segundo»; es un valor típico, no una garantía.
