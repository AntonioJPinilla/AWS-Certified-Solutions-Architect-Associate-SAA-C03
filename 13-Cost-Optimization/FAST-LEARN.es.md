# ⚡ Aprendizaje rápido - Optimización de costes

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)

> **Tiempo para completar**: 40-50 minutos | **Peso en el examen**: ~10-15 %

## 🎯 Conceptos imprescindibles (5 minutos)

### Selector de optimización de costes (SCRAP-BCT)
```
¿CARGA ESTABLE 24/7?             → Reserved Instances / Savings Plans
¿FLEXIBLE ENTRE EC2/LAMBDA?      → Compute Savings Plans
¿INTERRUMPIBLE / LOTE?           → Spot Instances
¿IMPREDECIBLE / CORTO PLAZO?     → On-Demand
¿BYOL / HARDWARE POR CUMPLIMIENTO? → Dedicated Hosts
¿VISUALIZAR Y PRONOSTICAR GASTO? → Cost Explorer
¿ALERTAR SOBRE EL GASTO?         → AWS Budgets
¿DATOS DE FACTURACIÓN LÍNEA A LÍNEA? → Cost and Usage Report (CUR) + Athena
¿COSTE POR PROYECTO/EQUIPO?      → Etiquetas de asignación de costes
¿UNA FACTURA, MUCHAS CUENTAS?    → Facturación consolidada de Organizations
¿ESTIMAR ANTES DE CONSTRUIR?     → Pricing Calculator
¿AJUSTE DE TAMAÑO (ML)?          → Compute Optimizer
¿COMPROBACIONES DE BUENAS PRÁCTICAS? → Trusted Advisor
```

**Regla mnemotécnica**: "Explorer explica el pasado, Budgets avisa del futuro, CUR contiene cada línea, Calculator calcula antes de construir"

### La mentalidad de optimización de costes
```
1. PARAR    → Apagar / eliminar lo que no usas (la victoria más grande y sencilla)
2. REDUCIR  → Ajustar el tamaño a la utilización real
3. COMPROMETER → Reserved / Savings Plans para la base estable
4. PUJAR    → Spot para trabajo tolerante a fallos
5. CAPAS    → Mover datos a clases de almacenamiento más baratas
6. ESCALAR  → Auto Scaling + sin servidor: pagar solo por lo que usas
7. VIGILAR  → Etiquetas, Budgets, Cost Explorer, revisiones periódicas
```

## 📊 Tablas de referencia rápida

### Opciones de compra de EC2
| Opción | Descuento | Compromiso | Ideal para |
|--------|----------|------------|----------|
| **On-Demand** | Ninguno | Ninguno | Corto plazo, impredecible, primeras aplicaciones |
| **Reserved Instances** | Hasta 72 % | 1 o 3 años | Carga estable y predecible |
| **Savings Plans** | Hasta 72 % | 1 o 3 años ($/hora) | Uso estable que necesita flexibilidad |
| **Spot** | Hasta 90 % | Ninguno | Tolerante a fallos, flexible, por lotes |
| **Dedicated Hosts** | Varía | 1 o 3 años opcional | Cumplimiento, licencias por socket/core |
| **Dedicated Instances** | Algo más que las compartidas | Ninguno | Aislamiento de hardware, sin visibilidad del host |
| **Capacity Reservation** | Ninguno (tarifa On-Demand) | Ninguno | Capacidad garantizada en una AZ |

### Savings Plans frente a Reserved Instances
| Característica | Savings Plans | Reserved Instances |
|---------|---------------|--------------------|
| **Compromiso** | $ por hora de uso | Una configuración de instancia específica |
| **Flexibilidad** | Alta | Baja |
| **Cubre** | EC2, Fargate, Lambda | EC2 (además, RDS, etc. tienen sus propias RI) |
| **Modificación** | Automática | Manual (intercambio / modificación) |
| **Descuento máximo** | Hasta 72 % | Hasta 72 % |

### Comparación de herramientas de costes
| Herramienta | Propósito | Característica clave |
|------|---------|-------------|
| **Cost Explorer** | Visualizar y analizar el gasto pasado | Gráficos, previsión, recomendaciones de RI/SP y ajuste de tamaño |
| **AWS Budgets** | Establecer límites y recibir alertas | Alertas reales + previstas, Budget Actions |
| **CUR** | Datos de facturación más detallados | Líneas de detalle en S3, consultar con Athena |
| **Etiquetas de asignación de costes** | Atribuir costes a proyecto/equipo | Deben activarse en la consola de Billing |
| **Pricing Calculator** | Estimar antes de desplegar | Exportar CSV/PDF, compartir estimaciones |
| **Compute Optimizer** | Ajuste de tamaño con ML | EC2, Auto Scaling, EBS, Lambda |
| **Trusted Advisor** | Comprobaciones de buenas prácticas | Las comprobaciones completas de costes requieren soporte Business/Enterprise |
| **Facturación consolidada** | Una factura para una organización | Descuentos por volumen, compartición de RI/SP |

### Clases de almacenamiento de S3 (de la más barata a la más cara, según el README)
| Clase de almacenamiento | $/GB-mes | Caso de uso |
|---------------|-----------|----------|
| **Glacier Deep Archive** | 0,00099 $ | Archivo a largo plazo, recuperación en horas |
| **Glacier Flexible Retrieval** | 0,0036 $ | Archivo, de minutos a horas |
| **Glacier Instant Retrieval** | 0,004 $ | Archivo, acceso en milisegundos |
| **One Zone-IA** | 0,01 $ | Acceso poco frecuente, datos recreables |
| **Standard-IA** | 0,0125 $ | Acceso poco frecuente, requiere Multi-AZ |
| **Standard** | 0,023 $ | Acceso frecuente |
| **Intelligent-Tiering** | Nivel de 0,023 $ + 0,0025 $ de monitorización | Acceso desconocido / cambiante |

## 🔥 Temas frecuentes del examen

### 1. Reserved Instances
```
COMPROMISO: 1 o 3 años, hasta 72 % menos que On-Demand

OPCIONES DE PAGO (más pago inicial = mayor descuento):
├── All Upfront     → mayor descuento, sin cargo mensual
├── Partial Upfront → intermedio
└── No Upfront      → menor descuento, cargo mensual

TIPOS:
├── Standard    → mayor descuento, no puede cambiar de familia,
│                 SÍ puede venderse en el RI Marketplace
├── Convertible → menor descuento, puede cambiar familia/SO/tenencia,
│                 NO puede venderse en el Marketplace
└── Scheduled   → heredado, ya no se vende a clientes nuevos

ALCANCE:
├── Regional → cualquier AZ de la región, flexibilidad de tamaño, SIN reserva de capacidad
└── Zonal    → una AZ, RESERVA capacidad, sin flexibilidad de tamaño
```

**Consejo de examen**: ¿Necesitas capacidad garantizada + descuento? RI zonal (o Capacity Reservation + Savings Plan/RI).

### 2. Savings Plans
```
QUÉ: Compromiso de un gasto de $/hora durante 1 o 3 años

TIPOS:
├── Compute Savings Plans      → MÁS flexible, hasta 66 %
│   └── EC2 (cualquier familia/tamaño/SO/región), Fargate, Lambda
├── EC2 Instance Savings Plans → hasta 72 %
│   └── Limitado a una familia de instancias en una región
│       (flexible en tamaño, SO, tenencia)
└── SageMaker Savings Plans    → hasta 64 %

PAGO: All / Partial / No Upfront

EXCESO: El uso por encima del compromiso se factura a On-Demand
```

**Consejo de examen**: "Varias regiones / mezcla de EC2, Fargate y Lambda" = Compute Savings Plan.

### 3. Spot Instances
```
DESCUENTO: Hasta 90 %
CÓMO: Capacidad EC2 sobrante; AWS puede reclamarla
AVISO: 2 minutos (metadatos de instancia + EventBridge/CloudWatch Events)

TIPOS DE SOLICITUD:
├── One-time   → se cierra después de cumplirse
└── Persistent → relanza tras una interrupción hasta cancelarse

SPOT FLEET (Spot + On-Demand opcional, capacidad objetivo):
├── Precio más bajo
├── Diversificado
├── Capacidad optimizada
└── Precio/capacidad optimizado

BUENO PARA: lotes, CI/CD, big data (EMR), HPC, capa web sin estado
             detrás de un balanceador, contenedores tolerantes a fallos
MALO PARA:  bases de datos, aplicaciones críticas sin tolerancia a fallos
```

**Consejo de examen**: "Puede interrumpirse" o "hora de inicio/fin flexible" = Spot. "No debe perder datos" = no Spot.

### 4. Dedicated Hosts frente a Dedicated Instances y Capacity Reservations
```
DEDICATED HOST:
├── Un servidor físico completo para ti
├── Visibilidad de sockets/cores, control de ubicación
├── BYOL con licencias por socket / por core
└── El más caro, precio por host

DEDICATED INSTANCE:
├── Aislamiento de hardware, sin visibilidad del servidor
└── Precio por instancia, más barato que los Hosts

CAPACITY RESERVATION:
├── Reserva capacidad en UNA AZ, sin compromiso
├── Se factura a tarifa On-Demand se use o no
└── Combínala con RI / Savings Plan para obtener descuento
```

### 5. Cost Explorer
```
QUÉ: Visualizar, analizar y pronosticar el gasto
FILTRAR / AGRUPAR POR: servicio, cuenta vinculada, región, etiqueta, tipo de instancia

RECOMENDACIONES:
├── Recomendaciones de Reserved Instances
├── Recomendaciones de Savings Plans
└── Recomendaciones de ajuste de tamaño

TAMBIÉN: Previsión, acceso por API
MIRA ATRÁS (historial) + pronostica hacia delante
```

### 6. AWS Budgets
```
TIPOS DE PRESUPUESTO (4):
├── Cost             → gasto frente a un umbral en $
├── Usage            → horas/GB/solicitudes
├── Savings Plans    → utilización / cobertura
└── Reservation      → utilización / cobertura de RI

ALERTAS:
├── Actual     → umbral ya superado
└── Forecasted → se prevé superarlo (basado en ML)

NOTIFICAR: Email, SNS (automatización), Chatbot (Slack/Chime)

BUDGET ACTIONS:
├── Aplicar una política de IAM (p. ej., denegar nuevos lanzamientos de EC2)
├── Aplicar una SCP (en Organizations)  [comportamiento real de AWS]
└── Detener instancias EC2 / RDS

PRECIO: Los 2 primeros presupuestos son gratis; después, 0,02 $/día por presupuesto
```

**Consejo de examen**: Budgets = alertas proactivas y respuesta automatizada. Cost Explorer = análisis. No los confundas.

### 7. Cost and Usage Report (CUR)
```
QUÉ: El conjunto de datos de facturación más completo, detalle línea a línea
ENTREGA: En un bucket de S3
FORMATO: CSV o Parquet (Parquet = comprimido, columnar)
GRANULARIDAD: Horaria, diaria, mensual
INCLUYE: IDs de recursos, uso, coste, etiquetas, detalles de RI/SP

PATRÓN:
CUR → S3 → Athena (SQL) → QuickSight (paneles)
```

### 8. Etiquetas de asignación de costes
```
TIPOS:
├── Etiquetas definidas por el usuario (p. ej., Project=website)
└── Etiquetas generadas por AWS (p. ej., aws:createdBy)

REGLAS:
├── DEBEN activarse en la consola de Billing
├── Aparecen en Cost Explorer y CUR (pueden tardar hasta ~24 horas)
├── No son retroactivas: solo se etiquetan los costes posteriores a la activación
└── Aplicar una estrategia de etiquetas coherente (estándar de nombres)

USO: showback / chargeback por proyecto, equipo, entorno
```

### 9. Organizations y facturación consolidada
```
BENEFICIOS:
├── UNA factura para todas las cuentas (función gratuita)
├── Descuentos por volumen del uso combinado (se alcanzan antes los tramos)
├── Compartición de Reserved Instances entre cuentas
└── Compartición de Savings Plans entre cuentas

PRÁCTICA:
├── Cuentas separadas por entorno / proyecto / equipo
├── Ver costes por cuenta en Cost Explorer (filtro de cuenta vinculada)
└── La misma estrategia de etiquetas en todas las cuentas
```

### 10. Costes de transferencia de datos
```
GRATIS:
├── Datos de ENTRADA desde Internet
├── Transferencia en la misma región entre muchos servicios (misma AZ es lo más seguro)
└── CloudFront al origen

CON CARGO:
├── Datos de SALIDA a Internet (por tramos: primeros 10 TB a 0,09 $/GB según el README)
├── Transferencia entre regiones
└── Transferencia entre AZ (cargo pequeño)

REDUCIRLO:
├── CloudFront (egreso más barato, menos accesos al origen)
├── Mantener recursos que se comunican mucho en la misma región/AZ
├── VPC Gateway Endpoints (S3, DynamoDB) en lugar de NAT Gateway
├── Direct Connect para volúmenes grandes y estables
└── Comprimir datos
```

### 11. Ahorro en almacenamiento y bases de datos
```
S3:
├── Políticas de ciclo de vida (Standard → IA → Glacier → expirar)
├── Intelligent-Tiering para patrones de acceso desconocidos
├── S3 Storage Class Analysis para conocer patrones de acceso
└── Abortar cargas multiparte incompletas

EBS:
├── gp3 en lugar de gp2 (base más barata, rendimiento ajustable)
├── Eliminar volúmenes no conectados y snapshots antiguos
└── sc1 (Cold HDD) para datos de rendimiento poco accedidos

RDS / AURORA:
├── Reserved Instances para bases de datos de producción
├── Ajustar tamaño; detener dev/test cuando estén inactivos
├── Aurora Serverless para cargas variables
└── Multi-AZ solo donde sea necesario

DYNAMODB:
├── On-Demand para tráfico impredecible
├── Provisioned + auto scaling para tráfico predecible
├── Capacidad reservada para uso provisionado estable
└── TTL para expirar elementos antiguos sin coste de escritura
```

### 12. Free Tier y conceptos básicos de precios
```
TRES TIPOS DE FREE TIER:
├── Always Free  → Lambda 1M solicitudes/mes, DynamoDB 25 GB, SNS 1M publicaciones
├── 12 Months    → EC2 750 h/mes t2/t3.micro, S3 5 GB, RDS 750 h/mes
└── Trials       → corto plazo (p. ej., Inspector, QuickSight)

PAGO POR USO:
├── Computación   → por segundo (Linux, mínimo 60 segundos) o por hora
├── Almacenamiento → por GB-mes
└── Transferencia  → ENTRADA gratis, SALIDA con cargo

FACTURACIÓN DE LAMBDA: solicitudes (0,20 $ por 1M después del 1M gratis)
                        + duración en GB-segundos (memoria x tiempo)
```

## 🧠 Escenarios habituales del examen

| Escenario | Respuesta |
|----------|--------|
| Servidor de base de datos estable 24/7 durante 3 años | Reserved Instances o Savings Plans (3 años) |
| Mezcla de EC2, Fargate y Lambda; se busca flexibilidad | Compute Savings Plans |
| Trabajo por lotes nocturno, reiniciable | Spot Instances |
| Dev/test usado solo en horario laboral | Detener según programación (o On-Demand) |
| Gasto por proyecto / equipo | Etiquetas de asignación de costes (activarlas) |
| Alerta cuando el coste mensual supera un límite | AWS Budgets (presupuesto de costes) |
| Alerta cuando la previsión superará el presupuesto | Alerta prevista de Budgets |
| Bloquear automáticamente nuevos lanzamientos al llegar al límite | Budget Action (política de IAM / SCP) |
| Encontrar instancias EC2 infrautilizadas | Compute Optimizer / ajuste de tamaño de Cost Explorer |
| Análisis SQL personalizado de líneas de facturación | CUR + Athena |
| Registros antiguos poco leídos, conservar barato | Ciclo de vida de S3 a Glacier / Deep Archive |
| Patrón de acceso a S3 desconocido o cambiante | S3 Intelligent-Tiering |
| Una factura y descuentos agrupados para muchas cuentas | Facturación consolidada de Organizations |
| Estimar el coste de una nueva arquitectura | Pricing Calculator |
| BYOL con licencia por socket | Dedicated Hosts |
| Instancias privadas que descargan de S3 vía NAT, factura alta | S3 Gateway VPC Endpoint |
| Usuarios globales descargando objetos grandes, egreso alto | CloudFront |
| Tráfico impredecible en DynamoDB | Modo de capacidad On-Demand |

## 🚀 Consejos de aprendizaje rápido

### Árbol de decisión: precios de EC2
```
¿La carga de trabajo puede interrumpirse?
├── SÍ → Spot (hasta 90 %)
└── NO
    ├── ¿Estable durante 1-3 años?
    │   ├── ¿Necesitas flexibilidad (familia/región/Fargate/Lambda)? → Compute Savings Plans
    │   ├── ¿Misma familia en una región? → EC2 Instance Savings Plans / Standard RI
    │   └── ¿Podrías cambiar el tipo de instancia? → Convertible RI
    ├── ¿Corta o impredecible? → On-Demand
    └── ¿Licencia/cumplimiento en servidor físico? → Dedicated Hosts
```

### Árbol de decisión: ¿qué herramienta de costes?
```
¿Quieres VER dónde se fue el dinero?        → Cost Explorer
¿Quieres un LÍMITE o una ALERTA?            → Budgets
¿Quieres los DATOS detallados en bruto?     → CUR (+ Athena / QuickSight)
¿Quieres AGRUPAR el coste por proyecto?     → Etiquetas de asignación de costes
¿Quieres PLANIFICAR el coste de una nueva carga? → Pricing Calculator
¿Quieres REDUCIR el desperdicio de lo que ya corre? → Compute Optimizer / Trusted Advisor
¿Quieres UNIR las facturas de muchas cuentas? → Facturación consolidada
```

## ⚡ Datos rápidos

- Spot: hasta **90 %**; RI y EC2 Instance Savings Plans: hasta **72 %**; Compute Savings Plans: hasta **66 %**
- Spot da un aviso de interrupción de **2 minutos**
- Los plazos de RI son de **1 o 3 años**; las Standard RI pueden venderse en el **RI Marketplace**, las Convertible no
- Las RI regionales **no** reservan capacidad; las zonales sí
- Las Scheduled RI y los Spot Blocks están **obsoletos / en desuso**
- Las Capacity Reservations se facturan se usen o no
- Budgets: **los 2 primeros gratis**, después **0,02 $/día** cada uno; 4 tipos: Cost, Usage, Savings Plans, Reservation
- CUR son los datos de facturación **más detallados**; se entregan en **S3**
- Las etiquetas deben **activarse** en Billing; pueden tardar hasta unas **24 horas** en aparecer
- La facturación consolidada es **gratuita** y permite descuentos por volumen y compartición de RI/SP
- Los datos **de entrada** son gratuitos; los datos **de salida** a Internet tienen cargo
- Lambda: las primeras **1M solicitudes** al mes son gratis; después, 0,20 $ por 1M
- Tipos de Free Tier: **Always Free**, **12 Months**, **Trials**
- Compute Optimizer se basa en ML y requiere **opt-in**
- Las comprobaciones completas de costes de Trusted Advisor requieren soporte **Business o Enterprise**
- Elimina volúmenes EBS no conectados y Elastic IPs sin usar (las inactivas cuestan dinero)

## 🚀 Repaso maestro de 5 minutos

### Patrones de coste habituales
```
1. BASE ESTABLE + PICOS
   Savings Plans / RI para la base + Auto Scaling On-Demand para los picos
   + Spot para la parte interrumpible

2. BIG DATA / LOTES
   EMR o trabajadores por lotes en Spot, checkpoint en S3

3. RETENCIÓN DE REGISTROS
   S3 Standard → ciclo de vida → Glacier → Deep Archive → expirar

4. GOBIERNO MULTICUENTA
   Organizations → Facturación consolidada → etiquetas → Budgets por cuenta
   → CUR → Athena → QuickSight

5. SUBNET PRIVADA A S3
   EC2 → Gateway VPC Endpoint → S3 (sin cargo de procesamiento de NAT)

6. AHORRO EN DEV/TEST
   Detener instancias fuera de horario, Aurora Serverless, tamaños más pequeños
```

### Errores comunes que hay que evitar
❌ Comprar compromisos de 3 años para cargas que pueden desaparecer
❌ Usar Spot para bases de datos o trabajos no reiniciables
❌ Olvidar activar las etiquetas de asignación de costes
❌ Esperar que las etiquetas se apliquen al gasto pasado
❌ Confundir Budgets (alertas) con Cost Explorer (análisis)
❌ Elegir EC2 Instance Savings Plans cuando se necesita flexibilidad entre regiones
❌ Dejar volúmenes EBS no conectados, snapshots antiguos y Elastic IPs inactivas
❌ Sobreaprovisionar "por si acaso" en lugar de ajustar el tamaño y escalar
❌ Mover datos entre regiones/AZ innecesariamente
❌ Usar Capacity Reservations esperando un descuento

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)

1. ¿Opción de EC2 más barata para trabajo interrumpible? __
2. ¿El Savings Plan más flexible? __
3. ¿Qué herramienta envía una alerta cuando el gasto previsto supera un límite? __
4. ¿Dónde se entrega CUR y qué se usa para consultarlo? __
5. ¿Qué debes hacer antes de que una etiqueta aparezca en Cost Explorer? __
6. ¿Se pueden vender Convertible RI en el Marketplace? __
7. ¿Qué servicio ofrece recomendaciones de ajuste de tamaño basadas en ML? __
8. ¿Qué opción de EC2 admite licencias BYOL por socket? __
9. ¿Cómo evitar los cargos de NAT Gateway al acceder a S3 de forma privada? __
10. ¿Qué función agrupa los descuentos por volumen entre cuentas? __

---

## ⏱️ Próximos pasos
- Tiempo dedicado: ~40-50 min
- Práctica: memorizar los casos de uso de los modelos de precios y el selector de herramientas de costes
- Listo para: preguntas de práctica de optimización de costes
- Preguntas de práctica: [Preguntas de práctica del Módulo 13](./PRACTICE-QUESTIONS.es.md)
- Diagramas de arquitectura: [Diagramas del Módulo 13](./DIAGRAMS.md)
- Continuar con: [Módulo 14 - Práctica](../14-Practice/FAST-LEARN.md)

---

**Respuestas rápidas**:
1) Spot Instances
2) Compute Savings Plans
3) AWS Budgets (alerta prevista)
4) Amazon S3; Athena (después QuickSight para visualizaciones)
5) Activarla en la consola de Billing (y esperar hasta ~24 horas)
6) No (solo las Standard RI)
7) AWS Compute Optimizer
8) Dedicated Hosts
9) Gateway VPC Endpoint
10) Facturación consolidada (AWS Organizations)
