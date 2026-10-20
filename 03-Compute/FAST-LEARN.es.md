# ⚡ Aprendizaje rápido - Servicios de computación

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)
>
> **Tiempo para completar**: 60-90 minutos | **Ponderación en el examen**: ~20-25 %

## 🎯 Conceptos imprescindibles (5 minutos)

### Selector de servicios de computación
```
¿NECESITA VM? → EC2
¿NECESITA SIN SERVIDOR? → Lambda
¿NECESITA CONTENEDORES? → ECS/EKS/Fargate
¿NECESITA PAAS? → Elastic Beanstalk
¿NECESITA ESCALADO AUTOMÁTICO? → Auto Scaling Group
¿NECESITA EQUILIBRIO DE CARGA? → ALB/NLB/GWLB
```

**Regla mnemotécnica**: «VeLoCiraptor Eats Lamb» = VM, Lambda, Containers, Elastic Beanstalk, Auto Scale, Load Balance (máquinas virtuales, Lambda, contenedores, Elastic Beanstalk, escalado automático y equilibrio de carga)

## 📊 Tablas de referencia rápida

### Tipos de instancia EC2 (CRAM-FACTS-PIG)
| Familia | Nombre | Caso de uso | Ejemplo |
|--------|------|----------|---------|
| **C** | Compute | Uso intensivo de CPU | Procesamiento por lotes, juegos |
| **R** | RAM | Uso intensivo de memoria | Bases de datos, caché |
| **M** | Medium | Uso general | Servidores web, aplicaciones |
| **T** | Tiny/Turbo | Rendimiento ampliable | Desarrollo/pruebas, tráfico bajo |
| **P/G** | GPU | Gráficos/ML | Aprendizaje automático, renderizado |
| **I/D/H** | I/O | Uso intensivo de almacenamiento | Bases de datos, almacenes de datos |

**Formato**: `t3.medium` = Familia(t) + Generación(3) + Tamaño(medium)

### Modelos de precios de EC2 (OSRSD)
| Modelo | Descuento | Compromiso | Caso de uso | Interrupción |
|-------|----------|----------|----------|--------------|
| **O**n-Demand (bajo demanda) | 0 % | Ninguno | Corto plazo, imprevisible | No |
| **S**pot | Hasta 90 % | Ninguno | Tolerante a fallos | SÍ (aviso de 2 min) |
| **R**eserved (reservadas) | Hasta 72 % | 1-3 años | Estado estable | No |
| **S**avings Plans | Hasta 66 % | 1-3 años | Flexible | No |
| **D**edicated (dedicadas) | 0 % | Ninguno/1-3 años | Cumplimiento, licencias | No |

## 🔥 Temas frecuentes del examen

### 1. Selección de equilibrador de carga (¡crítico!)
| Tipo | Capa | Protocolo | Caso de uso | Características clave |
|------|-------|----------|----------|--------------|
| **ALB** | 7 | HTTP/HTTPS | Microservicios, contenedores | Enrutamiento por ruta/host, destinos Lambda |
| **NLB** | 4 | TCP/UDP/TLS | Rendimiento extremo | IP estática, millones de solicitudes/s |
| **GWLB** | 3 | IP | Dispositivos de seguridad | Firewalls, IDS/IPS |
| **CLB** | 4 y 7 | HTTP/TCP | Legado (evitar) | Obsoleto |

**Regla mnemotécnica**: «ALN your Goals» = ALB (aplicaciones), NLB (red), GWLB (puerta de enlace)

### 2. Políticas de Auto Scaling
```
1. TARGET TRACKING (más común)
   └── "Mantener la CPU al 50 %"
   
2. STEP SCALING
   └── CPU 60-70 % → +1 instancia
   └── CPU 70-80 % → +2 instancias
   
3. SCHEDULED SCALING
   └── "Añadir 10 instancias a las 8:00 cada día"
   
4. PREDICTIVE SCALING
   └── Previsión basada en ML
```

**Consejo para el examen**: Target Tracking = configúrelo y olvídese (lo más sencillo)

### 3. Grupos de colocación
| Tipo | Colocación | AZ | Caso de uso | Rendimiento máximo |
|------|-----------|-----|----------|-----------------|
| **Cluster** | Mismo rack | Única | HPC, baja latencia | 10 Gbps |
| **Spread** | Racks distintos | Múltiples | Instancias críticas | 7 por AZ (límite) |
| **Partition** | Racks distintos | Múltiples | Aplicaciones distribuidas (Hadoop) | Varias particiones |

**Regla mnemotécnica**: «CSP» = Cluster (velocidad), Spread (seguridad), Partition (partes)

### 4. Conceptos esenciales de Lambda
```
TIEMPO MÁXIMO DE EJECUCIÓN: 15 minutos
MEMORIA MÁXIMA: 10.240 MB (10 GB)
ALMACENAMIENTO /tmp MÁXIMO: 10 GB
TAMAÑO MÁXIMO DEL PAQUETE DE DESPLIEGUE: 50 MB (comprimido), 250 MB (descomprimido)
EJECUCIONES SIMULTÁNEAS: 1000 (predeterminado, se puede aumentar)
```

**Precios**: pago por solicitud + duración (GB-segundos)

## 💡 Escenarios habituales del examen

### Escenario 1: Optimización de costos
**P**: una base de datos se ejecuta 24/7; ¿cómo reducir los costos?
**✅ RESPUESTA**: instancias reservadas (compromiso de 1-3 años)

### Escenario 2: Gestionar tráfico variable
**P**: el tráfico aumenta de forma imprevisible; necesita escalar
**✅ RESPUESTA**: grupo de Auto Scaling con una política de Target Tracking

### Escenario 3: Se requiere rendimiento extremo
**P**: se necesitan millones de solicitudes/s y una IP estática
**✅ RESPUESTA**: Network Load Balancer (NLB)

### Escenario 4: Enrutamiento de microservicios
**P**: enrutar /api a los servidores de API y /images a los servidores de imágenes
**✅ RESPUESTA**: Application Load Balancer con enrutamiento basado en rutas

### Escenario 5: Tareas cortas, sin servidores
**P**: procesar imágenes al cargarse; ejecución < 5 min
**✅ RESPUESTA**: Lambda activada por un evento de S3

### Escenario 6: Interrupción de trabajos por lotes aceptable
**P**: procesamiento por lotes; puede reiniciarse si se interrumpe
**✅ RESPUESTA**: instancias Spot (hasta un 90 % más baratas)

### Escenario 7: Clúster HPC de baja latencia
**P**: computación de alto rendimiento; se necesita la menor latencia posible
**✅ RESPUESTA**: grupo de colocación Cluster

## 🎓 Consejos para aprender rápido

### Datos de usuario de EC2 frente a metadatos
```
DATOS DE USUARIO (bootstrap)
└── Scripts que se ejecutan al lanzar la instancia
└── http://169.254.169.254/latest/user-data

METADATOS (información de la instancia)
└── Información de la instancia, IP, grupos de seguridad
└── http://169.254.169.254/latest/meta-data
```

### Conceptos clave de Auto Scaling
- **Mín**: instancias mínimas (siempre en ejecución)
- **Deseado**: objetivo actual
- **Máx**: instancias máximas (límite de costos)
- **Cooldown**: período de espera (300 s predeterminados)
- **Health Check**: estado de EC2 o estado del ELB

### Matriz de características de los equilibradores de carga
| Característica | ALB | NLB | GWLB |
|---------|-----|-----|------|
| Enrutamiento por ruta | ✅ | ❌ | ❌ |
| Enrutamiento por host | ✅ | ❌ | ❌ |
| Destinos Lambda | ✅ | ❌ | ❌ |
| IP estática | ❌ | ✅ | ❌ |
| PrivateLink | ❌ | ✅ | ✅ |
| Equilibrio de carga entre zonas | ✅ (siempre) | ❌ (opcional) | ✅ |

## 📝 Datos rápidos

### Tipos de instancias reservadas
1. **Standard** (estándar): 72 % de descuento, no se puede cambiar la familia de instancias
2. **Convertible**: 66 % de descuento, se puede cambiar la familia de instancias
3. **Scheduled** (programadas): para horarios predecibles

### Tipos de Savings Plans
1. **Compute**: el más flexible (EC2, Lambda, Fargate)
2. **EC2**: menos flexible (familia de instancias específica)
3. **SageMaker**: solo cargas de trabajo de ML

### Selección rápida de servicios de contenedores
| Servicio | Administración | Caso de uso |
|---------|------------|----------|
| **ECS** | Nativo de AWS | Contenedores solo para AWS |
| **EKS** | Kubernetes | Compatibilidad con K8s |
| **Fargate** | Sin servidor | Sin administración de servidores |

**Regla mnemotécnica**: ECS = Easy, EKS = Kubernetes, Fargate = Forget servers (ECS = fácil, EKS = Kubernetes, Fargate = olvídese de los servidores)

### Activadores de Lambda (habituales)
- API Gateway (API REST)
- Eventos de S3 (carga/eliminación)
- DynamoDB Streams
- CloudWatch Events/EventBridge
- Colas de SQS
- Temas de SNS
- Destinos de ALB

## 🚀 Repaso maestro de 5 minutos

### El árbol de decisión de computación
```
1. ¿Necesita servidores?
   NO → Lambda (si < 15 min) o Fargate
   SÍ → Continuar
   
2. ¿Estado estable 24/7?
   SÍ → Instancias reservadas
   NO → Continuar
   
3. ¿Puede tolerar interrupciones?
   SÍ → Instancias Spot
   NO → Bajo demanda
   
4. ¿Necesita equilibrio de carga?
   HTTP/HTTPS → ALB
   TCP/rendimiento extremo → NLB
   Dispositivos de seguridad → GWLB
```

### Prácticas recomendadas de Auto Scaling
✅ Usar Target Tracking (lo más sencillo)
✅ Varias AZ para alta disponibilidad
✅ Usar comprobaciones de estado del ELB (mejores que las de EC2)
✅ Establecer un período de enfriamiento adecuado
✅ Supervisar con CloudWatch

### Errores habituales que debe evitar
❌ Usar bajo demanda para cargas de trabajo estables (use reservadas)
❌ No usar Auto Scaling para cargas variables
❌ Despliegue en una sola AZ (sin alta disponibilidad)
❌ Usar ALB para TCP/UDP (use NLB)
❌ Olvidar que Spot puede interrumpirse
❌ Usar Lambda para tareas de larga duración (15 min máximo)

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)

1. ¿Tiempo máximo de Lambda? __
2. ¿Mejor equilibrador de carga para microservicios? __
3. ¿Modelo de precios más barato para cargas tolerantes a fallos? __
4. ¿Máximo de instancias por AZ en un grupo de colocación Spread? __
5. ¿Qué equilibrador de carga tiene IP estática? __
6. ¿Período de enfriamiento predeterminado de Auto Scaling? __
7. ¿Qué capa es ALB? __
8. ¿Se pueden interrumpir las instancias reservadas? __

---

### Instance Store frente a EBS
```
INSTANCE STORE (efímero)
├── Conectado físicamente
├── Muy rápido
├── Los datos se pierden al detener o terminar
└── Uso: datos temporales, caché

EBS (persistente)
├── Conectado por red
├── Rápido
├── Los datos persisten
└── Uso: base de datos, sistema operativo, datos permanentes
```

### Referencia rápida de tipos de volumen EBS
| Tipo | IOPS | Rendimiento | Caso de uso |
|------|------|------------|----------|
| gp3/gp2 | 16.000 | 1.000 MB/s | Uso general (arranque) |
| io2/io1 | 64.000+ | 1.000 MB/s | Bases de datos, crítico |
| st1 | 500 | 500 MB/s | Big data, registros |
| sc1 | 250 | 250 MB/s | Datos fríos |

## ⏱️ Próximos pasos
- Tiempo dedicado: ~60-90 min
- Práctica: lanzar EC2, crear un ASG y configurar un ALB
- Preparado para: preguntas de práctica de computación
- Continuar con: [Módulo 04 - Almacenamiento](../04-Storage/FAST-LEARN.md)

---

**Respuestas rápidas**:
1) 15 minutos
2) ALB (Application Load Balancer)
3) Instancias Spot (hasta un 90 % más baratas)
4) 7 instancias
5) NLB (Network Load Balancer)
6) 300 segundos
7) Capa 7 (aplicación)
8) No

---

> **Nota de revisión (tipos de instancia):** la mnemotecnia «CRAM-FACTS-PIG» no coincide letra por letra con las familias de la tabla: faltan A (ARM) y F (FPGA), y se agrupan P/G e I/D/H. La guía Ultra-Fast usa una lista más completa (CRAMFGPDI). Se ha conservado el original.

> **Nota de revisión (EBS):** la fila «gp3/gp2» mezcla los límites de dos tipos de volumen. gp3 alcanza 16.000 IOPS y 1.000 MB/s, pero gp2 alcanza 16.000 IOPS y solo 250 MB/s de rendimiento máximo. Se ha conservado la tabla original.
