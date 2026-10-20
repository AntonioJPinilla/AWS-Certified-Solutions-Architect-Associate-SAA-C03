# Módulo 09: Monitorización y gestión

> 🌐 **Idioma:** Español | [English version](README.md)

## Descripción general
Los servicios de monitorización y gestión permiten realizar un seguimiento del rendimiento, detectar problemas y mantener el cumplimiento. Este módulo abarca CloudWatch, CloudTrail, Config y Systems Manager.

## Objetivos de aprendizaje
- Monitorizar aplicaciones con CloudWatch
- Realizar un seguimiento de las llamadas a la API con CloudTrail
- Garantizar el cumplimiento con AWS Config
- Gestionar recursos con Systems Manager
- Optimizar el rendimiento con Trusted Advisor

---

## 1. Amazon CloudWatch

### ¿Qué es CloudWatch?
- Servicio de **monitorización y observabilidad**
- Recopilar y realizar un seguimiento de **métricas**
- Recopilar y monitorizar **archivos de registro**
- Establecer **alarmas** y automatizar acciones
- Visualizar con **paneles de control**

### Métricas de CloudWatch

**Métricas de servicios de AWS (automáticas)**
- EC2: CPU, red, disco, comprobaciones de estado
- EBS: operaciones de lectura y escritura
- S3: métricas de bucket
- RDS: conexiones a bases de datos, CPU
- Lambda: invocaciones, duración, errores
- **Monitorización predeterminada**: intervalos de 5 minutos
- **Monitorización detallada**: intervalos de 1 minuto (costo adicional)

**Métricas personalizadas**
- Publicar métricas propias con la API PutMetricData
- **Resolución estándar**: intervalos de 1 minuto
- **Alta resolución**: intervalos de 1 segundo
- Ejemplos: métricas de aplicaciones, métricas de negocio

**Métricas de memoria de EC2**
- **NO se incluyen de forma predeterminada** (solo CPU, red y disco)
- Es necesario instalar el **CloudWatch Agent** para enviar métricas de memoria

### Alarmas de CloudWatch

**Estados de las alarmas**
- **OK**: dentro del umbral
- **ALARM**: umbral superado
- **INSUFFICIENT_DATA**: datos insuficientes

**Acciones de las alarmas**
- **Auto Scaling**: escalar instancias EC2
- **Acciones de EC2**: detener, terminar, reiniciar, recuperar
- **SNS**: enviar notificaciones

**Alarmas compuestas**
- Combinar varias alarmas con lógica AND/OR
- Reducir el ruido de las alarmas

### CloudWatch Logs

**Grupos de registro**: colección de flujos de registro (p. ej., /aws/lambda/my-function)  
**Flujos de registro**: secuencia de eventos de registro (p. ej., ID de instancia)  
**Eventos de registro**: entradas de registro individuales con marca de tiempo  

**Orígenes de registros**
- **SDK**: registros de aplicaciones
- **CloudWatch Logs Agent**: EC2, en las instalaciones
- **Elastic Beanstalk**: registros de aplicaciones
- **ECS**: registros de contenedores
- **Lambda**: registros de funciones
- **VPC Flow Logs**: tráfico de red
- **API Gateway**: registros de solicitudes a la API
- **CloudTrail**: llamadas a la API (con filtro)
- **Route 53**: consultas de DNS

**Retención**
- **Nunca caducar** o hasta **10 años**
- Predeterminado: nunca caducar
- Se puede exportar a S3

**CloudWatch Logs Insights**
- **Consultar y analizar** datos de registro
- Lenguaje de consulta específico para este propósito
- Ejemplo: buscar errores, contar eventos, percentiles

**Filtros de métricas**
- Crear métricas a partir de datos de registro
- Ejemplo: contar las apariciones de «ERROR»
- Activar alarmas basadas en patrones de registro

**Suscripciones de registro**
- Procesamiento de registros en tiempo real
- Destinos:
  - **Kinesis Data Streams**: procesamiento en tiempo real
  - **Kinesis Data Firehose**: S3, Redshift
  - **Lambda**: procesamiento personalizado
- Se admiten suscripciones entre cuentas

### CloudWatch Agent
- **Recopilar registros y métricas** de EC2 y de entornos locales
- Métricas del sistema (memoria, uso de disco, procesos)
- **SSM Parameter Store** para una configuración centralizada
- **Agente unificado**: métricas + registros

### Paneles de control de CloudWatch
- **Visualizar métricas** y registros
- **Vista global**: entre regiones y entre cuentas
- **Paneles automáticos**: específicos de cada servicio (EC2, Lambda, etc.)
- Permite añadir gráficos, números y widgets de texto
- **Precio**: 3 paneles de control (hasta 50 métricas) gratis; después, 3 USD por panel al mes

### CloudWatch Events (ahora EventBridge)
- Consultar el módulo 08: EventBridge
- Programar trabajos cron
- Reaccionar a eventos de servicios de AWS

---

## 2. AWS CloudTrail

### ¿Qué es CloudTrail?
- Servicio de **gobernanza, cumplimiento y auditoría**
- **Registrar las llamadas a la API** realizadas en la cuenta de AWS
- **Quién, qué, cuándo y dónde**
- Habilitado de forma predeterminada (historial de 90 días)

### Eventos de CloudTrail

**Eventos de administración**
- Operaciones sobre recursos de AWS
- Ejemplos: crear una instancia EC2, modificar grupos de seguridad, adjuntar una política de IAM
- **Eventos de lectura**: operaciones de lectura (List, Describe, Get)
- **Eventos de escritura**: operaciones de modificación (Create, Delete, Update)
- **Habilitados de forma predeterminada**

**Eventos de datos**
- Operaciones sobre recursos dentro de un recurso
- Ejemplos: operaciones a nivel de objeto en S3, invocaciones de Lambda
- **Gran volumen** (deshabilitados de forma predeterminada)
- Se pueden registrar: operaciones sobre objetos de S3, ejecuciones de Lambda

**Eventos de Insights**
- Detectar **actividad inusual**
- Utiliza aprendizaje automático
- Ejemplos: ráfaga de acciones de IAM, aumento repentino del aprovisionamiento de recursos
- **Función de pago**

### Características de CloudTrail

**Rastros (trails)**
- Configurar qué eventos registrar
- Entregar a un **bucket de S3** (cifrado)
- Opcional: enviar a **CloudWatch Logs**
- **Multirregión** o **de una sola región**
- **Rastro de organización**: todas las cuentas de AWS Organizations

**Validación de integridad de archivos de registro**
- Garantizar que los registros no se han modificado
- Utiliza firmas digitales

**CloudTrail Lake**
- **Consultar registros de CloudTrail** con SQL
- Retener eventos hasta **7 años**
- Agregar registros de varias cuentas y regiones

### CloudTrail frente a CloudWatch

| Característica | CloudTrail | CloudWatch |
|---------|-----------|------------|
| **Propósito** | Auditoría de llamadas a la API | Monitorización del rendimiento |
| **Datos** | QUIÉN hizo QUÉ y CUÁNDO | Métricas, registros, eventos |
| **Caso de uso** | Seguridad, cumplimiento | Rendimiento, solución de problemas |
| **Ejemplo** | ¿Quién terminó la instancia EC2? | ¿Está alta la CPU? |

---

## 3. AWS Config

### ¿Qué es AWS Config?
- **Registrar y evaluar** configuraciones de recursos
- **Auditoría de cumplimiento**
- **Historial de configuración** y seguimiento de cambios
- **Monitorización continua**

### Características de AWS Config

**Grabador de configuración**
- Registra las configuraciones de recursos a lo largo del tiempo
- Almacena en S3
- Puede enviar a SNS para notificaciones

**Elementos de configuración**
- Instantánea de un recurso en un momento determinado
- Incluye: metadatos, atributos, relaciones y configuración

**Historial de configuración**
- Ver la configuración de un recurso a lo largo del tiempo
- Cronología de cambios

**Instantáneas de configuración**
- Colección de todos los elementos de configuración
- Se entregan a S3

### Reglas de Config

**Reglas administradas por AWS** (más de 190)
- Reglas predefinidas para buenas prácticas habituales
- Ejemplos:
  - `encrypted-volumes`: comprobar si los volúmenes EBS están cifrados
  - `s3-bucket-public-read-prohibited`: comprobar si los buckets de S3 son públicos
  - `iam-password-policy`: comprobar la política de contraseñas de IAM

**Reglas personalizadas**
- Funciones de Lambda para evaluar el cumplimiento
- Se activan por cambios de configuración o de forma periódica

**Remediación**
- **Remediación automática** mediante documentos de automatización de SSM
- Ejemplo: si un volumen EBS no está cifrado → eliminar el volumen (¡riesgoso!)
- Se pueden configurar reintentos

### Config Aggregator
- Agregar datos de Config de **varias cuentas y regiones**
- Vista centralizada del cumplimiento

### Config frente a CloudTrail

| Característica | Config | CloudTrail |
|---------|--------|-----------|
| **Enfoque** | Configuración de recursos | Llamadas a la API |
| **Pregunta** | ¿Cómo es el recurso? | ¿Quién hizo el cambio? |
| **Datos** | Estado de la configuración | Detalles de las llamadas a la API |
| **Ejemplo** | ¿Está abierto el puerto 22 del grupo de seguridad? | ¿Quién abrió el puerto 22? |

---

## 4. AWS Systems Manager (SSM)

### ¿Qué es Systems Manager?
- **Centro de operaciones** para recursos de AWS
- Gestionar servidores **EC2 y locales**
- Aplicación de parches, configuración y automatización
- **Servicio híbrido** (AWS + entornos locales)

### Características clave de SSM

#### Session Manager
- **Acceso seguro por shell** a EC2
- **Sin claves SSH, hosts bastión ni puertos abiertos**
- Registros de sesión enviados a S3 o CloudWatch
- Permisos de IAM para el control de acceso
- **Registro de auditoría** de todas las sesiones

#### Patch Manager
- **Automatizar la aplicación de parches** para el sistema operativo y las aplicaciones
- **Líneas base de parches**: qué parches instalar
- **Ventanas de mantenimiento**: cuándo aplicar los parches
- **Grupos de parches**: agrupar instancias para la aplicación de parches
- Informes de cumplimiento

#### Run Command
- **Ejecutar comandos** en instancias administradas
- No requiere SSH
- **Control de tasa** y **control de errores**
- Historial de comandos en CloudTrail
- Ejemplos: instalar software, ejecutar scripts, recopilar registros

#### State Manager
- **Mantener el estado deseado** de las instancias
- **Asociaciones**: vincular la configuración a las instancias
- Ejemplo: garantizar que el antivirus esté instalado y en ejecución

#### Parameter Store
- **Almacenamiento seguro** para configuración y secretos
- (Tratado en el módulo 07: Seguridad)
- **Almacenamiento jerárquico**: `/app/db/password`
- Integración con CloudFormation, Lambda, etc.
- **Estándar**: gratis, 4 KB, 10.000 parámetros
- **Avanzado**: 0,05 USD por parámetro, 8 KB, más de 100.000 parámetros

#### Inventory
- **Recopilar metadatos** de instancias administradas
- Sistema operativo, aplicaciones, configuración de red
- Consultar y visualizar con el panel de control de Inventory

#### Automation
- **Automatizar tareas habituales**
- **Runbooks** (documentos de automatización)
- Ejemplos: crear una AMI, aplicar parches a instancias, reiniciar servicios
- Integración con Config para la corrección automática

#### Fleet Manager
- **Vista centralizada** de las instancias administradas
- Explorador del sistema de archivos
- Contadores de rendimiento
- Editor del registro de Windows

---

## 5. AWS Trusted Advisor

### ¿Qué es Trusted Advisor?
- **Recomendaciones de buenas prácticas**
- Orientación en tiempo real
- **Cinco categorías**:
  1. **Optimización de costos**: reducir costos
  2. **Rendimiento**: mejorar el rendimiento
  3. **Seguridad**: cerrar brechas de seguridad
  4. **Tolerancia a fallos**: aumentar la disponibilidad
  5. **Límites de servicio**: comprobar las cuotas de servicio

### Planes de soporte

**Soporte Basic/Developer**
- **7 comprobaciones principales** (gratis):
  - Permisos de buckets de S3
  - Grupos de seguridad: puertos específicos sin restricciones
  - Uso de IAM
  - MFA en la cuenta raíz
  - Instantáneas públicas de EBS
  - Instantáneas públicas de RDS
  - Límites de servicio (50 comprobaciones)

**Soporte Business/Enterprise**
- **Todas las comprobaciones** (más de 115 comprobaciones)
- **Integración con CloudWatch**
- **Acceso programático** mediante la API de AWS Support
- **Notificaciones semanales por correo electrónico**

### Notificaciones de Trusted Advisor
- Configurar CloudWatch Events para los cambios de estado
- Automatizar acciones basadas en las recomendaciones

---

## 6. AWS Health (Personal Health Dashboard)

### ¿Qué es AWS Health?
- **Vista personalizada** del estado de los servicios de AWS
- Alertas sobre eventos que afectan a tus recursos
- **Notificaciones proactivas**
- **Orientación para la remediación**

### Características de AWS Health

**Service Health Dashboard**
- Estado general de los servicios de AWS (público)
- Información histórica

**Personal Health Dashboard**
- Vista personalizada para TUS recursos
- Alertas para:
  - Mantenimiento programado
  - Degradación del servicio
  - Problemas específicos de la cuenta

**Integración con EventBridge**
- Automatizar respuestas a eventos de estado
- Ejemplo: si EC2 tiene mantenimiento programado → crear una instantánea

---

## 7. Amazon EventBridge (integración de monitorización)

### EventBridge para monitorización
- Reaccionar a alarmas de CloudWatch
- Reaccionar a eventos de AWS Health
- Reaccionar a comprobaciones de Trusted Advisor
- Activar la corrección automatizada

Ejemplo: alarma de CloudWatch → EventBridge → Lambda → corregir el problema

---

## Buenas prácticas de monitorización

### Monitorización de aplicaciones
✅ **Métricas de CloudWatch**: realizar un seguimiento del rendimiento  
✅ **CloudWatch Logs**: centralizar registros  
✅ **Alarmas de CloudWatch**: alertar sobre problemas  
✅ **X-Ray**: trazabilidad distribuida (no se trata en profundidad)  

### Monitorización de seguridad
✅ **CloudTrail**: todas las llamadas a la API  
✅ **Config**: cumplimiento de recursos  
✅ **GuardDuty**: detección de amenazas  
✅ **Security Hub**: hallazgos centralizados  

### Monitorización operativa
✅ **Systems Manager**: aplicar parches y configurar  
✅ **Trusted Advisor**: comprobaciones de buenas prácticas  
✅ **AWS Health**: eventos de estado del servicio  

---

## Preguntas de práctica

**Q1.** ¿Qué servicio registra las llamadas a la API realizadas en tu cuenta de AWS?
- A. CloudWatch
- B. CloudTrail
- C. AWS Config
- D. X-Ray

**Respuesta**: B

**Q2.** ¿Cómo se pueden recopilar métricas de memoria de instancias EC2?
- A. Habilitar la monitorización detallada
- B. Instalar CloudWatch Agent
- C. Usar CloudTrail
- D. Las métricas de memoria son automáticas

**Respuesta**: B

**Q3.** ¿Qué servicio ayuda a comprobar si los volúmenes EBS están cifrados?
- A. CloudWatch
- B. CloudTrail
- C. AWS Config
- D. Inspector

**Respuesta**: C

**Q4.** ¿Cuál es el período de retención de los eventos de CloudTrail en el historial de eventos?
- A. 30 días
- B. 60 días
- C. 90 días
- D. 180 días

**Respuesta**: C

---

## Puntos clave

✅ CloudWatch monitoriza métricas y registros; CloudTrail registra las llamadas a la API  
✅ Se necesita CloudWatch Agent para las métricas de memoria y disco de EC2  
✅ Config realiza un seguimiento de la configuración de recursos y del cumplimiento  
✅ Systems Manager para tareas operativas (parches, automatización, acceso seguro)  
✅ Session Manager elimina la necesidad de hosts bastión y claves SSH  
✅ Trusted Advisor proporciona recomendaciones de buenas prácticas  
✅ CloudTrail registra QUIÉN hizo QUÉ; Config muestra CÓMO es el recurso  
✅ Usar CloudWatch Logs Insights para el análisis de registros  
✅ EventBridge integra la monitorización con la automatización  
✅ Habilitar siempre CloudTrail en todas las regiones por seguridad  

---

**Módulo anterior**: [Módulo 08: Integración de aplicaciones](../08-Application-Integration/README.md)  
**Módulo siguiente**: [Módulo 10: Migración y transferencia](../10-Migration/README.md)

---

> **Nota de revisión:** Trusted Advisor tiene actualmente seis categorías: optimización de costos, rendimiento, seguridad, tolerancia a fallos, excelencia operativa y cuotas de servicio. La fuente indica cinco categorías y denomina a la última «Service Limits»; el nombre actual es «Service Quotas». El número de comprobaciones y su reparto por plan de soporte también cambian con el tiempo.

> **Nota de revisión:** AWS Personal Health Dashboard forma parte actualmente de AWS Health Dashboard: la vista personalizada se denomina «Your account health» y la vista pública «Service health». La fuente conserva los nombres anteriores.
