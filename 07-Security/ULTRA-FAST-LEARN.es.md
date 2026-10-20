# 07: Seguridad y cumplimiento - Aprendizaje ultrarrápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## KMS (Key Management Service)

### Fundamentos de KMS
- Servicio de **cifrado administrado**
- Servicio **regional**
- Validado **FIPS 140-3 Nivel 3** (actualizado desde el Nivel 2 en 2023)
- Auditoría con CloudTrail
- **1 USD al mes** por clave administrada por el cliente

### Tipos de claves
- **Simétricas (AES-256)**: una sola clave, nunca se ve la clave, las más habituales
- **Asimétricas (RSA/ECC)**: par de claves pública/privada, se puede descargar la clave pública

### Claves de KMS
- **Administradas por AWS**: gratuitas, rotación automática anual, `aws/service-name`
- **Administradas por el cliente**: 1 USD al mes, rotación automática opcional, control total
- **Propiedad de AWS**: gratuitas, usadas por los servicios de AWS, sin visibilidad

### Operaciones de KMS
- **Encrypt**: datos < 4 KB
- **Decrypt**: descifrar texto cifrado
- **GenerateDataKey**: para el cifrado de sobre (> 4 KB)
- **Políticas de claves**: controlan el acceso (deben existir; la predeterminada permite a la cuenta raíz)

### Cifrado de sobre
1. KMS genera una clave de cifrado de datos (DEK)
2. Cifrar los datos con la DEK
3. Cifrar la DEK con la clave de KMS
4. Almacenar los datos cifrados y la DEK cifrada

## Secrets Manager
- Almacenar **secretos** (contraseñas, claves de API)
- **Rotación automática** (función de Lambda)
- Integración con RDS (rotación automática de contraseñas de bases de datos)
- **0,40 USD por secreto al mes + 0,05 USD por 10.000 llamadas a la API**

### Secrets Manager frente a Parameter Store
| Característica | Secrets Manager | Parameter Store |
|---------|-----------------|-----------------|
| Rotación automática | ✅ | ❌ |
| Integración con RDS | ✅ | ❌ |
| Costo | 0,40 USD por secreto | Gratuito (estándar) |
| Tamaño máximo | 65 KB | 4 KB (estándar), 8 KB (avanzado) |
| Caso de uso | Secretos con rotación | Configuración, parámetros |

## Parameter Store
- Almacenar **configuración** y secretos
- **Gratuito** (nivel estándar)
- Estructura **jerárquica**
- **Integración** con CloudFormation y Lambda
- **SecureString**: cifrado con KMS

## CloudHSM
- **FIPS 140-3 Nivel 3** (ahora el mismo nivel que KMS; la diferencia clave es el inquilino único)
- **Hardware dedicado** (no multinquilino)
- **El cliente administra las claves** (AWS administra el hardware)
- **Inquilino único**, desplegado en la VPC
- **Caso de uso**: cumplimiento normativo que exige el Nivel 3

## Certificate Manager (ACM)
- Aprovisionar, administrar y desplegar **certificados SSL/TLS**
- **Gratuitos** para los servicios de AWS
- **Renovación automática**
- Funciona con: ALB, NLB, CloudFront, API Gateway
- **No se pueden exportar** los certificados públicos (los privados sí)

## WAF (Web Application Firewall)
- Proteger contra **exploits web** (capa 7)
- **Reglas**: direcciones IP, encabezados HTTP, cuerpo, cadenas de URI
- **Reglas basadas en tasa**: protección contra DDoS
- **Se despliega en**: ALB, API Gateway, CloudFront, AppSync
- **Web ACL**: colección de reglas

### Tipos de reglas de WAF
- **Conjunto de IP**: bloquear o permitir IP
- **Coincidencia geográfica**: bloquear países
- **Restricción de tamaño**: tamaño de la solicitud
- **Inyección SQL**: detectar inyección SQL
- **XSS**: cross-site scripting
- **Basada en tasa**: limitar solicitudes (p. ej., 2.000 cada 5 min)

## Shield
- **Protección contra DDoS**
- **Shield Standard**: gratuito, automático, capa de red y transporte
- **Shield Advanced**: 3.000 USD al mes, protección mejorada, equipo de respuesta a DDoS, protección de costos

## GuardDuty
- **Detección de amenazas** mediante aprendizaje automático
- Analiza: CloudTrail, VPC Flow Logs y registros de DNS
- **Hallazgos**: llamadas a la API inusuales, instancias comprometidas, reconocimiento
- **Prueba gratuita de 30 días**
- Puede activar Lambda/SNS para una respuesta automatizada

## Inspector
- **Evaluación de seguridad automatizada**
- **EC2**: evaluaciones de red y de host (se requiere agente)
- **ECR**: escaneo de imágenes de contenedores
- **Lambda**: código y dependencias
- Hallazgos con gravedad y corrección

## Macie
- Servicio de **seguridad de datos** que usa aprendizaje automático
- Descubre y protege **datos sensibles** en S3 (PII, credenciales)
- **Hallazgos**: datos sensibles detectados
- Integración con EventBridge para la automatización

## Config
- **Auditoría y cumplimiento** de los recursos de AWS
- Registrar los **cambios de configuración** a lo largo del tiempo
- **Reglas**: evaluar el cumplimiento (administradas por AWS o personalizadas)
- **Corrección**: corregir automáticamente recursos que no cumplen (SSM Automation)
- **No es gratuito**: se paga por elemento de configuración y por evaluación de reglas

## CloudTrail
- **Registro de auditoría de API**
- **Quién, qué, cuándo y dónde** (usuario, acción, hora, IP)
- **90 días** en el historial de eventos (gratuito)
- **Largo plazo**: enviar a S3 o CloudWatch Logs
- **Eventos de gestión**: gratuitos (plano de control)
- **Eventos de datos**: de pago (plano de datos; p. ej., S3 GetObject)
- **Insights**: detectar actividad inusual

### CloudTrail frente a CloudWatch y Config
| Servicio | Propósito |
|---------|---------|
| CloudTrail | QUIÉN hizo QUÉ (llamadas a la API) |
| CloudWatch | Métricas y registros de rendimiento |
| Config | Cambios de configuración de recursos y cumplimiento |

## Detective
- **Investigación de seguridad** mediante aprendizaje automático
- Analizar y visualizar datos de seguridad
- Análisis de la causa raíz
- Usa: VPC Flow Logs, CloudTrail y GuardDuty

## Security Hub
- **Panel central de seguridad**
- Agrega hallazgos de GuardDuty, Inspector, Macie, etc.
- **Comprobaciones de cumplimiento**: CIS, PCI-DSS
- Corrección automatizada con EventBridge

## Firewall Manager
- **Administrar centralmente las reglas de firewall** entre cuentas
- Funciona con: WAF, Shield Advanced, grupos de seguridad y Network Firewall
- Requiere **AWS Organizations**

## Consejos rápidos para el examen
- **KMS**: regional, 1 USD al mes, cifrado < 4 KB
- **Cifrado de sobre**: para datos > 4 KB
- **CloudHSM**: Nivel 3, hardware dedicado, inquilino único
- **Secrets Manager**: rotación automática, 0,40 USD por secreto
- **Parameter Store**: almacenamiento de configuración gratuito
- **ACM**: certificados SSL/TLS gratuitos
- **WAF**: protección de capa 7, reglas basadas en tasa
- **Shield Standard**: protección DDoS gratuita
- **Shield Advanced**: 3.000 USD al mes, protección mejorada
- **GuardDuty**: detección de amenazas mediante aprendizaje automático
- **Inspector**: evaluación de seguridad (EC2, ECR, Lambda)
- **Macie**: encontrar PII o datos sensibles en S3
- **Config**: auditoría y corrección del cumplimiento
- **CloudTrail**: registro de API, 90 días gratuitos
- **Security Hub**: panel central de seguridad

---

> **Nota de revisión:** el tamaño máximo de un secreto de Secrets Manager es de 65.536 bytes, es decir, 64 KiB (habitualmente descrito como 64 KB), no 65 KB. El `README` y las preguntas de práctica del módulo usan 64 KB.

> **Nota de revisión:** CloudHSM ofrece clústeres en modo FIPS y no FIPS. Los clústeres en modo FIPS utilizan HSM validados FIPS 140-3 Nivel 3; no todos los clústeres de CloudHSM están en ese modo.
