# 12: Patrones de arquitectura - Aprendizaje ultrarrápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## Marco de AWS Well-Architected (6 pilares)

### 1. Excelencia operativa
- **Ejecutar y monitorizar** sistemas
- **IaC**: CloudFormation, CDK
- **Automatizar**: canalizaciones CI/CD
- **Cambios frecuentes y pequeños**: reducir el riesgo
- **Aprender de los fallos**: análisis posteriores a incidentes
- **Runbooks y playbooks**: documentar procedimientos

### 2. Seguridad
- **Identidad**: IAM, mínimo privilegio
- **Detección**: CloudTrail, GuardDuty, Config
- **Protección**: cifrado (en reposo, en tránsito)
- **Protección de la infraestructura**: VPC, grupos de seguridad, NACL
- **Protección de datos**: versionado, MFA Delete, copias de seguridad

### 3. Fiabilidad
- **Recuperarse de fallos**: Auto Scaling, Multi-AZ
- **Probar la recuperación**: simular fallos
- **Escalado automático**: gestionar los cambios de demanda
- **Gestionar la capacidad**: dimensionar los recursos adecuadamente
- **Principios de diseño**: sistemas distribuidos, degradación gradual

### 4. Eficiencia del rendimiento
- **Usar los recursos adecuados**: tipos de instancia, almacenamiento
- **Monitorizar el rendimiento**: CloudWatch
- **Experimentar**: probar distintas configuraciones
- **Presencia global**: despliegue en varias regiones
- **Sin servidor**: Lambda, Fargate (sin gestión de servidores)

### 5. Optimización de costes
- **Pagar por lo que se usa**: detener los recursos no utilizados
- **Reserved/Savings Plans**: comprometerse para obtener descuentos
- **Dimensionamiento adecuado**: ajustar los recursos a la carga de trabajo
- **Monitorizar costes**: Cost Explorer, Budgets
- **Medir la eficiencia**: coste por transacción

### 6. Sostenibilidad
- **Minimizar el impacto ambiental**
- **Usar servicios administrados**: mayor utilización
- **Reducir recursos inactivos**: Auto Scaling
- **Optimizar regiones**: menor huella de carbono

## Arquitectura multicapa

### Aplicación web de 3 capas
```
Usuarios → CloudFront → Route 53
  ↓
ALB (subred pública)
  ↓
Grupo de Auto Scaling de EC2 (subred privada)
  ↓
RDS Multi-AZ (subred privada)
```

**Componentes**:
- **Presentación**: CloudFront, Route 53, ALB
- **Aplicación**: EC2 Auto Scaling (subredes privadas)
- **Datos**: RDS Multi-AZ (subredes privadas)

**Características**:
- ✅ Alta disponibilidad (Multi-AZ)
- ✅ Escalabilidad (Auto Scaling)
- ✅ Seguridad (subredes privadas, SG)
- ✅ Rendimiento (CDN CloudFront)

## Arquitectura sin servidor

### Aplicación web sin servidor
```
Usuarios → CloudFront + S3 (estático)
  ↓
API Gateway
  ↓
Lambda
  ↓
DynamoDB
```

**Beneficios**:
- ✅ Sin gestión de servidores
- ✅ Escalado automático
- ✅ Pago por uso
- ✅ Alta disponibilidad (integrada)

**Casos de uso**: aplicaciones web, backends móviles, API

## Arquitectura basada en eventos

### Patrón 1: S3 → Lambda
```
S3 (carga de archivos) → Lambda (procesamiento) → DynamoDB/S3
```
**Caso de uso**: procesamiento de imágenes, ETL

### Patrón 2: fan-out de SNS
```
Aplicación → Tema SNS → [SQS 1, SQS 2, Lambda]
```
**Caso de uso**: procesamiento en paralelo, varios consumidores

### Patrón 3: EventBridge
```
Servicio de AWS → EventBridge → [Lambda, Step Functions, SQS]
```
**Caso de uso**: automatización basada en eventos

## Patrones de alta disponibilidad

### Despliegue Multi-AZ
- **RDS Multi-AZ**: conmutación por error automática
- **ELB**: distribuir entre AZ
- **Auto Scaling**: lanzar en varias AZ
- **S3**: 11 nueves de durabilidad, replicación automática

### Despliegue en varias regiones
- **Route 53**: política de enrutamiento de conmutación por error
- **Global Accelerator**: IP anycast
- **DynamoDB Global Tables**: replicación en varias regiones
- **Aurora Global Database**: retardo de replicación < 1 s
- **CloudFront**: ubicaciones de borde en todo el mundo

## Patrones de recuperación ante desastres

### 1. Copia de seguridad y restauración (la más barata y lenta)
- Copias de seguridad en S3/Glacier
- **RTO/RPO**: horas o días
- **Coste**: bajo

### 2. Pilot Light (servicios principales siempre activos)
- Configuración mínima siempre en ejecución
- **RTO**: decenas de minutos
- **Coste**: bajo-medio

### 3. Warm Standby (versión reducida)
- En ejecución, pero con capacidad mínima
- **RTO**: minutos
- **Coste**: medio

### 4. Multisitio (activo-activo completo)
- Capacidad completa en varias regiones
- **RTO**: en tiempo real
- **Coste**: alto

## Patrones de desacoplamiento

### Patrón de cola SQS
```
Productor → Cola SQS → Consumidor (Auto Scaling)
```
**Beneficios**: asíncrono, desacoplamiento, escalado independiente

### Patrón de equilibrador de carga
```
Usuarios → ALB → Grupos de destino (EC2, Lambda, IP)
```
**Beneficios**: distribuir la carga, comprobaciones de estado

## Patrones de caché

### Capa 1: CloudFront (borde)
- Cachear contenido estático en ubicaciones de borde
- **TTL**: 24 horas predeterminado
- **Caso de uso**: usuarios globales, activos estáticos

### Capa 2: ElastiCache (aplicación)
- Cachear consultas a la base de datos
- Latencia **submilisegundo**
- **Caso de uso**: lecturas frecuentes de la base de datos

### Capa 3: DAX (DynamoDB)
- Caché en memoria para DynamoDB
- Latencia de **microsegundos**
- **Caso de uso**: cargas de trabajo con muchas lecturas en DynamoDB

## Patrones de microservicios

### Basado en contenedores
```
ALB → ECS Fargate (descubrimiento de servicios)
  ↓
DynamoDB / RDS
```

### Sin servidor
```
API Gateway → Funciones Lambda → DynamoDB
```

**Beneficios**: escalado, despliegue y desarrollo independientes

## Patrones de seguridad

### Defensa en profundidad
```
CloudFront (WAF) → ALB (SG) → Subred privada (NACL) → EC2 (SG) → Datos (cifrado)
```

**Capas**:
1. **Borde**: CloudFront, WAF, Shield
2. **Red**: VPC, NACL, grupos de seguridad
3. **Aplicación**: IAM, cifrado
4. **Datos**: cifrado en reposo/en tránsito

## Escenarios del mundo real

### Escenario 1: sitio de comercio electrónico
- **Frontend**: CloudFront + S3 (estático)
- **API**: API Gateway + Lambda
- **Base de datos**: DynamoDB (productos), RDS (pedidos)
- **Búsqueda**: OpenSearch
- **Caché**: ElastiCache

### Escenario 2: streaming de vídeo
- **Almacenamiento**: S3
- **CDN**: CloudFront
- **Transcodificación**: MediaConvert o Lambda
- **Autenticación**: Cognito
- **URL firmadas**: restringir el acceso

### Escenario 3: canalización de big data
- **Ingesta**: Kinesis Data Streams
- **Procesamiento**: Lambda o Kinesis Analytics
- **Almacenamiento**: S3 (lago de datos)
- **Consulta**: Athena
- **Visualización**: QuickSight

## Consejos rápidos para el examen
- **3 capas**: capas de presentación, aplicación y datos
- **Sin servidor**: Lambda + API Gateway + DynamoDB
- **Alta disponibilidad**: Multi-AZ + Auto Scaling + ELB
- **DR**: copia de seguridad (la más barata) → multisitio (la más rápida)
- **Desacoplamiento**: usar SQS, SNS, EventBridge
- **Caché**: CloudFront (borde) → ElastiCache (aplicación) → DAX (DynamoDB)
- **Seguridad**: defensa en profundidad, varias capas
- **Microservicios**: ECS/EKS o Lambda
- **Coste**: Reserved/Savings Plans, dimensionamiento adecuado, monitorización
- **Rendimiento**: recursos adecuados, CDN, caché
- **Leer el escenario con atención**: ¡adaptar el patrón a los requisitos!

---

> **Nota de revisión:** la fuente de este resumen indica para Pilot Light un RTO de decenas de minutos, mientras que el README y FAST-LEARN indican un RTO de horas; se conserva el valor original de este archivo.
