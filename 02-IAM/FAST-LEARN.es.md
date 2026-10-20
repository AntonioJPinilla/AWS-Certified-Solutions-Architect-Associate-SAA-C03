# ⚡ Aprendizaje rápido - IAM (Identity & Access Management)

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)
>
> **Tiempo para completar**: 45-60 minutos | **Ponderación en el examen**: ~15-20 %

## 🎯 Conceptos imprescindibles (5 minutos)

### La trinidad de IAM (UPGR)
```
USERS → GROUPS → POLICIES → ROLES
Personas   Colecciones   Permisos   Servicios
```

**Regla mnemotécnica**: «U Go Play Rugby» = Users, Groups, Policies, Roles (usuarios, grupos, políticas y roles)

### Reglas de oro
1. **Usuario raíz** = no usarlo nunca para tareas diarias
2. **Usuarios de IAM** = personas y aplicaciones
3. **Roles** = servicios de AWS y acceso temporal
4. **Políticas** = documentos JSON que definen permisos
5. **Grupos** = organizar usuarios y aplicar políticas

## 📊 Tablas de referencia rápida

### Componentes de IAM de un vistazo
| Componente | Quién/qué | Credenciales | Ideal para |
|-----------|----------|-------------|----------|
| **Usuarios** | Personas/aplicaciones | A largo plazo | Acceso individual |
| **Grupos** | Conjuntos de usuarios | Ninguna | Organizar por función laboral |
| **Roles** | Servicios de AWS | Temporales | EC2, Lambda, acceso entre cuentas |
| **Políticas** | Reglas JSON | Ninguna | Definir permisos |

### Tipos de políticas (MIIR)
| Tipo | Ámbito | Caso de uso |
|------|-------|----------|
| **M**anaged - AWS (administrada por AWS) | Creada previamente por AWS | Permisos comunes |
| **M**anaged - Customer (administrada por el cliente) | La crea y reutiliza usted | Personalizada y reutilizable |
| **I**nline (en línea) | Asociada a 1 entidad | Relación estricta 1:1 |
| **I**dentity-based (basada en identidad) | Usuarios, grupos y roles | Quién puede hacer qué |
| **R**esource-based (basada en recursos) | Recursos (S3, etc.) | Quién puede acceder a este recurso |

## 🔥 Temas frecuentes del examen

### 1. Estructura de una política de IAM (VESPARC)
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow/Deny",
    "Principal": "who",
    "Action": "service:operation",
    "Resource": "arn:aws:service:region:account:resource",
    "Condition": "optional conditions"
  }]
}
```

**Regla mnemotécnica**: **V**ery **E**ffective **S**tatements **P**rovide **A**ctions on **R**esources with **C**onditions (declaraciones muy eficaces proporcionan acciones sobre recursos con condiciones)

### 2. ¡La denegación explícita prevalece!
```
Flujo de decisión:
1. Predeterminado = DENEGAR
2. Comprobar si hay una DENEGACIÓN explícita → Si la hay, DENEGAR (fin)
3. Comprobar si hay un PERMISO explícito → Si lo hay, PERMITIR
4. Si no se encuentra ningún PERMISO → DENEGAR
```

**Regla**: DENEGACIÓN explícita > PERMISO explícito > DENEGACIÓN predeterminada

### 3. Acceso entre cuentas
```
Cuenta A                        Cuenta B
├── El usuario necesita acceso →   ├── Recurso (S3)
└── Asumir el rol              →   └── Política de confianza
```

**Pasos**: crear el rol en la cuenta B → añadir la política de confianza → el usuario asume el rol

## 💡 Escenarios habituales del examen

### Escenario 1: Conceder a EC2 acceso a S3
**Pregunta**: una instancia EC2 necesita acceder a un bucket de S3
**❌ INCORRECTO**: almacenar credenciales en EC2
**✅ CORRECTO**: crear un rol de IAM y asociarlo a la instancia EC2

### Escenario 2: Acceso temporal para terceros
**Pregunta**: un auditor externo necesita acceso temporal
**✅ CORRECTO**: usar un rol de IAM con una política de confianza y proporcionar credenciales temporales

### Escenario 3: Restringir por dirección IP
**Pregunta**: permitir el acceso a S3 solo desde la IP de la oficina
**✅ CORRECTO**: usar la condición `aws:SourceIp`

```json
"Condition": {
  "IpAddress": {
    "aws:SourceIp": "203.0.113.0/24"
  }
}
```

### Escenario 4: MFA para operaciones confidenciales
**Pregunta**: exigir MFA para eliminar objetos de S3
**✅ CORRECTO**: usar la condición `aws:MultiFactorAuthPresent`

## 🎓 Consejos para aprender rápido

### Repaso de 1 minuto
- **Usuarios** = credenciales a largo plazo
- **Roles** = credenciales temporales
- **Grupos** = no pueden anidarse (no hay grupos dentro de grupos)
- **Políticas** = documentos JSON de permisos
- **IAM** = servicio global (no regional)

### Opciones de MFA (VHAS)
| Tipo | Ejemplo | Caso de uso |
|------|---------|----------|
| **V**irtual | Google Authenticator | El más común |
| **H**ardware | YubiKey | Alta seguridad |
| **A**WS | Dispositivo de AWS | Específico de AWS |
| **S**MS | Mensaje de texto | Obsoleto (no recomendado) |

### Tipos de acceso
```
1. ACCESO A LA CONSOLA
   └── Nombre de usuario + Contraseña (+ MFA)

2. ACCESO PROGRAMÁTICO
   └── Access Key ID + Secret Access Key
```

## 📝 Datos rápidos

### Prácticas recomendadas de IAM (10 principales)
1. ✅ Habilitar MFA en la cuenta raíz
2. ✅ No usar nunca la cuenta raíz para tareas diarias
3. ✅ Crear usuarios de IAM individuales
4. ✅ Usar grupos para asignar permisos
5. ✅ Conceder el mínimo privilegio
6. ✅ Usar roles para EC2 y Lambda
7. ✅ Rotar las credenciales con regularidad
8. ✅ Usar una política de contraseñas segura
9. ✅ Supervisar con CloudTrail
10. ✅ Eliminar las credenciales innecesarias

### Límites importantes
- Máximo de **5000 usuarios** por cuenta
- Máximo de **300 grupos** por cuenta
- Un usuario puede pertenecer a un máximo de **10 grupos**
- Máximo de **2 claves de acceso** por usuario
- Máximo de **10 políticas administradas** por usuario, grupo o rol

### Lógica de evaluación de políticas
```
1. Empezar con DENEGAR (predeterminado)
2. Evaluar todas las políticas
3. ¿DENEGACIÓN explícita? → DENEGAR inmediatamente
4. ¿PERMISO explícito? → PERMITIR
5. ¿Ningún PERMISO? → DENEGAR
```

## 🔐 Guía rápida de características de seguridad

### Componentes de la política de contraseñas
- Longitud mínima
- Requerir mayúsculas
- Requerir minúsculas
- Requerir números
- Requerir símbolos
- Caducidad de la contraseña
- Impedir la reutilización

### Prácticas recomendadas para las claves de acceso
- No incluirlas nunca en repositorios de código
- Rotarlas cada 90 días
- Eliminarlas si no se usan
- Usar roles de IAM en su lugar cuando sea posible

## 🚀 Repaso maestro de 5 minutos

### Hoja de referencia de IAM
1. **Usuarios**: credenciales permanentes, máximo 2 claves de acceso
2. **Grupos**: organizan usuarios, no pueden anidarse y no tienen credenciales
3. **Roles**: credenciales temporales, para servicios y acceso entre cuentas
4. **Políticas**: permisos en JSON; la denegación explícita prevalece
5. **Raíz**: habilitar MFA, protegerla y no usarla a diario
6. **Servicio**: global (no regional), gratuito
7. **Práctica recomendada**: mínimo privilegio siempre

### Errores habituales que debe evitar
❌ Usar la cuenta raíz para tareas diarias
❌ Incorporar credenciales en el código
❌ Crear claves de acceso cuando un rol sería suficiente
❌ Conceder permisos amplios (use el mínimo privilegio)
❌ Olvidar rotar las credenciales
❌ No habilitar MFA en las cuentas con privilegios
❌ Pensar que los grupos pueden contener grupos (¡no pueden!)

## 🎯 Práctica rápida para el examen

**Preguntas sobre decisiones de políticas** (respuestas al final)

1. Un usuario tiene PERMITIR en una política basada en identidad y DENEGAR en una política basada en recursos. ¿Resultado? __
2. No hay políticas explícitas asociadas al usuario. ¿Resultado? __
3. ¿Cuál es la mejor forma de dar acceso a DynamoDB a EC2? __
4. ¿Pueden anidarse los grupos? __
5. ¿IAM es regional o global? __
6. ¿Número máximo de claves de acceso por usuario? __

---

### Condiciones de política que debe memorizar

| Condición | Propósito | Ejemplo de uso |
|-----------|---------|----------|
| `aws:SourceIp` | Restricción por IP | Acceso solo desde la oficina |
| `aws:MultiFactorAuthPresent` | Requerir MFA | Operaciones confidenciales |
| `aws:CurrentTime` | Basado en tiempo | Solo horario laboral |
| `aws:SecureTransport` | Forzar HTTPS | Conexiones seguras |
| `aws:userid` | Usuario específico | Acceso específico por usuario |

## ⏱️ Próximos pasos
- Tiempo dedicado: ~45-60 min
- Práctica: escribir políticas de ejemplo
- Preparado para: preguntas de práctica de IAM
- Continuar con: [Módulo 03: Computación](../03-Compute/FAST-LEARN.md)

---

**Respuestas rápidas**:
1) DENEGAR (la denegación explícita prevalece)
2) DENEGAR (predeterminado)
3) Rol de IAM asociado a EC2
4) No
5) Global
6) 2

---

> **Nota de revisión:** el apartado «La trinidad de IAM (UPGR)» se presenta como una «trinidad», pero enumera cuatro componentes (usuarios, grupos, políticas y roles). La tabla «Tipos de políticas (MIIR)» también contiene cinco tipos —distingue dos variantes de políticas administradas— aunque la mnemotecnia tenga cuatro letras.
