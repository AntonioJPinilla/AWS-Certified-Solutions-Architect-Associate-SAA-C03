# Módulo 03: Servicios de computación

> 🌐 **Idioma:** Español | [English version](README.md)

## 📚 Descripción general

Servicios de computación de AWS para el examen SAA-C03: EC2, Lambda, contenedores, Auto Scaling y equilibradores de carga.

**Ponderación en el examen**: ~20-25 %

---

## 🎯 Servicios clave

1. **Amazon EC2** - Servidores virtuales
2. **AWS Lambda** - Funciones sin servidor
3. **Auto Scaling** - Gestión automática de capacidad
4. **Elastic Load Balancing** - Distribución del tráfico
5. **ECS/EKS/Fargate** - Servicios de contenedores
6. **Elastic Beanstalk** - Despliegue PaaS

---

## 1. Amazon EC2

### Tipos de instancia (CRAM FACTS)
- **C** - Optimizadas para computación
- **R** - Optimizadas para memoria (RAM)
- **M** - Uso general (Medium)
- **T** - Rendimiento ampliable (burstable)
- **I/D/H** - Optimizadas para almacenamiento

### Modelos de precios
| Modelo | Descuento | Caso de uso |
|-------|----------|----------|
| Bajo demanda (On-Demand) | Ninguno | Corto plazo, imprevisible |
| Reservadas (1-3 años) | Hasta 72 % | Estado estable |
| Savings Plans | Hasta 66 % | Compromiso flexible |
| Spot | Hasta 90 % | Cargas de trabajo tolerantes a fallos |
| Dedicadas | Ninguno | Cumplimiento, licencias |

### Grupos de colocación
- **Cluster** (clúster): baja latencia, misma AZ
- **Spread** (dispersión): máximo 7 por AZ, aplicaciones críticas
- **Partition** (partición): aplicaciones distribuidas (Hadoop, Kafka)

---

## 2. Auto Scaling

### Políticas de escalado
1. **Target Tracking** (seguimiento del objetivo): mantener una métrica (p. ej., CPU al 50 %)
2. **Step Scaling** (escalado por pasos): añadir o quitar instancias según alarmas
3. **Scheduled** (programado): escalado basado en tiempo
4. **Predictive** (predictivo): previsión basada en ML

### Conceptos clave
- Capacidad mínima, deseada y máxima
- Comprobaciones de estado
- Ganchos de ciclo de vida
- Períodos de enfriamiento (300 s predeterminados)

---

## 3. Elastic Load Balancing

| Tipo | Capa | Caso de uso | Características |
|------|-------|----------|----------|
| ALB | 7 (HTTP/HTTPS) | Microservicios, contenedores | Enrutamiento por ruta/host, destinos Lambda |
| NLB | 4 (TCP/UDP) | Rendimiento extremo | IP estática, millones de solicitudes/s |
| GWLB | 3 (red) | Dispositivos virtuales | Firewalls, IDS |
| CLB | 4 y 7 | Legado | No recomendado |

### Características
- Comprobaciones de estado
- Sesiones persistentes
- Equilibrio de carga entre zonas de disponibilidad
- Terminación SSL/TLS

---

## 4. AWS Lambda

### Límites
- Ejecución máxima: **15 minutos**
- Memoria: 128 MB - 10 GB
- Almacenamiento /tmp: 512 MB - 10 GB
- Ejecuciones simultáneas: 1000 (predeterminado)

### Tipos de invocación
1. **Síncrona**: API Gateway, CLI
2. **Asíncrona**: S3, SNS, EventBridge
3. **Asignación de origen de eventos**: SQS, Kinesis, DynamoDB Streams

### Precios
- $0.20 por 1 M de solicitudes
- $0.00001667 por GB-segundo

---

## 5. Servicios de contenedores

### ECS (Elastic Container Service)
**Tipos de lanzamiento:**
- **EC2**: usted administra las instancias
- **Fargate**: sin servidor, AWS administra

**Componentes:**
- Definición de tarea
- Tarea
- Servicio
- Clúster

### EKS (Elastic Kubernetes Service)
- Kubernetes administrado
- Compatible con Kubernetes estándar
- Costo de $0.10 por hora por clúster

### Fargate
- Contenedores sin servidor
- Funciona con ECS y EKS
- Pago por tarea

---

## 6. Otros servicios

### Elastic Beanstalk (PaaS)
- Despliegue de código; AWS gestiona la infraestructura
- Compatible con: Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker
- Incluye escalado automático y equilibrio de carga

### AWS Batch
- Computación por lotes administrada
- Aprovisionamiento automático de recursos
- Usa instancias Spot para ahorrar costos

### Lightsail
- VPS sencillo
- Precio mensual fijo
- Plantillas preconfiguradas

---

## 🎯 Consejos para el examen

### Árbol de decisión
```
¿Necesita computación?
├─ ¿Ejecutar código sin servidores? → Lambda
├─ ¿Contenedores?
│  ├─ ¿Sin administrar servidores? → Fargate
│  ├─ ¿Con Kubernetes? → EKS
│  └─ ¿Orquestación de AWS? → ECS
├─ ¿Solo desplegar código? → Elastic Beanstalk
└─ ¿Control total? → EC2
```

### Escenarios habituales
- **Carga de trabajo variable** → Auto Scaling + Spot
- **Redes de menor latencia** → Grupo de colocación Cluster
- **Enrutamiento basado en contenido** → ALB
- **Millones de solicitudes/s, IP estática** → NLB
- **Carga de trabajo estable de 3 años** → Instancias reservadas
- **Trabajo por lotes tolerante a fallos** → Instancias Spot
- **Ejecutar código ante eventos** → Lambda
- **Contenedores sin servidor** → Fargate

### Puntos clave
- EC2 Instance Store = efímero (se pierde al detener)
- EBS = almacenamiento en bloque persistente (específico de la AZ)
- Instancias T = CPU ampliable
- Instancias Spot = aviso de 2 minutos antes de la terminación
- Lambda máximo = 15 minutos
- ALB = capa 7, enrutamiento por contenido
- NLB = capa 4, rendimiento extremo
- Auto Scaling garantiza la capacidad mínima y máxima

---

**Tiempo estimado de estudio**: 8-10 horas  
**Dificultad**: ⭐⭐⭐

[⬅️ Anterior: IAM](../02-IAM/README.md) | [Siguiente: Almacenamiento ➡️](../04-Storage/README.md) | [📚 Principal](../README.md)

---

> **Nota de revisión:** el epígrafe «Instance Types (CRAM FACTS)» no se corresponde con las familias enumeradas: la lista contiene C, R, M, T e I/D/H, mientras que la mnemotecnia sugiere un conjunto más amplio. Las guías Fast-Learn y Ultra-Fast del módulo usan listas y siglas distintas (CRAM-FACTS-PIG y CRAMFGPDI). Se ha conservado el texto original; para el examen conviene estudiar las familias por su nombre completo y no solo por la sigla.
