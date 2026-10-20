# 09: Monitorización y gestión - Aprendizaje ultrarrápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## CloudWatch

### Métricas de CloudWatch
- **Servicios de AWS**: automáticas (CPU, red, disco, estado)
- **Predeterminado**: intervalos de 5 min
- **Monitorización detallada**: intervalos de 1 min (costo adicional)
- **Métricas personalizadas**: API PutMetricData, intervalos de 1 s posibles
- **Memoria de EC2**: NO predeterminada (se necesita CloudWatch Agent)

### Alarmas de CloudWatch
- **Estados**: OK, ALARM, INSUFFICIENT_DATA
- **Período**: de 10 s a 1 día
- **Acciones**: SNS, Auto Scaling, acción de EC2 (detener/terminar/reiniciar)
- **Alarmas compuestas**: AND/OR de varias alarmas

### CloudWatch Logs
- **Grupos de registro**: colección de flujos de registro
- **Flujos de registro**: secuencia de eventos de registro
- **Retención**: de 1 día a 10 años (nunca caducar)
- **Filtros de suscripción**: transmitir a Lambda, Kinesis, Firehose
- **Filtros de métricas**: extraer métricas de los registros
- **CloudWatch Logs Insights**: lenguaje de consulta para registros

### CloudWatch Agent
- **Recopilar registros y métricas** de EC2 y entornos locales
- **Métricas**: memoria, disco, procesos, netstat
- **Registros**: registros de aplicaciones, registros del sistema
- **Agente unificado**: registros + métricas

### Paneles de control de CloudWatch
- **Visualizar métricas**
- **Global** (entre regiones)
- **3 paneles de control gratis** (hasta 50 métricas)
- **Actualización automática**: de 1 min a 15 min

### EventBridge (CloudWatch Events)
- **Reaccionar a eventos** de servicios de AWS
- **Programación**: expresiones cron/rate
- **Patrón de evento**: coincidir con eventos específicos
- **Destinos**: Lambda, SQS, SNS, Step Functions, etc.

## CloudTrail
- **Registro de llamadas a la API** (gobernanza, cumplimiento, auditoría)
- **Quién, qué, cuándo, dónde**: usuario, acción, hora, IP
- **Historial de eventos**: 90 días gratis
- **Rastros (trails)**: almacenamiento a largo plazo en S3
- **Eventos de administración**: plano de control (gratis para el rastro)
- **Eventos de datos**: plano de datos (S3 GetObject, Lambda invoke) - de pago
- **Insights**: detectar actividad de API inusual (ML)

### Casos de uso de CloudTrail
- Análisis de seguridad, seguimiento de cambios en recursos, cumplimiento
- Solución de problemas, investigación forense

## AWS Config
- **Auditar configuraciones de recursos**
- **Registrar cambios** a lo largo del tiempo
- **Cumplimiento**: evaluar según reglas
- **Remediación**: corregir automáticamente lo no compatible (automatización de SSM)
- **No es gratuito**: se paga por elemento de configuración + evaluación de reglas

### Componentes de Config
- **Elementos de configuración**: instantánea de la configuración de un recurso
- **Historial de configuración**: cambios a lo largo del tiempo
- **Grabador de configuración**: registra cambios
- **Reglas de Config**: evaluación de cumplimiento (administradas por AWS o personalizadas)
- **Conformance packs**: colección de reglas + remediación

### Casos de uso de Config
- Auditoría de cumplimiento, análisis de seguridad
- Gestión de cambios, solución de problemas
- Ejemplos de reglas: versionado de buckets de S3, EBS cifrado, etiquetas obligatorias

## CloudWatch frente a CloudTrail frente a Config
| Servicio | Qué monitoriza | Caso de uso |
|---------|------------------|----------|
| CloudWatch | Métricas de rendimiento, registros | Rendimiento, alarmas |
| CloudTrail | Llamadas a la API (quién hizo qué) | Seguridad, auditoría |
| Config | Cambios de configuración de recursos | Cumplimiento, gobernanza |

## X-Ray
- **Trazabilidad distribuida**
- **Rastrear solicitudes** entre microservicios
- **Mapa de servicios**: representación visual
- **Segmentos**: trabajo realizado por un único componente
- **Subsegmentos**: medición detallada
- **Anotaciones**: indexadas para el filtrado
- **Metadatos**: no indexados
- **Muestreo**: reducir el costo (rastrear un % de las solicitudes)

### Casos de uso de X-Ray
- Identificar cuellos de botella de rendimiento
- Comprender las dependencias
- Encontrar errores y excepciones
- Localizar problemas en microservicios

## Trusted Advisor
- **Recomendaciones de buenas prácticas**
- **5 categorías**: optimización de costos, rendimiento, seguridad, tolerancia a fallos, límites de servicio
- **Gratis**: 7 comprobaciones principales (soporte Basic/Developer)
- **De pago**: todas las comprobaciones (soporte Business/Enterprise)

### Comprobaciones principales (gratis)
- Permisos de buckets de S3
- Grupos de seguridad (puertos sin restricciones)
- Uso de IAM
- MFA en la cuenta raíz
- Instantáneas públicas de EBS
- Instantáneas públicas de RDS
- Límites de servicio

### Todas las comprobaciones (de pago)
- Acceso completo a todas las recomendaciones
- Integración con CloudWatch
- Acceso programático mediante API

## Systems Manager (SSM)

### Características clave de SSM
- **Gestionar servidores EC2 y locales**
- **Gratis** (se paga por los recursos subyacentes)
- **SSM Agent**: debe instalarse (preinstalado en Amazon Linux 2, Ubuntu)

### Componentes de SSM

**Session Manager**
- **Acceso seguro por shell** sin SSH ni host bastión
- Sin puertos de entrada, sin claves SSH
- Auditoría con CloudTrail
- Registrar sesiones en S3 o CloudWatch

**Run Command**
- Ejecutar comandos en varias instancias
- Control de tasa, umbral de errores
- Integración con IAM, CloudTrail
- No requiere SSH

**Patch Manager**
- Automatizar la aplicación de parches del sistema operativo
- Líneas base de parches, ventanas de mantenimiento
- Informes de cumplimiento

**Parameter Store**
- **Almacenamiento seguro** para configuración y secretos
- **Gratis** (nivel estándar)
- Estructura **jerárquica** (`/app/prod/db-password`)
- **Integración**: CloudFormation, Lambda, ECS
- **SecureString**: cifrado con KMS

**Automation**
- Automatizar tareas de mantenimiento habituales
- Runbooks predefinidos
- Integración con Lambda, EventBridge

**Inventory**
- Recopilar metadatos de las instancias
- Sistema operativo, aplicaciones, configuraciones
- Consultar con Resource Data Sync

**State Manager**
- Mantener la configuración del estado deseado
- Aplicar configuraciones automáticamente

## Personal Health Dashboard
- **Alertas y orientación** para eventos de AWS
- **Notificaciones proactivas** para actividades programadas
- Vista **personalizada** (no es el estado general de AWS)

## Service Health Dashboard
- **Estado público de los servicios de AWS**
- **General** (no específico de la cuenta)
- Datos históricos

## Consejos rápidos para el examen
- **CloudWatch**: métricas, alarmas, registros, paneles de control
- **CloudWatch Agent**: métricas de memoria para EC2
- **CloudTrail**: registro de API, 90 días gratis
- **Config**: configuración de recursos, cumplimiento
- **X-Ray**: trazabilidad distribuida, microservicios
- **Trusted Advisor**: buenas prácticas, 7 comprobaciones gratis
- **SSM Session Manager**: SSH sin SSH ni host bastión
- **SSM Parameter Store**: almacenamiento de configuración gratis
- **SSM Run Command**: ejecutar en varias instancias
- **Personal Health Dashboard**: alertas específicas de la cuenta
- **Monitorización detallada**: intervalos de 1 min (costo adicional)
- **Retención de CloudWatch Logs**: de 1 día a 10 años

---

> **Nota de revisión:** Trusted Advisor tiene actualmente seis categorías: optimización de costos, rendimiento, seguridad, tolerancia a fallos, excelencia operativa y cuotas de servicio. La fuente indica cinco categorías y denomina a la última «Service Limits»; el nombre actual es «Service Quotas».

> **Nota de revisión:** AWS Personal Health Dashboard forma parte actualmente de AWS Health Dashboard: la vista personalizada se denomina «Your account health» y la vista pública «Service health». La fuente conserva los nombres anteriores.
