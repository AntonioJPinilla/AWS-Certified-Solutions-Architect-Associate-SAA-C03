# Módulo 01: Fundamentos de AWS

> 🌐 **Idioma:** Español | [English version](README.md)

## 📚 Descripción general

Este módulo abarca los conceptos fundamentales de Amazon Web Services (AWS) que son esenciales para el examen AWS Certified Solutions Architect - Associate (SAA-C03). Comprender estos conceptos es esencial para diseñar e implementar aplicaciones en AWS.

**Ponderación en el examen**: base para todos los demás dominios (~10 % de preguntas directas, pero esencial para comprender todo lo demás)

---

## 🎯 Objetivos de aprendizaje

Al finalizar este módulo, podrá:

- ✅ Explicar la infraestructura global de AWS (regiones, zonas de disponibilidad y ubicaciones de borde)
- ✅ Navegar por la consola de administración de AWS y usar AWS CLI
- ✅ Comprender los 6 pilares del Marco de AWS Well-Architected
- ✅ Identificar el modelo de responsabilidad compartida de AWS
- ✅ Describir los conceptos básicos de la administración de cuentas y la facturación de AWS
- ✅ Explicar las categorías de servicios de AWS y cuándo usar cada una

---

## 📖 Índice

1. [Infraestructura global de AWS](#1-infraestructura-global-de-aws)
2. [Herramientas de administración de AWS](#2-herramientas-de-administración-de-aws)
3. [Marco de AWS Well-Architected](#3-marco-de-aws-well-architected)
4. [Modelo de responsabilidad compartida](#4-modelo-de-responsabilidad-compartida)
5. [Administración de cuentas de AWS](#5-administración-de-cuentas-de-aws)
6. [Categorías de servicios de AWS](#6-categorías-de-servicios-de-aws)
7. [Consejos para el examen](#-consejos-para-el-examen)
8. [Preguntas de práctica](#-preguntas-de-práctica)

---

## 1. Infraestructura global de AWS

### 1.1 Regiones

**¿Qué es una región?**
- Un área geográfica que contiene varias zonas de disponibilidad
- Completamente independiente y aislada de las demás regiones
- Actualmente hay más de 30 regiones en todo el mundo

**Características principales:**
- Cada región tiene un código único (por ejemplo, `us-east-1`, `eu-west-1`)
- Los datos no salen de una región a menos que usted lo configure explícitamente
- Los precios varían según la región
- No todos los servicios están disponibles en todas las regiones

**Cómo elegir una región:**
```
Tenga en cuenta estos factores:
1. Cumplimiento: requisitos de soberanía de los datos
2. Proximidad: latencia hasta los usuarios finales
3. Servicios disponibles: no todos los servicios están en todas las regiones
4. Precios: los costos varían según la región
```

**Consejo para el examen**: 🎯 Elija la región más cercana a sus usuarios para minimizar la latencia.

### 1.2 Zonas de disponibilidad (AZ)

**¿Qué es una zona de disponibilidad?**
- Uno o más centros de datos independientes dentro de una región
- Cada AZ tiene energía, refrigeración y red independientes
- Está conectada a otras AZ mediante enlaces de baja latencia
- Cada región tiene un mínimo de 3 AZ (la mayoría tiene entre 3 y 6)

**Características principales:**
- Las AZ se denominan `us-east-1a`, `us-east-1b`, `us-east-1c`, etc.
- Están aisladas de los fallos de otras AZ
- Permiten la alta disponibilidad y la tolerancia a errores
- Hay ~100 AZ en total en todo el mundo

**Patrón de implementación en varias AZ:**
```
Región: us-east-1
├── AZ: us-east-1a
│   ├── Servidor de aplicaciones 1
│   └── Base de datos principal
├── AZ: us-east-1b
│   ├── Servidor de aplicaciones 2
│   └── Base de datos en espera
└── AZ: us-east-1c
    └── Servidor de aplicaciones 3
```

**Consejo para el examen**: 🎯 Implemente siempre en varias AZ para lograr alta disponibilidad.

### 1.3 Ubicaciones de borde (Edge Locations)

**¿Qué es una ubicación de borde?**
- Puntos de enlace para servicios de AWS como CloudFront y Route 53
- Se utilizan para almacenar contenido en caché más cerca de los usuarios finales
- Más de 400 ubicaciones de borde en todo el mundo (más que regiones)
- Forman parte de la red global de AWS

**Casos de uso:**
- Red de entrega de contenido (CloudFront)
- Servicio DNS (Route 53)
- AWS WAF y Shield
- Lambda@Edge

**Consejo para el examen**: 🎯 Las ubicaciones de borde no son regiones. Se usan para el almacenamiento en caché y el acceso de baja latencia.

### 1.4 Zonas locales (Local Zones)

**¿Qué es una zona local?**
- Una extensión de una región de AWS más cerca de grandes centros de población
- Proporciona una latencia de un solo dígito de milisegundos a los usuarios finales
- Es útil para aplicaciones sensibles a la latencia

**Ejemplo:** la zona local de Los Ángeles extiende la región `us-west-2`

### 1.5 Zonas de Wavelength (Wavelength Zones)

**¿Qué es una zona de Wavelength?**
- Infraestructura de AWS integrada en las redes 5G de los proveedores de telecomunicaciones
- Permite una latencia ultrabaja para dispositivos móviles y de borde
- Casos de uso: realidad aumentada/virtual, juegos en tiempo real y vehículos autónomos

---

## 2. Herramientas de administración de AWS

### 2.1 Consola de administración de AWS

**Interfaz web:**
- Interfaz visual en la que se puede hacer clic
- Disponible en: https://console.aws.amazon.com
- Ideal para: aprendizaje, exploración y tareas puntuales

**Características principales:**
- Búsqueda de servicios y favoritos
- Servicios visitados recientemente
- Grupos de recursos
- Paneles de costos y uso

### 2.2 Interfaz de línea de comandos de AWS (CLI)

**Herramienta de línea de comandos:**
```bash
# Instalar AWS CLI
pip install awscli

# Configurar credenciales
aws configure

# Ejemplo: listar buckets de S3
aws s3 ls

# Ejemplo: lanzar una instancia EC2
aws ec2 run-instances --image-id ami-12345678 --instance-type t2.micro
```

**Casos de uso:**
- Automatización y scripting
- Operaciones por lotes
- Integración con canalizaciones de CI/CD

### 2.3 Kits de desarrollo de software (SDK) de AWS

**Lenguajes de programación compatibles:**
- Python (Boto3)
- JavaScript/Node.js
- Java
- .NET
- Ruby
- PHP
- Go

**Ejemplo (Python):**
```python
import boto3

# Crear un cliente de S3
s3 = boto3.client('s3')

# Listar buckets
response = s3.list_buckets()
```

### 2.4 AWS CloudFormation

**Infraestructura como código (IaC):**
- Defina la infraestructura en plantillas JSON o YAML
- Controle las versiones de su infraestructura
- Realice implementaciones repetibles
- Revierta automáticamente en caso de errores

**Plantilla de ejemplo:**
```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-unique-bucket-name
```

### 2.5 AWS CloudShell

**Shell basado en el navegador:**
- Preconfigurado con AWS CLI y otras herramientas
- No requiere instalación
- 1 GB de almacenamiento por región
- Se autentica automáticamente con las credenciales de su consola

---

## 3. Marco de AWS Well-Architected

### 3.1 Descripción general

El Marco de AWS Well-Architected le ayuda a comprender las prácticas recomendadas para diseñar y operar sistemas fiables, seguros, eficientes y rentables en la nube.

**6 pilares: CROPSS (regla mnemotécnica: «CROPS + Security»)**

### 3.2 Excelencia operativa

**Principios de diseño:**
- Realizar operaciones como código
- Hacer cambios frecuentes, pequeños y reversibles
- Perfeccionar con frecuencia los procedimientos operativos
- Anticipar los fallos
- Aprender de los fallos operativos

**Servicios clave:**
- AWS CloudFormation
- AWS Config
- AWS CloudTrail
- Amazon CloudWatch

**Preguntas que debe formular:**
- ¿Cómo determina sus prioridades operativas?
- ¿Cómo diseña su carga de trabajo para lograr la excelencia operativa?

### 3.3 Seguridad

**Principios de diseño:**
- Implementar una base sólida de identidades
- Habilitar la trazabilidad
- Aplicar seguridad en todas las capas
- Automatizar las prácticas recomendadas de seguridad
- Proteger los datos en tránsito y en reposo
- Mantener a las personas alejadas de los datos
- Prepararse para eventos de seguridad

**Servicios clave:**
- AWS IAM
- AWS KMS
- AWS WAF
- AWS Shield
- Amazon GuardDuty

**Preguntas que debe formular:**
- ¿Cómo opera su carga de trabajo de forma segura?
- ¿Cómo administra las identidades y los permisos?

### 3.4 Fiabilidad

**Principios de diseño:**
- Recuperarse automáticamente de los fallos
- Probar los procedimientos de recuperación
- Escalar horizontalmente
- Dejar de adivinar la capacidad
- Gestionar los cambios mediante automatización

**Servicios clave:**
- Amazon Route 53
- Elastic Load Balancing
- Auto Scaling
- Amazon RDS Multi-AZ

**Preguntas que debe formular:**
- ¿Cómo diseña su carga de trabajo para adaptarse a los cambios en la demanda?
- ¿Cómo implementa su carga de trabajo para resistir fallos de componentes?

### 3.5 Eficiencia del rendimiento

**Principios de diseño:**
- Democratizar las tecnologías avanzadas
- Expandirse globalmente en minutos
- Usar arquitecturas sin servidor
- Experimentar con más frecuencia
- Tener en cuenta la simpatía mecánica (*mechanical sympathy*)

**Servicios clave:**
- AWS Lambda
- Amazon CloudFront
- Amazon ElastiCache
- Réplicas de lectura de Amazon RDS

**Preguntas que debe formular:**
- ¿Cómo selecciona los tipos y tamaños de recursos adecuados?
- ¿Cómo monitorea sus recursos para garantizar el rendimiento?

### 3.6 Optimización de costos

**Principios de diseño:**
- Implementar la gestión financiera de la nube
- Adoptar un modelo de consumo
- Medir la eficiencia general
- Dejar de gastar en «trabajo pesado indiferenciado» (*undifferentiated heavy lifting*)
- Analizar y atribuir los gastos

**Servicios clave:**
- Explorador de costos de AWS (Cost Explorer)
- AWS Budgets
- Instancias reservadas
- Savings Plans
- AWS Trusted Advisor

**Preguntas que debe formular:**
- ¿Cómo gobierna el uso?
- ¿Cómo monitorea el uso y los costos?

### 3.7 Sostenibilidad

**Principios de diseño:**
- Comprender su impacto
- Establecer objetivos de sostenibilidad
- Maximizar la utilización
- Anticipar y adoptar ofertas nuevas y más eficientes
- Usar servicios administrados
- Reducir el impacto posterior

**Servicios clave:**
- EC2 Auto Scaling
- Servicios sin servidor
- Procesadores AWS Graviton

**Consejo para el examen**: 🎯 Conozca de memoria los 6 pilares. Use la regla mnemotécnica **«CROPSS»** o **«SCROPP»**.

---

## 4. Modelo de responsabilidad compartida

### 4.1 Concepto

**«Seguridad DE la nube» frente a «seguridad EN la nube»**

```
┌──────────────────────────────────────────────────┐
│           RESPONSABILIDAD DEL CLIENTE            │
│              "Seguridad EN la nube"              │
├──────────────────────────────────────────────────┤
│ • Datos del cliente                              │
│ • Plataforma, aplicaciones, IAM                  │
│ • Sistema operativo, red, firewall               │
│ • Cifrado y autenticación del lado del cliente   │
│ • Cifrado del lado del servidor (sistema de      │
│   archivos/datos)                                │
│ • Protección del tráfico de red                  │
└──────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────┐
│              RESPONSABILIDAD DE AWS              │
│              "Seguridad DE la nube"              │
├──────────────────────────────────────────────────┤
│ • Hardware / Infraestructura global de AWS       │
│ • Regiones, AZ, ubicaciones de borde             │
│ • Computación, almacenamiento, bases de datos,   │
│   redes                                          │
│ • Software (hipervisor, SO del host)             │
│ • Seguridad física de los centros de datos       │
└──────────────────────────────────────────────────┘
```

### 4.2 Ejemplos por tipo de servicio

**IaaS (EC2):**
- **AWS**: hardware físico e hipervisor
- **Cliente**: parches del sistema operativo, grupos de seguridad y cifrado de datos

**PaaS (RDS):**
- **AWS**: parches del sistema operativo, parches de la base de datos y copias de seguridad
- **Cliente**: credenciales de la base de datos, acceso a la red y cifrado de datos

**SaaS (S3):**
- **AWS**: infraestructura, software y seguridad física
- **Cliente**: clasificación de datos, políticas de bucket y cifrado

**Consejo para el examen**: 🎯 Si usted puede configurarlo, es su responsabilidad.

---

## 5. Administración de cuentas de AWS

### 5.1 Conceptos básicos de la cuenta de AWS

**Usuario raíz:**
- Se crea al crear la cuenta de AWS
- Tiene acceso completo a todos los recursos
- **NUNCA lo use para tareas cotidianas**
- Habilite MFA de inmediato

**Prácticas recomendadas:**
- ✅ Cree usuarios de IAM para las tareas diarias
- ✅ Habilite MFA para el usuario raíz
- ✅ Use una contraseña segura
- ✅ No comparta las credenciales del usuario raíz
- ✅ Elimine las claves de acceso del usuario raíz

### 5.2 AWS Organizations

**¿Qué es AWS Organizations?**
- **Administrar varias cuentas de AWS de forma centralizada**
- Facturación consolidada para todas las cuentas
- Estructura jerárquica de cuentas con unidades organizativas (OU)
- Automatizar la creación de cuentas
- Aplicar políticas en todas las cuentas

**Ventajas principales:**
- ✅ **Facturación consolidada**: un único método de pago y descuentos por volumen
- ✅ **Administración centralizada**: controle el acceso y las políticas de seguridad
- ✅ **Políticas de control de servicios (SCP)**: establezca barreras de protección para los permisos
- ✅ **Automatización de cuentas**: creación programática de cuentas
- ✅ **Asignación de costos**: seguimiento de costos por etiquetas en todas las cuentas

#### Estructura de AWS Organizations

```
Raíz (organización)
│
├── Cuenta de administración (cuenta principal)
│   └── Paga todos los cargos y tiene acceso administrativo total
│
├── OU de producción
│   ├── Cuenta de aplicaciones de producción
│   ├── Cuenta de bases de datos de producción
│   └── Cuenta de red de producción
│
├── OU de desarrollo
│   ├── Cuenta de desarrollo 1
│   ├── Cuenta de desarrollo 2
│   └── Cuenta de pruebas
│
├── OU de seguridad
│   ├── Cuenta de auditoría de seguridad
│   └── Cuenta de archivo de registros
│
└── OU de sandbox
    ├── Sandbox 1
    └── Sandbox 2
```

**Prácticas recomendadas para las unidades organizativas (OU):**
- Agrupe las cuentas por función (producción, desarrollo, seguridad)
- Anide OU hasta 5 niveles de profundidad
- Aplique políticas diferentes a distintas OU
- Use nombres descriptivos para facilitar la administración

#### Políticas de control de servicios (SCP)

**¿Qué son las SCP?**
- Políticas JSON que definen los **permisos máximos** de las cuentas
- Actúan como **barreras de protección**: no otorgan permisos, solo los limitan
- Se aplican a nivel de raíz de la organización, de OU o de cuenta individual
- Se heredan a través de la jerarquía de OU

**Reglas importantes de las SCP:**
- ❌ Las SCP **NO** afectan a la cuenta de administración
- ❌ Las SCP **NO** otorgan permisos (solo los restringen)
- ✅ Las SCP prevalecen sobre las políticas de IAM en las cuentas de miembro
- ✅ Permisos efectivos = permisos de IAM Y permisos de SCP

**Ejemplo de SCP 1: denegar todo acceso a una región específica**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyAllOutsideUSEast1",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    }
  ]
}
```

**Ejemplo de SCP 2: exigir el cifrado de los volúmenes de EBS**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnencryptedEBS",
      "Effect": "Deny",
      "Action": [
        "ec2:CreateVolume",
        "ec2:RunInstances"
      ],
      "Resource": "*",
      "Condition": {
        "Bool": {
          "ec2:Encrypted": "false"
        }
      }
    }
  ]
}
```

**Ejemplo de SCP 3: impedir que los usuarios abandonen la organización**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "organizations:LeaveOrganization",
      "Resource": "*"
    }
  ]
}
```

**Casos de uso habituales de las SCP:**
- Restringir los servicios a regiones específicas (soberanía de los datos)
- Aplicar requisitos de cifrado
- Impedir la eliminación de los registros de CloudTrail
- Restringir los tipos de instancias a una lista aprobada
- Denegar los buckets de S3 públicos
- Impedir que se abandone la organización

**Lógica de evaluación de las SCP:**
```
Un usuario intenta realizar una acción
    ↓
¿Hay un Deny explícito en la SCP? → SÍ → ❌ DENEGAR
    ↓ NO
¿Hay un Allow explícito en la SCP? → SÍ → Comprobar la política de IAM
    ↓ NO                                  ↓
❌ DENEGAR (implícito)                     ¿Hay Allow en IAM? → SÍ → ✅ PERMITIR
                                                ↓ NO
                                              ❌ DENEGAR
```

**Consejo para el examen**: 🎯 Recuerde: las SCP afectan a TODOS los usuarios y roles de las cuentas de miembro, pero NO a la cuenta de administración.

#### AWS Control Tower

**¿Qué es AWS Control Tower?**
- **Forma sencilla de configurar y gobernar entornos de AWS con varias cuentas**
- Se basa en AWS Organizations
- Aprovisionamiento automatizado de cuentas
- Barreras de protección preconfiguradas (SCP y reglas de Config)
- Panel para el monitoreo del cumplimiento

**Características principales:**
- **Zona de aterrizaje**: base de referencia multicuenta bien arquitecturada
- **Barreras de protección**: preventivas (SCP) y de detección (reglas de Config)
- **Fábrica de cuentas**: aprovisionamiento automatizado de cuentas
- **Panel**: visibilidad y cumplimiento centralizados

**Barreras de protección de Control Tower:**

**Barreras de protección obligatorias** (siempre aplicadas):
- No permitir cambios en la configuración de CloudTrail
- No permitir la eliminación del archivo de registros
- Habilitar CloudTrail en todas las regiones
- Habilitar MFA para el usuario raíz

**Barreras de protección muy recomendadas**:
- Habilitar el cifrado de los volúmenes de EBS
- No permitir lectura y escritura públicas en buckets de S3
- Habilitar AWS Config en todas las regiones

**Barreras de protección electivas** (opcionales):
- Restringir los tipos de instancias EC2
- No permitir conexiones a internet desde la VPC
- Exigir etiquetas en los recursos

**Control Tower frente a Organizations:**
| Característica | Organizations | Control Tower |
|---------|---------------|---------------|
| Complejidad de configuración | Manual | Automatizada |
| Barreras de protección | SCP manuales | Predefinidas + personalizadas |
| Aprovisionamiento de cuentas | Manual | Fábrica de cuentas |
| Panel de cumplimiento | No | Sí |
| Caso de uso | Control total | Configuración rápida con prácticas recomendadas |

**Cuándo usar cada opción:**
- **Control Tower**: configuración rápida, gobernanza integrada y menos experiencia en AWS
- **Organizations**: máxima flexibilidad, políticas personalizadas y equipos con experiencia

#### AWS Resource Access Manager (RAM)

**¿Qué es AWS RAM?**
- **Compartir recursos de AWS entre cuentas** sin duplicarlos
- Compartir dentro de su organización o con cuentas específicas
- RAM no tiene costo adicional
- Administración centralizada de recursos

**Recursos que se pueden compartir:**
- **Subredes de VPC**: compartir subredes con otras cuentas (caso de uso habitual)
- **Transit Gateway**: compartir conexiones de Transit Gateway
- **Route 53 Resolver**: compartir reglas de resolución de consultas DNS
- **License Manager**: compartir licencias de software
- **Clústeres de Aurora**: compartir clústeres de bases de datos Aurora
- **Grupos de recursos**: compartir grupos de recursos
- **Reservas de capacidad**: compartir reservas de capacidad de EC2
- **Hosts dedicados**: compartir hosts dedicados
- **Listas de prefijos**: compartir listas de prefijos administradas

**Caso de uso habitual: uso compartido de subredes de VPC**
```
Cuenta A (cuenta de red)
└── VPC (10.0.0.0/16)
    ├── Subred privada 1 (compartida mediante RAM)
    └── Subred privada 2 (compartida mediante RAM)
        ↓
        Recurso compartido de RAM
        ↓
Cuenta B (cuenta de aplicaciones)
└── Las instancias EC2 se lanzan en las subredes de la cuenta A
    (pero son propiedad de la cuenta B)
```

**Ventajas del uso compartido de subredes:**
- ✅ Administración centralizada de la red
- ✅ Menor número de VPC
- ✅ Arquitectura de red simplificada
- ✅ Menor sobrecarga operativa
- ✅ Uso eficiente de las direcciones IP

**Proceso para compartir recursos con RAM:**
1. El propietario del recurso crea un recurso compartido
2. Especifica qué recursos se compartirán
3. Especifica qué cuentas u OU pueden acceder
4. Los destinatarios aceptan el recurso compartido (si están fuera de la organización)
5. Los destinatarios pueden usar los recursos, pero no modificarlos ni eliminarlos

**Consejo para el examen**: 🎯 RAM suele evaluarse con escenarios de uso compartido de subredes de VPC para centralizar las redes.

#### Facturación consolidada (Consolidated Billing)

**Cómo funciona la facturación consolidada:**
- Un único método de pago para todas las cuentas de la organización
- La cuenta de administración paga todos los cargos
- Las cuentas de miembro no pueden cambiar la configuración de facturación
- Uso combinado para obtener descuentos por volumen

**Ventajas de los descuentos por volumen:**
```
Cuenta 1: usa 500 GB de almacenamiento en S3
Cuenta 2: usa 800 GB de almacenamiento en S3
Cuenta 3: usa 700 GB de almacenamiento en S3
Total: 2000 GB → Se aplica un nivel de precios por volumen superior
```

**Etiquetas de asignación de costos:**
- Etiquetar recursos en todas las cuentas
- Seguir los costos por proyecto, departamento o entorno
- Generar informes de costos detallados
- Ejemplos: `Project:WebApp`, `Environment:Production`, `CostCenter:Engineering`

### 5.3 Facturación y administración de costos

**Servicios clave:**
- **AWS Budgets**: defina presupuestos y alertas personalizados
- **Explorador de costos de AWS (Cost Explorer)**: visualice y analice los costos
- **Informe de costo y uso de AWS**: datos detallados de costos
- **Detección de anomalías de costos de AWS**: alertas de anomalías de costos basadas en aprendizaje automático

**Capa gratuita (Free Tier):**
- 12 meses gratuitos para muchos servicios
- Servicios siempre gratuitos (límites de Lambda y DynamoDB)
- Pruebas gratuitas de corta duración

---

## 6. Categorías de servicios de AWS

### 6.1 Computación

- **EC2**: servidores virtuales
- **Lambda**: funciones sin servidor
- **ECS/EKS**: contenedores
- **Elastic Beanstalk**: PaaS

### 6.2 Almacenamiento

- **S3**: almacenamiento de objetos
- **EBS**: almacenamiento en bloque para EC2
- **EFS**: almacenamiento de archivos
- **Glacier**: almacenamiento de archivo

### 6.3 Bases de datos

- **RDS**: bases de datos relacionales administradas
- **DynamoDB**: base de datos NoSQL
- **Aurora**: base de datos relacional de alto rendimiento
- **Redshift**: almacén de datos

### 6.4 Redes

- **VPC**: red virtual
- **Route 53**: servicio DNS
- **CloudFront**: CDN
- **Direct Connect**: conexión dedicada

### 6.5 Seguridad e identidad

- **IAM**: administración de identidades y accesos
- **KMS**: administración de claves
- **WAF**: firewall de aplicaciones web
- **GuardDuty**: detección de amenazas

### 6.6 Administración y monitoreo

- **CloudWatch**: monitoreo y registro
- **CloudTrail**: auditoría de API
- **Config**: inventario de recursos y cumplimiento
- **Systems Manager**: centro de operaciones

---

## 🎯 Consejos para el examen

### Imprescindible para el examen

1. **Regiones y AZ:**
   - Mínimo 3 AZ por región
   - Implementar en varias AZ para lograr alta disponibilidad
   - Elegir la región según: cumplimiento, latencia, costo y servicios

2. **Marco de AWS Well-Architected:**
   - Conocer los 6 pilares: CROPSS
   - Entender los principios de diseño
   - Conocer los servicios clave de cada pilar

3. **Responsabilidad compartida:**
   - AWS = seguridad DE la nube
   - Cliente = seguridad EN la nube
   - Varía según el tipo de servicio (IaaS, PaaS o SaaS)

4. **Herramientas de administración:**
   - Consola = interfaz gráfica
   - CLI = automatización
   - SDK = programación
   - CloudFormation = infraestructura como código

### Escenarios habituales del examen

**Escenario 1**: *«Una empresa necesita garantizar que su aplicación siga disponible aunque falle un centro de datos completo».*
- **Respuesta**: implementar en varias zonas de disponibilidad

**Escenario 2**: *«¿Quién es responsable de aplicar parches al sistema operativo de una instancia EC2?»*
- **Respuesta**: el cliente (es IaaS: usted administra el sistema operativo)

**Escenario 3**: *«Una empresa quiere reducir la latencia de los usuarios de Europa que acceden a contenido alojado en us-east-1».*
- **Respuesta**: usar CloudFront (ubicaciones de borde)

### Asociación de palabras clave del examen

| Palabra clave | Piense en |
|---------|------------|
| "High Availability" | Implementación en varias AZ (Multi-AZ) |
| "Disaster Recovery" | Varias regiones (Multi-Region) |
| "Low Latency" | Ubicaciones de borde, CloudFront |
| "Compliance" | Elegir una región específica |
| "Infrastructure as Code" | CloudFormation |
| "Security OF cloud" | Responsabilidad de AWS |
| "Security IN cloud" | Responsabilidad del cliente |

---

## 📝 Preguntas de práctica

### Pregunta 1
**¿Cuál de las siguientes es una responsabilidad de AWS según el modelo de responsabilidad compartida?**

A) Aplicar parches al sistema operativo en instancias EC2  
B) Cifrar los datos almacenados en buckets de S3  
C) Seguridad física de los centros de datos  
D) Configurar grupos de seguridad

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación**: La seguridad física de los centros de datos es responsabilidad de AWS («seguridad DE la nube»). Las opciones A, B y D son responsabilidades del cliente («seguridad EN la nube»).
</details>

### Pregunta 2
**Una empresa quiere implementar una aplicación web que debe seguir disponible aunque un centro de datos completo de AWS deje de estar disponible. ¿Qué debería hacer?**

A) Implementar la aplicación en varias regiones  
B) Implementar la aplicación en varias zonas de disponibilidad  
C) Implementar la aplicación usando varias ubicaciones de borde  
D) Usar AWS CloudFormation para la implementación

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación**: Implementar la aplicación en varias zonas de disponibilidad dentro de una región garantiza que siga disponible aunque falle una AZ (centro de datos). La opción A (varias regiones) sería para la recuperación de desastres entre regiones. Las ubicaciones de borde (C) son para la entrega de contenido. CloudFormation (D) es para infraestructura como código.
</details>

### Pregunta 3
**¿Qué pilar del Marco de AWS Well-Architected se centra en la capacidad de recuperarse de fallos y adquirir recursos dinámicamente para satisfacer la demanda?**

A) Excelencia operativa  
B) Seguridad  
C) Fiabilidad  
D) Eficiencia del rendimiento

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación**: El pilar de fiabilidad se centra en la capacidad de recuperarse de los fallos y adquirir recursos de computación dinámicamente para satisfacer la demanda.
</details>

### Pregunta 4
**¿Cuál es el número mínimo de zonas de disponibilidad en una región de AWS?**

A) 1  
B) 2  
C) 3  
D) 4

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación**: Todas las regiones de AWS tienen un mínimo de 3 zonas de disponibilidad, aunque la mayoría tiene más.
</details>

### Pregunta 5
**Un arquitecto de soluciones necesita garantizar que los usuarios de Asia experimenten una baja latencia al acceder a contenido web estático alojado en us-east-1. ¿Qué debería usar?**

A) Implementar la aplicación en la región ap-southeast-1  
B) Usar Amazon CloudFront  
C) Crear una VPC en Asia  
D) Usar el enrutamiento por geoproximidad de Route 53

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación**: CloudFront utiliza ubicaciones de borde en todo el mundo para almacenar contenido en caché más cerca de los usuarios y reducir la latencia. Para contenido estático, esta opción es más rentable que implementar la aplicación en varias regiones (A).
</details>

---

## 🔗 Recursos adicionales

### Documentación oficial de AWS
- [Infraestructura global de AWS](https://aws.amazon.com/about-aws/global-infrastructure/)
- [Marco de AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/)
- [Modelo de responsabilidad compartida](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [Consola de administración de AWS](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/getting-started.html)

### Laboratorios prácticos
1. **Explorar las regiones y AZ de AWS**: navegue por la consola e identifique las regiones disponibles
2. **Configurar AWS CLI**: configure la CLI en su máquina local
3. **Crear una pila de CloudFormation**: implemente un bucket de S3 sencillo mediante IaC
4. **Habilitar MFA**: habilite la autenticación multifactor en su cuenta de AWS

### Próximos pasos
- ✅ Completar este módulo
- ➡️ **Siguiente**: [Módulo 02: Gestión de identidades y accesos (IAM)](../02-IAM/README.md)
- 📚 **Relacionado**: [Referencia rápida](../docs/reference/QUICK-REFERENCE.md) para comparar servicios

---

**Progreso del módulo**: 🎯 Fundamentos completados  
**Tiempo estimado de estudio**: 4-6 horas  
**Dificultad**: ⭐ Principiante

---

[⬅️ Volver al README principal](../README.md) | [Siguiente módulo: IAM ➡️](../02-IAM/README.md)
