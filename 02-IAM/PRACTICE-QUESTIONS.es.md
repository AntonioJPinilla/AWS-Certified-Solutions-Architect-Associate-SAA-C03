# IAM: preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales** del examen de certificación de AWS.

## Preguntas con formato de examen (SAA-C03)

---

### Pregunta 1
Una aplicación que se ejecuta en instancias Amazon EC2 necesita acceder a objetos de un bucket de Amazon S3. ¿Cuál es la forma MÁS segura de conceder este acceso?

A. Crear un usuario de IAM con acceso programático y almacenar las claves de acceso en la instancia EC2  
B. Crear un rol de IAM con permisos de S3 y asociarlo a la instancia EC2  
C. Hacer que el bucket de S3 sea público y permitir el acceso anónimo  
D. Usar las credenciales de la cuenta raíz en la instancia EC2  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Los roles de IAM proporcionan credenciales de seguridad temporales que se rotan automáticamente
- No es necesario administrar ni incorporar credenciales a largo plazo
- Es el enfoque más seguro y el recomendado por AWS
- Opción A: las claves de acceso son credenciales a largo plazo y suponen un riesgo de seguridad si se exponen
- Opción C: infringe las prácticas recomendadas de seguridad
- Opción D: nunca use credenciales de la cuenta raíz para aplicaciones
- **Práctica recomendada**: usar siempre roles de IAM para instancias EC2

**Referencias:** Roles de IAM, perfiles de instancia EC2 y prácticas recomendadas de seguridad de AWS
</details>

---

### Pregunta 2
Una empresa necesita conceder acceso temporal a auditores externos para revisar los registros de CloudTrail en S3. El acceso debe caducar a los 7 días. ¿Cuál es la MEJOR solución?

A. Crear usuarios de IAM para los auditores y eliminarlos después de 7 días  
B. Crear roles de IAM y proporcionar a los auditores credenciales de seguridad temporales mediante AWS STS  
C. Compartir las credenciales de la cuenta raíz durante 7 días  
D. Crear una URL prefirmada de S3 válida durante 7 días  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- AWS STS (Security Token Service) genera credenciales temporales
- Los usuarios externos pueden asumir roles de IAM mediante federación
- Las credenciales caducan automáticamente según la duración de la sesión
- Opción A: requiere eliminación manual y añade sobrecarga operativa
- Opción C: nunca comparta credenciales de la cuenta raíz
- Opción D: las URL prefirmadas funcionan, pero los roles de IAM son más completos
- **Mejor opción para acceso temporal**: STS con roles de IAM

**Referencias:** AWS STS, credenciales de seguridad temporales y acceso entre cuentas
</details>

---

### Pregunta 3
Un arquitecto de soluciones está escribiendo una política de IAM para denegar el acceso a todos los buckets de S3 excepto a un bucket específico llamado "production-data". ¿Qué elemento de la política debería utilizarse?

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::production-data",
        "arn:aws:s3:::production-data/*"
      ]
    },
    {
      "Effect": "Deny",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "s3:ResourceAccount": "${aws:PrincipalAccount}"
        }
      }
    }
  ]
}
```

¿Cuál es el enfoque correcto?

A. Usar el efecto Allow solo para el bucket específico  
B. Usar el efecto Deny para todos los buckets excepto para ese  
C. Usar Allow para el bucket específico y la denegación implícita para los demás  
D. Usar una política basada en recursos en el bucket de S3  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- IAM aplica una denegación predeterminada a todas las acciones que no se permiten explícitamente
- Permitir explícitamente el acceso al bucket "production-data"
- Todos los demás buckets se deniegan implícitamente
- No se necesita una declaración Deny explícita para los demás buckets
- **Lógica de evaluación de IAM**: denegación explícita > permiso > denegación implícita
- Política más sencilla: permitir solo el bucket específico

**Política correcta**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::production-data",
        "arn:aws:s3:::production-data/*"
      ]
    }
  ]
}
```

**Referencias:** Lógica de evaluación de políticas de IAM y políticas de IAM para S3
</details>

---

### Pregunta 4
Una empresa exige que todos los usuarios de IAM utilicen la autenticación multifactor (MFA) antes de poder eliminar objetos de S3. ¿Cómo se puede aplicar?

A. Habilitar MFA Delete en el bucket de S3  
B. Crear una política de IAM con una condición que exija MFA  
C. Usar políticas de control de servicios de AWS Organizations  
D. Configurar una política de bucket de S3 que exija MFA  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- La condición de política de IAM `aws:MultiFactorAuthPresent` exige MFA
- Se puede aplicar a acciones específicas como `s3:DeleteObject`

**Ejemplo de política**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::my-bucket/*",
      "Condition": {
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    }
  ]
}
```

- Opción A: MFA Delete protege el versionado, pero requiere MFA del propietario del bucket
- Opción C: las SCP pueden aplicarlo, pero la política de IAM es más directa
- Opción D: puede funcionar, pero la política de IAM es el enfoque estándar

**Referencias:** Condiciones de políticas de IAM y MFA con políticas de IAM
</details>

---

### Pregunta 5
Un equipo de desarrollo necesita acceso de solo lectura a todas las instancias EC2, pero el acceso de escritura solo debe concederse durante el horario laboral (de 9:00 a 17:00). ¿Cómo se puede implementar?

A. Usar condiciones de política de IAM basadas en tiempo  
B. Asociar y desasociar políticas manualmente durante el horario laboral  
C. Usar AWS Lambda para modificar las políticas de IAM según la hora  
D. Crear dos grupos de IAM separados y mover usuarios entre ellos  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- IAM admite condiciones basadas en tiempo mediante `aws:CurrentTime`
- Se pueden especificar rangos de fecha y hora para la evaluación de políticas

**Ejemplo de política**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:*",
      "Resource": "*",
      "Condition": {
        "DateGreaterThan": {"aws:CurrentTime": "2026-01-01T09:00:00Z"},
        "DateLessThan": {"aws:CurrentTime": "2026-01-01T17:00:00Z"}
      }
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:Describe*",
        "ec2:Get*",
        "ec2:List*"
      ],
      "Resource": "*"
    }
  ]
}
```

- El acceso de solo lectura está siempre permitido
- El acceso de escritura solo se permite durante las horas especificadas
- Las demás opciones requieren intervención manual o automatización compleja

**Referencias:** Condiciones de políticas de IAM y control de acceso basado en tiempo
</details>

---

### Pregunta 6
Una empresa quiere permitir que los usuarios cambien sus propias contraseñas, pero nada más. ¿Qué política administrada por AWS debería asociarse?

A. IAMFullAccess  
B. IAMUserChangePassword  
C. IAMReadOnlyAccess  
D. PowerUserAccess  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- `IAMUserChangePassword` es una política administrada por AWS para el cambio de contraseña de autoservicio
- Sigue el principio de mínimo privilegio
- Permite a los usuarios administrar solo sus propias contraseñas
- Opción A: demasiado permisiva, acceso completo a IAM
- Opción C: solo lectura, no puede cambiar contraseñas
- Opción D: acceso casi completo excepto a IAM

**Alternativa**: crear una política personalizada:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:ChangePassword",
        "iam:GetAccountPasswordPolicy"
      ],
      "Resource": "arn:aws:iam::*:user/${aws:username}"
    }
  ]
}
```

**Referencias:** Políticas administradas por AWS y gestión de contraseñas de autoservicio
</details>

---

### Pregunta 7
Una organización tiene varias cuentas de AWS. Quiere administrar los permisos de forma centralizada en todas las cuentas. ¿Cuál es la MEJOR solución?

A. Crear políticas de IAM idénticas en cada cuenta  
B. Usar AWS Organizations con políticas de control de servicios (SCP)  
C. Usar roles de IAM en cada cuenta  
D. Compartir usuarios de IAM entre cuentas  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Las políticas de control de servicios (SCP) establecen límites de permisos para cuentas de AWS completas
- Se aplican a nivel de organización, unidad organizativa (OU) o cuenta
- Se administran de forma centralizada desde la cuenta de administración
- Definen los permisos máximos disponibles; las políticas de IAM individuales siguen siendo necesarias
- Opción A: no es centralizado y es difícil de mantener
- Opción C: los roles ayudan con el acceso entre cuentas, pero no administran permisos de forma centralizada
- Opción D: los usuarios de IAM no se pueden compartir entre cuentas

**Ejemplo de SCP** (denegar todas las regiones excepto us-east-1):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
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

**Referencias:** AWS Organizations y políticas de control de servicios
</details>

---

### Pregunta 8
Una empresa usa SAML 2.0 para permitir que los empleados accedan a AWS con sus credenciales de Active Directory corporativo. ¿Qué tipo de acceso es este?

A. Acceso con usuario de IAM  
B. Acceso con la cuenta raíz  
C. Acceso federado  
D. Acceso programático  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- La federación permite que los usuarios accedan a AWS con sus credenciales corporativas existentes
- SAML 2.0 es un estándar para la federación de identidades
- Los usuarios se autentican con el IdP corporativo (como Active Directory)
- El IdP proporciona credenciales temporales de AWS mediante la asunción de un rol de IAM
- No es necesario crear usuarios de IAM para cada empleado
- **Tipos de federación**: SAML 2.0, OpenID Connect y agente de identidades personalizado

**Flujo de federación**:
1. El usuario se autentica con el IdP corporativo
2. El IdP genera una aserción SAML
3. El usuario presenta la aserción a AWS STS
4. STS devuelve credenciales temporales
5. El usuario accede a AWS con las credenciales temporales

**Referencias:** Federación de identidades, SAML 2.0 y AWS STS
</details>

---

### Pregunta 9
¿Qué afirmación sobre las políticas de IAM es correcta?

A. Las políticas basadas en identidad se asocian a recursos  
B. Las políticas basadas en recursos se asocian a identidades de IAM  
C. Las políticas basadas en identidad definen permisos para usuarios, grupos y roles  
D. Las políticas basadas en recursos no pueden especificar principales de otras cuentas  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Políticas basadas en identidad**: se asocian a usuarios, grupos y roles (quién puede hacer qué)
- **Políticas basadas en recursos**: se asocian a recursos como S3 o SQS (quién puede acceder a este recurso)
- Opción A: incorrecta; las políticas basadas en identidad se asocian a identidades
- Opción B: incorrecta; las políticas basadas en recursos se asocian a recursos
- Opción D: incorrecta; las políticas basadas en recursos SÍ pueden especificar principales de otras cuentas

**Ejemplos**:
- Basadas en identidad: política de usuario de IAM, política de rol
- Basadas en recursos: política de bucket de S3, política de clave de KMS, política de función Lambda

**Referencias:** Tipos de políticas de IAM y políticas basadas en identidad frente a basadas en recursos
</details>

---

### Pregunta 10
Una función Lambda necesita acceder a tablas de DynamoDB. ¿Cuál es la forma correcta de conceder permisos?

A. Crear un usuario de IAM para la función Lambda  
B. Crear un rol de ejecución de IAM para la función Lambda  
C. Añadir permisos directamente a la función Lambda  
D. Usar una política basada en recursos en DynamoDB  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- El rol de ejecución de Lambda define a qué puede acceder la función
- El servicio Lambda asume el rol cuando se ejecuta la función
- Se asocian políticas al rol (por ejemplo, AmazonDynamoDBFullAccess o una política personalizada)
- Opción A: las funciones Lambda no pueden usar usuarios de IAM
- Opción C: no existe ese mecanismo; deben usarse roles de IAM
- Opción D: DynamoDB no tiene políticas basadas en recursos como S3

**Ejemplo de política de rol de ejecución de Lambda**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:GetItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/MyTable"
    }
  ]
}
```

**Referencias:** Roles de ejecución de Lambda y roles de servicio
</details>

---

### Pregunta 11
¿Qué hace la siguiente condición de política de IAM?

```json
"Condition": {
  "IpAddress": {
    "aws:SourceIp": "203.0.113.0/24"
  }
}
```

A. Permite el acceso solo desde el rango de IP especificado  
B. Deniega el acceso desde el rango de IP especificado  
C. Registra el acceso desde el rango de IP especificado  
D. Enruta el tráfico a través del rango de IP especificado  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- La condición restringe la eficacia de la política a las solicitudes procedentes del rango de IP especificado
- Cuando se usa con "Effect": "Allow", concede acceso solo desde esas IP
- Cuando se usa con "Effect": "Deny", deniega el acceso desde esas IP
- No registra ni enruta tráfico
- **Caso de uso**: restringir el acceso a las IP de la red corporativa

**Ejemplo de política completa**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "203.0.113.0/24"
        }
      }
    }
  ]
}
```

**Referencias:** Condiciones de políticas de IAM y control de acceso basado en IP
</details>

---

### Pregunta 12
Una empresa quiere asegurarse de que los usuarios de IAM no puedan crear instancias EC2 más grandes que t3.medium. ¿Cómo se puede aplicar?

A. Usar una política de IAM con una condición que compruebe el tipo de instancia  
B. Usar reglas de AWS Config  
C. Usar AWS Budgets  
D. Usar los límites de instancias de EC2  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Las condiciones de las políticas de IAM pueden restringir los tipos de instancia EC2
- Clave de condición: `ec2:InstanceType`

**Ejemplo de política**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringEquals": {
          "ec2:InstanceType": ["t3.micro", "t3.small", "t3.medium"]
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "ec2:RunInstances",
      "Resource": [
        "arn:aws:ec2:*:*:subnet/*",
        "arn:aws:ec2:*:*:network-interface/*",
        "arn:aws:ec2:*:*:volume/*",
        "arn:aws:ec2:*:*:key-pair/*",
        "arn:aws:ec2:*:*:security-group/*",
        "arn:aws:ec2:*::image/*"
      ]
    }
  ]
}
```

- Opción B: las reglas de Config detectan el cumplimiento, no impiden las acciones
- Opción C: los presupuestos supervisan los costos, no restringen las acciones
- Opción D: los límites de servicio son cuotas de la cuenta, no restricciones basadas en políticas

**Referencias:** Condiciones de políticas de IAM y restricciones de tipos de instancia EC2
</details>

---

### Pregunta 13
¿Cuál es el número máximo de grupos de IAM a los que puede pertenecer un usuario?

A. 5  
B. 10  
C. 20  
D. Ilimitado  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Un usuario de IAM puede ser miembro de hasta 10 grupos
- Es un límite o cuota del servicio de AWS
- Los grupos simplifican la administración de permisos
- Si se necesitan permisos más complejos, se pueden usar varias políticas o roles

**Límites de IAM (clave para el examen)**:
- Usuarios por cuenta: 5000 (predeterminado)
- Grupos por cuenta: 300
- Grupos por usuario: 10
- Políticas administradas por usuario, grupo o rol: 10
- Tamaño de política en línea: 2048 caracteres para usuarios y 10.240 para roles

**Referencias:** Cuotas y límites de IAM
</details>

---

### Pregunta 14
Un desarrollador hizo commit accidentalmente de claves de acceso de AWS en un repositorio público de GitHub. ¿Qué se debe hacer INMEDIATAMENTE?

A. Cambiar la contraseña del usuario de IAM  
B. Eliminar el repositorio de GitHub  
C. Desactivar y eliminar las claves de acceso expuestas  
D. Habilitar MFA en la cuenta  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Las credenciales expuestas deben desactivarse o eliminarse de inmediato
- Se evita el acceso no autorizado con las claves comprometidas
- Pasos: desactivar las claves → crear claves nuevas → eliminar las claves antiguas → revisar CloudTrail
- Opción A: las contraseñas son independientes de las claves de acceso
- Opción B: eliminar el repositorio no ayuda si ya se ha clonado o indexado
- Opción D: MFA no protege las claves ya expuestas

**Pasos de respuesta a incidentes**:
1. Desactivar de inmediato las claves comprometidas
2. Revisar CloudTrail en busca de actividad no autorizada
3. Crear nuevas claves de acceso
4. Eliminar las claves comprometidas
5. Analizar los repositorios de código
6. Implementar la gestión de secretos (AWS Secrets Manager, Parameter Store)

**Referencias:** Prácticas recomendadas de seguridad de AWS y respuesta a incidentes
</details>

---

### Pregunta 15
¿Qué entidad de IAM puede tener tanto una política de confianza como una política de permisos?

A. Usuario de IAM  
B. Grupo de IAM  
C. Rol de IAM  
D. Política de IAM  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Los roles de IAM** tienen dos tipos de políticas:
  - **Política de confianza**: define quién puede asumir el rol (principal)
  - **Política de permisos**: define qué puede hacer el rol (acciones)
- Los usuarios y los grupos no tienen políticas de confianza
- Las políticas son documentos, no entidades que tengan otras políticas

**Ejemplo de política de confianza**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Ejemplo de política de permisos**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

**Referencias:** Roles de IAM, políticas de confianza y asunción de roles
</details>

---

### Pregunta 16
Una empresa necesita que proveedores externos accedan a buckets de S3 específicos sin crear usuarios de IAM. ¿Cuál es el MEJOR enfoque?

A. Compartir las credenciales de la cuenta raíz  
B. Crear roles de IAM entre cuentas con un ID externo  
C. Hacer públicos los buckets de S3  
D. Usar URL prefirmadas de S3  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Los roles entre cuentas permiten que cuentas externas accedan a los recursos
- El ID externo añade una capa de seguridad que evita el problema del diputado confundido
- El proveedor asume el rol desde su cuenta de AWS
- No es necesario administrar usuarios de IAM

**Configuración**:
1. Crear un rol de IAM en su cuenta
2. La política de confianza permite la cuenta de AWS del proveedor
3. Incluir un ID externo por seguridad
4. El proveedor asume el rol mediante STS AssumeRole

**Política de confianza con ID externo**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::VENDOR-ACCOUNT-ID:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "unique-external-id-123"
        }
      }
    }
  ]
}
```

**Referencias:** Acceso entre cuentas, ID externo y problema del diputado confundido
</details>

---

### Pregunta 17
¿Cuál es el efecto predeterminado cuando ninguna política de IAM permite o deniega explícitamente una acción?

A. Permitir  
B. Denegar  
C. Solicitar aprobación  
D. Registrar la acción  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- IAM usa la **denegación implícita** de forma predeterminada
- Todas las acciones se deniegan a menos que se permitan explícitamente
- **Lógica de evaluación**: denegación explícita → permiso → denegación implícita
- Una denegación explícita no se puede anular con un permiso
- Debe existir un permiso explícito para realizar la acción

**Flujo de evaluación de políticas**:
1. Evaluación de denegaciones: si alguna política tiene una denegación explícita → DENEGAR
2. Las SCP de Organizations: se aplican como límite de permisos
3. Políticas basadas en recursos: se evalúan
4. Políticas basadas en identidad: si alguna tiene un permiso → PERMITIR
5. Límites de permisos de IAM: se aplican como filtro
6. Políticas de sesión: se aplican a los roles asumidos
7. Predeterminado: DENEGAR (si no hay ningún permiso explícito)

**Referencias:** Lógica de evaluación de políticas de IAM
</details>

---

### Pregunta 18
Una empresa quiere conceder acceso temporal a objetos de S3 para usuarios no autenticados durante 1 hora. ¿Qué debería usarse?

A. Credenciales de usuario de IAM  
B. URL prefirmadas de S3  
C. Política de bucket de S3  
D. Rol de IAM  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Las URL prefirmadas conceden acceso limitado en el tiempo a objetos de S3
- El usuario final no necesita credenciales de AWS
- La URL contiene la información de autenticación
- Caduca una vez transcurrida la duración especificada

**Generar una URL prefirmada (AWS CLI)**:
```bash
aws s3 presign s3://my-bucket/object.pdf --expires-in 3600
```

**Casos de uso**:
- Enlaces de descarga temporales
- Formularios de carga para usuarios no autenticados
- Compartir contenido privado sin hacerlo público
- Acceso limitado en el tiempo a recursos

- Opción A: requiere crear usuarios; no sirve para acceso temporal o anónimo
- Opción C: las políticas de bucket no tienen límite temporal
- Opción D: los roles requieren autenticación

**Referencias:** URL prefirmadas de S3 y acceso temporal
</details>

---

### Pregunta 19
¿Cuál es el propósito de los límites de permisos de IAM?

A. Establecer los permisos máximos que puede tener una entidad de IAM  
B. Conceder permisos adicionales más allá de las políticas  
C. Sustituir las políticas de IAM  
D. Cifrar las credenciales de IAM  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Los límites de permisos establecen el límite máximo de permisos
- No pueden conceder más permisos de los que permite el límite
- Aunque una política basada en identidad lo permita, el límite puede restringirlo
- **Caso de uso**: delegar la administración de permisos de forma segura

**Escenario de ejemplo**:
- Establecer un límite de permisos para los desarrolladores
- Los desarrolladores pueden crear roles de IAM para Lambda
- Pero esos roles no pueden superar los permisos del límite
- Se evita la escalada de privilegios

**Permisos efectivos** = política basada en identidad ∩ límite de permisos

```json
// Permissions Boundary
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:*",
        "ec2:*",
        "lambda:*"
      ],
      "Resource": "*"
    }
  ]
}
```

Aunque la política basada en identidad permita acciones de IAM, el límite lo impide.

**Referencias:** Límites de permisos de IAM y administración delegada
</details>

---

### Pregunta 20
¿Cuáles de las siguientes acciones requieren MFA para la cuenta raíz según las prácticas recomendadas de AWS? (Elija DOS)

A. Iniciar sesión en la consola de AWS  
B. Cambiar la configuración de la cuenta  
C. Lanzar instancias EC2  
D. Eliminar buckets de S3  
E. Ver la información de facturación  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A, B**

**Explicación:**
- Prácticas recomendadas de AWS: habilitar MFA en la cuenta raíz de inmediato
- La cuenta raíz debe protegerse con MFA
- MFA es necesaria para operaciones confidenciales
- Algunas acciones, como cambiar la configuración de la cuenta, requieren la cuenta raíz y MFA

**Prácticas recomendadas para la cuenta raíz**:
1. ✅ Habilitar MFA en la cuenta raíz
2. ✅ No usar la cuenta raíz para tareas cotidianas
3. ✅ Eliminar las claves de acceso de la cuenta raíz (usar usuarios de IAM en su lugar)
4. ✅ Crear usuarios de IAM para tareas administrativas
5. ✅ Usar la cuenta raíz solo para tareas que la requieran
6. ✅ Proteger las credenciales de la cuenta raíz (gestor de contraseñas)

**Tareas que requieren la cuenta raíz**:
- Cambiar la configuración de la cuenta
- Cerrar la cuenta de AWS
- Cambiar el plan de soporte de AWS
- Restaurar los permisos de usuarios de IAM
- Registrarse como vendedor en Reserved Instance Marketplace
- Configurar un bucket de S3 para MFA Delete
- Registrarse en GovCloud

**Referencias:** Prácticas recomendadas para la cuenta raíz, MFA y seguridad de cuentas de AWS
</details>

---

## Resumen

**Total de preguntas**: 20  
**Temas cubiertos**:
- Roles de IAM y credenciales temporales (STS)
- Políticas de IAM (basadas en identidad, basadas en recursos y condiciones)
- Autenticación multifactor (MFA)
- Acceso entre cuentas e ID externo
- Federación de identidades (SAML 2.0)
- Políticas de control de servicios (SCP)
- Prácticas recomendadas de IAM
- Límites de permisos
- URL prefirmadas
- Seguridad de la cuenta raíz

**Consejos para el examen**:
1. **Preferir siempre roles de IAM frente a claves de acceso** para los servicios de AWS
2. **Usar STS** para credenciales temporales
3. **Evaluación de políticas**: denegación explícita > permiso > denegación implícita
4. **Cuenta raíz**: habilitar MFA y no usarla para tareas diarias
5. **Federación**: usar las credenciales corporativas existentes
6. **Entre cuentas**: usar roles con ID externo para terceros
7. **Límites de permisos**: establecer un tope máximo de permisos
8. **Límite de grupos**: un usuario puede pertenecer a un máximo de 10 grupos
9. **URL prefirmadas**: acceso temporal para usuarios no autenticados
10. **Principio de mínimo privilegio**: conceder los permisos mínimos necesarios

**Escenarios habituales del examen**:
- EC2 accede a S3 → usar un rol de IAM
- Acceso externo temporal → STS con un rol de IAM
- SSO corporativo → federación SAML 2.0
- Proveedor externo → rol entre cuentas con ID externo
- Acceso anónimo limitado en el tiempo → URL prefirmadas
- Restringir acciones → condiciones de políticas de IAM
- Gobernanza de varias cuentas → AWS Organizations con SCP

**Próximos pasos**:
- Repasar la lógica de evaluación de políticas de IAM
- Practicar la escritura de políticas de IAM con condiciones
- Comprender la diferencia entre políticas basadas en identidad y basadas en recursos
- Estudiar los patrones de acceso entre cuentas
- Repasar las prácticas recomendadas de seguridad de AWS

---

> **Nota de revisión (pregunta 3):** la política del enunciado incluye una declaración `Deny` con la condición `StringNotEquals` sobre `s3:ResourceAccount`, que compara la cuenta propietaria del bucket con la cuenta del principal; no restringe el acceso por el nombre del bucket. Por tanto, no implementa «denegar todo excepto production-data». El enfoque correcto es el de la respuesta C y la política simplificada de la explicación: permitir explícitamente solo los ARN de `production-data` y dejar que la denegación implícita cubra el resto.

> **Nota de revisión (pregunta 5):** la política de ejemplo usa fechas fijas (1 de enero de 2026, de 09:00 a 17:00 UTC), por lo que solo permitiría escribir en esa ventana concreta y no todos los días. Las condiciones basadas en `aws:CurrentTime` pueden filtrar por fecha y hora, pero un horario laboral recurrente requiere diseñar la condición con ese fin o complementarla con otro mecanismo.

> **Nota de revisión (pregunta 10):** la explicación de la opción D está desactualizada: en la documentación actual de AWS, DynamoDB sí admite políticas basadas en recursos para tablas. Aun así, la forma correcta de conceder permisos a una función Lambda es usar un rol de ejecución (respuesta B).
