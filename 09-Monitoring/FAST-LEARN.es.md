# ⚡ Aprendizaje rápido - Monitorización y gestión

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)

> **Tiempo para completar**: 45-60 minutos | **Peso en el examen**: ~10-15 %

## 🎯 Conceptos imprescindibles (5 minutos)

### Selector de servicios de monitorización (CCTXE)
```
¿MÉTRICAS Y ALARMAS? → CloudWatch
¿REGISTRO DE LLAMADAS A LA API? → CloudTrail
¿CUMPLIMIENTO DE RECURSOS? → Config
¿TRAZABILIDAD DISTRIBUIDA? → X-Ray
¿AUTOMATIZACIÓN? → Systems Manager, EventBridge
```

**Truco mnemotécnico**: "CloudWatch Watches, CloudTrail Tracks, Config Checks, X-Ray eXamines" (CloudWatch observa, CloudTrail rastrea, Config comprueba, X-Ray examina)

## 📊 Tablas de referencia rápida

### CloudWatch frente a CloudTrail frente a Config
| Pregunta | Servicio | Qué captura |
|----------|---------|------------------|
| "¿Cómo está rindiendo mi aplicación?" | **CloudWatch** | Métricas, registros, alarmas |
| "¿Quién hizo qué y cuándo?" | **CloudTrail** | Llamadas a la API, acciones de usuarios |
| "¿Cumple el recurso?" | **Config** | Cambios de configuración |
| "¿Dónde está el cuello de botella?" | **X-Ray** | Trazas de solicitudes |

### Matriz de servicios de monitorización
| Servicio | Propósito | Tipo de datos | Retención |
|---------|---------|-----------|-----------|
| **CloudWatch Metrics** | Monitorización del rendimiento | Series temporales numéricas | 15 meses |
| **CloudWatch Logs** | Agregación de registros | Registros de texto | Configurable |
| **CloudWatch Alarms** | Alertar sobre umbrales | Basado en métricas | N/A |
| **CloudTrail** | Pista de auditoría | Eventos de API | 90 días (historial de eventos) |
| **Config** | Cumplimiento | Instantáneas de configuración | Configurable |
| **X-Ray** | Trazabilidad | Trazas de solicitudes | 30 días |

## 🔥 Temas frecuentes del examen

### 1. Conceptos básicos de CloudWatch
```
MÉTRICAS (qué monitorizar)
├── Métricas predeterminadas (gratis, intervalos de 5 min)
│   └── EC2: CPU, red, disco (NO memoria/espacio en disco)
├── Métricas personalizadas (con costo, cualquier intervalo)
│   └── Nivel de aplicación, memoria, espacio en disco
└── Monitorización detallada (intervalos de 1 min, costo adicional)

ALARMAS (cuándo alertar)
├── OK - Métrica dentro del umbral
├── ALARM - Métrica por encima del umbral
├── INSUFFICIENT_DATA - Datos insuficientes
└── Acciones: SNS, Auto Scaling, acciones de EC2

REGISTROS (registro centralizado)
├── Grupos de registro (agrupación de aplicaciones)
├── Flujos de registro (instancia/recurso)
├── Filtros de métricas (extraer métricas de los registros)
├── Insights (consultar y analizar)
└── Exportar a S3 (archivo)

EVENTOS/EVENTBRIDGE (automatización)
├── Basados en programación (cron)
├── Basados en eventos (cambios de estado)
└── Destinos: Lambda, SNS, SQS, etc.
```

**Truco mnemotécnico**: "MALE" = Metrics, Alarms, Logs, Events (métricas, alarmas, registros, eventos)

### 2. Métricas de CloudWatch - Datos importantes
```
MÉTRICAS PREDETERMINADAS DE EC2 (cada 5 min, gratis)
✅ CPUUtilization
✅ NetworkIn/Out
✅ DiskReadOps/WriteOps
✅ StatusCheckFailed

NO PREDETERMINADAS (requieren métricas personalizadas o CloudWatch Agent)
❌ Uso de memoria
❌ Uso de espacio en disco
❌ Uso de swap
❌ Número de procesos

RESOLUCIÓN ESTÁNDAR: 1 minuto
ALTA RESOLUCIÓN: 1 segundo (solo métricas personalizadas)
```

### 3. Características clave de CloudTrail
```
QUÉ REGISTRA:
├── Eventos de administración (plano de control)
│   └── CreateBucket, TerminateInstance, etc.
├── Eventos de datos (plano de datos, de pago)
│   └── S3 GetObject, Lambda Invoke, DynamoDB PutItem
└── Eventos de Insights (actividad inusual, basada en ML)

ENTREGA:
├── Historial de eventos: 90 días (gratis, consola)
├── Rastro (trail): entrega continua a S3
├── CloudWatch Logs: monitorización en tiempo real
└── EventBridge: activar respuestas automatizadas

VALIDACIÓN:
├── Validación de integridad de archivos de registro
├── Archivos de resumen (firmas hash)
└── Detectar manipulación
```

**Consejo para el examen**: CloudTrail es específico de cada región a menos que se cree un rastro multirregión

### 4. Reglas de AWS Config
```
TIPOS:
├── Reglas administradas por AWS (predefinidas, más de 200)
│   └── s3-bucket-public-read-prohibited
│   └── required-tags
│   └── encrypted-volumes
└── Reglas personalizadas (basadas en Lambda)

CUMPLIMIENTO:
├── Compatible (cumple los requisitos)
├── No compatible (infringe las reglas)
└── No aplicable (no se aplica)

REMEDIACIÓN:
├── Remediación manual
├── Automática (automatización de Systems Manager)
└── Ejemplo: habilitar el cifrado automáticamente
```

## 💡 Escenarios habituales del examen

### Escenario 1: Monitorizar la memoria de EC2
**P**: CloudWatch no muestra el uso de memoria de EC2
**✅ RESPUESTA**: instalar CloudWatch Agent en EC2 y publicar métricas personalizadas

### Escenario 2: Auditar quién eliminó un objeto de S3
**P**: es necesario saber quién eliminó un objeto específico de S3
**✅ RESPUESTA**: CloudTrail con eventos de datos de S3 habilitados

### Escenario 3: Escalado automático basado en una métrica personalizada
**P**: escalar EC2 según la profundidad de la cola de la aplicación
**✅ RESPUESTA**: publicar una métrica personalizada en CloudWatch → alarma de CloudWatch → Auto Scaling

### Escenario 4: Alertar sobre una CPU alta
**P**: recibir una notificación cuando la CPU de EC2 supere el 80 % durante 5 minutos
**✅ RESPUESTA**: alarma de CloudWatch sobre CPUUtilization → tema de SNS

### Escenario 5: Encontrar el cuello de botella de rendimiento
**P**: una aplicación distribuida va lenta y hay que encontrar qué servicio causa el retraso
**✅ RESPUESTA**: AWS X-Ray (trazabilidad distribuida)

### Escenario 6: Garantizar que todos los buckets de S3 están cifrados
**P**: verificar continuamente el cumplimiento del cifrado de los buckets de S3
**✅ RESPUESTA**: AWS Config con la regla s3-bucket-server-side-encryption-enabled

### Escenario 7: Automatizar la respuesta a un evento de seguridad
**P**: revocar automáticamente una clave de IAM si se expone
**✅ RESPUESTA**: GuardDuty → EventBridge → Lambda (revocar la clave)

### Escenario 8: Centralizar registros de varias cuentas
**P**: agregar registros de 50 cuentas de AWS
**✅ RESPUESTA**: CloudWatch Logs con suscripciones entre cuentas

## 🎓 Consejos de aprendizaje rápido

### Estados de las alarmas de CloudWatch
```
OK → ALARM → OK (ciclo)

TRANSICIONES:
├── OK a ALARM: la métrica superó el umbral
├── ALARM a OK: la métrica volvió a la normalidad
└── Cualquiera a INSUFFICIENT_DATA: faltan datos

ACCIONES (se pueden configurar por estado):
├── OK: acción opcional
├── ALARM: enviar notificación, escalar, etc.
└── INSUFFICIENT_DATA: acción opcional
```

### Ejemplos de consultas de CloudWatch Logs Insights
```
# Find errors in last hour
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20

# Count by status code
stats count() by status_code

# Average response time
stats avg(response_time) by bin(5m)
```

### Capacidades de Systems Manager
```
PATCH MANAGER
└── Automatizar la aplicación de parches del sistema operativo

SESSION MANAGER
└── Acceso seguro por shell (sin claves SSH)

RUN COMMAND
└── Ejecutar comandos en el parque de instancias

PARAMETER STORE
└── Almacenamiento seguro de secretos y configuración

AUTOMATION
└── Runbooks para tareas habituales

STATE MANAGER
└── Mantener el estado deseado

INVENTORY
└── Recopilar metadatos de las instancias
```

## 📝 Datos rápidos

### Retención de métricas de CloudWatch
- **< 60 segundos** (alta resolución): 3 horas
- **60 segundos** (1 minuto): 15 días
- **300 segundos** (5 minutos): 63 días
- **3600 segundos** (1 hora): 455 días
- **Agregadas**: 15 meses

### Conceptos de CloudWatch Logs
```
JERARQUÍA DE REGISTROS:
└── Grupo de registro (aplicación)
    └── Flujo de registro (instancia/contenedor)
        └── Eventos de registro (registros individuales)

CARACTERÍSTICAS:
├── Retención: de 1 día a 10 años, nunca caducar
├── Cifrado: KMS en reposo
├── Exportación: a S3 (hasta 12 horas de retraso)
├── Suscripción: en tiempo real a Lambda, Kinesis, etc.
└── Insights: consultas similares a SQL
```

### CloudTrail frente a VPC Flow Logs
| Característica | CloudTrail | VPC Flow Logs |
|---------|------------|---------------|
| **Qué** | Llamadas a la API | Tráfico de red |
| **Nivel** | Cuenta | VPC/subred/ENI |
| **Formato** | JSON | Delimitado por espacios |
| **Almacenamiento** | S3, CloudWatch Logs | S3, CloudWatch Logs |
| **Uso** | Auditar acciones | Solucionar problemas de red |

### Conceptos de X-Ray
```
SEGMENTOS: solicitud/respuesta de un único servicio
SUBSEGMENTOS: medición detallada (llamadas a bases de datos, solicitudes HTTP)
TRAZAS: ruta de la solicitud de extremo a extremo
MAPA DE SERVICIOS: representación visual de la arquitectura
ANOTACIONES: metadatos indexados (se pueden buscar)
METADATOS: datos no indexados

MUESTREO: controlar el costo (no todas las solicitudes)
└── Predeterminado: primera solicitud/s + 5 % a partir de entonces
```

## 🚀 Repaso maestro de 5 minutos

### Árbol de decisión de monitorización
```
1. ¿Qué necesitas?
   RENDIMIENTO → métricas de CloudWatch
   QUIÉN LO HIZO → CloudTrail
   CUMPLIMIENTO → Config
   CUELLOS DE BOTELLA → X-Ray
   
2. Para CloudWatch, ¿qué específicamente?
   MÉTRICAS → datos de rendimiento
   REGISTROS → registros de aplicaciones
   ALARMAS → notificaciones
   EVENTOS → automatización
   
3. Para el registro, ¿cuál es el origen?
   APLICACIÓN → CloudWatch Logs
   LLAMADAS A LA API → CloudTrail
   RED → VPC Flow Logs
   EQUILIBRADOR DE CARGA → registros de acceso de ALB/NLB
```

### Buenas prácticas de CloudWatch
✅ Usar monitorización detallada para cargas de trabajo críticas
✅ Configurar alarmas para métricas clave
✅ Agregar registros en CloudWatch Logs
✅ Usar filtros de métricas para extraer métricas de los registros
✅ Establecer períodos de retención de registros adecuados
✅ Usar CloudWatch Insights para el análisis de registros
✅ Habilitar la monitorización entre regiones y cuentas
✅ Usar paneles de control para la visualización

### Patrones de monitorización habituales
```
1. PATRÓN DE ESCALADO AUTOMÁTICO
   Métrica de CloudWatch → alarma → política de Auto Scaling
   
2. PATRÓN DE ALERTAS
   Alarma de CloudWatch → SNS → correo electrónico/SMS/Lambda
   
3. PATRÓN DE ANÁLISIS DE REGISTROS
   Aplicación → CloudWatch Logs → filtro de métricas → alarma
   
4. PATRÓN DE CUMPLIMIENTO
   Regla de Config → no compatible → EventBridge → Lambda (remediar)
   
5. RESPUESTA A INCIDENTES
   GuardDuty/CloudTrail → EventBridge → Lambda → SNS
```

### Errores comunes que hay que evitar
❌ Esperar métricas de memoria de EC2 en las métricas predeterminadas (se necesita el agente)
❌ No habilitar CloudTrail en todas las regiones
❌ Olvidar que los eventos de datos de CloudTrail tienen un costo adicional
❌ No establecer la retención de registros (costos innecesarios)
❌ Usar CloudWatch cuando se necesita una pista de auditoría (usar CloudTrail)
❌ No usar filtros de métricas para extraer datos de los registros
❌ Crear demasiadas métricas personalizadas de alta resolución (costoso)
❌ No configurar correctamente las acciones de las alarmas

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)

1. ¿CloudWatch monitoriza la memoria de EC2 de forma predeterminada? __
2. ¿Qué servicio realiza un seguimiento de las llamadas a la API? __
3. ¿Durante cuánto tiempo es gratuito el historial de eventos de CloudTrail? __
4. ¿Qué servicio comprueba el cumplimiento de los recursos? __
5. ¿Qué servicio proporciona trazabilidad distribuida? __
6. ¿Cuál es la retención predeterminada de CloudWatch Logs? __
7. ¿Puede CloudTrail registrar eventos de datos de forma predeterminada? __
8. ¿Cuál es el intervalo predeterminado de las métricas de CloudWatch? __

---

### Panel de control de CloudWatch
```
CARACTERÍSTICAS:
├── Varias regiones en una sola vista
├── Actualización automática
├── Se puede compartir (público o dentro de la cuenta)
├── Tipos de widgets: línea, número, indicador, etc.
└── Gratis: 3 paneles de control (50 métricas cada uno)
    De pago: 3 USD por panel de control al mes
```

### EventBridge (CloudWatch Events)
```
ORÍGENES DE EVENTOS:
├── Servicios de AWS (cambio de estado de EC2, etc.)
├── Aplicaciones personalizadas
├── Socios SaaS
└── Programados (expresiones cron/rate)

DESTINOS (más de 20 servicios de AWS):
├── Funciones Lambda
├── Temas de SNS
├── Colas de SQS
├── Step Functions
├── Tareas de ECS
├── Systems Manager
└── Y muchos más

REGLAS: filtrar eventos → enrutar a destinos
```

### AWS Personal Health Dashboard
- **Service Health Dashboard**: estado global de los servicios de AWS
- **Personal Health Dashboard**: alertas específicas de la cuenta
  - Afectan a TUS recursos
  - Notificaciones proactivas
  - Orientación detallada para la remediación
  - Integración con EventBridge

## ⏱️ Próximos pasos
- Tiempo dedicado: ~45-60 min
- Práctica: crear una alarma de CloudWatch, habilitar CloudTrail y una regla de Config
- Listo para: preguntas de práctica de Monitorización
- Continuar con: [Módulo 10 - Migración](../10-Migration/FAST-LEARN.md)

---

**Respuestas rápidas**: 
1) No (se necesita CloudWatch Agent)
2) AWS CloudTrail
3) 90 días
4) AWS Config
5) AWS X-Ray
6) Nunca caducar (salvo que se configure)
7) No (hay que habilitarlos explícitamente y tienen costo adicional)
8) 5 minutos

---

> **Nota de revisión:** AWS Personal Health Dashboard forma parte actualmente de AWS Health Dashboard: la vista personalizada se denomina «Your account health» y la vista pública «Service health». La fuente conserva los nombres anteriores.
