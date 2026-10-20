# Servicios de computación: preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales** del examen de certificación de AWS.

## Preguntas con formato de examen (SAA-C03)

---

### Pregunta 1
Una empresa necesita ejecutar un trabajo de procesamiento por lotes que tolere interrupciones y minimice los costos. ¿Qué modelo de precios de EC2 debería utilizarse?

A. Instancias bajo demanda  
B. Instancias reservadas  
C. Instancias Spot  
D. Hosts dedicados  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Las instancias Spot ofrecen hasta un 90 % de descuento en comparación con las instancias bajo demanda
- Se pueden interrumpir con un aviso de 2 minutos cuando AWS necesita capacidad
- Son perfectas para cargas de trabajo tolerantes a fallos y flexibles
- **Casos de uso ideales**: trabajos por lotes, análisis de datos, procesamiento de imágenes, CI/CD
- Opción A: las instancias bajo demanda son las más caras
- Opción B: las reservadas requieren un compromiso de 1-3 años
- Opción D: los hosts dedicados son los más caros y se usan por cumplimiento

**Puntos clave**:
- Spot = la opción más barata, pero puede interrumpirse
- Mejor para: cargas de trabajo sin estado, tolerantes a fallos y flexibles

**Referencias:** Modelos de precios de EC2, instancias Spot
</details>

---

### Pregunta 2
Una aplicación experimenta picos de tráfico predecibles todos los lunes a las 9:00. ¿Cuál es el enfoque de Auto Scaling MÁS eficiente en costos?

A. Escalado por seguimiento del objetivo  
B. Escalado simple  
C. Escalado por pasos  
D. Escalado programado  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: D**

**Explicación:**
- El escalado programado escala según una programación predefinida
- Es perfecto para patrones de tráfico predecibles
- Escala antes de que se produzca el pico de tráfico (proactivo)
- Es la opción más eficiente en costos para patrones conocidos

**Ejemplo de programación**:
```bash
aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name my-asg \
  --scheduled-action-name monday-morning-scale \
  --recurrence "0 8 * * MON" \
  --desired-capacity 10
```

- Opción A: el seguimiento del objetivo es reactivo; escala después de que cambie la métrica
- Opciones B/C: el escalado por pasos y el simple son reactivos
- **Programado = proactivo; Target/Step/Simple = reactivos**

**Referencias:** Políticas de Auto Scaling, escalado programado
</details>

---

### Pregunta 3
Una aplicación web requiere alta disponibilidad en varias zonas de disponibilidad y distribución automática del tráfico. ¿Qué equilibrador de carga debería utilizarse para tráfico HTTP/HTTPS con enrutamiento avanzado?

A. Classic Load Balancer  
B. Application Load Balancer  
C. Network Load Balancer  
D. Gateway Load Balancer  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Application Load Balancer (ALB)** opera en la capa 7 (HTTP/HTTPS)
- Enrutamiento avanzado: basado en rutas, hosts y encabezados
- Compatibilidad con WebSocket y HTTP/2
- Es perfecto para aplicaciones web modernas

**Características de ALB**:
- Enrutamiento basado en rutas: `/api/*` → servidores de API, `/images/*` → servidores de imágenes
- Enrutamiento basado en hosts: `api.example.com` frente a `www.example.com`
- Enrutamiento por cadena de consulta/encabezado
- Respuesta fija, redirecciones
- Integración con AWS WAF
- Autenticación (OIDC, Cognito)

**Comparación de equilibradores de carga**:
- **CLB**: legado, capas 4/7, básico
- **ALB**: capa 7, HTTP/HTTPS, enrutamiento avanzado
- **NLB**: capa 4, TCP/UDP, rendimiento ultralto, IP estática
- **GLB**: capa 3, dispositivos virtuales de terceros

**Referencias:** Application Load Balancer, tipos de ELB
</details>

---

### Pregunta 4
Una aplicación de microservicios necesita un equilibrador de carga capaz de gestionar millones de solicitudes por segundo con latencia ultrabaja y direcciones IP estáticas. ¿Qué equilibrador de carga debería utilizarse?

A. Application Load Balancer  
B. Network Load Balancer  
C. Classic Load Balancer  
D. CloudFront  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Network Load Balancer (NLB)** opera en la capa 4 (TCP/UDP/TLS)
- Gestiona millones de solicitudes por segundo
- Latencia ultrabaja (microsegundos)
- Direcciones IP estáticas (una por AZ)
- Conserva la dirección IP de origen

**Casos de uso de NLB**:
- Requisitos de rendimiento extremo
- Necesidad de IP estática o elástica (lista blanca en firewalls)
- Tráfico TCP/UDP
- Puntos de enlace de PrivateLink
- Servidores de juegos, IoT, aplicaciones en tiempo real

**NLB frente a ALB**:
- **NLB**: capa 4, más rápido, IP estática, TCP/UDP
- **ALB**: capa 7, enrutamiento avanzado, HTTP/HTTPS

**Referencias:** Network Load Balancer, capa 4 frente a capa 7
</details>

---

### Pregunta 5
Una empresa quiere ejecutar código en respuesta a eventos sin administrar servidores. El código debe ejecutarse solo cuando se active y escalar automáticamente. ¿Qué servicio debería utilizarse?

A. Amazon EC2 con Auto Scaling  
B. AWS Lambda  
C. Amazon ECS  
D. AWS Elastic Beanstalk  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS Lambda** es un servicio de computación sin servidor
- Ejecución basada en eventos
- Escalado automático (de 1 a miles de ejecuciones simultáneas)
- Pago solo por el tiempo de computación (por milisegundo)
- Sin administración de servidores

**Características de Lambda**:
- **Tiempo máximo de ejecución**: 15 minutos
- **Memoria**: 128 MB a 10.240 MB
- **Paquete de despliegue**: 50 MB (comprimido), 250 MB (descomprimido)
- **Ejecuciones simultáneas**: 1000 (predeterminado, se puede aumentar)
- **Facturación**: por solicitud + tiempo de computación (GB-segundos)

**Activadores de Lambda**:
- API Gateway (API REST)
- Eventos de S3
- DynamoDB Streams
- EventBridge (programado o basado en eventos)
- SNS, SQS
- Kinesis

**Referencias:** AWS Lambda, computación sin servidor
</details>

---

### Pregunta 6
Una aplicación que se ejecuta en instancias EC2 experimenta tráfico variable y necesita mantener una utilización media de CPU del 50 %. ¿Qué política de Auto Scaling debería configurarse?

A. Escalado simple  
B. Escalado por pasos  
C. Escalado por seguimiento del objetivo  
D. Escalado predictivo  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **El escalado por seguimiento del objetivo** ajusta automáticamente la capacidad para mantener la métrica objetivo
- Especifique un valor objetivo (p. ej., CPU al 50 %); Auto Scaling hace el resto
- Es el más fácil de configurar y administrar
- Crea y administra las alarmas de CloudWatch automáticamente

**Ejemplo de configuración**:
```json
{
  "TargetValue": 50.0,
  "PredefinedMetricSpecification": {
    "PredefinedMetricType": "ASGAverageCPUUtilization"
  }
}
```

**Métricas predefinidas**:
- `ASGAverageCPUUtilization`
- `ASGAverageNetworkIn`
- `ASGAverageNetworkOut`
- `ALBRequestCountPerTarget`

**Tipos de políticas de escalado**:
- **Target Tracking**: mantener un valor de métrica específico (LO MÁS FÁCIL)
- **Step**: añadir o quitar capacidad según umbrales de alarmas de CloudWatch
- **Simple**: un único ajuste de escalado (legado)
- **Predictive**: previsión basada en ML

**Referencias:** Escalado por seguimiento del objetivo, políticas de Auto Scaling
</details>

---

### Pregunta 7
Una empresa necesita ejecutar contenedores Docker sin administrar instancias EC2. ¿Qué servicio debería utilizarse?

A. Amazon ECS con el tipo de lanzamiento EC2  
B. Amazon ECS con el tipo de lanzamiento Fargate  
C. Amazon EKS  
D. AWS Elastic Beanstalk  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS Fargate** es una plataforma de contenedores sin servidor
- No requiere administración de instancias EC2
- Pague por los recursos de vCPU y memoria utilizados
- Funciona con ECS y EKS

**Opciones de servicios de contenedores**:

| Servicio | Descripción | Administración |
|---------|-------------|------------|
| **ECS + EC2** | Orquestación de contenedores en EC2 | Administrar instancias |
| **ECS + Fargate** | Contenedores sin servidor | Sin administración de instancias |
| **EKS + EC2** | Kubernetes en EC2 | Administrar instancias + K8s |
| **EKS + Fargate** | Kubernetes sin servidor | Sin administración de instancias |

**Ventajas de Fargate**:
- Sin aprovisionamiento ni escalado de instancias
- Sin parchear ni proteger instancias
- Pago por tarea
- Operaciones más sencillas

**Cuándo usar Fargate frente a EC2**:
- **Fargate**: simplicidad y menor sobrecarga operativa
- **EC2**: necesidad de tipos de instancia específicos, GPU o optimización de costos para cargas de trabajo sostenidas

**Referencias:** AWS Fargate, Amazon ECS
</details>

---

### Pregunta 8
Una instancia EC2 necesita conectividad de baja latencia y alto caudal con otras instancias del mismo clúster. ¿Qué grupo de colocación debería utilizarse?

A. Grupo de colocación Cluster  
B. Grupo de colocación Spread  
C. Grupo de colocación Partition  
D. No se necesita ningún grupo de colocación  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- **El grupo de colocación Cluster** coloca las instancias cerca unas de otras en una única AZ
- Red de baja latencia (10 Gbps entre instancias)
- Alto caudal y redes mejoradas
- Todas las instancias están en el mismo rack o en proximidad física

**Tipos de grupos de colocación**:

| Tipo | Propósito | AZ | Máximo de instancias |
|------|---------|----|----|
| **Cluster** | Baja latencia, alto caudal | Una sola AZ | Limitado por el tipo de instancia |
| **Spread** | Reducir fallos correlacionados | Varias AZ | 7 por AZ |
| **Partition** | Cargas distribuidas grandes | Varias AZ | 7 particiones por AZ |

**Casos de uso**:
- **Cluster**: HPC, big data, aplicaciones de baja latencia
- **Spread**: aplicaciones críticas (cada instancia en un rack separado)
- **Partition**: Hadoop, Cassandra, Kafka (partición = rack)

**Limitaciones**:
- Cluster: solo una AZ
- Spread: máximo 7 instancias por AZ
- No se admiten todos los tipos de instancia

**Referencias:** Grupos de colocación de EC2
</details>

---

### Pregunta 9
Una empresa quiere desplegar una aplicación web con escalado automático, equilibrio de carga y supervisión del estado sin administrar la infraestructura. ¿Qué servicio debería utilizarse?

A. AWS Lambda  
B. Amazon EC2 con Auto Scaling  
C. AWS Elastic Beanstalk  
D. Amazon Lightsail  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **AWS Elastic Beanstalk** es PaaS (Platform as a Service)
- Cargue el código y Beanstalk gestiona el despliegue
- Aprovisionamiento automático: EC2, ALB, Auto Scaling, RDS, supervisión
- Varias plataformas: Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker

**Características de Elastic Beanstalk**:
- Aprovisionamiento automático de capacidad
- Equilibrio de carga
- Auto Scaling
- Supervisión del estado
- Actualizaciones de plataforma
- Conserva el control total sobre los recursos (no está totalmente abstraído)

**Opciones de despliegue**:
- **Todo a la vez**: la más rápida, con tiempo de inactividad
- **Por lotes**: lotes parciales, capacidad reducida
- **Por lotes con lote adicional**: mantiene la capacidad completa
- **Inmutable**: nuevas instancias, la más segura
- **Azul/verde**: manual mediante el intercambio de URL

**Beanstalk frente a otras opciones**:
- **Lambda**: funciones, no aplicaciones completas
- **EC2 + Auto Scaling**: configuración más manual
- **Lightsail**: más sencillo, menos escalable

**Referencias:** AWS Elastic Beanstalk, PaaS
</details>

---

### Pregunta 10
Una aplicación requiere una reserva de capacidad garantizada para instancias EC2 en una zona de disponibilidad específica sin compromiso a largo plazo. ¿Qué opción debería utilizarse?

A. Instancias reservadas  
B. Savings Plans  
C. Reservas de capacidad bajo demanda  
D. Instancias Spot  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Las reservas de capacidad bajo demanda (On-Demand Capacity Reservations)** reservan capacidad en una AZ específica
- Sin compromiso a largo plazo (se pueden cancelar en cualquier momento)
- Se cobran a tarifas bajo demanda se usen o no
- Garantizan la disponibilidad de capacidad cuando se necesita

**Comparación de opciones de capacidad**:

| Opción | Compromiso | Descuento | Garantía de capacidad |
|--------|------------|----------|-------------------|
| **Bajo demanda** | Ninguno | Ninguno | No |
| **Reservadas** | 1-3 años | Hasta 72 % | Sí (regional o zonal) |
| **Savings Plans** | 1-3 años | Hasta 66 % | No |
| **Reservas de capacidad** | Ninguno | Ninguno | Sí (zonal) |
| **Spot** | Ninguno | Hasta 90 % | No (puede interrumpirse) |

**Caso de uso**:
- Recuperación de desastres (reservar capacidad sin ejecutarla siempre)
- Eventos críticos para el negocio (Black Friday)
- Requisitos normativos o de cumplimiento

**Optimización de costos**: combinar una reserva de capacidad con un Savings Plan

**Referencias:** Reservas de capacidad bajo demanda
</details>

---

### Pregunta 11
Una función Lambda agota el tiempo de espera a los 3 segundos al procesar archivos grandes. ¿Qué debería cambiarse?

A. Aumentar la asignación de memoria de Lambda  
B. Aumentar la configuración de tiempo de espera de Lambda  
C. Usar capas de Lambda  
D. Cambiar a EC2  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- El tiempo de espera predeterminado de Lambda es de 3 segundos
- Se puede aumentar hasta 15 minutos (900 segundos)
- La configuración del tiempo de espera es independiente de la memoria

**Configuración de Lambda**:
- **Memoria**: 128 MB a 10.240 MB (10 GB)
- **Tiempo de espera**: 1 segundo a 900 segundos (15 minutos)
- **La CPU escala con la memoria** (1.792 MB = 1 vCPU)
- **Almacenamiento efímero (/tmp)**: 512 MB a 10.240 MB

**Ajuste del rendimiento**:
1. Aumentar el tiempo de espera para tareas de larga duración
2. Aumentar la memoria si el problema es de CPU (la CPU escala con la memoria)
3. Optimizar el código
4. Usar patrones asíncronos para tareas muy largas

**Cuándo NO es adecuado usar Lambda**:
- Tareas de más de 15 minutos
- Necesidad de GPU
- Aplicaciones con estado
- Requisitos de latencia en tiempo real (inicios en frío)

**Referencias:** Configuración de Lambda, límites de Lambda
</details>

---

### Pregunta 12
Una empresa quiere ejecutar instancias EC2 en servidores físicos dedicados por requisitos de cumplimiento. ¿Qué opción debería utilizarse?

A. Instancias dedicadas  
B. Hosts dedicados  
C. Instancias reservadas  
D. Instancias Spot  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Los hosts dedicados**: servidor físico dedicado a su uso
- Visibilidad de sockets, núcleos e ID del host
- Compatibilidad con BYOL (Bring Your Own License): Windows Server, SQL Server
- Cumplen requisitos de cumplimiento
- Es la opción más cara

**Instancias dedicadas frente a hosts dedicados**:

| Característica | Instancias dedicadas | Hosts dedicados |
|---------|-------------------|----------------|
| **Aislamiento** | A nivel de instancia | Servidor físico |
| **Visibilidad** | Sin visibilidad del hardware | Visibilidad de sockets/núcleos |
| **BYOL** | No compatible | Compatible |
| **Colocación** | Automática | Control de la colocación |
| **Facturación** | Por instancia | Por host |
| **Caso de uso** | Cumplimiento (requisito flexible) | BYOL, cumplimiento (estricto) |

**Casos de uso de hosts dedicados**:
- Licencias de software vinculadas al servidor
- Cumplimiento normativo
- Seguimiento del uso del host físico

**Referencias:** Hosts dedicados, instancias dedicadas, BYOL
</details>

---

### Pregunta 13
Un grupo de Auto Scaling tiene 10 instancias. Un administrador termina manualmente 3 instancias. ¿Qué ocurre a continuación?

A. Auto Scaling termina 3 instancias más  
B. Auto Scaling lanza 3 instancias nuevas  
C. Auto Scaling no hace nada  
D. Auto Scaling envía una alerta  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Auto Scaling mantiene la capacidad deseada
- Si se terminan instancias (manual o automáticamente), el ASG las reemplaza
- Garantiza que se mantenga el número deseado

**Configuración del grupo de Auto Scaling**:
- **Mínimo**: número mínimo de instancias
- **Deseado**: número objetivo de instancias
- **Máximo**: número máximo de instancias

**Actividades de escalado**:
- Escalado horizontal (scale out): lanzar instancias (deseado < actual)
- Escalado de reducción (scale in): terminar instancias (deseado > actual)
- Reemplazar instancias no saludables: terminar y reemplazar
- Reequilibrar entre AZ

**Protección de instancias**:
- Se puede habilitar la protección frente a la reducción en instancias específicas
- Evita que Auto Scaling termine las instancias protegidas
- La terminación manual sigue funcionando

**Referencias:** Grupos de Auto Scaling, capacidad deseada
</details>

---

### Pregunta 14
Una aplicación de procesamiento por lotes usa funciones Lambda, pero necesita coordinar varios pasos con gestión de errores y reintentos. ¿Qué servicio debería utilizarse?

A. Amazon SQS  
B. Amazon SNS  
C. AWS Step Functions  
D. Amazon EventBridge  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **AWS Step Functions** orquesta flujos de trabajo sin servidor
- Coordina varias funciones Lambda
- Gestión de errores, reintentos y ejecución paralela integrados
- Diseñador visual de flujos de trabajo

**Características de Step Functions**:
- **Máquina de estados**: definir el flujo de trabajo como estados
- **Gestión de errores**: capturar errores, lógica de reintentos
- **Ejecución paralela**: ejecutar pasos de forma concurrente
- **Estados de espera**: retrasos entre pasos
- **Estados de elección**: lógica condicional
- **Estados Map**: iterar sobre arrays

**Tipos de flujo de trabajo**:
- **Standard**: de larga duración (hasta 1 año), ejecución exactamente una vez
- **Express**: de corta duración (5 min), al menos una vez, alta frecuencia

**Casos de uso**:
- Canalizaciones ETL
- Procesamiento de pedidos
- Procesamiento de vídeo
- Flujos de trabajo de aprendizaje automático

**Step Functions frente a alternativas**:
- **SQS**: cola de mensajes, sin orquestación
- **SNS**: mensajería de publicación/suscripción, sin orquestación
- **EventBridge**: enrutamiento de eventos, flujos de trabajo más sencillos

**Referencias:** AWS Step Functions, orquestación sin servidor
</details>

---

### Pregunta 15
Una aplicación necesita un rendimiento constante con una CPU de referencia y la capacidad de aumentar por encima de esa referencia cuando sea necesario. ¿Qué tipo de instancia EC2 debería utilizarse?

A. M5 (uso general)  
B. C5 (optimizada para computación)  
C. T3 (rendimiento ampliable)  
D. R5 (optimizada para memoria)  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Las instancias T3/T4g** son instancias de rendimiento ampliable
- Rendimiento de CPU de referencia con un sistema de créditos
- Acumulan créditos de CPU cuando están por debajo de la referencia
- Aumentan por encima de la referencia usando créditos
- Son eficientes en costos para cargas de trabajo variables

**Créditos de CPU de T3**:
- El rendimiento de referencia depende del tamaño de la instancia
- Se ganan créditos cuando la CPU < referencia
- Se gastan créditos cuando la CPU > referencia
- **Modo ilimitado**: permite aumentar más allá de los créditos (cargos adicionales)

**Tipos de instancia T3**:
- t3.nano: 5 % de referencia
- t3.micro: 10 % de referencia
- t3.small: 20 % de referencia
- t3.medium: 20 % de referencia
- t3.large: 30 % de referencia

**Casos de uso**:
- Servidores web, desarrollo/pruebas
- Bases de datos pequeñas
- Repositorios de código
- Microservicios

**Cuándo NO usar T3**:
- Uso sostenido y alto de CPU
- Necesidades de alto rendimiento predecibles
- Usar C5/M5 para rendimiento sostenido

**Referencias:** Instancias T3, rendimiento ampliable, créditos de CPU
</details>

---

### Pregunta 16
Una empresa quiere desplegar aplicaciones en contenedores con Kubernetes sin administrar el plano de control. ¿Qué servicio debería utilizarse?

A. Amazon ECS  
B. Amazon EKS  
C. AWS Fargate  
D. AWS Elastic Beanstalk  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Amazon EKS** (Elastic Kubernetes Service) es Kubernetes administrado
- AWS administra el plano de control de Kubernetes
- Compatible con las herramientas estándar de Kubernetes (kubectl, Helm)
- Plano de control en varias AZ para alta disponibilidad

**Características de EKS**:
- Plano de control de K8s administrado (etcd, servidor de API)
- Actualizaciones y parches automáticos
- Integración con servicios de AWS (IAM, VPC, ALB, CloudWatch)
- Certificado por la CNCF (Kubernetes estándar)

**Opciones de nodos de trabajo de EKS**:
- **Nodos autoadministrados**: usted administra las instancias EC2
- **Grupos de nodos administrados**: AWS administra el ciclo de vida de EC2
- **Fargate**: sin servidor, sin administración de nodos

**ECS frente a EKS**:
- **ECS**: propietario de AWS, más sencillo, integración estrecha con AWS
- **EKS**: Kubernetes estándar, portátil, más complejo, experiencia previa en K8s

**Cuándo usar EKS**:
- Cargas de trabajo de Kubernetes existentes
- Experiencia en Kubernetes en el equipo
- Requisitos multicloud o híbridos
- Necesidad de herramientas estándar de Kubernetes

**Referencias:** Amazon EKS, Kubernetes en AWS
</details>

---

### Pregunta 17
Un grupo de Auto Scaling necesita asegurarse de que las instancias recién lanzadas estén listas para atender tráfico antes de recibir solicitudes. ¿Qué debería configurarse?

A. Comprobaciones de estado de EC2  
B. Comprobaciones de estado del ELB  
C. Período de gracia de la comprobación de estado de Auto Scaling  
D. Alarmas de CloudWatch  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **El período de gracia de la comprobación de estado** da tiempo a las instancias para arrancar y superar las comprobaciones
- Evita la terminación prematura durante la inicialización
- Valor predeterminado: 300 segundos (5 minutos)
- Debe ser mayor que el tiempo de arranque de la aplicación

**Comprobaciones de estado de Auto Scaling**:
- **Comprobación de estado de EC2**: la instancia está en ejecución (predeterminada)
- **Comprobación de estado del ELB**: la instancia supera las comprobaciones de estado del equilibrador de carga
- El período de gracia se aplica a ambos tipos

**Configuración recomendada**:
1. Establecer un período de gracia mayor que el tiempo de arranque de la aplicación
2. Habilitar las comprobaciones de estado del ELB
3. Configurar la comprobación de estado del ELB con el intervalo y el umbral adecuados

**Ejemplo**:
```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name my-asg \
  --health-check-type ELB \
  --health-check-grace-period 600  # 10 minutes
```

**Referencias:** Comprobaciones de estado de Auto Scaling, período de gracia
</details>

---

### Pregunta 18
Una empresa quiere migrar aplicaciones Windows mediante lift-and-shift a AWS sin refactorizar. ¿Qué opción de computación es MÁS adecuada?

A. AWS Lambda  
B. Amazon ECS  
C. Amazon EC2  
D. AWS Fargate  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Amazon EC2** para migraciones lift-and-shift
- Ejecutar Windows Server e instalar las aplicaciones tal cual
- Refactorización mínima
- Control total sobre el sistema operativo y la configuración

**Estrategias de migración (las 6 R)**:
1. **Rehost (lift-and-shift)**: mover tal cual a EC2
2. **Replatform (lift-tinker-shift)**: optimizaciones menores
3. **Repurchase**: pasar a SaaS
4. **Refactor/Re-architect**: rediseñar para la nube
5. **Retire**: desmantelar
6. **Retain**: mantener en las instalaciones

**Enfoque lift-and-shift**:
- Migración rápida
- Riesgo mínimo
- Se puede optimizar más adelante
- Usar AWS Application Migration Service (MGN)

**Otras opciones no adecuadas**:
- Lambda: requiere cambios en el código y está orientado a eventos
- ECS/Fargate: requiere contenedorización
- EC2 es la mejor opción para aplicaciones Windows «tal cual»

**Referencias:** Estrategias de migración, EC2 para Windows
</details>

---

### Pregunta 19
Una aplicación que se ejecuta en Lambda se invoca mediante eventos de S3. En horas punta se cargan miles de archivos simultáneamente. ¿Cómo debería gestionarlo Lambda?

A. Aumentar la memoria de Lambda  
B. Habilitar la concurrencia reservada de Lambda  
C. Lambda escala automáticamente de forma simultánea  
D. Usar Step Functions  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Lambda escala automáticamente para gestionar invocaciones simultáneas
- Cada evento de S3 activa una invocación de Lambda independiente
- Concurrencia predeterminada de la cuenta: 1000 (se puede solicitar un aumento)
- No se necesita configuración para el escalado básico

**Tipos de concurrencia de Lambda**:
- **Concurrencia de la cuenta**: total de ejecuciones simultáneas de todas las funciones (1000 predeterminadas)
- **Concurrencia reservada**: concurrencia dedicada para una función específica
- **Concurrencia aprovisionada**: instancias preinicializadas (reducen los inicios en frío)

**Cuándo usar concurrencia reservada**:
- Limitar la concurrencia de una función (evitar saturar sistemas posteriores)
- Garantizar concurrencia para funciones críticas
- Evitar que una función consuma toda la concurrencia de la cuenta

**Escenario de ejemplo**:
- Se cargan 1000 archivos en S3
- Lambda se invoca 1000 veces de forma simultánea (dentro de los límites de la cuenta)
- Si el límite de la cuenta es 1000, todas se ejecutan inmediatamente
- Si se supera el límite, algunas invocaciones se limitan (error 429)

**Referencias:** Concurrencia de Lambda, escalado automático
</details>

---

### Pregunta 20
Una aplicación web necesita mantener el estado de sesión. La aplicación se ejecuta en varias instancias EC2 detrás de un Application Load Balancer. ¿Cómo debería gestionarse el estado de sesión?

A. Almacenar los datos de sesión en el almacenamiento local de la instancia EC2  
B. Habilitar sesiones persistentes en ALB  
C. Almacenar los datos de sesión en Amazon ElastiCache o DynamoDB  
D. Usar NLB en lugar de ALB  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **El almacenamiento externo de sesiones** (ElastiCache/DynamoDB) es la práctica recomendada
- Las sesiones son accesibles desde cualquier instancia
- Sobreviven a los fallos de instancias
- Arquitectura verdaderamente sin estado

**Opciones de gestión de sesiones**:

| Opción | Ventajas | Inconvenientes |
|--------|------|------|
| **ElastiCache/DynamoDB** | Sin estado, escalable, resistente | Servicio adicional |
| **Sesiones persistentes** | Sencillo | Carga desigual, no resistente |
| **Almacenamiento local** | Rápido | Se pierde si falla la instancia |

**Por qué ElastiCache/DynamoDB es mejor**:
- ✅ Cualquier instancia puede atender cualquier solicitud
- ✅ Auto Scaling funciona correctamente
- ✅ El fallo de una instancia no pierde las sesiones
- ✅ Mejor distribución de la carga

**Problemas de las sesiones persistentes**:
- Utilización desigual de las instancias
- Las instancias nuevas no reciben tráfico inicialmente
- El fallo de una instancia implica perder las sesiones
- Usarlas solo si no es posible refactorizar

**Referencias:** Arquitectura sin estado, gestión de sesiones, ElastiCache
</details>

---

### Pregunta 21
Una empresa necesita ejecutar servicios de AWS en su propio centro de datos para cumplir estrictos requisitos de residencia de datos, manteniendo una experiencia de nube híbrida coherente. ¿Qué servicio de AWS debería utilizar?

A. AWS Outposts  
B. Amazon EC2 Dedicated Hosts  
C. AWS Snowball Edge  
D. AWS Direct Connect  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS Outposts lleva servicios, infraestructura y modelos operativos nativos de AWS a los centros de datos locales
- Proporciona una experiencia híbrida coherente
- Admite EC2, EBS, RDS, ECS, EKS, S3 y otros servicios
- Los hosts dedicados son para cumplimiento, no para nube híbrida
- Snowball Edge es para computación en el borde y transferencia de datos, no para ejecutar servicios completos de AWS
- Direct Connect es para conectividad de red, no para ejecutar servicios de AWS en las instalaciones

**Referencias:** AWS Outposts, nube híbrida
</details>

---

### Pregunta 22
Una organización de investigación necesita ejecutar trabajos por lotes a gran escala y de alto caudal en AWS con programación automática de trabajos y aprovisionamiento de recursos. ¿Qué servicio debería utilizar?

A. AWS Batch  
B. Amazon EC2 Auto Scaling  
C. AWS Lambda  
D. Amazon EMR  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS Batch es un servicio de computación por lotes totalmente administrado
- Aprovisiona automáticamente recursos de computación y programa trabajos
- Admite contenedores Docker y EC2/Spot/Fargate
- EC2 Auto Scaling escala instancias, pero no programa trabajos
- Lambda es para computación efímera orientada a eventos
- EMR es para procesamiento de big data, no para trabajos por lotes generales

**Referencias:** AWS Batch, computación por lotes
</details>

---

### Pregunta 23
Un equipo de desarrollo quiere compartir y desplegar aplicaciones sin servidor publicadas por AWS y terceros. ¿Qué servicio de AWS debería utilizar?

A. AWS Serverless Application Repository  
B. AWS Marketplace  
C. AWS Lambda Layers  
D. AWS CloudFormation StackSets  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS Serverless Application Repository es un repositorio administrado para aplicaciones sin servidor
- Permite compartir y desplegar aplicaciones basadas en Lambda
- Marketplace es para software comercial, no para aplicaciones sin servidor
- Lambda Layers es para compartir código, no aplicaciones completas
- CloudFormation StackSets es para despliegues en varias cuentas

**Referencias:** AWS Serverless Application Repository, despliegue sin servidor
</details>

---

### Pregunta 24
Una empresa quiere ejecutar cargas de trabajo de VMware en AWS con integración y administración fluidas mediante las herramientas de VMware que ya conoce. ¿Qué solución debería utilizar?

A. VMware Cloud on AWS  
B. AWS Outposts  
C. Amazon EC2 Dedicated Hosts  
D. AWS Snowball Edge  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- VMware Cloud on AWS integra VMware vSphere, NSX y vSAN con la infraestructura de AWS
- Permite una migración fluida y operaciones híbridas
- Lo administran conjuntamente AWS y VMware
- Outposts es para ejecutar servicios de AWS en las instalaciones
- Los hosts dedicados son para cumplimiento
- Snowball Edge es para computación en el borde

**Referencias:** VMware Cloud on AWS, VMware híbrido
</details>

---

### Pregunta 25
Una empresa global necesita desplegar servicios de computación y almacenamiento de AWS en el borde de las redes móviles para ofrecer aplicaciones de latencia ultrabaja. ¿Qué servicio de AWS debería utilizar?

A. AWS Wavelength  
B. AWS Outposts  
C. Amazon CloudFront  
D. AWS Direct Connect  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS Wavelength lleva los servicios de AWS al borde de las redes 5G
- Permite aplicaciones de latencia ultrabaja para dispositivos móviles y de borde
- Outposts es para centros de datos locales
- CloudFront es una CDN, no computación en el borde
- Direct Connect es para conectividad de red

**Referencias:** AWS Wavelength, computación en el borde
</details>

---

### Pregunta 26
Una empresa quiere ejecutar cargas de trabajo de Amazon ECS y EKS en su propia infraestructura fuera de AWS, administradas desde la consola de AWS. ¿Qué servicios debería utilizar?

A. Amazon ECS Anywhere y Amazon EKS Anywhere  
B. AWS Outposts  
C. AWS Fargate  
D. Amazon EC2 Dedicated Hosts  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- ECS Anywhere y EKS Anywhere extienden la orquestación de contenedores a la infraestructura local
- Se administran desde la consola de AWS
- Outposts es para ejecutar infraestructura de AWS en las instalaciones
- Fargate es para contenedores sin servidor en AWS
- Los hosts dedicados son para cumplimiento

**Referencias:** ECS Anywhere, EKS Anywhere, contenedores híbridos
</details>

---

### Pregunta 27
Un equipo necesita una base de datos administrada, escalable y compatible con Apache Cassandra para su aplicación. ¿Qué servicio de AWS debería utilizar?

A. Amazon Keyspaces  
B. Amazon DynamoDB  
C. Amazon RDS for PostgreSQL  
D. Amazon Aurora  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Amazon Keyspaces es una base de datos administrada compatible con Cassandra
- Admite Cassandra Query Language (CQL)
- DynamoDB es NoSQL, pero no es compatible con Cassandra
- RDS y Aurora son bases de datos relacionales

**Referencias:** Amazon Keyspaces, Cassandra administrado
</details>

---

### Pregunta 28
Una institución financiera necesita una base de datos de libro mayor totalmente administrada, inmutable y verificable criptográficamente. ¿Qué servicio de AWS debería utilizar?

A. Amazon QLDB  
B. Amazon Aurora  
C. Amazon RDS  
D. Amazon DynamoDB  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Amazon QLDB (Quantum Ledger Database) es una base de datos de libro mayor totalmente administrada
- Proporciona un registro de transacciones inmutable y verificable criptográficamente
- Aurora, RDS y DynamoDB no son bases de datos de libro mayor

**Referencias:** Amazon QLDB, base de datos de libro mayor
</details>

---

## Resumen

**Total de preguntas**: 28  
**Temas cubiertos**:
- Tipos de instancia y precios de EC2 (bajo demanda, reservadas, Spot, dedicadas)
- Auto Scaling (políticas, comprobaciones de estado, ciclo de vida)
- Elastic Load Balancing (ALB, NLB, CLB, GLB)
- AWS Lambda (configuración, límites, concurrencia)
- Servicios de contenedores (ECS, EKS, Fargate)
- Elastic Beanstalk (PaaS)
- Grupos de colocación
- Gestión de sesiones
- AWS Outposts
- AWS Batch
- AWS Serverless Application Repository
- VMware Cloud on AWS
- AWS Wavelength
- ECS Anywhere
- EKS Anywhere
- Amazon Keyspaces
- Amazon QLDB

**Consejos para el examen**:

**Precios de EC2**:
- **Spot**: la más barata (90 % de descuento), puede interrumpirse
- **Reservadas**: compromiso de 1-3 años, hasta 72 % de descuento
- **Savings Plans**: compromiso flexible, hasta 66 % de descuento
- **Bajo demanda**: sin compromiso, el precio más alto
- **Hosts dedicados**: BYOL, cumplimiento, los más caros

**Políticas de Auto Scaling**:
- **Target Tracking**: la más sencilla, mantener la métrica en el objetivo
- **Scheduled**: patrones predecibles
- **Step**: varios umbrales
- **Predictive**: previsión basada en ML

**Equilibradores de carga**:
- **ALB**: capa 7, HTTP/HTTPS, enrutamiento avanzado
- **NLB**: capa 4, rendimiento extremo, IP estática
- **CLB**: legado, básico
- **GLB**: capa 3, dispositivos virtuales

**Lambda**:
- Tiempo de espera máximo: 15 minutos
- Memoria: 128 MB - 10 GB
- La CPU escala con la memoria
- Escalado simultáneo automático

**Contenedores**:
- **ECS + EC2**: administrar instancias
- **ECS + Fargate**: contenedores sin servidor
- **EKS**: Kubernetes administrado

**Grupos de colocación**:
- **Cluster**: baja latencia, una sola AZ
- **Spread**: máxima disponibilidad, 7 por AZ
- **Partition**: aplicaciones distribuidas grandes

**Prácticas recomendadas**:
1. Usar roles de IAM para EC2 (no claves de acceso)
2. Almacenamiento externo de sesiones (ElastiCache/DynamoDB)
3. Varias AZ para alta disponibilidad
4. Dimensionar las instancias correctamente (usar métricas de CloudWatch)
5. Usar Spot para cargas tolerantes a fallos
6. Target Tracking para la mayoría de los escenarios de Auto Scaling

**Próximos pasos**:
- Practicar la identificación del modelo de precios correcto para cada escenario
- Entender cuándo usar cada tipo de equilibrador de carga
- Conocer las limitaciones de Lambda y cuándo usar alternativas
- Comparar ECS frente a EKS y Fargate frente a los tipos de lanzamiento EC2

---

> **Nota de revisión (pregunta 3):** la comparación de equilibradores usa «GLB» para el Gateway Load Balancer; la abreviatura oficial de AWS es **GWLB**. Se ha conservado «GLB» en el texto traducido para no alterar el original.

> **Nota de revisión (pregunta 10):** la tabla indica que las Reserved Instances garantizan capacidad «regional o zonal». Solo las Reserved Instances **zonales** reservan capacidad en una zona de disponibilidad concreta; las **regionales** aplican el descuento de facturación, pero no garantizan capacidad. La respuesta correcta sigue siendo C (On-Demand Capacity Reservations).

> **Nota de revisión (pregunta 13):** las desigualdades de la explicación están invertidas respecto al funcionamiento de Auto Scaling: el escalado horizontal (scale out) se produce cuando la capacidad deseada es **mayor** que la actual, y la reducción (scale in) cuando es **menor**. Se ha conservado el texto original.
