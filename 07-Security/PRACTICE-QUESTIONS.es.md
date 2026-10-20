# Seguridad - Preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales del examen** de certificación de AWS.

## Preguntas con estándar de examen (SAA-C03)

---

### Pregunta 1
Una empresa quiere cifrar datos en reposo en S3 con control total sobre las claves de cifrado, incluidas políticas de rotación personalizadas y registros de auditoría. ¿Qué método de cifrado se debería usar?

A. SSE-S3 (cifrado del lado del servidor con claves administradas por S3)  
B. SSE-KMS con claves administradas por AWS  
C. SSE-KMS con claves administradas por el cliente (CMK)  
D. SSE-C (claves proporcionadas por el cliente)  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **SSE-KMS con claves administradas por el cliente (CMK)** proporciona control total
- Permite crear, administrar y rotar las claves de cifrado
- CloudTrail proporciona un registro de auditoría del uso de las claves
- Control de acceso detallado mediante políticas de claves
- Rotación de claves automática o manual

**Comparación de las opciones de cifrado de S3**:

| Método | Gestión de claves | Rotación | Registro de auditoría | Costo |
|--------|----------------|----------|-------------|------|
| **SSE-S3** | AWS | AWS se encarga | No | Gratuito |
| **SSE-KMS (administradas por AWS)** | AWS | Anual (automática) | Sí (CloudTrail) | Cargos de API de KMS |
| **SSE-KMS (CMK)** | Cliente | Bajo demanda/anual | Sí (CloudTrail) | Cargos de API de KMS |
| **SSE-C** | Las proporciona el cliente | Las gestiona el cliente | No | Gratuito |

**Ventajas de las CMK**:
- Programa de rotación personalizado (habilitar la rotación automática anual)
- Deshabilitar o habilitar claves
- Definir políticas de claves y concesiones
- Acceso entre cuentas
- Registro de auditoría completo

**Referencias:** AWS KMS, cifrado de S3, claves administradas por el cliente
</details>

---

### Pregunta 2
Una aplicación necesita almacenar de forma segura credenciales de bases de datos que deben rotarse automáticamente cada 30 días. ¿Qué servicio de AWS es MÁS apropiado?

A. AWS Systems Manager Parameter Store  
B. AWS Secrets Manager  
C. AWS KMS  
D. Amazon S3 con cifrado  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS Secrets Manager** está diseñado específicamente para secretos con rotación integrada
- Rotación automática para RDS, DocumentDB, Redshift y Amazon Redshift
- Rotación personalizada basada en Lambda para otros servicios
- Versionado y rotación inmediata

**Características de Secrets Manager**:
- Rotación automática (programación configurable)
- Integración nativa con bases de datos de AWS
- Cifrado en reposo (KMS)
- Control de acceso detallado (IAM)
- Capacidad de auditoría (CloudTrail)
- Replicación entre regiones
- Gestión de versiones

**Secrets Manager frente a Parameter Store**:

| Característica | Secrets Manager | Parameter Store (estándar) | Parameter Store (avanzado) |
|---------|----------------|----------------------------|----------------------------|
| **Rotación automática** | Sí | No | No |
| **Integración nativa con RDS** | Sí | No | No |
| **Costo** | 0,40 USD por secreto al mes + llamadas a la API | Gratuito | 0,05 USD por parámetro al mes |
| **Tamaño del secreto** | 64 KB | 4 KB | 8 KB |
| **Cifrado** | Siempre (KMS) | Opcional (KMS) | Opcional (KMS) |
| **Caso de uso** | Credenciales de bases de datos, claves de API | Configuración, secretos sin rotación | Configuración, valores más grandes |

**Configuración de la rotación**:
```json
{
  "automaticallyAfterDays": 30,
  "rotationLambdaARN": "arn:aws:lambda:...",
  "rotationEnabled": true
}
```

**Referencias:** AWS Secrets Manager, rotación de secretos, gestión de credenciales
</details>

> **Nota de revisión:** la lista de servicios con rotación automática repite Redshift («Redshift y Amazon Redshift»); se trata del mismo servicio.

---

### Pregunta 3
Una empresa debe garantizar que todas las llamadas a la API de su organización de AWS se registren y se almacenen durante 7 años por motivos de cumplimiento. ¿Qué servicios se deberían configurar?

A. CloudWatch Logs con retención de 7 años  
B. CloudTrail con almacenamiento en S3 y ciclo de vida hacia Glacier  
C. AWS Config con almacenamiento a largo plazo  
D. VPC Flow Logs  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS CloudTrail** registra todas las llamadas a la API (eventos de gestión y de datos)
- Almacenar los registros en S3 para la retención a largo plazo
- Usar políticas de ciclo de vida de S3 para pasar a Glacier y optimizar costos

**Configuración de CloudTrail**:
1. Habilitar CloudTrail en todas las regiones
2. Almacenar los registros en un bucket de S3
3. Habilitar la validación de archivos de registro (comprobación de integridad)
4. Configurar una política de ciclo de vida de S3:
   - Pasar a Glacier después de 90 días
   - Retener durante 7 años

**Características de CloudTrail**:
- **Eventos de gestión**: operaciones del plano de control (CreateInstance, DeleteBucket)
- **Eventos de datos**: operaciones del plano de datos (S3 GetObject, invocaciones de Lambda)
- **Eventos de Insights**: detectar actividad inusual
- **Multirregión**: capturar eventos de todas las regiones
- **Multicuenta**: trail de la organización
- **Integridad de los archivos de registro**: detectar manipulaciones

**Configuración de prácticas recomendadas**:
```json
{
  "Trail": {
    "IsMultiRegionTrail": true,
    "IncludeGlobalServiceEvents": true,
    "IsOrganizationTrail": true,
    "EnableLogFileValidation": true
  }
}
```

**Ciclo de vida de S3 para optimizar costos**:
```json
{
  "Rules": [
    {
      "Transitions": [
        {"Days": 90, "StorageClass": "GLACIER"},
        {"Days": 180, "StorageClass": "DEEP_ARCHIVE"}
      ],
      "Expiration": {"Days": 2555}
    }
  ]
}
```

**Referencias:** AWS CloudTrail, registro para cumplimiento, retención a largo plazo
</details>

> **Nota de revisión:** CloudTrail no registra los eventos de datos de forma predeterminada; hay que habilitarlos y generan cargos adicionales. Los eventos de gestión sí se registran de forma predeterminada en el trail.

---

### Pregunta 4
Una empresa quiere detectar y responder automáticamente a las amenazas de seguridad de su entorno de AWS. ¿Qué servicio proporciona detección inteligente de amenazas?

A. AWS CloudTrail  
B. Amazon GuardDuty  
C. AWS Config  
D. AWS Security Hub  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Amazon GuardDuty** proporciona detección inteligente y continua de amenazas
- Usa aprendizaje automático e inteligencia sobre amenazas
- Analiza varias fuentes de datos automáticamente
- No hay infraestructura que administrar

**Fuentes de datos de GuardDuty**:
1. **Eventos de AWS CloudTrail**: llamadas a la API inusuales, despliegues no autorizados
2. **VPC Flow Logs**: direcciones IP maliciosas, patrones de tráfico inusuales
3. **Registros de DNS**: algoritmos de generación de dominios, comunicación con C&C
4. **Registros de auditoría de EKS**: eventos de seguridad de Kubernetes
5. **Eventos de datos de S3**: patrones de acceso sospechosos
6. **Actividad de red de Lambda**: conexiones sospechosas

**Tipos de hallazgos de GuardDuty**:
- **Reconocimiento**: escaneo de puertos, actividad de API inusual
- **Compromiso de instancias**: malware, minería de criptomonedas, puerta trasera
- **Compromiso de cuentas**: uso indebido de credenciales, comportamiento inusual
- **Compromiso de buckets**: acceso sospechoso a S3
- **Persistencia**: cambios en IAM, acceso no autorizado

**GuardDuty frente a otros servicios de seguridad**:

| Servicio | Propósito | Tipo de detección | Respuesta |
|---------|---------|----------------|----------|
| **GuardDuty** | Detección de amenazas | Automatizada basada en ML | Reglas de EventBridge |
| **Security Hub** | Hallazgos centralizados | Agregación | Manual/automatizada |
| **Inspector** | Escaneo de vulnerabilidades | Escaneos con agente/sin agente | Corrección manual |
| **Macie** | Protección de datos | PII/datos sensibles | Manual/automatizada |
| **Config** | Cumplimiento | Basada en reglas | Acciones de corrección |

**Patrón de respuesta automatizada**:
Hallazgo de GuardDuty → EventBridge → Lambda → Aislar instancia/Bloquear IP

**Referencias:** Amazon GuardDuty, detección de amenazas, automatización de seguridad
</details>

---

### Pregunta 5
Una empresa necesita garantizar que todos los buckets de S3 estén cifrados y no sean accesibles públicamente. ¿Qué servicio puede monitorizar y evaluar el cumplimiento de forma continua?

A. AWS CloudTrail  
B. AWS Config  
C. Amazon GuardDuty  
D. AWS Trusted Advisor  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS Config** monitoriza y registra continuamente las configuraciones de los recursos
- Evalúa el cumplimiento frente a las configuraciones deseadas
- Proporciona historial de configuración y seguimiento de cambios
- Corrección automatizada o manual

**Características clave de AWS Config**:

**Reglas de Config** (administradas y personalizadas):
- `s3-bucket-public-read-prohibited`
- `s3-bucket-public-write-prohibited`
- `s3-bucket-server-side-encryption-enabled`
- `encrypted-volumes`
- `required-tags`
- `approved-amis-by-id`

**Componentes de Config**:
1. **Grabador de configuración**: captura las configuraciones de los recursos
2. **Reglas de Config**: definen las configuraciones deseadas
3. **Acciones de corrección**: correcciones automáticas mediante SSM Automation
4. **Paquetes de conformidad**: reglas de cumplimiento empaquetadas
5. **Agregadores**: vista multicuenta y multirregión

**Ejemplo: cumplimiento del cifrado de S3**:
```json
{
  "ConfigRule": {
    "ConfigRuleName": "s3-encryption-enabled",
    "Source": {
      "Owner": "AWS",
      "SourceIdentifier": "S3_BUCKET_SERVER_SIDE_ENCRYPTION_ENABLED"
    }
  },
  "RemediationConfiguration": {
    "Automatic": true,
    "TargetType": "SSM_DOCUMENT",
    "TargetIdentifier": "AWS-EnableS3BucketEncryption"
  }
}
```

**Config frente a CloudTrail y GuardDuty**:
- **Config**: QUÉ (estado de configuración, cumplimiento)
- **CloudTrail**: QUIÉN/CUÁNDO (llamadas a la API, registro de auditoría)
- **GuardDuty**: AMENAZAS (amenazas de seguridad, anomalías)

**Referencias:** AWS Config, monitorización del cumplimiento, gestión de la configuración
</details>

---

### Pregunta 6
Una organización quiere administrar centralmente los hallazgos de seguridad de varias cuentas de AWS y servicios de seguridad. ¿Qué servicio se debería usar?

A. Amazon GuardDuty  
B. AWS Security Hub  
C. AWS Config  
D. Amazon Inspector  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS Security Hub** proporciona una vista centralizada de seguridad y cumplimiento
- Agrega hallazgos de varios servicios y cuentas de AWS
- Cumplimiento de estándares de seguridad (CIS, PCI-DSS, AWS Foundational Security Best Practices)
- Comprobaciones de cumplimiento automatizadas

**Integraciones de Security Hub**:

**Servicios de AWS**:
- Amazon GuardDuty (detección de amenazas)
- Amazon Inspector (evaluación de vulnerabilidades)
- Amazon Macie (protección de datos)
- AWS IAM Access Analyzer (análisis de políticas de IAM)
- AWS Firewall Manager (gestión de reglas de firewall)
- AWS Config (reglas de cumplimiento)
- Amazon Detective (investigación de seguridad)

**Integraciones de terceros**:
- Splunk, Palo Alto Networks, Trend Micro, etc.

**Características de Security Hub**:
1. **Panel consolidado**: una única vista
2. **Estándares de seguridad**: CIS AWS Foundations, PCI-DSS, prácticas recomendadas de AWS
3. **Comprobaciones automatizadas**: evaluación continua del cumplimiento
4. **Agregación de hallazgos**: de todos los servicios integrados
5. **Insights personalizados**: crear vistas personalizadas
6. **Corrección automatizada**: EventBridge + Lambda/SSM

**Flujo de trabajo de Security Hub**:
```
Varias cuentas → Cuenta de administración de Security Hub
↓
Hallazgos de GuardDuty, Inspector, Macie, Config e IAM Access Analyzer
↓
Comprobaciones de cumplimiento de estándares de seguridad
↓
Panel consolidado + corrección automatizada
```

**Casos de uso**:
- Gestión de seguridad multicuenta
- Informes de cumplimiento
- Evaluación de la postura de seguridad
- Flujos de trabajo de corrección automatizada

**Referencias:** AWS Security Hub, gestión centralizada de la seguridad
</details>

---

### Pregunta 7
Una empresa quiere detectar cuándo los buckets de S3 contienen información de identificación personal (PII) sensible. ¿Qué servicio se debería usar?

A. Amazon GuardDuty  
B. Amazon Macie  
C. AWS Config  
D. Amazon Inspector  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Amazon Macie** es un servicio de seguridad de datos que descubre y protege datos sensibles
- Usa aprendizaje automático para identificar PII, datos financieros y credenciales
- Inventario y clasificación automatizados de buckets de S3
- Monitorización y alertas continuas

**Capacidades de Macie**:

**Descubrimiento de datos**:
- Números de tarjetas de crédito
- Números de la seguridad social
- Números de pasaporte
- Números de permiso de conducir
- Números de cuentas bancarias
- Información sanitaria personal
- Credenciales de autenticación

**Características de Macie**:
1. **Trabajos de descubrimiento automatizados**: escanear buckets de S3
2. **Tipos de datos sensibles**: identificadores predefinidos y personalizados
3. **Inventario de buckets**: evaluación completa de los buckets de S3
4. **Hallazgos de políticas**: acceso público, cifrado y problemas de replicación
5. **Hallazgos de datos sensibles**: ubicación y tipo de datos sensibles
6. **Integración**: Security Hub y EventBridge para la automatización

**Tipos de hallazgos de Macie**:

| Categoría | Ejemplos |
|----------|----------|
| **Hallazgos de políticas** | Bucket público, sin cifrar, sin versionado |
| **Hallazgos de datos sensibles** | PII detectada, credenciales encontradas |

**Patrón de respuesta automatizada**:
```
Macie detecta PII → EventBridge → Lambda → 
  - Cifrar el bucket
  - Actualizar la política del bucket
  - Enviar una notificación por SNS
  - Crear un ticket de Jira
```

**Macie frente a otros servicios**:
- **Macie**: privacidad de datos, detección de PII en S3
- **GuardDuty**: detección de amenazas, actividad maliciosa
- **Inspector**: escaneo de vulnerabilidades (EC2, ECR, Lambda)
- **Config**: cumplimiento de la configuración

**Referencias:** Amazon Macie, protección de datos, detección de PII
</details>

---

### Pregunta 8
Una empresa quiere analizar las políticas de IAM para identificar recursos compartidos con entidades externas. ¿Qué servicio proporciona esta capacidad?

A. AWS IAM Policy Simulator  
B. IAM Access Analyzer  
C. AWS Trusted Advisor  
D. AWS Config  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **IAM Access Analyzer** usa razonamiento automatizado para analizar las políticas de recursos
- Identifica recursos compartidos con entidades principales externas
- Valida las políticas de IAM frente a las prácticas recomendadas
- Genera hallazgos para su revisión

**Características de IAM Access Analyzer**:

**1. Análisis de acceso externo**:
- Buckets de S3
- Roles de IAM
- Claves de KMS
- Funciones de Lambda
- Colas de SQS
- Secretos de Secrets Manager
- Temas de SNS

**2. Validación de políticas**:
- Comprobar la gramática de la política
- Advertencias de seguridad
- Errores y sugerencias
- Recomendaciones de prácticas recomendadas

**3. Generación de políticas**:
- Generar políticas a partir de la actividad de CloudTrail
- Políticas de mínimo privilegio
- Revisar y refinar

**Tipos de hallazgos**:
```json
{
  "FindingType": "ExternalAccess",
  "Resource": "arn:aws:s3:::my-bucket",
  "Principal": {
    "AWS": "123456789012"
  },
  "Condition": {},
  "Action": ["s3:GetObject"]
}
```

**Access Analyzer frente a otras herramientas**:

| Herramienta | Propósito |
|------|---------|
| **Access Analyzer** | Acceso externo, validación de políticas, generación de políticas |
| **Policy Simulator** | Probar los efectos de las políticas |
| **Trusted Advisor** | Prácticas recomendadas, optimización de costos |
| **Config** | Cumplimiento de la configuración de recursos |

**Casos de uso**:
- Identificar acceso externo no intencionado
- Validar políticas antes del despliegue
- Generar políticas de mínimo privilegio
- Monitorización continua de cambios de acceso

**Referencias:** IAM Access Analyzer, análisis de políticas, detección de acceso externo
</details>

---

### Pregunta 9
Una aplicación web necesita protección contra exploits web habituales, como la inyección SQL y el cross-site scripting (XSS). ¿Qué servicio de AWS proporciona esta protección?

A. AWS Shield  
B. AWS WAF  
C. Grupos de seguridad  
D. Listas de control de acceso de red  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS WAF** (Web Application Firewall) protege contra exploits web habituales
- Filtra las solicitudes HTTP/HTTPS según reglas
- Se integra con CloudFront, ALB, API Gateway y AppSync
- Reglas administradas y reglas personalizadas

**Capacidades de AWS WAF**:

**1. Grupos de reglas administradas**:
- Reglas administradas de AWS (Core Rule Set, Known Bad Inputs, SQL Database, etc.)
- Reglas de AWS Marketplace (de terceros)
- Reglas basadas en tasa (protección contra DDoS)

**2. Reglas personalizadas**:
- Filtrado por dirección IP
- Bloqueo geográfico
- Coincidencia de cadenas y expresiones regulares
- Restricciones de tamaño
- Protección contra inyección SQL
- Protección contra XSS

**3. Filtrado de solicitudes**:
```json
{
  "Rule": {
    "Name": "BlockSQLInjection",
    "Statement": {
      "SqliMatchStatement": {
        "FieldToMatch": {
          "QueryString": {}
        }
      }
    },
    "Action": {"Block": {}}
  }
}
```

**Componentes de WAF**:

| Componente | Descripción |
|-----------|-------------|
| **Web ACL** | Contenedor de reglas |
| **Reglas** | Condiciones de coincidencia + acción |
| **Grupos de reglas** | Colección de reglas reutilizables |
| **Conjuntos de IP** | Lista de direcciones IP |
| **Conjuntos de patrones regex** | Patrones de expresiones regulares |

**Regla basada en tasa** (protección contra DDoS):
```json
{
  "RateBasedStatement": {
    "Limit": 2000,
    "AggregateKeyType": "IP"
  }
}
```

**WAF frente a Shield**:
- **WAF**: filtrado a nivel de aplicación (capa 7), reglas personalizadas
- **Shield Standard**: protección DDoS de red y transporte (capas 3/4), automática y gratuita
- **Shield Advanced**: protección DDoS mejorada, protección de costos, soporte 24/7

**Reglas de WAF habituales**:
1. Bloquear intentos de inyección SQL
2. Bloquear ataques XSS
3. Limitar la tasa (evitar abusos)
4. Restricciones geográficas
5. Lista negra/blanca de IP
6. Coincidencia de cadenas y patrones

**Referencias:** AWS WAF, seguridad de aplicaciones web, protección OWASP
</details>

---

### Pregunta 10
Una empresa quiere proteger su aplicación contra ataques DDoS y garantizar la protección de costos durante ataques a gran escala. ¿Qué servicio proporciona estas características?

A. AWS WAF  
B. AWS Shield Standard  
C. AWS Shield Advanced  
D. Grupos de seguridad  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **AWS Shield Advanced** proporciona protección DDoS mejorada con protección de costos
- Acceso 24/7 al equipo de respuesta a DDoS (DRT)
- Detección y mitigación avanzadas de ataques
- Protección de costos frente a cargos de escalado durante los ataques

**Comparación de Shield**:

| Característica | Shield Standard | Shield Advanced |
|---------|----------------|-----------------|
| **Costo** | Gratuito | 3.000 USD al mes |
| **Nivel de protección** | Red y transporte (L3/L4) | Red y aplicación (L3/L4/L7) |
| **Equipo de respuesta a DDoS** | No | Acceso 24/7 |
| **Protección de costos** | No | Sí (cargos de escalado) |
| **Detección avanzada** | Básica | Mejorada, en tiempo real |
| **Detección basada en el estado de salud** | No | Sí |
| **Capa de aplicación** | Mediante WAF | Incluida + WAF |

**Características de Shield Advanced**:

**1. Protección de costos**:
- Protege frente a cargos de escalado durante ataques DDoS
- Cubre: EC2, ELB, CloudFront, Route 53 y Global Accelerator

**2. Equipo de respuesta a DDoS (DRT)**:
- Soporte experto 24/7
- Análisis y mitigación de ataques
- Reglas de mitigación personalizadas

**3. Métricas avanzadas**:
- Visibilidad de ataques en tiempo real
- Datos históricos de ataques
- Integración con CloudWatch

**4. Alcance de la protección**:
- Distribuciones de CloudFront
- Zonas alojadas de Route 53
- Aceleradores de Global Accelerator
- Equilibradores de carga elásticos
- Direcciones IP elásticas de EC2

**5. Detección basada en el estado de salud**:
- Monitoriza el estado de la aplicación
- Mitigación proactiva
- Integración con las comprobaciones de estado de Route 53

**Cuándo usar Shield Advanced**:
- Aplicaciones críticas para el negocio
- Sitios web de alto perfil
- Cuando no se puede tolerar el tiempo de inactividad
- Cuando se necesita protección de costos
- Cuando se quiere soporte experto del DRT

**Arquitectura de prácticas recomendadas**:
```
Usuarios → CloudFront (Shield Advanced) → 
  ALB (Shield Advanced + WAF) → 
    instancias EC2 (Auto Scaling)
```

**Referencias:** AWS Shield Advanced, protección DDoS, protección de costos
</details>

---

### Pregunta 11
Una empresa necesita escanear instancias EC2 e imágenes de contenedores en busca de vulnerabilidades de software. ¿Qué servicio se debería usar?

A. Amazon GuardDuty  
B. Amazon Inspector  
C. AWS Security Hub  
D. Amazon Macie  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Amazon Inspector** proporciona evaluación automatizada de vulnerabilidades
- Escanea instancias EC2, imágenes de contenedores (ECR) y funciones de Lambda
- Análisis de accesibilidad de red
- Detección de vulnerabilidades en paquetes (CVE)

**Características de Amazon Inspector v2**:

**1. Escaneo continuo**:
- Evaluación automatizada y continua
- No se necesitan agentes para ECR
- Agente de SSM para EC2 (despliegue automático)

**2. Detección de vulnerabilidades**:
- **CVE (Common Vulnerabilities and Exposures)**
- Paquetes del sistema operativo
- Dependencias de aplicaciones
- Exposición de red

**3. Tipos de recursos**:
- **Instancias EC2**: vulnerabilidades del sistema operativo y de aplicaciones
- **Imágenes de contenedores de ECR**: vulnerabilidades de imágenes
- **Funciones de Lambda**: vulnerabilidades de código y paquetes

**4. Puntuación de riesgo**:
- Puntuación de Inspector (0-10)
- Gravedad: crítica, alta, media, baja e informativa
- Priorización según la explotabilidad y CVSS

**5. Integración**:
- Security Hub (hallazgos centralizados)
- EventBridge (corrección automatizada)
- AWS Organizations (multicuenta)

**Ejemplo de hallazgo de Inspector**:
```json
{
  "FindingType": "PACKAGE_VULNERABILITY",
  "Severity": "HIGH",
  "Title": "CVE-2021-44228 - Apache Log4j",
  "Description": "Remote code execution vulnerability",
  "Recommendation": "Update to version 2.17.0 or later",
  "AffectedResources": ["i-1234567890abcdef0"]
}
```

**Inspector frente a otros servicios**:
- **Inspector**: escaneo de vulnerabilidades (EC2, ECR, Lambda)
- **GuardDuty**: detección de amenazas (actividad maliciosa)
- **Macie**: protección de datos (PII en S3)
- **Config**: cumplimiento de la configuración

**Corrección automatizada**:
```
Hallazgo de Inspector → EventBridge → Lambda → 
  - Aplicar parches a la instancia (SSM Patch Manager)
  - Actualizar la imagen
  - Crear un ticket
```

**Referencias:** Amazon Inspector, evaluación de vulnerabilidades, detección de CVE
</details>

---

### Pregunta 12
Una empresa quiere exigir que todas las nuevas instancias EC2 tengan volúmenes EBS cifrados. ¿Cómo se puede aplicar esta exigencia en toda la organización?

A. Regla de AWS Config con corrección manual  
B. Política de control de servicios (SCP) en AWS Organizations  
C. Política de IAM en cada usuario  
D. Función de AWS Lambda para comprobar las instancias  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Las **políticas de control de servicios (SCP)** proporcionan controles preventivos centralizados
- Se aplican a nivel de organización, unidad organizativa (OU) o cuenta
- Ningún usuario de las cuentas de miembro puede anularlas
- Definen los límites máximos de permisos

**Ejemplo de SCP: exigir EBS cifrado**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnencryptedEBSVolumes",
      "Effect": "Deny",
      "Action": [
        "ec2:RunInstances",
        "ec2:CreateVolume"
      ],
      "Resource": "arn:aws:ec2:*:*:volume/*",
      "Condition": {
        "Bool": {
          "ec2:Encrypted": "false"
        }
      }
    }
  ]
}
```

**SCP frente a otros controles**:

| Método | Prevención | Detección | Alcance | Anulación |
|--------|-----------|-----------|-------|----------|
| **SCP** | Sí | No | Organización/OU/Cuenta | No se puede anular |
| **Política de IAM** | Sí | No | Usuario/Rol/Grupo | Un administrador puede cambiarla |
| **Regla de Config** | No | Sí | Cuenta | Solo detección |
| **Lambda** | Posible | Sí | Personalizado | Complejo |

**Prácticas recomendadas para SCP**:

**1. Controles preventivos**:
- Denegar recursos sin cifrar
- Denegar buckets de S3 públicos
- Restringir regiones
- Impedir acciones del usuario raíz

**2. Ejemplo: restricción de regiones**:
```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {
      "aws:RequestedRegion": ["us-east-1", "us-west-2"]
    }
  }
}
```

**3. Ejemplo: denegar S3 público**:
```json
{
  "Effect": "Deny",
  "Action": [
    "s3:PutBucketPublicAccessBlock"
  ],
  "Resource": "*",
  "Condition": {
    "Bool": {
      "s3:BlockPublicAcls": "false"
    }
  }
}
```

**Lógica de evaluación de SCP**:
1. Denegación explícita en la SCP → DENEGAR
2. La SCP permite + IAM permite → PERMITIR
3. Predeterminado → DENEGAR

**Seguridad en varias capas**:
- **SCP**: preventiva (en toda la organización)
- **Config**: de detección (monitorización del cumplimiento)
- **Corrección automatizada**: correctiva (corregir lo que no cumple)

**Referencias:** SCP de AWS Organizations, controles preventivos, gobernanza multicuenta
</details>

> **Nota de revisión:** los ejemplos de SCP son ilustrativos. Para impedir realmente un bucket de S3 público no basta con denegar `s3:PutBucketPublicAccessBlock`; también hay que controlar acciones como `s3:PutBucketPolicy`, `s3:PutBucketAcl` y otras que pueden conceder acceso público, además de las condiciones y los recursos adecuados.

---

### Pregunta 13
Una empresa necesita garantizar que los objetos de S3 no se puedan eliminar durante 7 años y que ni siquiera la cuenta raíz pueda anular esta protección. ¿Qué característica se debería configurar?

A. Versionado de S3 con políticas de ciclo de vida  
B. S3 Object Lock en modo Compliance  
C. S3 Object Lock en modo Governance  
D. MFA Delete  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **S3 Object Lock en modo Compliance** aplica WORM (Write Once Read Many)
- Ningún usuario puede anularlo, incluida la cuenta raíz
- El período de retención no se puede acortar
- Las versiones de los objetos no se pueden eliminar durante el período de retención

**Modos de Object Lock**:

| Característica | Modo Governance | Modo Compliance |
|---------|----------------|-----------------|
| **Anulación** | Sí (con permiso especial) | No (ni siquiera la cuenta raíz) |
| **Eliminación** | Se puede eliminar con permiso | No se puede eliminar |
| **Cambio de retención** | Se puede acortar con permiso | No se puede acortar |
| **Caso de uso** | Gobernanza interna | Cumplimiento normativo |

**Componentes de Object Lock**:

**1. Modos de retención**:
- **Compliance**: inmutable, cumplimiento normativo
- **Governance**: flexible, políticas internas

**2. Período de retención**:
- Período fijo (días/años)
- Fecha de protección hasta

**3. Retención legal (legal hold)**:
- Protección indefinida
- Se activa y se desactiva
- Independiente del período de retención
- Requiere el permiso `s3:PutObjectLegalHold`

**Requisitos de configuración**:
1. **El versionado debe estar habilitado** (Object Lock requiere versionado)
2. **Object Lock se habilita en la creación del bucket** (no se puede habilitar después)
3. **Configuración de retención predeterminada** (opcional, se puede aplicar por objeto)

**Ejemplo de modo Compliance**:
```json
{
  "ObjectLockConfiguration": {
    "ObjectLockEnabled": "Enabled",
    "Rule": {
      "DefaultRetention": {
        "Mode": "COMPLIANCE",
        "Years": 7
      }
    }
  }
}
```

**Ejemplo de retención legal**:
```bash
aws s3api put-object-legal-hold \
  --bucket my-bucket \
  --key document.pdf \
  --legal-hold Status=ON
```

**Casos de uso de cumplimiento**:
- SEC Rule 17a-4 (servicios financieros)
- HIPAA (atención sanitaria)
- FINRA (sector financiero)
- Documentos legales
- Archivos normativos

**Object Lock frente a otras protecciones**:
- **Versionado**: se pueden eliminar versiones
- **MFA Delete**: añade MFA, pero todavía se puede eliminar
- **Object Lock Governance**: se puede anular con permisos
- **Object Lock Compliance**: inmutabilidad real

**Referencias:** S3 Object Lock, cumplimiento WORM, requisitos normativos
</details>

> **Nota de revisión:** S3 Object Lock también se puede habilitar en un bucket existente que ya tenga el versionado habilitado; no es necesario crear el bucket con Object Lock desde el principio. La afirmación «no se puede habilitar después» está desactualizada.

---

### Pregunta 14
Una empresa quiere proporcionar acceso temporal y con privilegios limitados a proveedores externos para que realicen tareas específicas en su cuenta de AWS. ¿Cuál es el MEJOR enfoque?

A. Crear usuarios de IAM con contraseñas  
B. Compartir temporalmente las credenciales de la cuenta raíz  
C. Crear roles de IAM entre cuentas con un ID externo  
D. Crear claves de acceso y compartirlas  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Los **roles de IAM entre cuentas con un ID externo** proporcionan acceso temporal seguro
- No se necesitan credenciales a largo plazo
- El ID externo evita el problema del diputado confundido (confused deputy)
- Permisos detallados con límites de duración de sesión

**Arquitectura de acceso entre cuentas**:

**1. Política de confianza** (en la cuenta propia):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::VENDOR-ACCOUNT:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "UniqueExternalId12345"
        }
      }
    }
  ]
}
```

**2. Política de permisos**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }
  ]
}
```

**ID externo: prevención del diputado confundido**:

**El problema**:
- El proveedor usa el mismo nombre de rol para todos los clientes
- Un atacante podría engañar al proveedor para que acceda a tus recursos

**La solución**:
- Un ID externo único por cliente
- El proveedor debe proporcionar el ID externo correcto para asumir el rol
- Evita el acceso no autorizado

**Pasos de implementación**:

**Tu cuenta**:
1. Crear un rol de IAM para el proveedor
2. Establecer la política de confianza con el ID de la cuenta del proveedor
3. Añadir la condición del ID externo (el proveedor lo proporciona)
4. Adjuntar la política de permisos (mínimo privilegio)
5. Configurar la duración de la sesión (1-12 horas)

**Cuenta del proveedor**:
1. Configurar la asunción del rol
2. Proporcionar el ID externo al asumir el rol
3. Recibir credenciales temporales
4. Las credenciales caducan automáticamente después de la duración de la sesión

**Ejemplo de AssumeRole** (lado del proveedor):
```bash
aws sts assume-role \
  --role-arn arn:aws:iam::YOUR-ACCOUNT:role/VendorRole \
  --role-session-name vendor-session \
  --external-id UniqueExternalId12345 \
  --duration-seconds 3600
```

**Ventajas**:
- ✅ Sin credenciales a largo plazo
- ✅ Rotación automática de credenciales
- ✅ Auditable (CloudTrail)
- ✅ Acceso limitado en el tiempo
- ✅ Revocable (eliminar el rol)
- ✅ Evita el diputado confundido

**Prácticas recomendadas**:
1. Usar siempre un ID externo
2. Aplicar el principio de mínimo privilegio
3. Duraciones de sesión cortas (1-2 horas)
4. Monitorizar con CloudTrail
5. Revisar los permisos periódicamente
6. Usar MFA para roles sensibles

**Referencias:** acceso entre cuentas, ID externo, problema del diputado confundido, roles de IAM
</details>

---

### Pregunta 15
Una empresa necesita rotar automáticamente los certificados SSL/TLS de sus equilibradores de carga de aplicaciones. ¿Qué servicio debería usar?

A. AWS Certificate Manager (ACM)  
B. AWS Secrets Manager  
C. AWS KMS  
D. Certificados de servidor de IAM  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- **AWS Certificate Manager (ACM)** proporciona certificados SSL/TLS gratuitos
- Renovación automática (sin intervención manual)
- Despliegue automático en los servicios integrados
- Gratuitos para certificados públicos

**Características de ACM**:

**1. Renovación automática**:
- ACM renueva automáticamente los certificados antes de que caduquen
- Sin tiempo de inactividad durante la renovación
- Despliega automáticamente el certificado renovado

**2. Servicios compatibles**:
- Elastic Load Balancing (ALB, NLB, CLB)
- Amazon CloudFront
- Amazon API Gateway
- AWS App Runner
- AWS Elastic Beanstalk

**3. Tipos de certificados**:
- **Certificados públicos**: gratuitos, validados mediante DNS o correo electrónico
- **Certificados privados**: de pago, mediante AWS Private CA

**4. Métodos de validación**:
- **Validación por DNS**: añadir un registro CNAME (recomendado)
- **Validación por correo electrónico**: enviar un correo a los contactos del dominio

**Solicitud de certificado de ACM**:
```bash
aws acm request-certificate \
  --domain-name example.com \
  --subject-alternative-names *.example.com \
  --validation-method DNS
```

**Validación por DNS (Route 53)**:
```bash
# ACM provides CNAME record
# Add to Route 53:
Name: _abc123.example.com
Type: CNAME
Value: _xyz789.acm-validations.aws
```

**Requisito de CloudFront**:
- El certificado debe estar en la región **us-east-1**
- Debe ser un certificado público
- Se puede usar un comodín (*.example.com)

**Monitorización de certificados**:
- Métricas de CloudWatch para la caducidad
- Eventos de EventBridge para el estado de la renovación
- Notificaciones de AWS Health Dashboard

**Prácticas recomendadas**:
1. Usar la validación por DNS (más rápida y automática)
2. Usar ACM para todos los servicios compatibles
3. Monitorizar la caducidad de los certificados (respaldo)
4. Usar comodines para los subdominios
5. Habilitar la renovación automática

**Referencias:** AWS Certificate Manager, certificados SSL/TLS, renovación automática
</details>

---

### Pregunta 16
Una empresa quiere administrar centralmente las reglas de firewall en varias cuentas de AWS y VPC. ¿Qué servicio se debería usar?

A. Grupos de seguridad  
B. Listas de control de acceso de red  
C. AWS Firewall Manager  
D. AWS WAF  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **AWS Firewall Manager** configura y administra centralmente las reglas de firewall
- Funciona entre cuentas y recursos de AWS Organizations
- Garantiza políticas de seguridad coherentes
- Aplica políticas automáticamente a los recursos nuevos

**Capacidades de Firewall Manager**:

**1. Políticas compatibles**:
- Reglas de AWS WAF (ALB, CloudFront, API Gateway)
- Protecciones de AWS Shield Advanced
- Grupos de seguridad de VPC
- Reglas de AWS Network Firewall
- Route 53 Resolver DNS Firewall
- Dispositivos de firewall de terceros

**2. Tipos de políticas**:

| Tipo de política | Alcance | Caso de uso |
|-------------|-------|----------|
| **Política de WAF** | CloudFront, ALB, API Gateway | Protección de aplicaciones web |
| **Shield Advanced** | CloudFront, ALB, EIP | Protección DDoS |
| **Grupo de seguridad** | EC2, ENI | Firewall a nivel de VPC |
| **Network Firewall** | VPC | Firewall con estado |
| **DNS Firewall** | VPC | Filtrado de consultas DNS |

**3. Aplicación de políticas**:
- Se aplican automáticamente a todas las cuentas de la organización
- Se aplican automáticamente a los recursos nuevos
- Monitorización centralizada del cumplimiento

**Ejemplo de caso de uso de Firewall Manager**:

**Escenario**: aplicar reglas de WAF a todos los ALB de la organización

**Configuración**:
```json
{
  "Policy": {
    "PolicyName": "EnforceWAFOnAllALBs",
    "ResourceType": "AWS::ElasticLoadBalancingV2::LoadBalancer",
    "IncludeMap": {
      "ACCOUNT": ["*"]
    },
    "RemediationEnabled": true,
    "SecurityServicePolicyData": {
      "Type": "WAF",
      "ManagedServiceData": {
        "RuleGroups": ["AWSManagedRulesCommonRuleSet"]
      }
    }
  }
}
```

**Ventajas**:
1. **Gestión centralizada**: una sola consola para todas las cuentas
2. **Cumplimiento automático**: las políticas se aplican automáticamente
3. **Seguridad coherente**: las mismas reglas en todas partes
4. **Menos sobrecarga**: sin configuración manual por cuenta
5. **Visibilidad**: panel de cumplimiento

**Firewall Manager frente a la gestión manual**:

| Aspecto | Firewall Manager | Manual |
|--------|-----------------|--------|
| **Configuración** | Una vez (centralizada) | Por cuenta/recurso |
| **Recursos nuevos** | Automática | Manual |
| **Cumplimiento** | Monitorizado | Comprobaciones manuales |
| **Actualizaciones** | Centralizadas | Por cuenta |
| **Cuentas** | Multicuenta | Una sola cuenta |

**Políticas habituales**:

**1. Reglas de WAF habituales**:
- Protección contra inyección SQL
- Protección contra XSS
- Limitación de tasa (evitar abusos)
- Restricciones geográficas
- Lista negra/blanca de IP
- Coincidencia de cadenas y patrones

**2. Reglas de grupos de seguridad**:
- Restringir SSH (puerto 22) a las IP corporativas
- Denegar todo el tráfico de salida no autorizado

**3. DNS Firewall**:
- Bloquear dominios maliciosos conocidos
- Prevención de exfiltración de datos

**Requisitos previos**:
- AWS Organizations habilitado
- Cuenta de administrador de Firewall Manager
- AWS Config habilitado en todas las cuentas
- Rol vinculado al servicio de AWS Config

**Referencias:** AWS Firewall Manager, gestión centralizada de la seguridad, firewall multicuenta
</details>

> **Nota de revisión:** Firewall Manager administra políticas de WAF, Shield Advanced, grupos de seguridad y listas de control de acceso de red (NACL), Network Firewall y Route 53 Resolver DNS Firewall. No administra dispositivos de firewall de terceros; lo que ofrece es la posibilidad de usar reglas administradas adquiridas en AWS Marketplace.

---

### Pregunta 17
Un desarrollador confirma accidentalmente credenciales de AWS en un repositorio público de GitHub. ¿Qué acciones inmediatas se deberían tomar? (Elegir TRES)

A. Cambiar la contraseña del usuario de IAM  
B. Desactivar y eliminar inmediatamente las claves de acceso expuestas  
C. Revisar los registros de CloudTrail en busca de actividad no autorizada  
D. Habilitar MFA en la cuenta  
E. Crear nuevas claves de acceso antes de eliminar las antiguas  
F. Consultar AWS Personal Health Dashboard  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B, C, E**

**Explicación:**

**Pasos de respuesta inmediata**:

**1. Desactivar o eliminar las credenciales expuestas (B)**:
- **PRIMERO**: desactivar las claves inmediatamente
- **SEGUNDO**: revisar la actividad
- **TERCERO**: eliminar las claves después de crear otras nuevas

```bash
# Deactivate immediately
aws iam update-access-key \
  --access-key-id AKIAIOSFODNN7EXAMPLE \
  --status Inactive \
  --user-name compromised-user

# After review, delete
aws iam delete-access-key \
  --access-key-id AKIAIOSFODNN7EXAMPLE \
  --user-name compromised-user
```

**2. Revisar los registros de CloudTrail (C)**:
- Comprobar si hay llamadas a la API no autorizadas
- Identificar el alcance del compromiso
- Documentar los recursos afectados

```bash
# Check recent activity
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=AKIA... \
  --max-items 50
```

**3. Crear nuevas credenciales antes de eliminar las antiguas (E)**:
- Garantizar la continuidad de la aplicación
- Actualizar las aplicaciones con las nuevas claves
- Después, eliminar las claves comprometidas

**Lista de comprobación completa de respuesta a incidentes**:

**Inmediato (minutos)**:
- [ ] Desactivar las credenciales expuestas
- [ ] Alertar al equipo de seguridad
- [ ] Comprobar los hallazgos de GuardDuty

**Corto plazo (horas)**:
- [ ] Revisar los registros de CloudTrail (7-90 días)
- [ ] Identificar acciones no autorizadas
- [ ] Evaluar los daños (recursos nuevos, acceso a datos)
- [ ] Crear nuevas credenciales
- [ ] Actualizar las aplicaciones
- [ ] Eliminar las credenciales antiguas
- [ ] Revocar las credenciales temporales (si se asumió un rol)

**Medio plazo (días)**:
- [ ] Revisar las políticas de IAM (reducir permisos)
- [ ] Habilitar MFA (no es prioridad inmediata, pero es importante)
- [ ] Implementar AWS Secrets Manager
- [ ] Configurar alarmas de CloudWatch para actividad inusual
- [ ] Revisar los grupos de seguridad y las NACL
- [ ] Comprobar si hay puertas traseras (usuarios y roles de IAM)

**Largo plazo (semanas)**:
- [ ] Implementar AWS SSO
- [ ] Imponer MFA en toda la organización
- [ ] Usar roles de IAM en lugar de claves de acceso
- [ ] Implementar la rotación de secretos
- [ ] Formación en seguridad
- [ ] Escanear repositorios de código (git-secrets)
- [ ] Implementar controles preventivos

**Consultas de investigación en CloudTrail**:
```sql
-- Find all actions by compromised key
SELECT eventTime, eventName, awsRegion, sourceIPAddress, userAgent
FROM cloudtrail_logs
WHERE userIdentity.accessKeyId = 'AKIA...'
ORDER BY eventTime DESC

-- Look for suspicious patterns
-- - CreateUser, CreateAccessKey (persistence)
-- - RunInstances (cryptocurrency mining)
-- - PutBucketPolicy (data exfiltration)
-- - CreateRole, AttachRolePolicy (privilege escalation)
```

**Hallazgos de GuardDuty que hay que comprobar**:
- UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration
- Persistence:IAMUser/UserPermissions
- PrivilegeEscalation:IAMUser/AdministrativePermissions
- Impact:IAMUser/MaliciousIPCaller

**Por qué las otras opciones son incorrectas**:
- **A (contraseña)**: las claves de acceso y las contraseñas son independientes
- **D (MFA)**: es importante, pero no es la prioridad inmediata
- **F (PHD)**: no está relacionado con la exposición de credenciales

**Estrategias de prevención**:
1. **No incluir nunca credenciales en los commits** del control de versiones
2. Usar **roles de IAM** para las aplicaciones
3. Implementar **AWS Secrets Manager** o **Parameter Store**
4. Usar **git-secrets** o **git-hound** para escanear repositorios
5. Habilitar **AWS GuardDuty** para la detección
6. Rotar las credenciales periódicamente
7. Usar **credenciales de corta duración** (STS)
8. Implementar **AWS SSO** para los usuarios

**Referencias:** respuesta a incidentes, exposición de credenciales, análisis de CloudTrail, prácticas recomendadas de seguridad
</details>

> **Nota de revisión:** la opción B indica «desactivar y eliminar inmediatamente» las claves, pero la explicación recomienda desactivarlas primero, revisar la actividad y eliminarlas después de crear las nuevas. La secuencia de la explicación es la práctica recomendada; la opción B mezcla ambos pasos.

---

### Pregunta 18
Una empresa quiere garantizar el cifrado de datos en tránsito entre su centro de datos local y AWS. ¿Qué opción de conectividad proporciona cifrado de forma predeterminada?

A. AWS Direct Connect  
B. AWS Site-to-Site VPN  
C. Puerta de enlace de Internet  
D. AWS PrivateLink  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS Site-to-Site VPN** usa IPsec para cifrar los datos en tránsito
- El cifrado está integrado y es automático
- No se necesita configuración adicional para el cifrado

**Comparación de opciones de conectividad**:

| Opción | Cifrado | Velocidad | Configuración | Costo |
|--------|-----------|-------|-------|------|
| **Site-to-Site VPN** | Sí (IPsec) | Hasta 1,25 Gbps | Minutos | Bajo |
| **Direct Connect** | No (pero se puede añadir) | 1-100 Gbps | Semanas | Alto |
| **DX + VPN** | Sí | 1-100 Gbps | Semanas | Alto |
| **Internet** | Solo HTTPS | Variable | Inmediata | Muy bajo |

**Características de Site-to-Site VPN**:

**1. Cifrado**:
- Túnel IPsec
- Cifrado AES-256-GCM o AES-128-GCM
- Hashing SHA-2
- Grupos DH (Diffie-Hellman)

**2. Redundancia**:
- AWS proporciona 2 túneles VPN por conexión
- Activo/pasivo o activo/activo
- Disponibilidad multi-AZ

**3. Enrutamiento dinámico**:
- Compatibilidad con BGP
- Conmutación por error automática
- Propagación de rutas

**Configuración de VPN**:
```json
{
  "VPNConnection": {
    "IKEVersions": ["ikev2"],
    "Phase1EncryptionAlgorithms": ["AES256-GCM-16"],
    "Phase1IntegrityAlgorithms": ["SHA2-256"],
    "Phase1DHGroupNumbers": [14],
    "Phase2EncryptionAlgorithms": ["AES256-GCM-16"],
    "Phase2IntegrityAlgorithms": ["SHA2-256"]
  }
}
```

**Cifrado de Direct Connect**:

**Opción 1: DX + Public VIF + VPN**:
- VPN sobre Direct Connect
- Cifrado, pero complejo

**Opción 2: DX + VPN (separados)**:
- Direct Connect para el primario (sin cifrar)
- VPN para el respaldo (cifrado)

**Opción 3: MACsec** (Direct Connect):
- Cifrado de capa 2
- Solo conexiones de 10 Gbps y 100 Gbps
- No disponible en todas las ubicaciones

**Cuándo elegir**:

**Site-to-Site VPN**:
- Se necesita cifrado inmediato
- Se busca optimizar costos
- Un ancho de banda inferior a 1 Gbps es suficiente
- Se requiere una configuración rápida

**Direct Connect**:
- Transferencias de datos grandes
- Se necesita un rendimiento constante
- Se puede añadir VPN para el cifrado
- Inversión a largo plazo

**Práctica recomendada: híbrida**:
- Primario: Direct Connect (rendimiento)
- Respaldo: VPN (cifrada, conmutación por error)
- Proporciona tanto rendimiento como cifrado

**Referencias:** Site-to-Site VPN, Direct Connect, cifrado en tránsito, conectividad híbrida
</details>

---

### Pregunta 19
Una empresa quiere garantizar que las instancias EC2 solo se puedan lanzar en VPC y subredes aprobadas. ¿Cómo se puede aplicar esta exigencia a nivel de organización?

A. Política de IAM con una condición que compruebe el ID de la VPC  
B. Política de control de servicios (SCP) en AWS Organizations  
C. Regla de AWS Config  
D. Reglas de grupos de seguridad  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Una **política de control de servicios (SCP)** proporciona un control preventivo en toda la organización
- Puede restringir acciones según la VPC o la subred
- Las cuentas de miembro no pueden eludirla
- Se aplica antes que las políticas de IAM

**Ejemplo de SCP: restringir a VPC aprobadas**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RequireApprovedVPC",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:subnet/*",
      "Condition": {
        "StringNotEquals": {
          "ec2:Vpc": [
            "arn:aws:ec2:us-east-1:123456789012:vpc/vpc-approved1",
            "arn:aws:ec2:us-west-2:123456789012:vpc/vpc-approved2"
          ]
        }
      }
    }
  ]
}
```

**Ejemplo de SCP: restringir a subredes aprobadas**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RequireApprovedSubnets",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:subnet/*",
      "Condition": {
        "StringNotLike": {
          "ec2:Subnet": [
            "arn:aws:ec2:*:*:subnet/subnet-12345678",
            "arn:aws:ec2:*:*:subnet/subnet-87654321"
          ]
        }
      }
    }
  ]
}
```

**Claves de condición útiles de EC2**:

| Clave de condición | Caso de uso |
|---------------|----------|
| `ec2:Vpc` | Restringir a VPC específicas |
| `ec2:Subnet` | Restringir a subredes específicas |
| `ec2:InstanceType` | Limitar los tipos de instancia |
| `ec2:Region` | Restricciones de región |
| `ec2:Tenancy` | Dedicado frente a predeterminado |
| `ec2:RootDeviceType` | EBS frente a almacén de instancias |

**Aplicación en varias capas**:

**Capa 1: SCP (preventiva)**:
```json
{
  "Effect": "Deny",
  "Action": "ec2:RunInstances",
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {
      "ec2:Vpc": "arn:aws:ec2:*:*:vpc/vpc-approved*"
    }
  }
}
```

**Capa 2: política de IAM (preventiva)**:
```json
{
  "Effect": "Allow",
  "Action": "ec2:RunInstances",
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "ec2:Subnet": [
        "arn:aws:ec2:*:*:subnet/subnet-prod1",
        "arn:aws:ec2:*:*:subnet/subnet-prod2"
      ]
    }
  }
}
```

**Capa 3: Config (de detección)**:
```json
{
  "ConfigRuleName": "instances-in-approved-subnets",
  "Source": {
    "Owner": "CUSTOM_LAMBDA",
    "SourceIdentifier": "arn:aws:lambda:..."
  }
}
```

**Por qué la SCP es la mejor opción**:
1. **En toda la organización**: se aplica a todas las cuentas
2. **Preventiva**: bloquea antes de la creación
3. **No se puede anular**: ni siquiera los administradores pueden eludirla
4. **Centralizada**: se administra desde la cuenta de administración
5. **Se hereda**: se aplica a las OU y a las cuentas hijas

**Comparación**:
- **SCP**: preventiva, en toda la organización, no se puede anular
- **IAM**: preventiva, a nivel de cuenta, los administradores pueden cambiarla
- **Config**: de detección, alerta después de la creación
- **Grupos de seguridad**: a nivel de red, no controlan el lanzamiento

**Referencias:** políticas de control de servicios, restricciones de VPC, controles de lanzamiento de EC2
</details>

> **Nota de revisión:** las SCP no se aplican a la cuenta de administración de la organización; afectan a las cuentas de miembro y a las unidades organizativas. Por eso, la afirmación de que se aplican a «todas las cuentas» y que ni siquiera un administrador puede eludirlas debe entenderse dentro de las cuentas de miembro.

---

### Pregunta 20
Una empresa necesita monitorizar y responder a patrones inusuales de actividad de API que podrían indicar credenciales comprometidas. ¿Qué combinación de servicios es MÁS eficaz?

A. CloudTrail + CloudWatch Logs  
B. GuardDuty + EventBridge + Lambda  
C. Config + SNS  
D. Inspector + Security Hub  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **GuardDuty** usa aprendizaje automático para detectar actividad de API inusual automáticamente
- **EventBridge** enruta los hallazgos a la respuesta automatizada
- **Lambda** ejecuta las acciones de corrección
- Detección y respuesta a amenazas totalmente automatizadas

**Arquitectura de respuesta automatizada a amenazas**:

```
Eventos de CloudTrail (llamadas a la API)
      ↓
GuardDuty (análisis basado en ML)
      ↓
Hallazgo: UnauthorizedAccess:IAMUser/MaliciousIPCaller
      ↓
Regla de EventBridge
      ↓
Función de Lambda
      ↓
Respuesta automatizada:
  - Aislar la instancia
  - Deshabilitar las credenciales
  - Crear una instantánea
  - Enviar una notificación por SNS
  - Crear un ticket de soporte
```

**Ejemplo de hallazgo de GuardDuty**:
```json
{
  "schemaVersion": "2.0",
  "accountId": "123456789012",
  "region": "us-east-1",
  "partition": "aws",
  "id": "finding-id",
  "arn": "arn:aws:guardduty:...",
  "type": "UnauthorizedAccess:IAMUser/MaliciousIPCaller.Custom",
  "service": {
    "serviceName": "guardduty",
    "detectorId": "detector-id",
    "action": {
      "actionType": "AWS_API_CALL",
      "awsApiCallAction": {
        "api": "RunInstances",
        "serviceName": "ec2.amazonaws.com",
        "callerType": "Remote IP",
        "remoteIpDetails": {
          "ipAddressV4": "198.51.100.0",
          "organization": {
            "isp": "Malicious ISP"
          },
          "geoLocation": {
            "lat": 39.0,
            "lon": -77.0
          }
        }
      }
    }
  },
  "severity": 8,
  "title": "API call originated from a known malicious IP address",
  "description": "API RunInstances was invoked from a known malicious IP address"
}
```

**Regla de EventBridge** (enruta los hallazgos de GuardDuty):
```json
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": {
    "severity": [7, 8, 9],
    "type": [
      "UnauthorizedAccess:IAMUser/MaliciousIPCaller",
      "UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration",
      "PrivilegeEscalation:IAMUser/AdministrativePermissions"
    ]
  }
}
```

**Función de respuesta de Lambda** (ejemplo en Python):
```python
import boto3

def lambda_handler(event, context):
    finding = event['detail']
    finding_type = finding['type']
    severity = finding['severity']
    
    iam = boto3.client('iam')
    ec2 = boto3.client('ec2')
    sns = boto3.client('sns')
    
    # Extract compromised credentials
    if 'resource' in finding:
        resource = finding['resource']
        
        # If IAM user compromised
        if resource['resourceType'] == 'AccessKey':
            access_key_id = resource['accessKeyDetails']['accessKeyId']
            user_name = resource['accessKeyDetails']['userName']
            
            # Disable access key
            iam.update_access_key(
                UserName=user_name,
                AccessKeyId=access_key_id,
                Status='Inactive'
            )
            
            # Attach deny-all policy
            iam.attach_user_policy(
                UserName=user_name,
                PolicyArn='arn:aws:iam::aws:policy/AWSDenyAll'
            )
            
        # If EC2 instance compromised
        elif resource['resourceType'] == 'Instance':
            instance_id = resource['instanceDetails']['instanceId']
            
            # Create snapshot for forensics
            volumes = ec2.describe_volumes(
                Filters=[{'Name': 'attachment.instance-id', 'Values': [instance_id]}]
            )
            for volume in volumes['Volumes']:
                ec2.create_snapshot(
                    VolumeId=volume['VolumeId'],
                    Description=f'Forensic snapshot - GuardDuty finding {finding["id"]}'
                )
            
            # Isolate instance (change to quarantine SG)
            ec2.modify_instance_attribute(
                InstanceId=instance_id,
                Groups=['sg-quarantine']
            )
            
            # Optionally stop instance
            ec2.stop_instances(InstanceIds=[instance_id])
    
    # Send notification
    sns.publish(
        TopicArn='arn:aws:sns:us-east-1:123456789012:security-alerts',
        Subject=f'GuardDuty Finding: {finding_type}',
        Message=f"""
        Severity: {severity}
        Type: {finding_type}
        Description: {finding['description']}
        
        Automated actions taken:
        - Credentials disabled
        - Instance isolated
        - Forensic snapshots created
        - Security team notified
        - Create support ticket
        """
    )
    
    return {
        'statusCode': 200,
        'body': 'Automated response completed'
    }
```

**Tipos de hallazgos habituales de GuardDuty**:

| Tipo de hallazgo | Descripción | Respuesta |
|--------------|-------------|----------|
| **UnauthorizedAccess:IAMUser/MaliciousIPCaller** | Llamadas a la API desde una IP maliciosa | Deshabilitar credenciales |
| **UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration** | Credenciales usadas fuera de AWS | Rotar credenciales |
| **PrivilegeEscalation:IAMUser/AdministrativePermissions** | El usuario obtuvo permisos de administrador | Revocar permisos |
| **Persistence:IAMUser/UserPermissions** | El usuario creó nuevas claves de acceso | Revisar y eliminar |
| **Impact:IAMUser/AnomalousBehavior** | Actividad de API inusual | Investigar |

**Manual de respuesta completo**:

**Detección** (GuardDuty):
- Monitorización continua
- Detección de anomalías basada en ML
- Fuentes de inteligencia sobre amenazas

**Enrutamiento** (EventBridge):
- Filtrar por gravedad
- Enrutar a la respuesta adecuada

**Respuesta** (Lambda):
- Deshabilitar credenciales
- Aislar recursos
- Crear instantáneas forenses
- Alertar al equipo de seguridad
- Crear un ticket de incidente

**Investigación** (manual):
- Revisar los registros de CloudTrail
- Analizar el alcance del compromiso
- Identificar los recursos afectados
- Análisis de la causa raíz

**Corrección** (manual/automatizada):
- Rotar credenciales
- Actualizar las políticas de IAM
- Eliminar puertas traseras
- Aplicar parches de seguridad
- Actualizar los grupos de seguridad

**Prevención** (largo plazo):
- Implementar MFA
- Usar roles de IAM
- Imponer el mínimo privilegio
- Revisiones de acceso periódicas
- Formación en seguridad

**Por qué esta combinación es la mejor**:
1. **GuardDuty**: detección inteligente (sin reglas manuales)
2. **EventBridge**: enrutamiento flexible
3. **Lambda**: respuesta automatizada (acción inmediata)
4. **Escalable**: sin infraestructura
5. **Integral**: cubre toda la actividad de API de AWS

**Alternativa (manual)**:
- CloudTrail → CloudWatch Logs → Filtros de métricas → Alarmas → SNS
- Requiere definir patrones manualmente
- Menos inteligente
- Respuesta manual

**Referencias:** GuardDuty, respuesta automatizada a incidentes, EventBridge, automatización de seguridad
</details>

> **Nota de revisión:** en el ejemplo de Python, el parámetro `Groups` de `modify_instance_attribute` espera una lista de **IDs** de grupos de seguridad (por ejemplo, `sg-0123456789abcdef0`), no nombres como `sg-quarantine`. El código es ilustrativo y no funcionaría tal como está con un nombre.

---

### Pregunta 21
Una empresa necesita proporcionar a los auditores acceso a informes de cumplimiento y acuerdos de varios servicios de AWS. ¿Qué servicio de AWS deberían usar?

A. AWS Artifact  
B. AWS Audit Manager  
C. AWS Config  
D. AWS Security Hub  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS Artifact proporciona acceso bajo demanda a informes de cumplimiento y acuerdos de AWS
- Se usa para requisitos de auditoría, cumplimiento y normativos
- Audit Manager sirve para automatizar la recopilación de evidencias, no para acceder a informes
- Config sirve para el cumplimiento de recursos, no para informes
- Security Hub sirve para hallazgos de seguridad, no para documentos de cumplimiento

**Referencias:** AWS Artifact, informes de cumplimiento
</details>

---

### Pregunta 22
Un equipo de seguridad quiere automatizar la recopilación de evidencias para marcos de cumplimiento como PCI DSS e HIPAA. ¿Qué servicio de AWS deberían usar?

A. AWS Audit Manager  
B. AWS Artifact  
C. AWS Config  
D. AWS Security Hub  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS Audit Manager automatiza la recopilación de evidencias para auditorías
- Asigna los recursos de AWS a los requisitos de control
- Artifact sirve para descargar informes de cumplimiento
- Config sirve para el cumplimiento de recursos, no para recopilar evidencias
- Security Hub sirve para hallazgos de seguridad

**Referencias:** AWS Audit Manager, automatización del cumplimiento
</details>

---

### Pregunta 23
Una empresa necesita administrar y usar módulos de seguridad de hardware (HSM) dedicados para operaciones criptográficas en la nube de AWS. ¿Qué servicio deberían usar?

A. AWS CloudHSM  
B. AWS KMS  
C. AWS Secrets Manager  
D. Amazon Macie  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS CloudHSM proporciona dispositivos HSM dedicados en la nube de AWS
- Se usa para la gestión de claves de inquilino único con cumplimiento FIPS 140-3 Nivel 3
- KMS usa HSM administrados y compartidos
- Secrets Manager sirve para secretos, no para HSM
- Macie sirve para la detección de PII

**Referencias:** AWS CloudHSM, módulos de seguridad de hardware
</details>

---

### Pregunta 24
Un analista de seguridad necesita investigar y visualizar las relaciones entre los recursos de AWS y la actividad sospechosa durante un incidente de seguridad. ¿Qué servicio de AWS debería usar?

A. Amazon Detective  
B. AWS Security Hub  
C. Amazon GuardDuty  
D. AWS Config  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Amazon Detective ayuda a analizar, investigar y visualizar incidentes de seguridad
- Se integra con GuardDuty, Security Hub y CloudTrail
- Security Hub agrega hallazgos, no investiga
- GuardDuty detecta amenazas, no investiga
- Config rastrea cambios de recursos, no relaciones

**Referencias:** Amazon Detective, investigación de seguridad
</details>

---

### Pregunta 25
Una empresa necesita proporcionar autenticación de Microsoft Active Directory para aplicaciones y recursos de AWS. ¿Qué servicio de AWS deberían usar?

A. AWS Directory Service  
B. AWS IAM  
C. AWS SSO  
D. Amazon Cognito  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS Directory Service proporciona Microsoft AD administrado en AWS
- Admite autenticación de AD para EC2, RDS, WorkSpaces y otros servicios
- IAM es para identidades nativas de AWS
- SSO es para el inicio de sesión único basado en SAML/OIDC
- Cognito es para la autenticación de usuarios de aplicaciones, no para AD

**Referencias:** AWS Directory Service, Microsoft AD administrado
</details>

> **Nota de revisión:** AWS SSO pasó a llamarse AWS IAM Identity Center. El servicio sigue proporcionando inicio de sesión único basado en SAML/OIDC, pero la denominación actual de la consola y la documentación es IAM Identity Center.

---

## Resumen

**Total de preguntas**: 25  
**Temas cubiertos**:
- AWS KMS (SSE-S3, SSE-KMS, CMK, rotación de claves)
- AWS Secrets Manager (rotación automática)
- AWS CloudTrail (registro de API, cumplimiento)
- Amazon GuardDuty (detección de amenazas)
- AWS Config (monitorización del cumplimiento)
- AWS Security Hub (hallazgos centralizados)
- Amazon Macie (detección de PII)
- IAM Access Analyzer (acceso externo, validación de políticas)
- AWS WAF (Web Application Firewall)
- AWS Shield (protección DDoS)
- Amazon Inspector (escaneo de vulnerabilidades)
- Políticas de control de servicios (SCP)
- S3 Object Lock (cumplimiento WORM)
- Acceso entre cuentas (ID externo)
- AWS Certificate Manager (SSL/TLS)
- AWS Firewall Manager (gestión centralizada de firewalls)
- Respuesta a incidentes (exposición de credenciales)
- Site-to-Site VPN (cifrado en tránsito)
- Respuesta automatizada a amenazas
- AWS Artifact (informes de cumplimiento)
- AWS Audit Manager (recopilación de evidencias)
- AWS CloudHSM (HSM dedicados)
- Amazon Detective (investigación de seguridad)
- AWS Directory Service (autenticación de AD)

**Consejos para el examen**:

**Cifrado**:
- **SSE-S3**: lo administra AWS, sencillo y gratuito
- **SSE-KMS (CMK)**: control total, rotación y registro de auditoría
- **SSE-C**: el cliente proporciona las claves
- **Object Lock Compliance**: inmutable, normativo

**Gestión de secretos**:
- **Secrets Manager**: rotación automática, integración con bases de datos
- **Parameter Store**: configuración, sin rotación automática

**Registro y monitorización**:
- **CloudTrail**: QUIÉN hizo QUÉ y CUÁNDO
- **Config**: QUÉ cambió y cumplimiento
- **GuardDuty**: AMENAZAS (actividad maliciosa)

**Detección de amenazas**:
- **GuardDuty**: detección inteligente de amenazas
- **Inspector**: escaneo de vulnerabilidades
- **Macie**: protección de datos (PII en S3)
- **Access Analyzer**: acceso externo, validación de políticas

**Protección DDoS**:
- **Shield Standard**: gratuito, automático, L3/L4
- **Shield Advanced**: de pago, DRT, protección de costos
- **WAF**: filtrado a nivel de aplicación

**Cumplimiento**:
- **Config**: monitorización continua del cumplimiento
- **Security Hub**: hallazgos centralizados
- **SCP**: controles preventivos

**Seguridad multicuenta**:
- **Organizations + SCP**: controles preventivos
- **Security Hub**: hallazgos centralizados
- **Firewall Manager**: reglas de firewall centralizadas
- **GuardDuty**: detección de amenazas multicuenta

**Acceso entre cuentas**:
- Usar roles de IAM con ID externo
- No compartir nunca credenciales
- Sesiones limitadas en el tiempo

**Respuesta a incidentes**:
1. Deshabilitar las credenciales inmediatamente
2. Revisar CloudTrail
3. Evaluar los daños
4. Corregir
5. Implementar la prevención

**Prácticas recomendadas**:
1. Habilitar MFA en todas partes
2. Usar roles de IAM en lugar de claves de acceso
3. Implementar el mínimo privilegio
4. Habilitar CloudTrail en todas las regiones
5. Usar AWS Security Hub para una vista central
6. Automatizar la respuesta a amenazas
7. Realizar auditorías de seguridad periódicas
8. Cifrar todo (en reposo y en tránsito)

**Próximos pasos**:
- Comprender cuándo usar cada servicio de seguridad
- Practicar la escritura de SCP y políticas de IAM
- Aprender los procedimientos de respuesta a incidentes
- Revisar las prácticas recomendadas de seguridad de AWS
- Practicar patrones de respuesta automatizada
