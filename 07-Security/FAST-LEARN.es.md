# ⚡ Aprendizaje rápido - Seguridad y cumplimiento

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)

> **Tiempo para completar**: 60-75 minutos | **Peso en el examen**: ~20-25 %

## 🎯 Conceptos que debes conocer (5 minutos)

### Selector de servicios de seguridad (KSS-WCGI)
```
¿CLAVES DE CIFRADO? → KMS (Key Management Service)
¿SECRETOS/CONTRASEÑAS? → Secrets Manager
¿CERTIFICADOS? → ACM (Certificate Manager)
¿FIREWALL? → Security Groups, NACLs, WAF
¿PROTECCIÓN DDoS? → Shield (Standard/Advanced)
¿CUMPLIMIENTO? → CloudTrail, Config, Inspector
¿IDENTIDAD? → IAM, Cognito, Directory Service
¿DETECCIÓN? → GuardDuty, Macie, Detective
```

**Ayuda mnemotécnica**: "Keys Secure Secrets, While Controlling Guarding Identity"

## 📊 Tablas de referencia rápida

### Matriz de servicios de cifrado
| Servicio | Tipo | Caso de uso | Gestión de claves |
|---------|------|----------|----------------|
| **KMS** | Claves de cifrado | Cifrar recursos de AWS | Administradas por AWS o por el cliente |
| **CloudHSM** | Módulo de hardware | Cumplimiento normativo | Solo el cliente |
| **Secrets Manager** | Rotación de secretos | Credenciales de bases de datos, claves de API | Rotación automática |
| **Parameter Store** | Configuración/secretos | Configuración de aplicaciones, secretos simples | Nivel gratuito disponible |
| **ACM** | Certificados SSL/TLS | HTTPS/TLS | Administrados por AWS, renovación automática |

### Servicios de monitorización de seguridad
| Servicio | Qué hace | Qué detecta | Modelo de costos |
|---------|--------------|---------|------------|
| **GuardDuty** | Detección de amenazas | Actividad maliciosa, anomalías | Eventos analizados |
| **Macie** | Seguridad de datos | Datos sensibles en S3 (PII) | GB escaneados |
| **Inspector** | Evaluación de vulnerabilidades | Vulnerabilidades en EC2/ECR | Evaluaciones realizadas |
| **Detective** | Investigación de seguridad | Análisis de la causa raíz | GB ingeridos |
| **Security Hub** | Panel central | Agrega hallazgos | Comprobaciones realizadas |

## 🔥 Temas frecuentes en el examen

### 1. Tipos de claves de KMS (¡crítico!)
```
CLAVES ADMINISTRADAS POR AWS
├── Gratuitas
├── Rotación automática cada año (obligatoria)
├── Formato: aws/service-name (p. ej., aws/s3)
└── Uso: cifrado predeterminado

CLAVES ADMINISTRADAS POR EL CLIENTE (CMK)
├── 1 USD al mes por clave
├── Rotación automática opcional (anual)
├── Control total sobre las políticas de claves
├── Se pueden deshabilitar o eliminar
└── Uso: requisitos personalizados, cumplimiento

CLAVES PROPIEDAD DE AWS
├── Gratuitas
├── AWS las usa para varias cuentas
├── Sin visibilidad ni control
└── Uso: cifrado de DynamoDB (predeterminado)
```

**Ayuda mnemotécnica**: "AMC" = AWS (gratuitas, automáticas), Customer (control, costo), Owned (opacas)

### 2. Estados del cifrado de datos
```
CIFRADO EN REPOSO
├── KMS para la mayoría de los servicios de AWS
├── S3: SSE-S3, SSE-KMS, SSE-C
├── EBS: volúmenes cifrados
├── RDS: cifrado en la creación
└── DynamoDB: cifrado del lado del servidor

CIFRADO EN TRÁNSITO
├── SSL/TLS (HTTPS)
├── VPN (Site-to-Site)
├── Direct Connect + VPN
├── Cifrado del lado del cliente
└── Los servicios de AWS usan TLS de forma predeterminada
```

### 3. WAF, Shield y Firewall Manager
| Servicio | Capa | Propósito | Caso de uso |
|---------|-------|---------|----------|
| **WAF** | Capa 7 | Firewall de aplicaciones web | Protección contra inyección SQL y XSS |
| **Shield Standard** | Capas 3/4 | Protección DDoS | Gratuita, automática |
| **Shield Advanced** | Capas 3/4/7 | DDoS mejorado | 3.000 USD al mes, soporte 24/7 |
| **Firewall Manager** | Varias | Gestión central | Seguridad multicuenta |

**Reglas de WAF**:
- Direcciones IP
- Encabezados y cuerpo HTTP
- Cadenas de consulta
- Ubicación geográfica
- Limitación de tasa

### 4. AWS Config frente a CloudTrail
| Característica | CloudTrail | Config |
|---------|------------|--------|
| **Propósito** | Quién hizo qué | Cumplimiento de recursos |
| **Registra** | Llamadas a la API | Cambios de configuración de recursos |
| **Pregunta** | "¿Quién lanzó esta EC2?" | "¿Está cifrado el bucket de S3?" |
| **Salida** | Registros de eventos | Instantáneas de configuración |
| **Reglas** | N/A | Reglas de cumplimiento |
| **Corrección** | No | Sí (con Systems Manager) |

**Ayuda mnemotécnica**: "Trail = rastro de acciones, Config = cumplimiento de la configuración"

## 💡 Escenarios habituales del examen

### Escenario 1: cifrar un volumen EBS no cifrado existente
**P**: Se necesita cifrar un volumen EBS no cifrado
**✅ RESPUESTA**: Crear una instantánea → Copiarla con cifrado → Crear un volumen a partir de la instantánea cifrada

### Escenario 2: rotar credenciales de bases de datos
**P**: Automatizar la rotación de la contraseña de la base de datos cada 30 días
**✅ RESPUESTA**: AWS Secrets Manager con rotación automática (no Parameter Store)

### Escenario 3: protegerse contra DDoS
**P**: La aplicación web necesita protección contra DDoS
- **Básica (gratuita)**: Shield Standard (habilitado automáticamente)
- **Avanzada**: Shield Advanced + WAF + Route 53

### Escenario 4: detectar acceso no autorizado
**P**: Recibir alertas sobre actividad sospechosa en la cuenta de AWS
**✅ RESPUESTA**: Habilitar GuardDuty (detección de amenazas)

### Escenario 5: encontrar datos sensibles en S3
**P**: Descubrir buckets de S3 que contienen números de tarjetas de crédito o PII
**✅ RESPUESTA**: Amazon Macie

### Escenario 6: auditar llamadas a la API
**P**: Rastrear quién eliminó un objeto de S3
**✅ RESPUESTA**: CloudTrail (registra todas las llamadas a la API)

### Escenario 7: garantizar el cumplimiento
**P**: Verificar que todos los buckets de S3 están cifrados y son privados
**✅ RESPUESTA**: AWS Config con reglas de cumplimiento

### Escenario 8: acceso entre cuentas de forma segura
**P**: La cuenta A necesita acceder a recursos de la cuenta B
**✅ RESPUESTA**: Roles de IAM con política de confianza (no compartir credenciales)

## 🎓 Consejos para aprender rápido

### Cifrado de sobre de KMS
```
CÓMO FUNCIONA:
1. La clave de cifrado de datos (DEK) cifra los datos
2. La CMK cifra la DEK
3. Almacenar juntos los datos cifrados y la DEK cifrada

POR QUÉ:
├── Más rápido (cifrado local)
├── Menos tráfico de red
├── Mejor rendimiento para datos grandes
└── La CMK nunca sale de KMS
```

### Capas de seguridad de S3 (defensa en profundidad)
```
1. Políticas de IAM (permisos de usuario)
2. Políticas de bucket (basadas en recursos)
3. S3 Block Public Access (a nivel de cuenta)
4. Cifrado (SSE-S3, SSE-KMS, SSE-C)
5. Versionado + MFA Delete
6. Endpoints de VPC (acceso privado)
7. CloudTrail (auditoría de acceso)
8. Macie (detección de datos sensibles)
```

### Secrets Manager frente a Parameter Store
| Característica | Secrets Manager | Parameter Store |
|---------|----------------|-----------------|
| **Rotación** | ✅ Automática (RDS, etc.) | ❌ Manual |
| **Costo** | $$$ (0,40 USD por secreto al mes) | Gratuito (estándar), $ (avanzado) |
| **Integración** | RDS, Redshift, DocumentDB | Cualquier servicio |
| **Entre regiones** | Replicar secretos | Hay que copiarlos manualmente |
| **Caso de uso** | Credenciales de bases de datos, claves de API | Configuración de aplicaciones, valores simples |

**Decisión**: ¿Necesitas rotación? → Secrets Manager; en caso contrario → Parameter Store

## 📝 Datos para repaso rápido

### Límites importantes de KMS
- **Tasa máxima de solicitudes**: 5.500/10.000/30.000 (según el tipo de clave)
- **Tamaño máximo de datos**: 4 KB (usar cifrado de sobre para tamaños mayores)
- **Rotación automática**: cada 365 días (solo CMK)
- **Eliminación de claves**: período de espera de 7-30 días
- **Regiones**: hay claves multirregión disponibles

### Prácticas recomendadas de CloudTrail
✅ Habilitarlo en todas las regiones
✅ Habilitar la validación de archivos de registro (integridad)
✅ Cifrar los registros con KMS
✅ Almacenarlos en S3 con una política de ciclo de vida
✅ Monitorizarlos con CloudWatch Logs
✅ Usar un trail de AWS Organizations (multicuenta)
✅ Habilitarlo para eventos de gestión y de datos

### Fuentes de datos de GuardDuty
- VPC Flow Logs
- Registros de eventos de CloudTrail
- Registros de DNS
- Registros de auditoría de EKS
- Eventos de datos de S3
- Eventos de inicio de sesión de RDS
- Datos de volúmenes de EBS
- Actividad de red de Lambda

### Programas de cumplimiento (ejemplos)
- **PCI DSS** - Tarjetas de pago
- **HIPAA** - Atención sanitaria
- **SOC 1/2/3** - Controles de seguridad
- **ISO 27001** - Seguridad de la información
- **FedRAMP** - Gobierno de Estados Unidos
- **GDPR** - Protección de datos de la UE

## 🚀 Repaso maestro de 5 minutos

### Lista de comprobación de prácticas recomendadas de seguridad
✅ **Identidad**: MFA en la cuenta raíz y en todos los usuarios
✅ **Acceso**: Mínimo privilegio, usar roles
✅ **Detección**: GuardDuty, CloudTrail, Config
✅ **Infraestructura**: Grupos de seguridad, NACL
✅ **Datos**: Cifrado en reposo y en tránsito
✅ **Incidentes**: CloudTrail, copias de seguridad, manuales de actuación
✅ **Cumplimiento**: Reglas de Config, comprobaciones automatizadas

### Árbol de decisión de cifrado
```
1. ¿Qué hay que cifrar?
   DATOS EN REPOSO → KMS, SSE
   DATOS EN TRÁNSITO → TLS/SSL, VPN
   
2. ¿Quién gestiona las claves?
   AWS → Claves administradas por AWS (gratuitas)
   TÚ → Claves administradas por el cliente ($)
   CUMPLIMIENTO → CloudHSM (dedicado)
   
3. Para S3, ¿qué nivel de control?
   SIMPLE → SSE-S3
   AUDITORÍA → SSE-KMS
   TUS CLAVES → SSE-C
   ANTES DE SUBIR → Del lado del cliente
```

### Gestión de certificados
```
ACM (AWS Certificate Manager)
├── Certificados SSL/TLS gratuitos
├── Renovación automática
├── Integración: ALB, CloudFront, API Gateway
├── Regional (excepto CloudFront = us-east-1)
└── No se puede exportar la clave privada

IMPORTAR CERTIFICADOS
├── Certificados de terceros
├── Renovación manual
├── Se pueden exportar
└── Uso: certificados existentes, requisitos especiales
```

### Errores habituales que hay que evitar
❌ No habilitar MFA en la cuenta raíz
❌ Usar la cuenta raíz para tareas diarias
❌ Compartir credenciales de IAM
❌ Olvidar CloudTrail en todas las regiones
❌ No cifrar los datos sensibles
❌ Buckets de S3 públicos con datos sensibles
❌ Usar Parameter Store cuando se necesita rotación
❌ No habilitar GuardDuty para la detección de amenazas
❌ Almacenar secretos en el código o en variables de entorno
❌ No usar Shield Standard (¡es gratuito!)

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)

1. ¿Qué rota las contraseñas de bases de datos automáticamente? __
2. ¿Qué servicio detecta PII en S3? __
3. ¿Se puede cifrar una RDS no cifrada existente? __
4. ¿Qué registra las llamadas a la API? __
5. ¿Cuánto cuesta Shield Standard? __
6. ¿Cuál es el tamaño máximo de datos de una clave de KMS? __
7. ¿Qué detecta amenazas mediante aprendizaje automático? __
8. ¿Qué comprueba el cumplimiento de los recursos? __

---

### Modelo de responsabilidad compartida - Seguridad
```
RESPONSABILIDAD DE AWS (Seguridad DE la nube)
├── Seguridad física de los centros de datos
├── Hardware e infraestructura
├── Infraestructura de red
├── Operaciones de servicios administrados
└── Hipervisor

RESPONSABILIDAD DEL CLIENTE (Seguridad EN la nube)
├── Cifrado de datos (en reposo y en tránsito)
├── IAM (usuarios, grupos, roles, políticas)
├── Parches y actualizaciones del sistema operativo
├── Seguridad de las aplicaciones
├── Configuración de red (SG, NACL)
├── Configuración del firewall
└── Validación del cumplimiento
```

### AWS Organizations - Características de seguridad
- **Políticas de control de servicios (SCP)**: limitar permisos
- **Facturación consolidada**: seguimiento de costos de seguridad
- **CloudTrail**: trail de la organización
- **GuardDuty**: administrador delegado
- **Security Hub**: vista central de seguridad
- **Config**: reglas de la organización

### AWS Systems Manager - Session Manager
- **Propósito**: acceso seguro por shell a EC2
- **No se necesitan claves SSH**: acceso basado en IAM
- **Auditoría**: CloudTrail registra todas las sesiones
- **Sin host bastión**: acceso directo mediante consola o CLI
- **Puerto 22**: no es necesario (usa el puerto 443)

## ⏱️ Próximos pasos
- Tiempo empleado: ~60-75 min
- Práctica: habilitar GuardDuty, crear una clave de KMS y configurar CloudTrail
- Listo para: las preguntas de práctica de seguridad
- Continuar con: [Módulo 08 - Integración de aplicaciones](../08-Application-Integration/FAST-LEARN.md)

---

**Respuestas rápidas**:
1) AWS Secrets Manager
2) Amazon Macie
3) No (hay que crear una nueva a partir de una instantánea con cifrado)
4) AWS CloudTrail
5) Gratuito (habilitado automáticamente)
6) 4 KB (usar cifrado de sobre para más)
7) Amazon GuardDuty
8) AWS Config

---

> **Nota de revisión:** CloudTrail registra las llamadas a la API de Session Manager, como `StartSession`, pero no el contenido de las sesiones. Para auditar el contenido hay que configurar el registro de sesiones en S3 o CloudWatch Logs.

> **Nota de revisión:** AWS KMS permite configurar el período de rotación automática de las claves administradas por el cliente; 365 días es el valor predeterminado, no el único valor posible.
