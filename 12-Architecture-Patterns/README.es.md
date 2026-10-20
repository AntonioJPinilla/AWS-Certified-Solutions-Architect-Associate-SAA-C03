# Módulo 12: Patrones de arquitectura

> 🌐 **Idioma:** Español | [English version](README.md)

## Descripción general
Este módulo abarca los patrones de arquitectura y los principios de diseño habituales en AWS que son esenciales para el examen Solutions Architect.

## Objetivos de aprendizaje
- Diseñar arquitecturas multicapa
- Implementar arquitecturas sin servidor
- Crear sistemas basados en eventos
- Diseñar para alta disponibilidad y recuperación ante desastres
- Optimizar arquitecturas para coste y rendimiento

---

## 1. Revisión del Marco de AWS Well-Architected

### Los seis pilares

1. **Excelencia operativa**: ejecutar y monitorizar sistemas
2. **Seguridad**: proteger datos y sistemas
3. **Fiabilidad**: recuperarse de fallos y satisfacer la demanda
4. **Eficiencia del rendimiento**: utilizar los recursos de forma eficiente
5. **Optimización de costes**: evitar costes innecesarios
6. **Sostenibilidad**: minimizar el impacto ambiental

### Principios de diseño
- **Dejar de adivinar la capacidad**: escalado automático
- **Probar a escala de producción**: la nube lo hace asequible
- **Automatizar**: IaC, CI/CD
- **Permitir arquitecturas evolutivas**: adaptarse a los cambios
- **Guiar las arquitecturas con datos**: métricas de CloudWatch
- **Mejorar mediante game days**: simular fallos

---

## 2. Patrón de arquitectura multicapa

### Arquitectura clásica de tres capas

```
┌─────────────────────────────────────────────┐
│              Usuarios / Internet            │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│       Capa de presentación (web)            │
│  CloudFront → Route 53 → ALB → EC2/ECS      │
│          Grupo de Auto Scaling              │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│       Capa de aplicación (lógica)           │
│         ALB → EC2/ECS/Lambda                │
│          Grupo de Auto Scaling              │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│        Capa de datos (base de datos)        │
│     RDS Multi-AZ / Aurora / DynamoDB        │
│           ElastiCache (caché)               │
│              S3 (almacenamiento)            │
└─────────────────────────────────────────────┘
```

### Componentes clave
- **Route 53**: DNS y comprobaciones de estado
- **CloudFront**: CDN para contenido estático
- **ALB**: equilibrio de carga de capa 7
- **EC2 Auto Scaling**: escalado horizontal
- **Despliegue Multi-AZ**: alta disponibilidad
- **RDS con réplicas de lectura**: escalado de la base de datos
- **ElastiCache**: reducir la carga de la base de datos

### Buenas prácticas
- ✅ Desplegar en varias zonas de disponibilidad
- ✅ Usar Auto Scaling para la elasticidad
- ✅ Implementar capas de caché
- ✅ Separar presentación, lógica y datos
- ✅ Usar servicios administrados cuando sea posible

---

## 3. Patrón de arquitectura sin servidor

### Aplicación web sin servidor

```
┌─────────────────────────────────────────────┐
│                  Usuarios                   │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│    CloudFront + S3 (sitio web estático)     │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│    API Gateway (API REST/WebSocket)         │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│       Funciones Lambda (computación)        │
└────┬──────────────────────────────────┬─────┘
     │                                  │
┌────▼──────────────┐         ┌─────────▼─────┐
│  DynamoDB         │         │  Bucket S3    │
│  (base de datos   │         │ (almacén)     │
│   NoSQL)          │         │               │
└───────────────────┘         └───────────────┘
```

### Componentes sin servidor
- **S3**: alojar el sitio web estático
- **CloudFront**: CDN global
- **API Gateway**: puntos de conexión de API REST
- **Lambda**: computación sin servidor
- **DynamoDB**: base de datos NoSQL
- **Cognito**: autenticación de usuarios
- **Step Functions**: orquestación

### Beneficios
- ✅ Sin gestión de servidores
- ✅ Escalado automático
- ✅ Pago por uso
- ✅ Alta disponibilidad integrada
- ✅ Menor sobrecarga operativa

### Casos de uso
- Aplicaciones web
- Backends móviles
- Backends de API
- Procesamiento de archivos en tiempo real
- Procesamiento de flujos

---

## 4. Arquitectura basada en eventos

### Patrón basado en eventos

```
┌──────────────┐
│  Productores │ (S3, DynamoDB, IoT, aplicaciones personalizadas)
└──────┬───────┘
       │
┌──────▼───────────────────────────────────────┐
│       Bus de eventos / cola / flujo          │
│   EventBridge / SNS / SQS / Kinesis          │
└──────┬───────────────────────────────────────┘
       │
┌──────▼───────┐
│ Consumidores │ (Lambda, ECS, EC2, SQS)
└──────────────┘
```

### Orígenes de eventos
- **Eventos de S3**: objeto creado o eliminado
- **DynamoDB Streams**: modificaciones de tablas
- **Kinesis**: flujos de datos en tiempo real
- **SNS**: mensajería de publicación/suscripción
- **SQS**: cola de mensajes
- **EventBridge**: bus de eventos para servicios de AWS, SaaS y aplicaciones personalizadas

### Patrones

**Patrón de publicación/suscripción (SNS)**
- El publicador envía un mensaje a un tema
- Varios suscriptores reciben el mensaje
- Patrón de distribución fan-out

**Patrón de cola (SQS)**
- El productor envía mensajes a una cola
- El consumidor sondea y procesa
- Desacoplamiento y almacenamiento en búfer

**Patrón de flujo (Kinesis)**
- Transmisión de datos en tiempo real
- Varios consumidores leen el mismo flujo
- Procesamiento ordenado por partición

### Beneficios
- ✅ Acoplamiento débil
- ✅ Escalabilidad
- ✅ Resiliencia
- ✅ Flexibilidad
- ✅ Procesamiento en tiempo real

---

## 5. Arquitectura de microservicios

### Microservicios en AWS

```
┌─────────────────────────────────────────────┐
│              API Gateway                    │
└──┬──────┬──────┬──────┬──────┬─────────────┘
   │      │      │      │      │
   ▼      ▼      ▼      ▼      ▼
┌───────┐┌───────┐┌───────┐┌───────┐┌───────┐
│Usuario││Pedido ││  Pago ││Inven. ││Envío  │
│Serv.  ││Serv.  ││Serv.  ││Serv.  ││Serv.  │
│Lambda ││ECS    ││Lambda ││ECS    ││Lambda │
└──┬────┘└──┬────┘└──┬────┘└──┬────┘└──┬────┘
   │        │        │        │        │
   ▼        ▼        ▼        ▼        ▼
┌───────┐┌───────┐┌───────┐┌───────┐┌───────┐
│Dynamo ││RDS    ││Dynamo ││RDS    ││S3     │
│DB     ││Aurora ││DB     ││Aurora ││       │
└───────┘└───────┘└───────┘└───────┘└───────┘
```

### Herramientas para microservicios
- **Computación**: Lambda, ECS, EKS
- **Gestión de API**: API Gateway, ALB
- **Descubrimiento de servicios**: AWS Cloud Map, ECS Service Discovery
- **Comunicación**: SQS, SNS, EventBridge
- **Orquestación**: Step Functions
- **Monitorización**: CloudWatch, X-Ray

### Beneficios
- ✅ Despliegue independiente
- ✅ Diversidad tecnológica
- ✅ Aislamiento de fallos
- ✅ Escalabilidad por servicio
- ✅ Autonomía de equipos

---

## 6. Patrones de alta disponibilidad

### Despliegue Multi-AZ

**Activo-Activo**
```
Región: us-east-1
┌─────────────────────────────────────────────┐
│          Route 53 (ponderado)               │
└──────────────┬─────────────┬────────────────┘
               │             │
    ┌──────────▼──────┐  ┌──▼─────────────┐
    │   AZ-1a         │  │   AZ-1b        │
    │   ALB           │  │   ALB          │
    │   Flota EC2     │  │   Flota EC2    │
    │   RDS principal │  │  RDS en espera │
    └─────────────────┘  └────────────────┘
```

**Activo-Pasivo**
```
Región primaria: us-east-1        Región en espera: us-west-2
┌─────────────────────┐         ┌─────────────────────┐
│  Route 53 Failover  │         │   Route 53 Failover │
│     (Primaria)      │         │    (Secundaria)     │
│  ┌──────────────┐   │         │  ┌──────────────┐   │
│  │   ALB + EC2  │   │         │  │   ALB + EC2  │   │
│  │   RDS        │───┼────────▶│  │  RDS réplica │   │
│  └──────────────┘   │         │  └──────────────┘   │
└─────────────────────┘         └─────────────────────┘
          (Activa)                     (En espera)
```

### Componentes para alta disponibilidad
- **Varias AZ**: conmutación por error automática
- **Auto Scaling**: reemplazar instancias en mal estado
- **Elastic Load Balancing**: distribuir el tráfico
- **Route 53**: conmutación por error basada en DNS
- **RDS Multi-AZ**: conmutación por error de la base de datos
- **S3**: 99,999999999 % de durabilidad
- **Alarmas de CloudWatch**: recuperación automatizada

---

## 7. Estrategias de recuperación ante desastres

### Estrategias de DR (RPO/RTO)

**Copia de seguridad y restauración** (la más barata y lenta)
- **RPO**: horas
- **RTO**: horas o días
- Copias de seguridad en S3 y restauración cuando sea necesario
- Uso: aplicaciones no críticas

**Pilot Light** (servicios principales siempre en ejecución)
- **RPO**: minutos
- **RTO**: horas
- Versión mínima en ejecución (por ejemplo, replicación de base de datos)
- Escalar cuando ocurra un desastre

**Warm Standby** (versión reducida en ejecución)
- **RPO**: segundos
- **RTO**: minutos
- Totalmente funcional pero a menor escala
- Escalar cuando ocurra un desastre

**Activo-Activo multisitio** (la más cara y rápida)
- **RPO**: casi cero
- **RTO**: casi cero
- Producción completa en varias regiones
- Route 53 distribuye el tráfico

### Herramientas de DR
- **AWS Backup**: copia de seguridad centralizada
- **Replicación entre regiones de S3**: replicación de datos
- **RDS Read Replicas**: replicación de base de datos (se pueden promover)
- **Aurora Global Database**: retardo inferior a 1 segundo
- **DynamoDB Global Tables**: activo-activo en varias regiones
- **Route 53**: conmutación por error de DNS
- **CloudFormation**: infraestructura como código para un despliegue rápido

---

## 8. Estrategias de caché

### Capas de caché

```
Solicitud del usuario
    ↓
┌─────────────────┐
│   CloudFront    │ (caché en el borde)
└────────┬────────┘
         ↓
┌─────────────────┐
│   API Gateway   │ (caché de API)
└────────┬────────┘
         ↓
┌─────────────────┐
│   Aplicación    │
└────────┬────────┘
         ↓
┌─────────────────┐
│  ElastiCache/   │ (caché de base de datos)
│     DAX         │
└────────┬────────┘
         ↓
┌─────────────────┐
│   Base de datos │
└─────────────────┘
```

### Buenas prácticas de caché
- ✅ Cachear en varias capas
- ✅ Establecer TTL adecuados
- ✅ Implementar la invalidación de caché
- ✅ Usar el patrón cache-aside
- ✅ Monitorizar las tasas de acierto de caché

---

## 9. Patrones de optimización de costes

### Estrategias

**Dimensionamiento adecuado (right sizing)**
- Usar métricas de CloudWatch
- Elegir tipos de instancia adecuados
- Usar AWS Compute Optimizer

**Capacidad reservada**
- Instancias reservadas (1-3 años)
- Savings Plans
- Capacidad reservada para RDS, ElastiCache, etc.

**Instancias Spot**
- Para cargas de trabajo tolerantes a fallos
- Procesamiento por lotes, big data
- Pueden ahorrar hasta un 90 %

**Auto Scaling**
- Reducir la capacidad fuera de las horas punta
- Escalado programado
- Seguimiento de objetivos

**Optimización del almacenamiento**
- Políticas de ciclo de vida de S3
- Optimización de volúmenes de EBS
- Eliminar las instantáneas no utilizadas
- Usar S3 Intelligent-Tiering

**Sin servidor**
- Pago por uso
- Sin costes de capacidad inactiva
- Lambda, DynamoDB On-Demand, Fargate

### Monitorización de costes
- AWS Cost Explorer
- AWS Budgets
- Etiquetas de asignación de costes
- Comprobaciones de costes de Trusted Advisor

---

## 10. Patrones de seguridad

### Defensa en profundidad

```
┌─────────────────────────────────────────────┐
│       Borde: WAF, Shield, CloudFront        │
├─────────────────────────────────────────────┤
│       Red: NACL, grupos de seguridad        │
├─────────────────────────────────────────────┤
│       Aplicación: IAM, Cognito              │
├─────────────────────────────────────────────┤
│   Datos: KMS, cifrado en reposo/tránsito    │
└─────────────────────────────────────────────┘
```

### Principios de seguridad
- **Mínimo privilegio**: políticas de IAM
- **Cifrado**: en reposo y en tránsito
- **Aislamiento de red**: subredes privadas, VPC
- **Monitorización**: CloudTrail, GuardDuty, Config
- **Respuesta automatizada**: EventBridge + Lambda

---

## Escenarios prácticos

### Escenario 1: aplicación web con mucho tráfico
**Requisitos**: gestionar millones de usuarios en todo el mundo, latencia inferior a 100 ms

**Solución**:
- CloudFront para CDN global
- Route 53 con enrutamiento basado en latencia
- Despliegue en varias regiones con ALB
- Aurora Global Database
- ElastiCache para caché
- Auto Scaling para computación

### Escenario 2: procesamiento por lotes optimizado en costes
**Requisitos**: procesar grandes conjuntos de datos durante la noche, sensible a los costes

**Solución**:
- Instancias Spot para computación (hasta un 90 % de ahorro)
- S3 para almacenamiento de datos (ciclo de vida a Glacier)
- Lambda para la orquestación de trabajos
- Step Functions para el flujo de trabajo
- CloudWatch Events para la programación

### Escenario 3: base de datos de alta disponibilidad
**Requisitos**: pérdida de datos cero, RTO < 1 min

**Solución**:
- Aurora con Multi-AZ
- Réplicas de lectura de Aurora en varias regiones
- Enrutamiento de conmutación por error de Route 53
- Copias de seguridad automatizadas con PITR
- Promoción de réplicas entre regiones para DR

### Escenario 4: API sin servidor
**Requisitos**: tráfico impredecible, pago por uso

**Solución**:
- API Gateway para la gestión de API
- Lambda para computación
- DynamoDB para base de datos
- Cognito para autenticación
- CloudWatch para monitorización
- X-Ray para trazabilidad

---

## Antipatrones que hay que evitar

❌ **Punto único de fallo**: desplegar siempre en varias AZ  
❌ **Escalado manual**: usar Auto Scaling en su lugar  
❌ **Arquitectura monolítica**: dividir en microservicios  
❌ **Ignorar la seguridad**: implementar defensa en profundidad  
❌ **Sobreaprovisionamiento**: usar Auto Scaling y dimensionamiento adecuado  
❌ **Sin monitorización**: implementar monitorización integral  
❌ **Acoplamiento fuerte**: usar colas y arquitectura basada en eventos  
❌ **Sin recuperación ante desastres**: implementar la estrategia de DR adecuada  

---

## Decisiones clave de arquitectura

### Elección de computación
- **EC2**: control total, requisitos específicos de SO
- **Lambda**: sin servidor, basado en eventos, < 15 min
- **ECS/EKS**: contenedores, microservicios
- **Fargate**: contenedores sin servidor

### Elección de base de datos
- **RDS/Aurora**: relacional, transacciones ACID
- **DynamoDB**: NoSQL, alto rendimiento, sin servidor
- **ElastiCache**: caché en memoria
- **Redshift**: almacén de datos, analítica

### Elección de almacenamiento
- **S3**: almacenamiento de objetos, contenido estático
- **EBS**: almacenamiento en bloques para EC2
- **EFS**: almacenamiento de archivos compartido entre instancias
- **FSx**: sistemas de archivos especializados (Windows, Lustre)

### Elección de integración
- **Síncrona**: API Gateway, ALB
- **Asíncrona**: SQS, SNS, EventBridge
- **Streaming**: Kinesis, MSK

---

## Puntos clave

✅ Diseñar para el fallo (asumir que todo falla)  
✅ Implementar elasticidad (escalado automático)  
✅ Desacoplar componentes (usar colas, arquitectura basada en eventos)  
✅ Usar servicios administrados (reducir la sobrecarga operativa)  
✅ Optimizar costes (dimensionamiento adecuado, escalado automático, instancias Spot)  
✅ Proteger cada capa (defensa en profundidad)  
✅ Monitorizar todo (CloudWatch, X-Ray)  
✅ Automatizar la recuperación (arquitecturas autorreparables)  
✅ Diseñar para escala global (varias regiones, CloudFront)  
✅ Pensar en cloud-native (aprovechar los servicios de AWS)  

---

## Recursos adicionales

- [Centro de arquitectura de AWS](https://aws.amazon.com/architecture/)
- [AWS Well-Architected Tool](https://aws.amazon.com/well-architected-tool/)
- [Arquitecturas de referencia de AWS](https://aws.amazon.com/architecture/reference-architecture-diagrams/)
- [AWS This Is My Architecture](https://aws.amazon.com/this-is-my-architecture/)

---

**Módulo anterior**: [Módulo 11: Analítica](../11-Analytics/README.es.md)  
**Módulo siguiente**: [Módulo 13: Optimización de costes](../13-Cost-Optimization/README.md)

---

> **Nota de revisión:** en el diagrama de tres capas y en el de ULTRA-FAST-LEARN, CloudFront aparece antes de Route 53, mientras que FAST-LEARN muestra el orden Route 53 → CloudFront; el flujo habitual es Usuarios → Route 53 → CloudFront. Además, el diagrama «Activo-Activo» etiqueta una instancia RDS «en espera», que en una instancia RDS Multi-AZ estándar no atiende lecturas y no forma parte de un despliegue activo-activo. Por último, el escenario 3 exige pérdida de datos cero, pero las réplicas de Aurora entre regiones replican de forma asíncrona; se conservan los enunciados originales. También se señala que CloudWatch Events aparece con su nombre anterior; ha evolucionado a Amazon EventBridge.
