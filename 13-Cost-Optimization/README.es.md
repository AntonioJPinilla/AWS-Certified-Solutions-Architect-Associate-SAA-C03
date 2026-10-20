# Módulo 13: Optimización de costes

> 🌐 **Idioma:** Español | [English version](README.md)

## Descripción general
La optimización de costes es un aspecto crítico de la arquitectura cloud y un pilar clave del AWS Well-Architected Framework. Este módulo cubre los modelos de precios de AWS, las herramientas de gestión de costes y las estrategias para optimizar el gasto en AWS.

## Objetivos de aprendizaje
- Comprender los modelos de precios y las opciones de compra de AWS
- Usar AWS Cost Explorer para el análisis de costes
- Configurar presupuestos y alertas
- Implementar estrategias de optimización de costes
- Usar eficazmente las herramientas de gestión de costes de AWS
- Comprender AWS Free Tier

---

## 1. Fundamentos de precios de AWS

### Precios de pago por uso
- **Sin costes iniciales**: Paga solo por lo que usas
- **Sin compromisos mínimos**: Escala hacia arriba o hacia abajo libremente
- **Sin gastos de cancelación**: Deja de usar los servicios en cualquier momento

### Principios clave de precios

**1. Computación**
- Pago por tiempo de computación (por segundo o por hora)
- Dejas de pagar cuando detienes las instancias

**2. Almacenamiento**
- Pago por los datos almacenados (por GB)
- Las distintas clases de almacenamiento tienen precios diferentes

**3. Transferencia de datos**
- **Entrada**: Generalmente gratis
- **Salida**: Se aplican cargos (varía según el destino)
- **Entre servicios de AWS en la misma región**: A menudo gratis
- **Entre regiones**: Se aplican cargos

### AWS Free Tier

**Tres tipos:**

**1. Siempre gratis**
- Servicios que siempre son gratis dentro de unos límites
- Ejemplos:
  - **Lambda**: 1M solicitudes gratis/mes
  - **DynamoDB**: 25 GB de almacenamiento
  - **SNS**: 1M publicaciones/mes
  - **CloudWatch**: 10 métricas personalizadas

**2. 12 meses gratis**
- Gratis durante los primeros 12 meses tras crear la cuenta de AWS
- Ejemplos:
  - **EC2**: 750 horas/mes de t2.micro o t3.micro
  - **S3**: 5 GB de almacenamiento estándar
  - **RDS**: 750 horas/mes de db.t2.micro
  - **CloudFront**: 50 GB de transferencia de datos de salida

**3. Pruebas**
- Pruebas gratuitas a corto plazo para servicios específicos
- Ejemplos:
  - **SageMaker**: 250 horas/2 meses de t2.medium
  - **Redshift**: 750 horas/2 meses
  - **Inspector**: prueba de 90 días

### Coste total de propiedad (TCO)

**Costes en las instalaciones:**
- Hardware (servidores, almacenamiento, red)
- Licencias de software
- Costes del centro de datos (espacio, energía, refrigeración)
- Personal de TI (salario, formación)
- Mantenimiento y soporte

**Costes de AWS:**
- Computación, almacenamiento, red
- Costes locales reducidos o eliminados
- **TCO Calculator**: Compara los costes locales con los de AWS

---

## 2. Modelos de precios de EC2

### Descripción general de las opciones de compra

| Opción | Caso de uso | Descuento | Compromiso |
|--------|----------|----------|------------|
| **On-Demand** | Cargas a corto plazo, impredecibles | Ninguno | Ninguno |
| **Reserved** | Uso estable y predecible | Hasta 72 % | 1 o 3 años |
| **Savings Plans** | Uso flexible de computación | Hasta 72 % | 1 o 3 años |
| **Spot Instances** | Cargas tolerantes a fallos y flexibles | Hasta 90 % | Ninguno |
| **Dedicated Hosts** | Cumplimiento, licencias | Varía | 1 o 3 años (opcional) |
| **Dedicated Instances** | Aislamiento de hardware | Ligeramente superior | Ninguno |

---

### 2.1 Instancias On-Demand

**Características:**
- Pago por segundo (Linux/Windows, mínimo 60 segundos)
- Sin compromisos a largo plazo
- Sin pagos iniciales

**Cuándo usarlas:**
- **Cargas a corto plazo**: Desarrollo, pruebas
- **Cargas impredecibles**: No se puede pronosticar el uso
- **Aplicaciones nuevas**: Prueba de nuevas aplicaciones
- **Cargas con picos**: Patrones de uso irregulares

**Ejemplo de precios:**
```
t3.medium en us-east-1: 0,0416 $/hora
Ejecución 24/7 durante 1 mes: 0,0416 $ × 730 horas = 30,37 $/mes
```

---

### 2.2 Reserved Instances (RI)

**Características:**
- **Compromiso de 1 o 3 años**
- **Hasta 72 % de descuento** frente a On-Demand
- Reserva capacidad en una zona de disponibilidad
- Tres opciones de pago

**Opciones de pago:**

**1. All Upfront**
- Pagas el importe completo por adelantado
- Mayor descuento (~72 %)
- Sin cargos mensuales

**2. Partial Upfront**
- Pagas una parte por adelantado
- Tarifa mensual más baja
- Descuento moderado (~50-60 %)

**3. No Upfront**
- Sin pago inicial
- Cargos mensuales
- Descuento menor (~40-50 %)

**Tipos de RI:**

**Standard RI:**
- Mayor descuento (hasta 72 %)
- No se puede cambiar la familia de instancias
- Se puede cambiar el tamaño de instancia dentro de la misma familia
- Se pueden vender en RI Marketplace

**Convertible RI:**
- Descuento menor (hasta 54 %)
- Se puede cambiar la familia de instancias, el sistema operativo y la tenencia
- Más flexibilidad
- No se pueden vender en el marketplace

**Scheduled RI:**
- Reservan capacidad para franjas horarias específicas
- Ejemplo: Todos los viernes de 8:00 a 17:00
- **Nota**: Ya no están disponibles para nuevas compras (heredadas)

**Alcance de las RI:**

**RI regionales:**
- Se aplican a cualquier AZ de la región
- Sin reserva de capacidad
- Flexibilidad de tamaño de instancia

**RI zonales:**
- Se aplican solo a una AZ específica
- Reservan capacidad en esa AZ
- Sin flexibilidad de tamaño de instancia

**Cuándo usarlas:**
- Cargas estables (bases de datos, servidores siempre activos)
- Patrones de uso predecibles
- Proyectos a largo plazo

**Ejemplo de precios:**
```
t3.medium On-Demand: 0,0416 $/hora = 304 $/año
t3.medium RI (1 año, All Upfront): ~182 $/año
Ahorro: ~40 %

t3.medium RI (3 años, All Upfront): ~109 $/año
Ahorro: ~65 %
```

---

### 2.3 Savings Plans

**¿Qué son los Savings Plans?**
- **Modelo de precios flexible**
- Compromiso de uso constante ($/hora) durante 1 o 3 años
- Hasta 72 % de descuento frente a On-Demand
- Más flexibles que las Reserved Instances

**Tipos de Savings Plans:**

**1. Compute Savings Plans**
- **Los más flexibles**
- Hasta 66 % de descuento
- Se aplican a:
  - EC2 (cualquier familia de instancias, tamaño, sistema operativo y región)
  - Fargate
  - Lambda
- Se aplican automáticamente al uso elegible

**2. EC2 Instance Savings Plans**
- Hasta 72 % de descuento
- Se aplican a una familia de instancias específica en una región específica
- Flexibles en:
  - Tamaño de instancia (p. ej., large, xlarge)
  - Sistema operativo (Linux, Windows)
  - Tenencia (compartida, dedicada)
- Menos flexibles que Compute Savings Plans

**3. SageMaker Savings Plans**
- Hasta 64 % de descuento
- Para instancias de SageMaker

**Opciones de pago:**
- All Upfront
- Partial Upfront
- No Upfront

**Cómo funciona:**
```
Compromiso: 10 $/hora durante 1 año (Compute Savings Plan)

Uso:
- 5× m5.large en us-east-1: 6 $/hora → Cubierto por el plan
- 3× c5.xlarge en eu-west-1: 4 $/hora → Cubierto por el plan
- 2× tareas Fargate: 2 $/hora → Cubierto parcialmente
- Total: 12 $/hora
  - 10 $/hora a la tarifa del Savings Plan (con descuento)
  - 2 $/hora a la tarifa On-Demand
```

**Savings Plans frente a Reserved Instances:**

| Característica | Savings Plans | Reserved Instances |
|---------|---------------|-------------------|
| **Flexibilidad** | Alta (familia de instancias, región) | Baja (instancia específica) |
| **Descuento** | Hasta 72 % | Hasta 72 % |
| **Se aplica a** | EC2, Fargate, Lambda | Solo EC2 |
| **Compromiso** | Uso en $/hora | Instancia específica |
| **Modificación** | Automática | Manual |

**Cuándo usarlos:**
- Uso estable pero se necesita flexibilidad
- Cargas en varias regiones
- Mezcla de EC2, Fargate y Lambda

---

### 2.4 Spot Instances

**Características:**
- **Hasta 90 % de descuento** frente a On-Demand
- Usan capacidad EC2 sobrante
- AWS puede interrumpirlas con un aviso de 2 minutos
- Se puede establecer un precio máximo (opcional)

**Cómo funcionan las Spot Instances:**
1. Solicitas Spot Instances a tu precio máximo
2. Las instancias se ejecutan cuando el precio Spot < tu precio máximo
3. AWS puede reclamar las instancias cuando necesita capacidad
4. Recibes un aviso de 2 minutos antes de la terminación

**Interrupción de Spot Instances:**
```
AWS envía una notificación → aviso de 2 minutos → instancia terminada
```

**Gestión de la terminación de Spot Instances:**
- EC2 envía un aviso de terminación a los metadatos de la instancia
- Notificación de CloudWatch Events
- Uso: Guardar el trabajo, guardar puntos de control, apagar de forma ordenada

**Tipos de solicitud Spot:**

**Solicitud única:**
- Las instancias se lanzan una vez
- La solicitud se cierra cuando se satisface

**Solicitud persistente:**
- La solicitud permanece abierta
- Relanza las instancias si se interrumpen
- Hasta que cancelas la solicitud

**Spot Fleet:**
- Conjunto de instancias Spot y On-Demand
- Define la capacidad objetivo
- Plantillas de lanzamiento con tipos de instancia
- Estrategias:
  - **Precio más bajo**: Lanza instancias del grupo de menor precio
  - **Diversificada**: Distribuye entre todos los grupos
  - **Capacidad optimizada**: Lanza en grupos con capacidad óptima
  - **Precio y capacidad optimizados**: Mejor precio para la capacidad

**Spot Blocks (obsoletos):**
- Reservan Spot Instances durante 1-6 horas
- Ya no están disponibles para nuevos usuarios

**Cuándo usar Spot Instances:**
- **Procesamiento por lotes**: Análisis de datos, procesamiento de imágenes
- **Cargas de CI/CD**: Servidores de compilación, pruebas
- **Big data y analítica**: EMR, Hadoop, Spark
- **Cargas en contenedores**: ECS, EKS con tolerancia a fallos
- **Servidores web detrás de un balanceador de carga**: Con Auto Scaling
- **Computación de alto rendimiento (HPC)**

**Cuándo NO usarlas:**
- Bases de datos (riesgo de pérdida de datos)
- Aplicaciones críticas sin tolerancia a fallos
- Aplicaciones que no pueden soportar interrupciones

**Buenas prácticas:**
1. **Diversificar**: Usa varios tipos de instancia y AZ
2. **Apagado ordenado**: Gestiona los avisos de terminación
3. **Puntos de control**: Guarda el progreso con regularidad
4. **Combinar con On-Demand**: Usa Spot Fleet con respaldo On-Demand

**Ejemplo de precios:**
```
c5.large On-Demand: 0,085 $/hora
c5.large Spot: 0,025 $/hora (típico)
Ahorro: ~70 %

Nota: Los precios Spot fluctúan según la oferta y la demanda
```

---

### 2.5 Dedicated Hosts

**Características:**
- **Servidor EC2 físico** dedicado a tu uso
- Control total sobre la ubicación de las instancias
- Uso de licencias de software vinculadas al servidor existentes
- La opción más cara

**Casos de uso:**
- **Requisitos de cumplimiento**: Requisitos normativos de hardware dedicado
- **Licencias**: Bring Your Own License (BYOL) - licencias por socket, por núcleo
- **Visibilidad**: Se necesitan detalles del servidor físico

**Precios:**
- Precio por host (no por instancia)
- On-Demand o Reserved (1 o 3 años)

**Dedicated Hosts frente a Dedicated Instances:**

| Característica | Dedicated Hosts | Dedicated Instances |
|---------|----------------|---------------------|
| **Aislamiento** | Servidor físico | Aislamiento a nivel de hardware |
| **Visibilidad** | Visibilidad completa del servidor | Sin visibilidad del servidor |
| **Licencias** | BYOL compatible | BYOL limitado |
| **Ubicación** | Control de la ubicación de las instancias | Sin control |
| **Precios** | Por host | Por instancia |
| **Coste** | Mayor | Menor que los hosts |

---

### 2.6 Capacity Reservations

**¿Qué son las Capacity Reservations?**
- **Reservan capacidad en una AZ específica**
- No requieren compromiso
- Se cobran a la tarifa On-Demand se usen o no

**Cuándo usarlas:**
- Garantizar capacidad para cargas críticas
- Necesidades de capacidad a corto plazo
- Escenarios de recuperación ante desastres

**Tipos:**
- **On-Demand Capacity Reservations**: Reservan capacidad, sin descuento
- **Con RI o Savings Plans**: Descuento en la factura + reserva de capacidad

---

## 3. Precios de otros servicios de AWS

### Precios de S3

**Componentes:**
1. **Almacenamiento**: Por GB-mes
2. **Solicitudes**: PUT, GET, LIST, etc.
3. **Transferencia de datos**: Transferencia de datos de salida
4. **Gestión**: Inventario, analítica, replicación

**Precios de las clases de almacenamiento (us-east-1):**

| Clase de almacenamiento | $/GB-mes | Caso de uso |
|--------------|------------|----------|
| **S3 Standard** | 0,023 $ | Acceso frecuente |
| **S3 Intelligent-Tiering** | 0,023 $ + 0,0025 $ de monitorización | Patrones de acceso desconocidos |
| **S3 Standard-IA** | 0,0125 $ | Acceso poco frecuente |
| **S3 One Zone-IA** | 0,01 $ | Poco frecuente, no crítico |
| **S3 Glacier Instant** | 0,004 $ | Archivo, recuperación instantánea |
| **S3 Glacier Flexible** | 0,0036 $ | Archivo, de minutos a horas |
| **S3 Glacier Deep Archive** | 0,00099 $ | Archivo a largo plazo, 12-48 h |

**Optimización de costes:**
- Usar la clase de almacenamiento adecuada
- Políticas de ciclo de vida para mover objetos
- S3 Intelligent-Tiering para patrones desconocidos
- Eliminar cargas multiparte incompletas
- Usar S3 Analytics para comprender los patrones de acceso

---

### Precios de RDS

**Componentes:**
1. **Horas de instancia**: Tamaño y tipo de instancia de base de datos
2. **Almacenamiento**: GB-mes (magnético, SSD, Provisioned IOPS)
3. **Solicitudes de E/S**: Para almacenamiento magnético
4. **Copias de seguridad**: Almacenamiento de copias de seguridad por encima de la asignación gratuita
5. **Transferencia de datos**: Transferencia de datos de salida

**Optimización de costes:**
- Ajustar el tamaño de las instancias
- Usar Reserved Instances para bases de datos de producción
- Eliminar snapshots innecesarios
- Usar Aurora Serverless para cargas variables
- Multi-AZ solo donde sea necesario

---

### Precios de Lambda

**Componentes:**
1. **Solicitudes**: El primer 1M gratis, después 0,20 $ por 1M de solicitudes
2. **Duración**: GB-segundo (memoria × tiempo de ejecución)
   - Los primeros 400.000 GB-segundos gratis
   - 0,0000166667 $ por GB-segundo a partir de ahí

**Ejemplo:**
```
Función: 512 MB de memoria, se ejecuta en 100 ms
Ejecuciones: 1M/mes

Cargos por solicitudes: Gratis (dentro del nivel gratuito)
Duración: 1M × 0,512 GB × 0,1 s = 51.200 GB-segundos
Cargos: 51.200 - 400.000 = 0 (dentro del nivel gratuito)
Total: 0 $
```

**Optimización de costes:**
- Ajustar la asignación de memoria
- Optimizar el tiempo de ejecución de la función
- Usar la concurrencia reservada con criterio (se cobra aunque no se use)

---

### Precios de transferencia de datos

**Reglas generales:**

**Gratis:**
- Transferencia de datos de entrada (de Internet a AWS)
- Transferencia de datos entre servicios de la misma región
- Transferencia de datos de CloudFront al origen

**Con cargo:**
- Salida a Internet (precios por tramos)
- Transferencia de datos entre regiones
- Transferencia de datos entre AZ (cargo pequeño)

**Tramos de precios (salida a Internet):**
```
Primeros 10 TB: 0,09 $/GB
Siguientes 40 TB: 0,085 $/GB
Siguientes 100 TB: 0,07 $/GB
Más de 150 TB: 0,05 $/GB
```

**Optimización de costes:**
- Usar CloudFront para reducir los costes de transferencia
- Mantener los recursos en la misma región
- Usar VPC endpoints para evitar la transferencia de datos de NAT Gateway
- Comprimir los datos antes de transferirlos

---

## 4. AWS Cost Explorer

### ¿Qué es Cost Explorer?
- **Visualizar y analizar los costes de AWS**
- Gráficos y diagramas interactivos
- Datos históricos (hasta 12 meses)
- Previsión de costes futuros (hasta 12 meses)
- Uso gratuito (las llamadas a la API se cobran)

### Características clave

**1. Informes de costes y uso:**
- Ver costes por servicio, cuenta, región, etiqueta
- Granularidad diaria o mensual
- Filtrar y agrupar por varias dimensiones

**2. Gráficos y diagramas:**
- Tendencias temporales
- Gráficos de barras, gráficos de líneas
- Comparaciones apiladas

**3. Previsión:**
- Predecir los costes de los próximos 3-12 meses
- Basado en patrones de uso históricos
- Intervalo de confianza del 80 %

**4. Recomendaciones:**
- Recomendaciones de ajuste de tamaño
- Recomendaciones de Reserved Instances
- Recomendaciones de Savings Plans

**5. Opciones de filtrado:**
- **Intervalo de tiempo**: Últimos 3, 6, 12 meses; fechas personalizadas
- **Granularidad**: Diaria, mensual
- **Servicio**: Servicios específicos de AWS
- **Cuenta vinculada**: Para Organizations
- **Región**: Por región de AWS
- **Zona de disponibilidad**
- **Tipo de instancia**
- **Tipo de uso**
- **Etiquetas**: Etiquetas de asignación de costes personalizadas

**6. Agrupación:**
- Servicio
- Cuenta vinculada
- Región
- Tipo de instancia
- Tipo de uso
- Etiqueta

### Casos de uso habituales

**1. Identificar los factores de coste:**
```
Pregunta: ¿Qué servicio cuesta más?
Filtro: Últimos 6 meses
Agrupar por: Servicio
Resultado: EC2 = 60 %, RDS = 20 %, S3 = 10 %, Otros = 10 %
```

**2. Seguir las tendencias de costes:**
```
Pregunta: ¿Cómo evolucionan los costes a lo largo del tiempo?
Vista: Costes mensuales de los últimos 12 meses
Conclusión: Los costes aumentaron un 20 % en el último trimestre
```

**3. Analizar por entorno:**
```
Pregunta: ¿Costes de producción frente a desarrollo?
Filtro: Etiqueta = Environment
Agrupar por: Etiqueta Environment
Resultado: Producción = 50.000 $, Desarrollo = 10.000 $
```

**4. Análisis regional de costes:**
```
Pregunta: ¿Qué región es más cara?
Agrupar por: Región
Resultado: us-east-1 = 70 %, eu-west-1 = 20 %, ap-south-1 = 10 %
```

### Recomendaciones de Reserved Instances

**Qué ofrece:**
- Analiza el uso histórico de On-Demand
- Recomienda qué RI comprar
- Muestra el ahorro potencial
- Distintos plazos de RI (1 año, 3 años)
- Distintas opciones de pago

**Criterios de recomendación:**
- Basados en los últimos 7, 30 o 60 días de uso
- Tiene en cuenta los patrones de uso
- Maximiza el ahorro

**Ejemplo de recomendación:**
```
Tipo de instancia: m5.large en us-east-1
Actual: On-Demand (ejecución 24/7)
Recomendación: Standard RI de 1 año, All Upfront
Ahorro estimado: 1.200 $/año (40 %)
```

### Recomendaciones de ajuste de tamaño

**Qué ofrece:**
- Identifica instancias infrautilizadas
- Recomienda tipos de instancia más pequeños
- Estima el ahorro de costes

**Cómo funciona:**
- Analiza métricas de CloudWatch (CPU, memoria, red)
- Identifica instancias que están de forma constante por debajo del umbral
- Recomienda reducir el tamaño

**Ejemplo:**
```
Instancia: m5.2xlarge (8 vCPU, 32 GB de RAM)
CPU media: 10 %
Memoria media: 20 %
Recomendación: Reducir a m5.large (2 vCPU, 8 GB de RAM)
Ahorro: 150 $/mes
```

### API de Cost Explorer
- Acceso programático a los datos de costes
- Crear paneles de costes personalizados
- Automatizar el análisis de costes
- **Precios**: 0,01 $ por solicitud de API

---

## 5. AWS Budgets

### ¿Qué es AWS Budgets?
- **Establecer presupuestos personalizados de costes y uso**
- Recibir alertas cuando se superen
- Hacer un seguimiento frente a los umbrales del presupuesto
- Nivel gratuito: los 2 primeros presupuestos son gratis, 0,02 $/día por presupuesto a partir de ahí

### Tipos de presupuesto

**1. Presupuesto de costes:**
- Seguir los costes reales
- Alertar cuando los costes superan el umbral
- Ejemplo: Alertar si el coste mensual > 1.000 $

**2. Presupuesto de uso:**
- Seguir el uso de servicios específicos
- Medido en unidades (horas, GB, solicitudes)
- Ejemplo: Alertar si el uso de EC2 > 1.000 horas/mes

**3. Presupuesto de Savings Plans:**
- Seguir la utilización de Savings Plans
- Alertar sobre una utilización baja
- Ejemplo: Alertar si la utilización < 90 %

**4. Presupuesto de reservas:**
- Seguir la utilización y cobertura de RI
- Alertar sobre RI infrautilizadas
- Ejemplo: Alertar si la utilización de RI < 80 %

### Configuración del presupuesto

**1. Importe del presupuesto:**
- **Fijo**: El mismo importe en cada periodo (1.000 $/mes)
- **Planificado**: Importes diferentes por periodo (varía según el mes)

**2. Periodo del presupuesto:**
- Diario
- Mensual
- Trimestral
- Anual

**3. Filtros:**
- Servicios específicos
- Cuentas vinculadas
- Regiones
- Etiquetas
- Tipos de instancia

**4. Umbrales de alerta:**
- Valor absoluto (500 $)
- Porcentaje del presupuesto (80 %)
- Previsión de superación

**5. Notificaciones:**
- Correo electrónico a los destinatarios
- Tema de SNS (para automatización)
- Chatbot (Slack, Chime)

### Tipos de alertas de presupuesto

**Real:**
- Alerta cuando el coste/uso real supera el umbral
- Ejemplo: Alertar cuando el coste real > 800 $

**Prevista:**
- Alerta cuando el coste/uso previsto superará el presupuesto
- Usa ML para predecir
- Ejemplo: Alertar si se prevé superar los 1.000 $ a final de mes

### Acciones de presupuesto
- **Respuestas automatizadas** a las alertas de presupuesto
- Aplicar políticas de IAM
- Detener instancias EC2 o RDS
- Dirigirse a grupos o usuarios específicos

**Ejemplo de acción de presupuesto:**
```
Presupuesto: Costes mensuales de EC2
Umbral: 100 % del presupuesto (1.000 $)
Acción: Aplicar una política de IAM para denegar nuevos lanzamientos de EC2
```

### Plantillas de presupuesto
- **Presupuestos preconfigurados** para escenarios habituales
- Zero Spend Budget (supervisión del Free Tier)
- Monthly Cost Budget
- Daily Savings Plans Coverage Budget

### Buenas prácticas

**1. Empezar de forma sencilla:**
- Crear un presupuesto general de costes mensuales
- Añadir presupuestos específicos por servicio más adelante

**2. Usar varios umbrales:**
- 50 % de advertencia
- 80 % de alerta
- 100 % crítico

**3. Configurar alertas previstas:**
- Aviso temprano de excesos de presupuesto
- Tiempo para tomar medidas correctivas

**4. Usar SNS para automatización:**
- Activar funciones Lambda
- Automatizar respuestas (detener instancias, notificar a los equipos)

**5. Presupuestos basados en etiquetas:**
- Presupuesto por proyecto, equipo o entorno
- Requiere etiquetas de asignación de costes

**Ejemplo de configuración de presupuesto:**
```
Nombre del presupuesto: Costes mensuales de AWS
Tipo: Presupuesto de costes
Importe: 5.000 $/mes
Periodo: Mensual

Alertas:
- 50 % (2.500 $): Correo a finance@company.com
- 80 % (4.000 $): Correo a management@company.com
- 100 % (5.000 $): Correo + SNS a ops-team
- 100 % previsto: Correo al CTO

Filtros:
- Todos los servicios
- Todas las regiones
```

---

## 6. AWS Cost and Usage Reports (CUR)

### ¿Qué es CUR?
- **Los datos de costes y uso más completos**
- Información detallada de facturación línea a línea
- Se entrega en un bucket de S3
- Se puede consultar con Athena
- Servicio gratuito (pagas por el almacenamiento en S3)

### Características clave

**Datos incluidos:**
- Detalles línea a línea de cada servicio
- IDs de recursos
- Cantidades de uso
- Costes y cargos
- Etiquetas de asignación de costes
- Detalles de Reserved Instances
- Información de Savings Plans

**Opciones de formato:**
- CSV
- Parquet (comprimido, columnar)

**Granularidad temporal:**
- Horaria
- Diaria
- Mensual

**Versionado:**
- Sobrescribir el informe existente
- Crear una nueva versión del informe

### Configurar CUR

**Pasos:**
1. Crear un bucket de S3 para los informes
2. Configurar CUR en la consola de Billing
3. Configurar los detalles del informe:
   - Nombre del informe
   - Granularidad temporal
   - Incluir IDs de recursos (opcional)
   - Integración de datos (Athena, Redshift, QuickSight)
4. Los informes se entregan a diario

**Estructura de S3:**
```
s3://my-cur-bucket/
  └── reports/
      └── my-cur-report/
          └── 20260101-20260201/
              ├── my-cur-report-Manifest.json
              ├── my-cur-report-00001.parquet
              └── my-cur-report-00002.parquet
```

### Consultar CUR con Athena

**Configuración:**
1. Habilitar la integración con Athena en la configuración de CUR
2. CUR crea tablas de Glue automáticamente
3. Consultar con Athena

**Consultas de ejemplo:**

**Coste total por servicio:**
```sql
SELECT 
    line_item_product_code,
    SUM(line_item_unblended_cost) AS cost
FROM cur_database.cur_table
WHERE year = '2026' AND month = '01'
GROUP BY line_item_product_code
ORDER BY cost DESC;
```

**Tendencia diaria de costes:**
```sql
SELECT 
    line_item_usage_start_date,
    SUM(line_item_unblended_cost) AS daily_cost
FROM cur_database.cur_table
WHERE year = '2026' AND month = '01'
GROUP BY line_item_usage_start_date
ORDER BY line_item_usage_start_date;
```

**Coste por etiqueta:**
```sql
SELECT 
    resource_tags_user_environment,
    SUM(line_item_unblended_cost) AS cost
FROM cur_database.cur_table
WHERE year = '2026' AND month = '01'
GROUP BY resource_tags_user_environment;
```

### Visualizar con QuickSight
- Conectar QuickSight a los datos de CUR en S3
- Crear paneles y visualizaciones
- Compartir informes con las partes interesadas

---

## 7. Etiquetas de asignación de costes de AWS

### ¿Qué son las etiquetas de asignación de costes?
- **Etiquetas para organizar y seguir los costes de AWS**
- Pares clave-valor asociados a los recursos
- Aparecen en Cost Explorer y CUR
- Permiten el seguimiento de costes por proyecto, equipo y entorno

### Tipos de etiquetas

**1. Etiquetas generadas por AWS:**
- AWS las aplica automáticamente
- Prefijo: `aws:`
- Ejemplos:
  - `aws:createdBy`
  - `aws:cloudformation:stack-name`

**2. Etiquetas definidas por el usuario:**
- Las creas tú
- Pares clave-valor personalizados
- Ejemplos:
  - `Environment: Production`
  - `Project: WebApp`
  - `Team: Engineering`
  - `CostCenter: 12345`

### Activar etiquetas

**Pasos:**
1. Etiquetar recursos en la consola de AWS o mediante la API
2. Ir a **Billing → Cost Allocation Tags**
3. **Activar las etiquetas definidas por el usuario**
4. Esperar 24 horas para que las etiquetas aparezcan en los informes

### Buenas prácticas

**1. Definir una estrategia de etiquetado:**
- Estandarizar las claves y los valores de las etiquetas
- Documentar la política de etiquetado
- Aplicarla con las políticas de etiquetas de AWS Organizations

**2. Categorías de etiquetas habituales:**
- **Entorno**: Producción, Desarrollo, Staging
- **Proyecto**: Nombre del proyecto o de la aplicación
- **Propietario**: Equipo o persona responsable
- **Centro de costes**: Para chargeback
- **Cumplimiento**: Clasificación de datos, requisitos de cumplimiento

**3. Automatizar el etiquetado:**
- Usar CloudFormation o Terraform para etiquetar recursos
- AWS Systems Manager para el etiquetado masivo
- Lambda para etiquetar automáticamente según criterios

**4. Aplicar el etiquetado:**
- Políticas de IAM para exigir etiquetas
- Reglas de AWS Config para comprobar el cumplimiento
- Service Control Policies (SCP) en Organizations

**Ejemplo de política de etiquetado:**
```
Etiquetas obligatorias:
- Environment: [Production | Development | Staging]
- Project: <ProjectName>
- Owner: <EmailAddress>
- CostCenter: <CostCenterCode>

Aplicación:
- La política de IAM deniega la creación de recursos sin las etiquetas obligatorias
- La regla de Config marca los recursos no conformes
```

---

## 8. AWS Organizations y facturación consolidada

### Facturación consolidada

**¿Qué es?**
- **Una sola factura para todas las cuentas** de una organización
- Se paga desde la cuenta maestra/de gestión
- Los descuentos por volumen se aplican a todas las cuentas
- Función gratuita

**Beneficios:**

**1. Pago único:**
- Una factura para todas las cuentas
- Simplifica la contabilidad

**2. Descuentos por volumen:**
- Agrega el uso de todas las cuentas
- Se alcanzan antes los tramos de precios superiores
- Ahorros en S3, transferencia de datos de EC2, etc.

**3. Compartición de Reserved Instances:**
- Las RI compradas en una cuenta pueden aplicarse a otras
- Automático en toda la organización
- Se puede desactivar la compartición de RI por cuenta

**4. Compartición de Savings Plans:**
- Igual que la compartición de RI
- Se aplica entre las cuentas miembro

**Ejemplo de descuento por volumen:**
```
Cuenta A: 5 TB de transferencia de datos → 0,09 $/GB
Cuenta B: 5 TB de transferencia de datos → 0,09 $/GB
Cuenta C: 5 TB de transferencia de datos → 0,09 $/GB

Por separado: 15 TB × 0,09 $ = 1.350 $

Consolidado: 15 TB
- Primeros 10 TB × 0,09 $ = 900 $
- Siguientes 5 TB × 0,085 $ = 425 $
Total: 1.325 $
Ahorro: 25 $
```

### Asignación de costes en Organizations

**Seguir los costes por cuenta:**
- Cost Explorer: Filtrar por cuenta vinculada
- CUR: Líneas separadas por cuenta
- Budgets: Establecer por cuenta

**Buenas prácticas:**
- Cuentas separadas por entorno (Prod, Dev, Test)
- Cuentas separadas por proyecto o equipo
- Usar etiquetas de asignación de costes en todas las cuentas

---

## 9. Estrategias de optimización de costes

### 1. Ajuste de tamaño

**¿Qué es el ajuste de tamaño?**
- Adecuar los tipos de instancia a las necesidades reales de la carga de trabajo
- Reducir el tamaño de los recursos sobredimensionados
- Proceso continuo

**Cómo ajustar el tamaño:**
1. **Monitorizar métricas**: CPU, memoria y red de CloudWatch
2. **Identificar recursos infrautilizados**: CPU < 20 %, memoria < 40 %
3. **Probar instancias más pequeñas**: Validar el rendimiento
4. **Implementar los cambios**: Redimensionar durante la ventana de mantenimiento
5. **Monitorizar después del cambio**: Asegurar que el rendimiento es aceptable

**Herramientas:**
- Recomendaciones de ajuste de tamaño de Cost Explorer
- AWS Compute Optimizer
- Métricas y alarmas de CloudWatch

**Ahorro potencial:**
- Reducción del 20-50 % en los costes de EC2
- Ahorros similares en RDS y ElastiCache

---

### 2. Optimización de las opciones de compra

**Estrategia:**
- Usar RI o Savings Plans para cargas estables
- Usar Spot para cargas tolerantes a fallos y flexibles
- Usar On-Demand para cargas con picos e impredecibles

**Mezcla de ejemplo:**
```
Aplicación web:
- Base (70 %): Reserved Instances o Savings Plans
- Variable (20 %): On-Demand para escalar
- Procesamiento por lotes (10 %): Spot Instances
```

**Estrategia de RI/Savings Plans:**
- Analizar los patrones de uso
- Empezar con un plazo más corto (1 año)
- Aumentar la cobertura gradualmente
- Objetivo del 60-80 % de cobertura para cargas predecibles

---

### 3. Auto Scaling

**Beneficios:**
- Reducir la capacidad durante el uso bajo
- Evitar el sobredimensionamiento
- Pagar solo por la capacidad necesaria

**Implementación:**
- EC2 Auto Scaling
- DynamoDB Auto Scaling
- Aurora Auto Scaling
- ECS Service Auto Scaling

**Ejemplo:**
```
Aplicación sin Auto Scaling:
- Aprovisionada para el pico: 10 instancias × 24/7
- Coste: 10 × 730 horas × 0,05 $ = 365 $/mes

Con Auto Scaling:
- Media: 4 instancias (escalado de 2 a 10 según la carga)
- Coste: 4 × 730 horas × 0,05 $ = 146 $/mes
- Ahorro: 219 $/mes (60 %)
```

---

### 4. Optimización del almacenamiento

**Políticas de ciclo de vida de S3:**
- Transición a clases de almacenamiento más baratas
- Eliminar objetos antiguos automáticamente

**Ejemplo de política:**
```
Día 0-30: S3 Standard
Día 30-90: S3 Standard-IA
Día 90-365: S3 Glacier Flexible Retrieval
Día 365+: S3 Glacier Deep Archive o eliminar
```

**Optimización de EBS:**
- Eliminar volúmenes no utilizados
- Crear snapshots y eliminar volúmenes antiguos
- Usar gp3 en lugar de gp2 (menor coste, mejor rendimiento)
- Eliminar snapshots antiguos

**Almacenamiento de RDS:**
- Eliminar copias de seguridad automatizadas innecesarias
- Usar Aurora Serverless para cargas variables
- Archivar datos antiguos en S3

---

### 5. Optimización de la red

**Reducir los costes de transferencia de datos:**
- Usar CloudFront para la distribución de contenido
- Mantener los recursos en la misma región
- Usar VPC endpoints en lugar de NAT Gateways para los servicios de AWS
- Comprimir los datos antes de transferirlos

**Ejemplo:**
```
Sin CloudFront:
- 100 TB/mes de EC2 a Internet
- Coste: 100.000 GB × 0,09 $ = 9.000 $

Con CloudFront:
- EC2 a CloudFront: Gratis (misma región)
- CloudFront a Internet: 100.000 GB × 0,085 $ = 8.500 $
- Ahorro: 500 $/mes
```

---

### 6. Arquitecturas sin servidor

**Beneficios:**
- Pagar solo por el uso real
- Sin costes de capacidad inactiva
- Escalado automático

**Opciones sin servidor:**
- Lambda en lugar de EC2
- Aurora Serverless en lugar de RDS
- DynamoDB On-Demand en lugar de aprovisionado
- Fargate en lugar de EC2 para contenedores

**Ejemplo:**
```
Backend de API:
- EC2 (t3.medium 24/7): 30 $/mes mínimo
- Lambda: 0 $ (dentro del nivel gratuito para tráfico bajo)
  O 5-10 $/mes para tráfico moderado
```

---

### 7. Eliminar recursos no utilizados

**Desperdicio habitual:**
- Instancias EC2 detenidas pero no terminadas (cargos de EBS)
- Volúmenes EBS no conectados
- Snapshots antiguos
- Elastic IPs no utilizadas
- AMIs antiguas
- Balanceadores de carga inactivos
- Instancias RDS infrautilizadas

**Proceso de limpieza:**
- Usar AWS Config para identificar recursos no utilizados
- Implementar etiquetado para seguir a los propietarios de los recursos
- Limpieza automatizada con Lambda
- Auditorías periódicas (mensuales o trimestrales)

---

### 8. Usar AWS Compute Optimizer

**¿Qué es Compute Optimizer?**
- **Recomendaciones impulsadas por ML**
- Tipos de instancia EC2 óptimos
- Configuraciones de grupos de Auto Scaling
- Configuraciones de volúmenes EBS
- Configuraciones de memoria de funciones Lambda

**Cómo funciona:**
- Analiza métricas de CloudWatch
- Usa machine learning
- Recomienda configuraciones optimizadas
- Estima el ahorro de costes

**Precios:**
- Gratis para recomendaciones basadas en los últimos 14 días
- Recomendaciones mejoradas (3 meses): cargo adicional

---

### 9. Monitorizar y revisar con regularidad

**Establecer una cadencia de revisión:**
- Semanal: Monitorizar presupuestos y alertas
- Mensual: Revisar Cost Explorer, identificar anomalías
- Trimestral: Análisis en profundidad, ajuste de tamaño, revisión de RI/SP
- Anual: Planificación estratégica, análisis de TCO

**Métricas clave a seguir:**
- Coste mensual total
- Coste por servicio
- Coste por entorno/proyecto
- Coste por cliente (para SaaS)
- Tendencias de costes (intermensuales, interanuales)

---

## 10. Herramientas adicionales de gestión de costes

### AWS Trusted Advisor

**¿Qué es?**
- **Comprobaciones automatizadas de buenas prácticas**
- Recomendaciones de optimización de costes
- Forma parte de los planes de soporte

**Comprobaciones de optimización de costes:**

**Nivel gratuito (soporte Basic/Developer):**
- Límites de servicio
- Algunas comprobaciones de seguridad

**Nivel completo (soporte Business/Enterprise):**
- Instancias EC2 infrautilizadas
- Instancias RDS inactivas
- Elastic IPs no asociadas
- Volúmenes EBS con baja utilización
- RI infrautilizadas
- Optimización de EC2 Reserved Instances

**Acceso a Trusted Advisor:**
- Consola de AWS → Trusted Advisor
- API para acceso programático
- CloudWatch Events para acciones automatizadas

---

### AWS Pricing Calculator

**¿Qué es?**
- **Estimar los costes de los servicios de AWS**
- Crear estimaciones detalladas de costes
- Compartir y exportar estimaciones

**Características:**
- Configuración servicio por servicio
- Varios modelos de precios
- Precios regionales
- Agrupación (por servicio, por nivel de arquitectura)
- Exportación a CSV, PDF

**Casos de uso:**
- Planificación de la arquitectura
- Aprobación de presupuestos
- Estimación de costes de pruebas de concepto
- Planificación de migraciones

**Ejemplo:**
```
Arquitectura: Aplicación web
- 3× instancias EC2 m5.large (On-Demand): 182 $/mes
- Application Load Balancer: 25 $/mes
- RDS db.m5.large (Multi-AZ): 300 $/mes
- 500 GB S3 Standard: 11,50 $/mes
- 1 TB de transferencia de datos: 90 $/mes
Total: 608,50 $/mes
```

---

### AWS Migration Hub (análisis de TCO)

**Migration Evaluator** (anteriormente TSO Logic):
- Crear el caso de negocio para la migración a la nube
- Evaluar la infraestructura local
- Proyectar los costes de AWS
- Comparar el TCO (local frente a AWS)

---

### Herramientas de terceros

**Opciones populares:**
- **CloudHealth** (VMware): Gestión de costes multicloud
- **CloudCheckr**: Optimización de costes y seguridad
- **Spot.io**: Gestión automatizada de Spot Instances
- **ProsperOps**: Gestión autónoma de RI/SP
- **Kubecost**: Monitorización de costes de Kubernetes

---

## 11. Pilares de la optimización de costes (Well-Architected)

### AWS Well-Architected Framework - Optimización de costes

**5 principios de diseño:**

**1. Implementar la gestión financiera en la nube**
- Establecer transparencia de costes
- Equipo o persona dedicada
- Revisiones periódicas

**2. Adoptar un modelo de consumo**
- Pagar solo por lo que se usa
- Escalar hacia arriba/abajo según la demanda
- Sin sobredimensionamiento

**3. Medir la eficiencia global**
- Medir el valor empresarial
- Coste por transacción
- Coste por usuario

**4. Dejar de gastar en tareas pesadas no diferenciadas**
- Usar servicios administrados
- Centrarse en el valor empresarial, no en la infraestructura

**5. Analizar y atribuir el gasto**
- Entender quién gasta qué
- Etiquetas de asignación de costes
- Modelos de chargeback/showback

**Buenas prácticas:**
- Practicar la gestión financiera en la nube
- Conocimiento del gasto y del uso
- Recursos rentables
- Gestionar la demanda y la oferta
- Optimizar con el tiempo

---

## 12. Resumen de consejos para el examen

### Conceptos clave

✅ **Modelos de precios de EC2**
- **On-Demand**: Sin compromiso, corto plazo
- **Reserved**: Compromiso de 1-3 años, hasta 72 % de ahorro
- **Savings Plans**: Flexibles, compromiso en $/hora
- **Spot**: Hasta 90 % de ahorro, pueden interrumpirse
- **Dedicated Hosts**: BYOL, cumplimiento

✅ **Cost Explorer**
- Visualizar y analizar costes
- Previsión
- Recomendaciones de ajuste de tamaño y RI
- Filtrar y agrupar por etiquetas, servicio, región

✅ **AWS Budgets**
- Establecer presupuestos de costes y uso
- Alertas reales y previstas
- 4 tipos: Cost, Usage, Savings Plans, Reservation
- Budget Actions para automatización

✅ **Etiquetas de asignación de costes**
- Seguir costes por proyecto, equipo, entorno
- Deben activarse en la consola de Billing
- Aparecen en Cost Explorer y CUR después de 24 horas

✅ **Facturación consolidada**
- Una sola factura para todas las cuentas de la organización
- Descuentos por volumen entre cuentas
- Compartición de RI y Savings Plans

✅ **Estrategias de optimización**
- Ajuste de tamaño (adecuar la instancia a la carga)
- Usar RI/Savings Plans para cargas estables
- Spot para cargas tolerantes a fallos
- Auto Scaling para evitar el sobredimensionamiento
- Políticas de ciclo de vida de S3
- Eliminar recursos no utilizados

### Escenarios habituales

**Escenario 1: Reducir los costes de EC2 para una carga estable**
- **Solución**: Comprar Reserved Instances o Savings Plans
- Compromiso de 1 o 3 años, hasta 72 % de ahorro

**Escenario 2: Carga de procesamiento por lotes, horario flexible**
- **Solución**: Spot Instances
- Hasta 90 % de ahorro, gestionar las interrupciones de forma ordenada

**Escenario 3: Seguir los costes por proyecto**
- **Solución**: Etiquetas de asignación de costes
- Etiquetar los recursos con la etiqueta Project y filtrar en Cost Explorer

**Escenario 4: Alertar cuando el coste mensual supera los 5.000 $**
- **Solución**: AWS Budgets
- Crear un presupuesto de costes con una alerta en el umbral de 5.000 $

**Escenario 5: Identificar instancias EC2 infrautilizadas**
- **Solución**: Recomendaciones de ajuste de tamaño de Cost Explorer
- O AWS Compute Optimizer

**Escenario 6: Reducir los costes de almacenamiento de S3 para datos antiguos**
- **Solución**: Políticas de ciclo de vida de S3
- Transición a Glacier o Deep Archive después de X días

**Escenario 7: Análisis detallado de costes y consultas**
- **Solución**: Cost and Usage Reports (CUR) + Athena
- Consultar con SQL para análisis personalizados

**Escenario 8: Una sola factura para varias cuentas de AWS**
- **Solución**: AWS Organizations con facturación consolidada
- Descuentos por volumen y compartición de RI

---

## 13. Práctica guiada

### Laboratorio 1: Cost Explorer
1. Abrir Cost Explorer en la consola de Billing
2. Ver los costes de los últimos 6 meses
3. Agrupar por servicio
4. Filtrar por una etiqueta específica
5. Crear una previsión para los próximos 3 meses

### Laboratorio 2: AWS Budgets
1. Crear un presupuesto de costes mensual (100 $)
2. Establecer umbrales de alerta (50 %, 80 %, 100 %)
3. Configurar notificaciones por correo electrónico
4. Probar creando recursos para activar la alerta

### Laboratorio 3: Etiquetas de asignación de costes
1. Etiquetar instancias EC2 con las etiquetas Environment y Project
2. Activar las etiquetas en la consola de Billing
3. Esperar 24 horas
4. Filtrar Cost Explorer por etiquetas

### Laboratorio 4: Compra de Reserved Instances
1. Revisar las recomendaciones de RI en Cost Explorer
2. Analizar el ahorro potencial
3. Comprar una RI de 1 año para una carga estable (probar con t3.micro)
4. Verificar la aplicación de la RI en la siguiente factura

### Laboratorio 5: Ajuste de tamaño
1. Lanzar una instancia EC2 sobredimensionada (p. ej., m5.xlarge)
2. Monitorizar métricas de CloudWatch (CPU, red)
3. Usar las recomendaciones de ajuste de tamaño de Cost Explorer
4. Reducir a un tipo de instancia adecuado

---

## 14. Recursos adicionales

### Documentación de AWS
- [Precios de AWS](https://aws.amazon.com/pricing/)
- [Gestión de costes](https://aws.amazon.com/aws-cost-management/)
- [Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)
- [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)
- [Optimización de costes de Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/)

### Herramientas
- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS TCO Calculator (heredado)](https://aws.amazon.com/tco-calculator/)
- [AWS Free Tier](https://aws.amazon.com/free/)

### Whitepapers
- Cost Optimization Pillar - AWS Well-Architected Framework
- Cost Optimization Best Practices

---

## Referencia rápida

| Herramienta | Propósito | Característica clave |
|------|---------|-------------|
| **Cost Explorer** | Visualizar y analizar costes | Gráficos, previsión, recomendaciones |
| **AWS Budgets** | Establecer presupuestos de costes/uso | Alertas, acciones, seguimiento |
| **CUR** | Datos de facturación detallados | Detalles línea a línea, consultar con Athena |
| **Etiquetas de asignación de costes** | Seguir costes por categoría | Etiquetar recursos, filtrar en las herramientas |
| **Trusted Advisor** | Comprobaciones de buenas prácticas | Recomendaciones de optimización de costes |
| **Pricing Calculator** | Estimar costes | Planificar y presupuestar servicios de AWS |
| **Compute Optimizer** | Recomendaciones impulsadas por ML | Tipos y tamaños de instancia óptimos |
| **Facturación consolidada** | Una sola factura para la organización | Descuentos por volumen, compartición de RI |

---

**Módulo siguiente:** [14-Practice →](../14-Practice/README.md)

**Módulo anterior:** [← 12-Architecture-Patterns](../12-Architecture-Patterns/README.es.md)

---

> **Nota de revisión:** el ejemplo de precios de Reserved Instances indica que 0,0416 $/hora equivalen a 304 $/año; a 8.760 horas anuales, el coste On-Demand sería de unos 364 $/año, por lo que los porcentajes de ahorro del ejemplo no cuadran con esa base. Además, la tabla que compara Savings Plans con Reserved Instances indica que las RI se aplican «Solo EC2»; existen RI específicas para otros servicios, como RDS, ElastiCache, Redshift y OpenSearch. Por último, CloudWatch Events aparece con su denominación anterior; actualmente forma parte de Amazon EventBridge. Se conservan los valores y enunciados originales.
