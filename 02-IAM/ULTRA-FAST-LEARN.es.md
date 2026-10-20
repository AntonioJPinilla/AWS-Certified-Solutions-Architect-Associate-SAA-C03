# 02: IAM - Aprendizaje ultra-rápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## Conceptos básicos de IAM
- **Servicio gratuito**, global (no regional)
- **Autenticación**: QUIÉN (usuarios, roles)
- **Autorización**: QUÉ (políticas)
- **Sin acceso predeterminado**: DENEGACIÓN explícita de forma predeterminada

## Entidades de IAM

### Usuarios
- Identidad con nombre permanente (persona o aplicación)
- Máximo de **5000 usuarios** por cuenta
- Puede pertenecer a un máximo de **10 grupos**
- Acceso: contraseña de consola + claves de acceso (CLI/SDK)

### Grupos
- Conjunto de usuarios
- **NO pueden anidarse**
- Asociar políticas a los grupos
- Los usuarios heredan las políticas del grupo

### Roles
- **Credenciales temporales** para servicios y usuarios
- Sin credenciales a largo plazo (sin contraseña ni claves de acceso)
- **AssumeRole** para asumirlos
- Casos de uso: EC2 accediendo a S3, acceso entre cuentas

## Políticas de IAM

### Estructura de una política (JSON)
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow/Deny",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::bucket/*",
    "Condition": {}
  }]
}
```

### Tipos de políticas
1. **Administradas por AWS**: creadas y mantenidas por AWS; no se pueden editar
2. **Administradas por el cliente**: las crea usted, control total, reutilizables
3. **En línea**: asociadas directamente a un usuario, grupo o rol; relación 1:1; se eliminan con la entidad

### Evaluación de políticas
- **La DENEGACIÓN explícita** siempre prevalece
- **Predeterminado**: denegación implícita
- Orden: denegación explícita > permiso explícito > denegación implícita

## Prácticas recomendadas de seguridad
- ✅ Habilitar **MFA** en la cuenta raíz
- ✅ **No usar nunca la cuenta raíz** para tareas diarias
- ✅ Crear **usuarios de IAM individuales** (no compartidos)
- ✅ Usar **grupos** para asignar permisos
- ✅ Principio de **mínimo privilegio**
- ✅ **Rotar las credenciales** con regularidad
- ✅ Usar **roles** para instancias EC2 (no claves de acceso)
- ✅ Habilitar **CloudTrail** para el registro de auditoría

## Opciones de MFA
- **MFA virtual**: Google Authenticator, Authy
- **Llave de seguridad U2F**: YubiKey
- **Llave de hardware (key fob)**: Gemalto
- **Llave de hardware (key fob) para GovCloud**: SurePassID

## Federación de identidades
- **SAML 2.0**: inicio de sesión corporativo (AD, ADFS)
- **Identidades web**: Google, Facebook, Amazon
- **Cognito**: aplicaciones móviles y web, identidades sociales o empresariales
- **SSO**: acceso centralizado a varias cuentas

## Informe de credenciales de IAM
- Enumera todos los usuarios y el estado de sus credenciales
- Informe **a nivel de cuenta**
- Se usa para la **auditoría de cumplimiento**

## IAM Access Advisor
- Muestra los permisos de servicio concedidos y el último acceso
- Datos **a nivel de usuario**
- Se usa para implementar el **mínimo privilegio**

## Consejos rápidos para el examen
- **Usuario raíz**: protegerlo, habilitar MFA y no usarlo
- **Roles > claves de acceso**: usar siempre roles para EC2
- **Límite de tamaño de las políticas**: 2 KB (en línea), 6 KB (administradas)
- **Máximo de políticas por usuario, grupo o rol**: 10 políticas administradas
- **Política de contraseñas**: exigir complejidad y rotación
- **Claves de acceso**: máximo 2 por usuario
- **Entre cuentas**: usar roles, no políticas basadas en recursos (excepto S3, SNS y SQS)
- **Límite de permisos**: permisos máximos que puede tener un usuario
- **SCP > política de IAM**: las SCP restringen incluso el acceso de administrador

---

> **Nota de revisión (conceptos básicos):** el apartado «Conceptos básicos de IAM» indica «Explicit DENY by default» («DENEGACIÓN explícita de forma predeterminada»), pero la evaluación de IAM comienza con una **denegación implícita**: si no existe un permiso explícito, la acción se deniega. La denegación explícita solo se aplica cuando una política la declara. El propio documento lo describe correctamente más abajo («Predeterminado: denegación implícita»).

> **Nota de revisión (límites de políticas):** «Policy size limit: 2 KB (inline), 6 KB (managed)» simplifica en exceso los límites. Las políticas administradas tienen un límite de 6144 caracteres (6 KB), pero el de las políticas en línea depende de la entidad: 2048 caracteres para usuarios, 5120 para grupos y 10.240 para roles.
