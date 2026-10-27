# Módulo 07: Seguridad y cumplimiento

> 🌐 **Idioma:** Español | [English version](README.md)

## Descripción general
La seguridad es la base de la arquitectura de soluciones en AWS. Este módulo abarca el cifrado, la monitorización, el cumplimiento y los servicios de seguridad.

## Objetivos de aprendizaje
- Implementar el cifrado con KMS y CloudHSM
- Proteger las aplicaciones con WAF, Shield y GuardDuty
- Gestionar secretos con Secrets Manager y Parameter Store
- Comprender los servicios de cumplimiento y gobernanza de AWS
- Implementar prácticas recomendadas de seguridad

---

## 1. AWS KMS (Key Management Service)

### ¿Qué es KMS?
- **Servicio administrado** para crear y controlar claves de cifrado
- Integrado con la mayoría de los servicios de AWS
- Validado **FIPS 140-3 Nivel 3** (actualizado desde FIPS 140-2 Nivel 2 en mayo de 2023; FIPS 140-3 desde febrero de 2025)
- Auditoría con CloudTrail
- **Servicio regional**

### Tipos de claves de KMS

**Claves simétricas (AES-256)**
- **Una sola clave** para cifrar y descifrar
- Los servicios de AWS usan CMK simétricas
- **Nunca se obtiene acceso a la clave en sí** (es necesario llamar a la API de KMS)
- Caso de uso más habitual

**Claves asimétricas (RSA y ECC)**
- **Clave pública** (descargable) y **clave privada** (inaccesible)
- Se usan para cifrar/descifrar o firmar/verificar
- La clave pública se puede descargar
- Caso de uso: cifrado fuera de AWS, cuando los usuarios no pueden llamar a la API de KMS

### Claves de KMS

**Claves administradas por AWS**
- Gratuitas
- Rotación automática cada 1 año
- Formato: `aws/service-name` (p. ej., `aws/s3`)

**Claves administradas por el cliente**
- **1 USD al mes**
- Rotación: opcional, automática cada año (recomendada)
- Se pueden habilitar o deshabilitar
- Control total sobre la política de claves

**Claves propiedad de AWS**
- AWS las usa de forma compartida entre cuentas
- No se pueden ver ni administrar
- Gratuitas

**Claves de CloudHSM (almacén de claves personalizado)**
- Claves almacenadas en un clúster de CloudHSM
- Más costosas

### Políticas de claves de KMS

Política de claves predeterminada:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "Enable IAM User Permissions",
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::ACCOUNT-ID:root"},
    "Action": "kms:*",
    "Resource": "*"
  }]
}
```

### Operaciones de KMS

**Cifrado**:
- `Encrypt`: cifra hasta 4 KB de datos
- `GenerateDataKey`: genera una clave de datos para el cifrado de sobre
- `GenerateDataKeyWithoutPlaintext`: genera una clave de datos cifrada

**Descifrado**:
- `Decrypt`: descifra texto cifrado
- Se necesita permiso en la política de claves

**Rotación**:
- Automática: cada año para las claves administradas por el cliente
- Manual: crear una clave nueva y actualizar el alias

**Límites**:
- **Solicitudes por segundo**: 5.500 (compartidas entre operaciones)
- **10.000 o 30.000** en algunas regiones
- Se puede solicitar un aumento de cuota
- Usar el almacenamiento en caché de claves de datos para reducir las llamadas a la API

### Cifrado de sobre (envelope encryption)
- Cifrar los datos con una **clave de datos**
- Cifrar la clave de datos con la **clave maestra** (KMS)
- Reduce la carga de red (cifra archivos grandes localmente)
- API `GenerateDataKey`

---

## 2. AWS CloudHSM

### ¿Qué es CloudHSM?
- **Módulo de seguridad de hardware (HSM)** en la nube de AWS
- Cumplimiento **FIPS 140-3 Nivel 3**
- **El cliente administra las claves por completo**
- Se ejecuta en la VPC
- **Resistente a manipulaciones y de inquilino único**

### CloudHSM frente a KMS

| Característica | KMS | CloudHSM |
|---------|-----|----------|
| **Modo de tenencia** | Multinquilino | Inquilino único |
| **Control de claves** | Lo administra AWS | Lo administra el cliente |
| **Certificación FIPS** | FIPS 140-3 Nivel 3 (desde 2023/2025) | FIPS 140-3 Nivel 3 |
| **Factor diferenciador** | Multinquilino, administrado por AWS | Inquilino único, administrado por el cliente |
| **Tipos de claves** | Simétricas y asimétricas | Simétricas y asimétricas |
| **Precios** | Por llamada a la API y por clave | Por hora (clúster) |
| **Integración** | Integración nativa con AWS | Integración limitada |
| **Alta disponibilidad** | Automática | Manual (clúster multi-AZ) |

### Casos de uso de CloudHSM
- **Cumplimiento con aislamiento de inquilino único**: cargas de trabajo reguladas que requieren HSM dedicados
- **Control total** sobre las claves
- **Gestión de claves personalizada**
- Descarga de SSL/TLS
- Oracle TDE (Transparent Data Encryption)

---

## 3. AWS Secrets Manager

### ¿Qué es Secrets Manager?
- Almacenar, recuperar y rotar **secretos** (contraseñas, claves de API)
- **Rotación automática** de secretos
- Integración con RDS, Redshift y DocumentDB
- **Cifrado** mediante KMS
- **0,40 USD por secreto al mes** más llamadas a la API

### Secrets Manager frente a Parameter Store

| Característica | Secrets Manager | Parameter Store |
|---------|----------------|-----------------|
| **Precio** | 0,40 USD por secreto al mes | Gratuito (estándar), 0,05 USD por parámetro avanzado |
| **Rotación** | Automática (Lambda) | Manual |
| **Integración** | RDS, Redshift, DocumentDB | Limitada |
| **Tamaño del secreto** | 64 KB | 4 KB (estándar), 8 KB (avanzado) |
| **Cifrado** | Obligatorio (KMS) | Opcional |
| **Caso de uso** | Credenciales de bases de datos | Configuración de aplicaciones |

### Rotación de secretos
- **Rotación automática**:
  - RDS MySQL/PostgreSQL/Aurora
  - Redshift
  - DocumentDB
- Una **función de Lambda** realiza la rotación
- Programas de rotación: 30, 60 o 90 días, o personalizados

---

## 4. SSM Parameter Store

### ¿Qué es Parameter Store?
- **Almacenamiento seguro** de configuración y secretos
- Cifrado opcional mediante KMS
- **Sin servidor y escalable**
- Seguimiento de versiones
- Integración con CloudFormation

### Niveles de parámetros

| Característica | Estándar | Avanzado |
|---------|----------|----------|
| **Precio** | Gratuito | 0,05 USD por parámetro al mes |
| **Parámetros** | 10.000 | 100.000 o más |
| **Tamaño máximo** | 4 KB | 8 KB |
| **Políticas** | No | Sí (expiración, notificaciones) |
| **Rendimiento** | Menor | Mayor |

### Políticas de parámetros (avanzado)
- **Expiration**: eliminar el parámetro después de una fecha
- **ExpirationNotification**: evento de EventBridge antes de la expiración
- **NoChangeNotification**: evento si el parámetro no cambia

---

## 5. AWS Certificate Manager (ACM)

### ¿Qué es ACM?
- Aprovisionar, administrar y desplegar **certificados SSL/TLS**
- **Gratuitos** para certificados públicos
- **Renovación automática**
- Integración con: ELB, CloudFront y API Gateway
- No se puede usar para EC2 (hay que usar IAM o instalarlo manualmente)

### Características de ACM
- **Certificados públicos**:
  - Gratuitos
  - Renovación automática
  - Validación de dominio (correo electrónico o DNS)
- **Certificados privados**:
  - Para aplicaciones internas
  - Requiere AWS Private Certificate Authority
  - **400 USD al mes** por la CA privada
- **Importar certificados**:
  - Certificados de terceros
  - Renovación manual

---

## 6. AWS WAF (Web Application Firewall)

### ¿Qué es WAF?
- Protege las aplicaciones web frente a **exploits habituales**
- Se despliega en: **CloudFront, ALB, API Gateway y AppSync**
- Define **Web ACL** (listas de control de acceso web)

### Reglas de WAF
- **Conjunto de IP**: bloquear o permitir IP (hasta 10.000)
- **Encabezados HTTP, cuerpo HTTP y cadenas de URI**
- **Restricciones de tamaño** (p. ej., > 5 KB)
- **Coincidencia geográfica**: bloquear países
- **Reglas basadas en tasa**: protección contra DDoS (p. ej., > 2.000 solicitudes en 5 min)

### Reglas administradas
- **Reglas administradas de AWS**: gratuitas
- **Reglas de AWS Marketplace**: de terceros
- Grupos de reglas para:
  - OWASP Top 10
  - Inyección SQL
  - Cross-Site Scripting (XSS)
  - Entradas maliciosas conocidas

### Casos de uso de WAF
- Prevención de **inyección SQL**
- Prevención de **Cross-Site Scripting (XSS)**
- **Limitación de tasa** y protección contra DDoS
- **Bloqueo geográfico**
- **Bloqueo de agentes de usuario específicos**

---

## 7. AWS Shield

### ¿Qué es AWS Shield?
- Servicio de **protección contra DDoS**

### Shield Standard
- **Gratuito** para todos los clientes de AWS
- Protección contra ataques habituales de capa 3 y 4
- Protege: CloudFront, Route 53 y Global Accelerator

### Shield Advanced
- **3.000 USD al mes por organización**
- Protección DDoS mejorada
- **Equipo de respuesta a DDoS (DRT) disponible 24/7**
- **Protección de costos**: reembolso de los cargos de escalado durante un ataque DDoS
- Protege: EC2, ELB, CloudFront, Global Accelerator y Route 53
- Análisis avanzado de ataques e informes

---

## 8. AWS Firewall Manager

### ¿Qué es Firewall Manager?
- **Administración centralizada de reglas de seguridad** entre cuentas
- Requiere **AWS Organizations**
- Administra:
  - Reglas de WAF
  - Shield Advanced
  - Grupos de seguridad
  - Network Firewall
  - Route 53 Resolver DNS Firewall

### Beneficios de Firewall Manager
- Aplicar políticas de seguridad en toda la organización
- Corrección automática de recursos que no cumplen
- Administración centralizada

---

## 9. Amazon GuardDuty

### ¿Qué es GuardDuty?
- **Detección inteligente de amenazas**
- Aprendizaje automático para detectar anomalías
- **Prueba gratuita de 30 días**
- Datos de entrada:
  - Registros de eventos de CloudTrail
  - VPC Flow Logs
  - Registros de DNS
  - Opcional: registros de auditoría de Kubernetes y eventos de inicio de sesión de RDS

### Hallazgos de GuardDuty
- **Minería de criptomonedas**
- **Llamadas a la API inusuales**
- **Despliegues no autorizados**
- **Instancias comprometidas**
- **Reconocimiento** por parte de atacantes

### Integración de GuardDuty
- **EventBridge**: automatizar la corrección
- **SNS**: notificaciones
- **Lambda**: acciones personalizadas
- **Detective**: investigación profunda

---

## 10. Amazon Inspector

### ¿Qué es Inspector?
- **Evaluación de seguridad automatizada**
- Para **instancias EC2, imágenes de contenedores y funciones de Lambda**
- Comprueba:
  - **Vulnerabilidades** (CVE)
  - **Exposición de red**
  - **Desviaciones de las prácticas recomendadas**

### Características de Inspector
- Análisis continuo mientras las instancias están en ejecución
- **Puntuaciones de riesgo** con los hallazgos
- Integración con **Systems Manager**
- Informes enviados a **Security Hub**

### Inspector frente a GuardDuty
- **Inspector**: vulnerabilidades y problemas de configuración
- **GuardDuty**: actividad maliciosa y amenazas

---

## 11. Amazon Macie

### ¿Qué es Macie?
- Servicio de **seguridad de datos** y **privacidad**
- Descubre y protege **datos sensibles en S3**
- Usa aprendizaje automático y coincidencia de patrones
- Identifica:
  - **PII** (información de identificación personal)
  - **Datos financieros**
  - **Credenciales**

### Casos de uso de Macie
- Cumplimiento del RGPD
- Cumplimiento de PCI-DSS
- Prevención de pérdida de datos
- Auditoría de seguridad de buckets de S3

---

## 12. AWS Security Hub

### ¿Qué es Security Hub?
- **Gestión centralizada de la seguridad**
- Agrega hallazgos de:
  - GuardDuty
  - Inspector
  - Macie
  - IAM Access Analyzer
  - Systems Manager
  - Firewall Manager
  - Soluciones de partners
- **Estándares de seguridad**: CIS, PCI-DSS y prácticas recomendadas de AWS
- **Corrección automatizada** con EventBridge y Lambda

---

## 13. Amazon Detective

### ¿Qué es Detective?
- **Analizar e investigar** problemas de seguridad
- Recopila datos de registro automáticamente:
  - VPC Flow Logs
  - CloudTrail
  - Hallazgos de GuardDuty
- **Aprendizaje automático** y **visualizaciones**
- Análisis de la causa raíz
- Funciona con GuardDuty

---

## 14. AWS Audit Manager

### ¿Qué es Audit Manager?
- **Auditoría continua** para el cumplimiento
- Recopilación automatizada de evidencias
- **Marcos predefinidos**: HIPAA, GDPR, PCI-DSS y SOC 2
- Genera informes listos para auditoría

---

## 15. AWS Config

### ¿Qué es AWS Config?
- Registra los **cambios de configuración** a lo largo del tiempo
- **Auditoría de cumplimiento**
- **Historial de configuración** y **seguimiento de cambios**
- NO impide los cambios (usar reglas de Config y corrección)

### Reglas de AWS Config
- Evalúan el cumplimiento de los recursos
- **Reglas administradas de AWS** o **reglas personalizadas** (Lambda)
- Pueden activar **corrección automática** (documentos de automatización de SSM)

### Config frente a CloudTrail
- **Config**: aspecto de los recursos y cambios de configuración
- **CloudTrail**: quién realizó cada llamada a la API

---

## 16. AWS Systems Manager

### Session Manager
- **Acceso seguro por shell** a EC2 y servidores en las instalaciones
- **Sin claves SSH, hosts bastión ni puertos abiertos**
- Registros de sesión en S3 o CloudWatch Logs
- Permisos de IAM para el control de acceso

### Patch Manager
- Automatizar la aplicación de parches en instancias EC2 y servidores en las instalaciones
- Aplicar parches según una programación
- Análisis de cumplimiento

### Parameter Store
- (Tratado anteriormente)

### Automatización de Systems Manager
- Automatizar tareas de mantenimiento habituales
- Simplificar tareas complejas
- Integración con Config para la corrección

---

## 17. AWS Trusted Advisor

### ¿Qué es Trusted Advisor?
- **Recomendaciones de prácticas recomendadas**
- Cinco categorías:
  1. **Optimización de costos**
  2. **Rendimiento**
  3. **Seguridad**
  4. **Tolerancia a fallos**
  5. **Límites de servicio**

### Comprobaciones de Trusted Advisor
**Soporte Basic/Developer**:
- 7 comprobaciones básicas (permisos de buckets de S3, grupos de seguridad, uso de IAM, MFA en la cuenta raíz, instantáneas de EBS, instantáneas de RDS y límites de servicio)

**Soporte Business/Enterprise**:
- Todas las comprobaciones
- Integración con CloudWatch
- Acceso programático mediante API

---

## Prácticas recomendadas de seguridad

### Protección de datos
- ✅ Cifrar los datos en reposo (KMS, CloudHSM)
- ✅ Cifrar los datos en tránsito (TLS/SSL)
- ✅ Usar endpoints de VPC para los servicios de AWS
- ✅ Habilitar el versionado de S3 y MFA Delete
- ✅ Usar S3 Object Lock para el cumplimiento

### Gestión de identidades y accesos
- ✅ Usar roles de IAM en lugar de claves de acceso
- ✅ Habilitar MFA para los usuarios con privilegios
- ✅ Implementar el mínimo privilegio
- ✅ Usar IAM Access Analyzer
- ✅ Rotar las credenciales periódicamente

### Protección de la infraestructura
- ✅ Usar grupos de seguridad como firewalls
- ✅ Usar NACL para la protección a nivel de subred
- ✅ Implementar WAF para las aplicaciones web
- ✅ Habilitar AWS Shield para la protección contra DDoS
- ✅ Usar subredes privadas para los recursos de backend

### Detección
- ✅ Habilitar CloudTrail en todas las regiones
- ✅ Habilitar GuardDuty para la detección de amenazas
- ✅ Usar Config para la monitorización del cumplimiento
- ✅ Centralizar los registros en CloudWatch
- ✅ Habilitar VPC Flow Logs

### Respuesta a incidentes
- ✅ Automatizar las respuestas con EventBridge y Lambda
- ✅ Usar Security Hub para centralizar los hallazgos
- ✅ Implementar estrategias de copia de seguridad y recuperación
- ✅ Documentar los procedimientos de respuesta a incidentes

---

## Preguntas de práctica

1. **¿Qué servicio proporciona HSM dedicados de inquilino único en los que el cliente administra las claves por completo?**
   - A. KMS
   - B. CloudHSM
   - C. Secrets Manager
   - D. Certificate Manager
   
   **Respuesta**: B
   
   *(Nota: desde mayo de 2023, los HSM de KMS también están validados FIPS 140-2/140-3 Nivel 3. El nivel FIPS ya no es el factor diferenciador; lo son el inquilino único y el control total de las claves).*

2. **¿Qué servicio de AWS rota automáticamente las credenciales de bases de datos?**
   - A. KMS
   - B. Parameter Store
   - C. Secrets Manager
   - D. IAM
   
   **Respuesta**: C

3. **¿Qué servicio detecta despliegues no autorizados y minería de criptomonedas?**
   - A. Inspector
   - B. GuardDuty
   - C. Macie
   - D. Detective
   
   **Respuesta**: B

4. **¿Cuál es la diferencia entre Shield Standard y Shield Advanced?**
   - A. Standard es gratuito; Advanced cuesta 3.000 USD al mes
   - B. Standard solo para CloudFront; Advanced para todos los servicios
   - C. Standard para capa 3/4; Advanced para capa 7
   - D. No hay diferencia
   
   **Respuesta**: A

---

## Laboratorios prácticos

### Laboratorio 1: cifrado con KMS
1. Crear una clave de KMS administrada por el cliente
2. Cifrar un bucket de S3 con KMS
3. Subir archivos
4. Habilitar la rotación automática de claves
5. Consultar los registros de CloudTrail de las operaciones de KMS

### Laboratorio 2: Secrets Manager
1. Crear un secreto para la contraseña de una base de datos RDS
2. Configurar la rotación automática
3. Referenciar el secreto en la aplicación
4. Probar la rotación

### Laboratorio 3: GuardDuty
1. Habilitar GuardDuty
2. Generar hallazgos de ejemplo
3. Crear una regla de EventBridge para los hallazgos
4. Enviar notificaciones a SNS

### Laboratorio 4: WAF
1. Crear una Web ACL
2. Añadir una regla basada en tasa
3. Añadir una regla de bloqueo geográfico
4. Asociarla a un ALB
5. Probar las reglas

---

## Puntos clave

✅ KMS administra las claves de cifrado (FIPS 140-3 Nivel 3); CloudHSM es para HSM dedicados de inquilino único con control total de las claves  
✅ Secrets Manager para la rotación automática de credenciales de bases de datos  
✅ Parameter Store para la configuración de aplicaciones (más económico que Secrets Manager)  
✅ WAF protege contra inyección SQL, XSS y limitación de tasa  
✅ Shield Standard (gratuito) para capas 3 y 4; Shield Advanced (3.000 USD al mes) para una protección mejorada  
✅ GuardDuty para la detección de amenazas; Inspector para vulnerabilidades  
✅ Macie para descubrir datos sensibles en S3  
✅ Security Hub centraliza los hallazgos de seguridad entre servicios  
✅ Cifrar siempre los datos sensibles en reposo y en tránsito  
✅ Usar CloudTrail para el registro de API y Config para el seguimiento de la configuración de los recursos  

---

## Recursos adicionales

- [AWS Security Best Practices](https://aws.amazon.com/architecture/security-identity-compliance/)
- [AWS KMS Documentation](https://docs.aws.amazon.com/kms/)
- [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/)
- [GuardDuty User Guide](https://docs.aws.amazon.com/guardduty/)

---

**Módulo anterior**: [Módulo 06: Redes y entrega de contenido](../06-Networking/README.md)  
**Módulo siguiente**: [Módulo 08: Integración de aplicaciones](../08-Application-Integration/README.md)

---

> **Nota de revisión:** la lista de Trusted Advisor indica cinco categorías e incluye «Límites de servicio». La documentación actual de AWS mantiene seis categorías: optimización de costos, rendimiento, seguridad, tolerancia a fallos, límites de servicio (ahora «Service Quotas») y excelencia operativa. Además, las comprobaciones disponibles para los planes Basic y Developer han cambiado; conviene consultar la referencia vigente de Trusted Advisor.

> **Nota de revisión:** CloudHSM ofrece clústeres en modo FIPS y no FIPS; los clústeres en modo FIPS utilizan HSM validados FIPS 140-3 Nivel 3. AWS KMS también está protegido por HSM validados FIPS 140-3 Nivel 3, por lo que el factor diferenciador real es el inquilino único y el control total de las claves.
