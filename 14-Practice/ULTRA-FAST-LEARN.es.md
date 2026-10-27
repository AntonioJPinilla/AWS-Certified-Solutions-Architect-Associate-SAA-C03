# 14: Práctica y preparación del examen - Aprendizaje ultrarrápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## Formato del examen (SAA-C03)

### Detalles del examen
- **Preguntas**: 65 (50 puntuadas + 15 no puntuadas)
- **Duración**: 130 minutos (2 horas y 10 minutos)
- **Formato**: Elección múltiple + respuesta múltiple
- **Puntuación para aprobar**: 720/1000 (72 %)
- **Coste**: 150 USD
- **Validez**: 3 años
- **Idioma**: inglés, japonés, coreano y chino simplificado

### Tipos de pregunta
1. **Elección múltiple**: 1 respuesta correcta de 4
2. **Respuesta múltiple**: 2 o más respuestas correctas de 5 o más

### Dominios del examen
| Dominio | Peso |
|--------|--------|
| 1. Diseñar arquitecturas seguras | 30% |
| 2. Diseñar arquitecturas resilientes | 26% |
| 3. Diseñar arquitecturas de alto rendimiento | 24% |
| 4. Diseñar arquitecturas optimizadas en costes | 20% |

## Temas clave del examen

### Dominio 1: Arquitecturas seguras (30 %)
- ✅ **IAM**: usuarios, grupos, roles, políticas, MFA
- ✅ **Cifrado**: KMS, CloudHSM, SSL/TLS
- ✅ **Seguridad de red**: grupos de seguridad, NACL, WAF
- ✅ **Protección de datos**: cifrado de S3, cifrado de RDS, versionado
- ✅ **Cumplimiento**: CloudTrail, Config, GuardDuty, Inspector

### Dominio 2: Arquitecturas resilientes (26 %)
- ✅ **Alta disponibilidad**: Multi-AZ, Auto Scaling, ELB
- ✅ **Recuperación ante desastres**: copias de seguridad, RTO/RPO, failover
- ✅ **Desacoplamiento**: SQS, SNS, EventBridge
- ✅ **Durabilidad de datos**: S3 (once nueves), RDS Multi-AZ, Aurora

### Dominio 3: Arquitecturas de alto rendimiento (24 %)
- ✅ **Almacenamiento**: clases de S3, tipos de EBS, EFS frente a FSx
- ✅ **Bases de datos**: RDS frente a Aurora frente a DynamoDB frente a Redshift
- ✅ **Caché**: CloudFront, ElastiCache, DAX
- ✅ **Computación**: tipos de EC2, Lambda, contenedores
- ✅ **Red**: VPC, Direct Connect, CloudFront, Global Accelerator

### Dominio 4: Arquitecturas optimizadas en costes (20 %)
- ✅ **Precios de EC2**: On-Demand, Reserved, Savings Plans, Spot
- ✅ **Optimización de almacenamiento**: ciclo de vida de S3, EBS gp3
- ✅ **Herramientas de costes**: Cost Explorer, Budgets, Trusted Advisor
- ✅ **Ajuste de tamaño**: Compute Optimizer, métricas de CloudWatch
- ✅ **Sin servidor**: Lambda, DynamoDB On-Demand, Fargate

## Servicios críticos que hay que dominar

### Los 20 servicios principales (conócelos a fondo)
1. **IAM**: políticas, roles, límites de permisos
2. **EC2**: tipos de instancia, precios, grupos de ubicación
3. **S3**: clases de almacenamiento, versionado, replicación, ciclo de vida
4. **VPC**: subredes, tablas de rutas, IGW, NAT, endpoints
5. **ELB**: ALB frente a NLB frente a GWLB, entre zonas, sesiones persistentes
6. **Auto Scaling**: políticas, comprobaciones de estado, período de enfriamiento
7. **RDS**: Multi-AZ, réplicas de lectura, copias de seguridad
8. **Aurora**: base de datos global, serverless, endpoints
9. **DynamoDB**: claves, índices, modos de capacidad, streams
10. **Lambda**: límites, concurrencia, capas, desencadenadores
11. **CloudFront**: orígenes, OAI, URL firmadas, TTL
12. **Route 53**: políticas de enrutamiento, comprobaciones de estado
13. **SQS**: Standard frente a FIFO, tiempo de visibilidad, DLQ
14. **SNS**: temas, patrón fan-out, filtrado
15. **CloudWatch**: métricas, alarmas, logs, paneles
16. **CloudTrail**: registro de API, eventos de gestión frente a eventos de datos
17. **KMS**: tipos de clave, cifrado de sobre, políticas
18. **EBS**: tipos de volumen, snapshots, cifrado
19. **ElastiCache**: Redis frente a Memcached, estrategias de caché
20. **EventBridge**: patrones de eventos, reglas, destinos

## Escenarios habituales del examen

### Escenario 1: Alta disponibilidad
**Patrón de pregunta**: «La empresa necesita una disponibilidad del 99,99 %...»
**Respuesta**: Multi-AZ + Auto Scaling + ALB/NLB

### Escenario 2: Optimización de costes
**Patrón de pregunta**: «Reducir costes para una carga de trabajo predecible...»
**Respuesta**: Reserved Instances o Savings Plans

### Escenario 3: Sin servidor
**Patrón de pregunta**: «Sin gestión de infraestructura...»
**Respuesta**: Lambda + API Gateway + DynamoDB

### Escenario 4: Recuperación ante desastres
**Patrón de pregunta**: «RTO de 1 hora, RPO de 15 minutos...»
**Respuesta**: Elegir la estrategia de DR adecuada (Pilot Light o Warm Standby)

### Escenario 5: Transferencia de datos
**Patrón de pregunta**: «Transferir 500 TB a AWS...»
**Respuesta**: Snowball (no por internet)

### Escenario 6: Caché
**Patrón de pregunta**: «Reducir la carga de la base de datos, latencia inferior al milisegundo...»
**Respuesta**: ElastiCache (Redis o Memcached)

### Escenario 7: Análisis
**Patrón de pregunta**: «Consultar datos de S3 sin cargarlos...»
**Respuesta**: Athena (o Redshift Spectrum)

### Escenario 8: Procesamiento en tiempo real
**Patrón de pregunta**: «Procesar datos de streaming en tiempo real...»
**Respuesta**: Kinesis Data Streams + Lambda/Analytics

### Escenario 9: Replicación entre regiones
**Patrón de pregunta**: «Replicar datos en otra región para DR...»
**Respuesta**: S3 CRR, réplica de lectura de RDS, Aurora Global Database

### Escenario 10: Seguridad
**Patrón de pregunta**: «Cifrar datos en reposo y en tránsito...»
**Respuesta**: KMS (en reposo) + SSL/TLS (en tránsito)

## Reglas mnemotécnicas y trucos de memoria

### Tipos de instancia EC2: **CRAMFGPDI**
- **C**: Compute (cómputo)
- **R**: RAM (memoria)
- **A**: ARM
- **M**: Medium (general)
- **T**: Tiny/Burstable (pequeña/ampliable)
- **F**: FPGA
- **G**: GPU (gráficos)
- **P**: GPU (paralelo)
- **D**: Dense storage (almacenamiento denso)
- **I**: I/O optimized (optimizado para E/S)

### Clases de almacenamiento de S3: **S-I-S-O-G³**
- **S**: Standard
- **I**: Intelligent-Tiering
- **S**: Standard-IA
- **O**: One Zone-IA
- **G³**: 3 tipos de Glacier (Instant, Flexible, Deep Archive)

### Enrutamiento de Route 53: **SWLFGPM**
- **S**: Simple
- **W**: Weighted
- **L**: Latency
- **F**: Failover
- **G**: Geolocation
- **P**: Geoproximity
- **M**: Multi-value

### Las 6 R de la migración: **RRRRRT**
- **R**ehost (reubicar)
- **R**eplatform (replataformar)
- **R**epurchase (readquirir)
- **R**efactor (refactorizar)
- **R**etire (retirar)
- **R**etain (retener)

## Hoja de repaso de última hora

### Árbol de decisión de almacenamiento
- **Almacenamiento de objetos**: S3
- **Almacenamiento en bloques**: EBS (una sola AZ) o EFS (multi-AZ)
- **Almacenamiento de archivos (Windows)**: FSx for Windows
- **Almacenamiento de archivos (Linux)**: EFS o FSx for Lustre
- **Archivo**: S3 Glacier

### Árbol de decisión de bases de datos
- **Relacional + administrado por AWS**: RDS o Aurora
- **NoSQL clave-valor**: DynamoDB
- **Caché**: ElastiCache (Redis o Memcached)
- **Almacén de datos**: Redshift
- **Grafos**: Neptune
- **Libro mayor**: QLDB
- **Series temporales**: Timestream

### Árbol de decisión de computación
- **Aplicaciones tradicionales**: EC2
- **Contenedores**: ECS, EKS, Fargate
- **Funciones sin servidor**: Lambda
- **PaaS**: Elastic Beanstalk
- **Procesamiento por lotes**: AWS Batch

### Números clave que recordar
- **S3**: 5 TB de tamaño máximo por objeto, once nueves de durabilidad
- **Lambda**: 15 min como máximo, 10 GB de memoria máxima
- **RDS**: 1-35 días de copia de seguridad automatizada
- **DynamoDB**: 400 KB de tamaño máximo por elemento
- **SQS**: 256 KB de tamaño máximo por mensaje, 14 días de retención máxima
- **EC2**: 90 % de descuento con Spot, 72 % con Reserved
- **VPC**: 5 IP reservadas por subred
- **CloudTrail**: 90 días gratis en el historial de eventos
- **EBS**: gp3 16K IOPS, io2 256K IOPS

## Consejos para el día del examen

### Antes del examen
- ✅ Repasa esta guía ultrarrápida
- ✅ Haz exámenes de práctica (puntuación del 80 % o más de forma constante)
- ✅ Duerme bien (8 horas)
- ✅ Llega 30 min antes (o prueba la conexión a internet si es online)

### Durante el examen
- ✅ **Lee con atención**: cada palabra importa
- ✅ **Marca para revisar**: no te quedes atascado (2 min como máximo por pregunta)
- ✅ **Elimina respuestas incorrectas**: normalmente 2 son obviamente incorrectas
- ✅ **Vigila las palabras clave**: «most cost-effective», «least operational overhead», «highest availability»
- ✅ **Gestiona el tiempo**: 2 min por pregunta = 130 min en total
- ✅ **Revisa las marcadas**: usa el tiempo restante

### Trampas habituales
- ❌ **Pensar demasiado**: normalmente el primer instinto es correcto
- ❌ **Ignorar las palabras clave**: «cost-effective» ≠ «high-performance»
- ❌ **No leer todas las opciones**: la respuesta D puede ser mejor
- ❌ **Dar por supuesto**: cíñete a lo que dice la pregunta

## Palabras clave que hay que vigilar

### Rendimiento/velocidad
- «**Lowest latency**» → CloudFront, ElastiCache, DAX
- «**Real-time**» → Kinesis Streams, Lambda
- «**High IOPS**» → io1/io2, Instance Store
- «**Fast transfer**» → S3 Transfer Acceleration, DataSync

### Coste
- «**Most cost-effective**» → Spot, S3 Glacier, sin servidor
- «**Optimize costs**» → Reserved, Savings Plans, ajuste de tamaño
- «**Pay per use**» → Lambda, DynamoDB On-Demand

### Disponibilidad/fiabilidad
- «**High availability**» → Multi-AZ, Auto Scaling
- «**Disaster recovery**» → copias de seguridad, multi-región
- «**Durable**» → S3 (once nueves)

### Seguridad
- «**Encrypt**» → KMS, SSL/TLS
- «**Least privilege**» → políticas y roles de IAM
- «**Audit**» → CloudTrail, Config

### Operaciones
- «**Least operational overhead**» → servicios administrados, sin servidor
- «**Automate**» → Lambda, EventBridge, Step Functions
- «**No infrastructure**» → sin servidor (Lambda, Fargate, Aurora Serverless)

## Recordatorios finales
- 🎯 **Lee la pregunta dos veces** antes de responder
- 🎯 **Elimina primero las respuestas obviamente incorrectas**
- 🎯 **Busca palabras clave** (coste, rendimiento, seguridad)
- 🎯 **No pienses demasiado**: no es una pregunta trampa
- 🎯 **Las buenas prácticas de AWS** suelen ganar
- 🎯 **Administrado > autoadministrado** cuando tengas dudas
- 🎯 **Multi-AZ > una sola AZ** para producción
- 🎯 **Revisa las preguntas marcadas** al final

## ¡Buena suerte! 🍀
**¡Puedes hacerlo!** Confía en tu preparación y mantén la calma. 💪

---

> **Nota de revisión:** la retención de copias de seguridad automatizadas de RDS se indica aquí como 1-35 días; en Amazon RDS el valor configurable es 0-35 días (0 desactiva las copias automatizadas). Se conserva la cifra original.

> **Nota de revisión:** las 256.000 IOPS de io2 corresponden al máximo de io2 Block Express; los volúmenes io2 estándar tienen un máximo inferior. Se conserva la cifra original.
