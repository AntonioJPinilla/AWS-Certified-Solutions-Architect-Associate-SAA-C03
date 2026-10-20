# Módulo 02: Identity and Access Management (IAM)

> 🌐 **Idioma:** Español | [English version](README.md)

## 📚 Descripción general

AWS Identity and Access Management (IAM) es un servicio fundamental para controlar de forma segura el acceso a los recursos de AWS. Este módulo abarca los usuarios, los grupos, los roles y las políticas de IAM, así como las prácticas recomendadas de seguridad esenciales para el examen SAA-C03.

**Ponderación en el examen**: ~15-20 % (aparece en el dominio de seguridad y a lo largo de todo el examen)

---

## 🎯 Objetivos de aprendizaje

Al finalizar este módulo, será capaz de:

- ✅ Crear y administrar usuarios, grupos y roles de IAM
- ✅ Escribir y aplicar políticas de IAM con JSON
- ✅ Implementar la autenticación multifactor (MFA)
- ✅ Comprender las prácticas recomendadas de IAM y los principios de seguridad
- ✅ Configurar el acceso entre cuentas
- ✅ Implementar la federación de identidades
- ✅ Usar roles de IAM para instancias EC2 y servicios

---

## 📖 Índice

1. [Descripción general de IAM](#1-descripción-general-de-iam)
2. [Usuarios de IAM](#2-usuarios-de-iam)
3. [Grupos de IAM](#3-grupos-de-iam)
4. [Roles de IAM](#4-roles-de-iam)
5. [Políticas de IAM](#5-políticas-de-iam)
6. [Autenticación multifactor (MFA)](#6-autenticación-multifactor-mfa)
7. [Prácticas recomendadas de IAM](#7-prácticas-recomendadas-de-iam)
8. [Federación de identidades](#8-federación-de-identidades)
9. [Consejos para el examen](#-consejos-para-el-examen)
10. [Preguntas de práctica](#-preguntas-de-práctica)

---

## 1. Descripción general de IAM

### 1.1 ¿Qué es IAM?

**AWS Identity and Access Management** le permite:
- Controlar QUIÉN puede acceder a sus recursos de AWS (autenticación)
- Controlar QUÉ puede hacer (autorización)
- Administrar el acceso de forma centralizada
- Sin cargo adicional (servicio gratuito)

### 1.2 Conceptos clave

```
┌─────────────────────────────────────────┐
│           Componentes de IAM            │
├─────────────────────────────────────────┤
│                                         │
│  Usuarios   →  Personas/aplicaciones    │
│  Grupos     →  Conjunto de usuarios     │
│  Roles      →  Permisos para servicios  │
│  Políticas  →  Definen los permisos     │
│                                         │
└─────────────────────────────────────────┘
```

### 1.3 Características de IAM

- **Servicio global**: no está vinculado a una región específica
- **Permisos granulares**: control preciso sobre los recursos
- **Credenciales temporales**: para roles y usuarios federados
- **Compatibilidad con MFA**: capa adicional de seguridad
- **Federación de identidades**: integración con directorios corporativos
- **Gratuito**: sin costo adicional

**Consejo para el examen**: 🎯 IAM es un servicio global: los cambios se aplican al instante en todas las regiones.

---

## 2. Usuarios de IAM

### 2.1 ¿Qué es un usuario de IAM?

Un usuario de IAM representa a una persona o una aplicación que interactúa con AWS.

**Características:**
- Credenciales permanentes
- Puede tener acceso a la consola (contraseña)
- Puede tener acceso programático (claves de acceso)
- Máximo de 5000 usuarios por cuenta de AWS

### 2.2 Creación de usuarios de IAM

**Dos tipos de acceso:**

1. **Acceso a la consola de administración de AWS**
   - Requiere nombre de usuario y contraseña
   - Permite habilitar MFA
   - Para usuarios humanos

2. **Acceso programático**
   - Access Key ID + Secret Access Key
   - Para la CLI, los SDK y las llamadas a la API
   - Para aplicaciones y scripts

```bash
# Example: Using access keys with CLI
aws configure
AWS Access Key ID: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name: us-east-1
Default output format: json
```

### 2.3 Credenciales de usuario

**Política de contraseñas:**
- Longitud mínima
- Requerir tipos de caracteres específicos
- Caducidad de la contraseña
- Impedir la reutilización de contraseñas
- Requerir el restablecimiento por parte del administrador

**Claves de acceso:**
- Cada usuario puede tener un máximo de 2 claves de acceso activas
- Rotarlas con regularidad (práctica recomendada de seguridad)
- No incluirlas nunca en el código ni confirmarlas en el control de versiones
- Usar roles de IAM en su lugar cuando sea posible

**Consejo para el examen**: 🎯 NUNCA comparta claves de acceso. Use roles para EC2 en lugar de incluir claves.

---

## 3. Grupos de IAM

### 3.1 ¿Qué es un grupo de IAM?

Un conjunto de usuarios de IAM con permisos compartidos.

**Puntos clave:**
- Simplifica la administración de permisos
- Los usuarios pueden pertenecer a varios grupos
- Los grupos no pueden anidarse (no hay grupos dentro de grupos)
- No existe un grupo predeterminado

### 3.2 Patrones de grupos habituales

```
Estructura de la organización:
├── Administradores
│   ├── Acceso completo a AWS
│   └── Usuarios: Alice, Bob
├── Desarrolladores
│   ├── Acceso a EC2, S3 y RDS
│   └── Usuarios: Charlie, Diana, Eve
├── Operadores
│   ├── Solo lectura + CloudWatch
│   └── Usuarios: Frank, Grace
└── Auditores
    ├── Acceso de solo lectura
    └── Usuarios: Henry, Iris
```

### 3.3 Prácticas recomendadas

- ✅ Asignar permisos a los grupos, no a usuarios individuales
- ✅ Usar nombres de grupo descriptivos (por ejemplo, "S3-Admins", "EC2-ReadOnly")
- ✅ Revisar las pertenencias a los grupos con regularidad
- ❌ No crear un grupo para cada usuario individual

**Consejo para el examen**: 🎯 Los grupos sirven para organizar usuarios, no para anidar otros grupos.

---

## 4. Roles de IAM

### 4.1 ¿Qué es un rol de IAM?

Un conjunto de permisos que pueden asumir entidades de confianza.

**Diferencias clave con los usuarios:**
- No tienen credenciales permanentes
- Credenciales de seguridad temporales
- Pueden asumirlos usuarios, aplicaciones o servicios
- Casos de uso: instancias EC2, funciones Lambda y acceso entre cuentas

### 4.2 Componentes de un rol

**Política de confianza** (quién puede asumir el rol):
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Service": "ec2.amazonaws.com"
    },
    "Action": "sts:AssumeRole"
  }]
}
```

**Política de permisos** (qué pueden hacer):
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::my-bucket/*"
  }]
}
```

### 4.3 Casos de uso habituales de los roles

**1. Rol de instancia EC2:**
```
Instancia EC2 → Asume el rol → Accede a S3/DynamoDB/etc.
```
**Ventajas**: no se necesitan claves de acceso en el código de la aplicación

**2. Acceso entre cuentas:**
```
Usuario de la cuenta A → Asume el rol → Accede a los recursos de la cuenta B
```

**3. Comunicación entre servicios:**
```
Función Lambda → Asume el rol → Accede a RDS/S3/etc.
```

**4. Usuarios federados:**
```
Usuario corporativo → SAML/OIDC → Asume el rol → Acceso a AWS
```

### 4.4 Roles de instancia EC2 (perfiles de instancia)

```
Aplicación en EC2:
  ↓
Rol de IAM asociado a la instancia
  ↓
Credenciales temporales rotadas automáticamente
  ↓
Acceso seguro a los servicios de AWS
```

**Práctica recomendada**: usar siempre roles de IAM para EC2 en lugar de incluir claves de acceso.

**Consejo para el examen**: 🎯 Los roles proporcionan credenciales temporales. Son perfectos para EC2 y Lambda.

---

## 5. Políticas de IAM

### 5.1 ¿Qué es una política de IAM?

Documentos JSON que definen permisos.

**Tipos de políticas:**
1. **Políticas administradas por AWS**: creadas y mantenidas por AWS
2. **Políticas administradas por el cliente**: creadas y mantenidas por usted
3. **Políticas en línea**: se incorporan directamente en un usuario, grupo o rol

### 5.2 Estructura de una política

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ListBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-bucket",
      "Condition": {
        "StringLike": {
          "s3:prefix": ["home/${aws:username}/*"]
        }
      }
    }
  ]
}
```

**Componentes:**
- **Version**: versión del lenguaje de políticas (siempre "2012-10-17")
- **Statement**: una o más declaraciones de permisos
  - **Sid**: identificador de la declaración (opcional, para facilitar la lectura)
  - **Effect**: "Allow" o "Deny"
  - **Action**: acciones de los servicios de AWS (por ejemplo, "s3:GetObject")
  - **Resource**: ARN de los recursos afectados
  - **Condition**: condiciones opcionales para cuándo se aplica la política

### 5.3 Ejemplos de políticas

**Acceso de solo lectura a S3:**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "s3:GetObject",
      "s3:ListBucket"
    ],
    "Resource": [
      "arn:aws:s3:::my-bucket",
      "arn:aws:s3:::my-bucket/*"
    ]
  }]
}
```

**Solo inicio y detención de EC2:**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "ec2:StartInstances",
      "ec2:StopInstances"
    ],
    "Resource": "*",
    "Condition": {
      "StringEquals": {
        "ec2:ResourceTag/Environment": "Development"
      }
    }
  }]
}
```

### 5.4 Lógica de evaluación de permisos

```
Flujo de decisión:
1. De forma predeterminada, todo está DENEGADO
2. Comprobar si hay una DENEGACIÓN explícita → Si la hay, DENEGAR (fin)
3. Comprobar si hay un PERMISO explícito → Si lo hay, PERMITIR
4. Si no hay un PERMISO explícito → DENEGAR (implícita)
```

**Regla clave**: 🔴 **¡La DENEGACIÓN explícita siempre prevalece!**

### 5.5 Variables de política

Use variables para permisos dinámicos:

```json
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "arn:aws:s3:::my-bucket/home/${aws:username}/*"
}
```

**Variables habituales:**
- `${aws:username}` - nombre del usuario de IAM
- `${aws:userid}` - identificador único del usuario de IAM
- `${aws:PrincipalAccount}` - identificador de la cuenta
- `${aws:CurrentTime}` - fecha y hora actuales

**Consejo para el examen**: 🎯 La DENEGACIÓN explícita anula todas las declaraciones de PERMISO.

---

## 6. Autenticación multifactor (MFA)

### 6.1 ¿Qué es MFA?

Una capa adicional de seguridad además de la contraseña.

**Algo que sabe** (contraseña) + **Algo que tiene** (dispositivo MFA)

### 6.2 Tipos de dispositivos MFA

**1. Dispositivo MFA virtual:**
- Google Authenticator
- Microsoft Authenticator  
- Authy
- El más común y cómodo

**2. Dispositivo MFA de hardware:**
- Gemalto token
- YubiKey
- Dispositivo físico

**3. Llave de seguridad U2F:**
- YubiKey
- Admite varios usuarios raíz y usuarios de IAM

### 6.3 Cuándo usar MFA

**Requerido para:**
- ✅ La cuenta raíz (¡siempre!)
- ✅ Los usuarios de IAM con acceso administrativo
- ✅ Los usuarios de IAM que acceden a datos confidenciales

**Práctica recomendada:**
- Habilitar MFA para todos los usuarios con acceso a la consola
- Usar MFA para el acceso programático a operaciones confidenciales

### 6.4 MFA con la CLI

```bash
# Get temporary credentials with MFA
aws sts get-session-token \
  --serial-number arn:aws:iam::123456789012:mfa/username \
  --token-code 123456

# Returns temporary credentials valid for 12 hours
```

**Consejo para el examen**: 🎯 Habilite siempre MFA en la cuenta raíz. Es una práctica recomendada de seguridad fundamental.

---

## 7. Prácticas recomendadas de IAM

### 7.1 Prácticas recomendadas de seguridad

1. **Proteger las credenciales del usuario raíz**
   - Habilitar MFA en la cuenta raíz
   - No usar la cuenta raíz para tareas cotidianas
   - Eliminar las claves de acceso de la cuenta raíz

2. **Conceder el mínimo privilegio**
   - Empezar con permisos mínimos
   - Añadir permisos según sea necesario
   - Revisar y eliminar los permisos no utilizados

3. **Usar grupos para asignar permisos**
   - No asociar políticas directamente a los usuarios
   - Más fácil de administrar a escala

4. **Usar roles para las aplicaciones**
   - No incluir nunca claves de acceso en el código
   - Usar roles de IAM para EC2, Lambda, etc.

5. **Rotar las credenciales con regularidad**
   - Cambiar las contraseñas periódicamente
   - Rotar las claves de acceso cada 90 días
   - Eliminar las credenciales no utilizadas

6. **Habilitar MFA**
   - Especialmente para los usuarios con privilegios
   - La cuenta raíz y los administradores

7. **Usar condiciones en las políticas**
   - Restringir por dirección IP
   - Requerir MFA
   - Restricciones basadas en el tiempo

8. **Monitorear la actividad**
   - Usar CloudTrail para el registro de llamadas a la API
   - Revisar los informes de credenciales de IAM
   - Configurar alertas para actividad inusual

### 7.2 Políticas administradas por AWS que debe conocer

| Nombre de la política | Descripción |
|-------------|-------------|
| **AdministratorAccess** | Acceso completo a todos los servicios de AWS |
| **PowerUserAccess** | Acceso de administrador excepto IAM |
| **ReadOnlyAccess** | Acceso de solo lectura a todos los servicios |
| **IAMFullAccess** | Acceso completo solo a IAM |
| **AmazonS3ReadOnlyAccess** | Acceso de solo lectura a S3 |
| **AmazonEC2FullAccess** | Acceso completo a EC2 |

### 7.3 Principio de mínimo privilegio

**Mal ejemplo** ❌:
```json
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*"
}
```

**Buen ejemplo** ✅:
```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:PutObject"
  ],
  "Resource": "arn:aws:s3:::my-specific-bucket/folder/*"
}
```

**Consejo para el examen**: 🎯 Mínimo privilegio = los permisos mínimos necesarios para realizar el trabajo.

---

## 8. Federación de identidades

### 8.1 ¿Qué es la federación de identidades?

Permite que los usuarios accedan a AWS con credenciales de proveedores de identidades externos.

**Ventajas:**
- Experiencia de inicio de sesión único (SSO)
- Administración centralizada de usuarios
- No es necesario crear usuarios de IAM para cada persona
- Aprovechar el directorio corporativo existente

### 8.2 Métodos de federación

**1. Federación SAML 2.0:**
- Active Directory corporativo
- Microsoft ADFS
- Proveedores SAML 2.0 personalizados

```
Usuario → Inicio de sesión corporativo → Aserción SAML → AWS STS → Credenciales temporales
```

**2. Federación de identidades web:**
- Login with Amazon
- Login with Facebook
- Login with Google
- Sign in with Apple

**3. AWS SSO (IAM Identity Center):**
- Administración centralizada del acceso
- Integrado con AWS Organizations
- Compatibilidad con aplicaciones SAML 2.0

**4. Agente de identidades personalizado (identity broker):**
- Su propia aplicación autentica a los usuarios
- Llama directamente a AWS STS
- Devuelve credenciales temporales

### 8.3 AWS STS (Security Token Service)

**Proporciona credenciales temporales con privilegios limitados:**

```bash
# Assume role
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/MyRole \
  --role-session-name my-session

# Returns:
# - AccessKeyId
# - SecretAccessKey
# - SessionToken
# - Expiration (default 1 hour, max 12 hours)
```

**API principales de STS:**
- `AssumeRole` - asumir un rol
- `AssumeRoleWithSAML` - para la federación SAML
- `AssumeRoleWithWebIdentity` - para la federación de identidades web
- `GetSessionToken` - autenticación con MFA
- `GetFederationToken` - para el agente de identidades

**Consejo para el examen**: 🎯 Federación = identidades externas que acceden a AWS. Siempre usa STS para obtener credenciales temporales.

---

## 🎯 Consejos para el examen

### Imprescindible para el examen

1. **Conceptos básicos de IAM:**
   - Usuarios = credenciales a largo plazo
   - Roles = credenciales temporales
   - Grupos = conjunto de usuarios (sin anidamiento)
   - Políticas = definen permisos en JSON

2. **Evaluación de políticas:**
   - Predeterminado = denegar
   - Denegación explícita > permiso explícito
   - Se necesita un permiso explícito para acceder

3. **Prácticas recomendadas:**
   - No usar nunca la cuenta raíz para tareas diarias
   - Habilitar siempre MFA en la cuenta raíz
   - Usar roles para EC2 (no claves de acceso)
   - Conceder el mínimo privilegio
   - Rotar las credenciales con regularidad

4. **Acceso entre cuentas:**
   - Usar roles de IAM
   - Definir la relación de confianza
   - Cambiar de rol en la consola o en la CLI

5. **Federación:**
   - SAML 2.0 para directorios corporativos
   - Identidades web para inicios de sesión sociales
   - Siempre usa AWS STS
   - Devuelve credenciales temporales

### Escenarios habituales del examen

**Escenario 1**: *"Una aplicación que se ejecuta en EC2 necesita acceder a S3. ¿Cómo deben proporcionarse las credenciales?"*
- **Respuesta**: asociar un rol de IAM a la instancia EC2

**Escenario 2**: *"Una empresa quiere que sus empleados accedan a AWS con sus credenciales corporativas."*
- **Respuesta**: configurar la federación SAML 2.0 con el proveedor de identidades corporativo

**Escenario 3**: *"Una política permite el acceso a S3, pero otra política lo deniega explícitamente. ¿Qué ocurre?"*
- **Respuesta**: se deniega el acceso (la denegación explícita siempre prevalece)

**Escenario 4**: *"¿Cómo conceder acceso temporal a un auditor externo?"*
- **Respuesta**: crear un rol de IAM con los permisos necesarios; el auditor asume el rol

### Asignación de palabras clave del examen

| Palabra clave | Piense en |
|---------|------------|
| "Credenciales temporales" | Rol de IAM / STS |
| "Directorio corporativo" | Federación SAML 2.0 |
| "Inicio de sesión social" | Federación de identidades web |
| "EC2 necesita acceso" | Rol de IAM (perfil de instancia) |
| "Entre cuentas" | Rol de IAM con política de confianza |
| "Mínimo privilegio" | Los permisos mínimos necesarios |
| "MFA" | Capa adicional de seguridad |

---

## 📝 Preguntas de práctica

### Pregunta 1
**Una aplicación que se ejecuta en una instancia EC2 necesita acceder a objetos de un bucket de S3. ¿Cuál es la forma MÁS segura de conceder acceso?**

A) Almacenar las credenciales de AWS en el código de la aplicación  
B) Crear un usuario de IAM y compartir las claves de acceso  
C) Asociar un rol de IAM a la instancia EC2  
D) Hacer que el bucket de S3 sea accesible públicamente

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación**: asociar un rol de IAM a EC2 es el método más seguro. Proporciona credenciales temporales que se rotan automáticamente y no es necesario almacenar credenciales en el código.
</details>

### Pregunta 2
**Una empresa quiere exigir que todas las llamadas a la API de S3 se autentiquen con MFA. ¿Qué característica de IAM debería utilizarse?**

A) Grupos de IAM  
B) Condiciones de las políticas de IAM  
C) IAM Access Analyzer  
D) Políticas de control de servicios

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación**: las condiciones de las políticas de IAM permiten exigir MFA. Ejemplo de condición: `"aws:MultiFactorAuthPresent": "true"`
</details>

### Pregunta 3
**¿Qué ocurre cuando una política de IAM deniega explícitamente una acción, pero otra política permite explícitamente la misma acción?**

A) Se permite la acción  
B) Se deniega la acción  
C) Las políticas entran en conflicto y fallan  
D) Prevalece la política más reciente

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación**: la denegación explícita siempre anula el permiso explícito. Es una regla fundamental de la evaluación de políticas de IAM.
</details>

### Pregunta 4
**Una empresa necesita permitir que sus empleados accedan a AWS con sus credenciales actuales de Active Directory corporativo. ¿Qué debería implementar?**

A) Crear usuarios de IAM para cada empleado  
B) Usar la federación de identidades web  
C) Configurar la federación SAML 2.0  
D) Compartir las credenciales de la cuenta raíz

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación**: la federación SAML 2.0 permite que los usuarios se autentiquen con Active Directory corporativo y accedan a AWS con credenciales temporales mediante STS.
</details>

### Pregunta 5
**¿Qué entidad de IAM puede usarse para definir permisos, pero no puede tener permisos asociados directamente?**

A) Usuario de IAM  
B) Grupo de IAM  
C) Rol de IAM  
D) Política de IAM

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación**: los grupos de IAM se usan para organizar usuarios y asignar permisos, pero lo que se asocia al grupo son las políticas, no los permisos directamente. Además, los grupos no pueden anidarse.
</details>

### Pregunta 6
**Un arquitecto de soluciones necesita conceder a una empresa externa acceso temporal a un bucket de S3 durante 7 días. ¿Cuál es el MEJOR enfoque?**

A) Crear un usuario de IAM con una clave de acceso  
B) Hacer que el bucket de S3 sea público  
C) Crear un rol de IAM y compartir las credenciales de asunción del rol  
D) Compartir la contraseña de la cuenta de AWS

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación**: los roles de IAM pueden ser asumidos por entidades externas mediante políticas de confianza. La empresa externa puede asumir el rol para obtener credenciales temporales. Transcurridos los 7 días, puede eliminar el rol o modificar la política de confianza.
</details>

---

## 🔗 Recursos adicionales

### Documentación oficial de AWS
- [Guía del usuario de IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/)
- [Prácticas recomendadas de IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Referencia de políticas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies.html)
- [Referencia de la API de STS](https://docs.aws.amazon.com/STS/latest/APIReference/)

### Laboratorios prácticos
1. **Crear usuarios y grupos de IAM**: configurar una estructura de grupos para su organización
2. **Escribir políticas de IAM personalizadas**: crear políticas de mínimo privilegio para casos de uso específicos
3. **Asociar un rol a EC2**: lanzar una instancia EC2 con un rol de IAM y acceder a S3
4. **Habilitar MFA**: habilitar un dispositivo MFA virtual en su usuario de IAM
5. **Acceso entre cuentas**: configurar la asunción de roles entre dos cuentas

### Próximos pasos
- ✅ Completar este módulo
- ➡️ **Siguiente**: [Módulo 03: Servicios de computación](../03-Compute/README.md)
- ⬅️ **Anterior**: [Módulo 01: Fundamentos de AWS](../01-AWS-Fundamentals/README.md)

---

**Progreso del módulo**: 🎯 IAM dominado  
**Tiempo estimado de estudio**: 6-8 horas  
**Dificultad**: ⭐⭐ Intermedio

---

[⬅️ Volver al README principal](../README.md) | [Siguiente módulo: Computación ➡️](../03-Compute/README.md)

---

> **Nota de revisión:** la pregunta 5 es ambigua en el original. En IAM, los permisos nunca se asocian directamente a una entidad: se conceden mediante políticas adjuntas a usuarios, grupos o roles. La respuesta del original es B (grupo de IAM), coherente con su explicación, pero la formulación del enunciado también podría encajar con la opción D (política de IAM).
