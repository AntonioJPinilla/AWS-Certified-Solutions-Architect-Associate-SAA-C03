# ⚡ Aprendizaje rápido - Fundamentos de AWS

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)
>
> **Tiempo para completar**: 30-45 minutos | **Ponderación en el examen**: ~10 % (fundamentos)

## 🎯 Conceptos imprescindibles (5 minutos)

### Infraestructura global de AWS: los 3 pilares
```
REGIONES → ZONAS DE DISPONIBILIDAD → UBICACIONES DE BORDE
  30+        3-6 por región                 400+
Aisladas   Centros de datos independientes   Puntos de conexión de CDN
```

**Regla mnemotécnica: «RAE» = Regions, AZs, Edge (regiones, zonas de disponibilidad, ubicaciones de borde)**

### Cifras clave que recordar
- **Regiones**: más de 30 en todo el mundo
- **AZ por región**: mínimo 3; habitualmente, entre 3 y 6
- **Ubicaciones de borde**: más de 400 (las más numerosas)
- **Zonas locales**: extensiones de las regiones para latencia ultrabaja

## 📊 Tablas de referencia rápida

### Criterios de selección de región (CPAS)
| Factor | Pregunta que formular |
|--------|----------------|
| **C**ompliance (cumplimiento) | ¿Leyes de soberanía de los datos? |
| **P**roximity (proximidad) | ¿Dónde están los usuarios? |
| **A**vailability (disponibilidad) | ¿El servicio está disponible aquí? |
| **S**pending (gasto) | ¿Cuál es el costo? |

### Marco de AWS Well-Architected: 6 pilares (OSCRPS)
| Pilar | Pregunta clave | Consejo rápido |
|--------|--------------|-----------|
| **O** — Excelencia operativa (Operational Excellence) | ¿Ejecutar y monitorear? | Automatizar todo |
| **S** — Seguridad (Security) | ¿Proteger los datos? | Defensa en profundidad |
| **C** — Optimización de costos (Cost Optimization) | ¿Reducir el costo? | Pagar solo por lo que se usa |
| **R** — Fiabilidad (Reliability) | ¿Recuperarse de los fallos? | Multi-AZ siempre |
| **P** — Eficiencia del rendimiento (Performance Efficiency) | ¿Recursos adecuados? | Ajustar a la carga de trabajo |
| **S** — Sostenibilidad (Sustainability) | ¿Minimizar el impacto? | Optimizar la utilización |

## 🔥 Temas más frecuentes del examen

### 1. Modelo de responsabilidad compartida
```
RESPONSABILIDAD DE AWS (seguridad DE la nube)
├── Seguridad física
├── Hardware/infraestructura
├── Infraestructura de red
└── Hipervisor

RESPONSABILIDAD DEL CLIENTE (seguridad EN la nube)
├── Cifrado de datos
├── Permisos de IAM
├── Parches del sistema operativo
├── Seguridad de las aplicaciones
└── Configuración de red
```

**Regla mnemotécnica**: AWS = HARDWARE; usted = SOFTWARE Y DATOS

### 2. Patrón de alta disponibilidad
```
✅ CORRECTO: implementar en varias AZ dentro de la misma región
❌ INCORRECTO: implementación en una sola AZ
❌ INCORRECTO: varias regiones para HA (eso es DR, no HA)
```

### 3. Herramientas de administración de AWS: elección rápida
| Herramienta | Ideal para | Escenario del examen |
|------|----------|---------------|
| Consola | Interfaz visual, aprendizaje | Tareas puntuales |
| CLI | Automatización, scripts | Tareas repetibles |
| SDK | Código de aplicaciones | Desarrollo de aplicaciones |
| CloudFormation | Infraestructura como código | Replicar entornos |

## 💡 Escenarios habituales del examen

### Escenario 1: minimizar la latencia
**Pregunta**: los usuarios de Europa experimentan una latencia alta
**Respuesta**: implementar en la región de la UE (eu-west-1) + usar CloudFront para el contenido estático

### Escenario 2: garantizar la alta disponibilidad
**Pregunta**: la aplicación debe sobrevivir al fallo de un centro de datos
**Respuesta**: implementar en varias AZ dentro de la misma región

### Escenario 3: recuperación de desastres
**Pregunta**: protegerse frente al fallo de toda una región
**Respuesta**: copia de seguridad o replicación en otra región

### Escenario 4: cumplimiento de datos
**Pregunta**: los datos no pueden salir del país
**Respuesta**: elegir una región en ese país + verificar la residencia de los datos

## 🎓 Consejos para el aprendizaje rápido

### Repaso de 1 minuto
- Región = geografía (varios edificios)
- AZ = edificio (centro de datos independiente)
- Borde = punto de caché (entrega más rápida)

### AWS Organizations: administración de varias cuentas
```
ESTRUCTURA:
Raíz (organización)
├── Cuenta de administración (paga las facturas, acceso completo)
├── OU de producción
│   ├── Cuenta de aplicaciones
│   └── Cuenta de bases de datos
└── OU de desarrollo
    └── Cuentas de desarrollo
```

**Conceptos clave:**
- **Organizations**: administrar varias cuentas de forma centralizada
- **OU (unidades organizativas)**: agrupar cuentas de forma lógica
- **SCP (políticas de control de servicios)**: barreras de protección de permisos máximos
- **Facturación consolidada**: una única factura y descuentos por volumen

### Políticas de control de servicios (SCP): CRÍTICO PARA EL EXAMEN
```
❌ Las SCP NO otorgan permisos
✅ Las SCP establecen los permisos máximos (barreras de protección)
❌ Las SCP NO afectan a la cuenta de administración
✅ Las SCP afectan a todas las cuentas de miembro
✅ Permisos efectivos = política de IAM Y SCP
```

**Casos de uso habituales de las SCP:**
| Escenario | Acción de la SCP |
|----------|------------|
| Restringir a regiones específicas | Denegar todas las acciones fuera de las regiones permitidas |
| Exigir cifrado | Denegar la creación de recursos no cifrados |
| Impedir abandonar la organización | Denegar organizations:LeaveOrganization |
| Proteger CloudTrail | Denegar la eliminación o modificación de los registros |

**Ejemplo rápido de SCP:**
```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {
      "aws:RequestedRegion": ["us-east-1", "eu-west-1"]
    }
  }
}
```

### Control Tower frente a Organizations
| Característica | Organizations | Control Tower |
|---------|---------------|---------------|
| Configuración | Manual | Automatizada (minutos) |
| Barreras de protección | SCP manuales | Predefinidas + personalizadas |
| Cuentas | Creación manual | Fábrica de cuentas |
| Ideal para | Personalizado/flexible | Rapidez y prácticas recomendadas |

**Consejo para el examen**: Control Tower = Organizations + automatización + prácticas recomendadas

### AWS Resource Access Manager (RAM)
**Objetivo**: compartir recursos entre cuentas de AWS

**Caso de uso más habitual**: uso compartido de subredes de VPC
```
Cuenta de red
└── VPC con subredes
    ↓ (compartidas mediante RAM)
Cuentas de aplicaciones
└── Lanzar instancias EC2 en subredes compartidas
```

**Ventajas:**
- ✅ Administración de red centralizada
- ✅ Menor proliferación de VPC
- ✅ Uso eficiente de las direcciones IP
- ✅ Sin duplicación de recursos

**Otros recursos que se pueden compartir:**
- Subredes de VPC (el más evaluado)
- Transit Gateway
- Reglas de Route 53 Resolver
- Clústeres de Aurora
- Configuraciones de License Manager

### Ventajas de la facturación consolidada
1. **Factura única**: un solo pago para todas las cuentas
2. **Descuentos por volumen**: el uso combinado mejora los precios
3. **Uso compartido de RI**: las instancias reservadas se comparten entre cuentas
4. **Asignación de costos**: las etiquetas funcionan en toda la organización

**Ejemplo:**
```
Cuenta 1: 500 GB en S3
Cuenta 2: 800 GB en S3
Cuenta 3: 700 GB en S3
Total: 2000 GB → Se aplica el nivel de precios superior a todas
```
- Multi-AZ = alta disponibilidad
- Multi-Region = recuperación de desastres

### Errores habituales que evitar
❌ Confundir una AZ con una región
❌ Pensar que las ubicaciones de borde son regiones
❌ Implementar en una sola AZ para lograr alta disponibilidad
❌ Asumir que todos los servicios están en todas las regiones
❌ Olvidar los límites de la responsabilidad compartida

## 📝 Datos de repaso rápido

**Servicios globales frente a regionales:**
- **Globales**: IAM, CloudFront, Route 53, WAF
- **Regionales**: EC2, RDS, VPC, Lambda, S3 (espacio de nombres global)

**Categorías de servicios (CSDMANS):**
- **C**ompute (computación): EC2, Lambda
- **S**torage (almacenamiento): S3, EBS, EFS
- **D**atabase (bases de datos): RDS, DynamoDB
- **M**onitoring (monitoreo): CloudWatch, CloudTrail
- **A**nalytics (analítica): Athena, EMR
- **N**etworking (redes): VPC, Route 53
- **S**ecurity (seguridad): IAM, KMS, Secrets Manager

## 🚀 Repaso intensivo de 5 minutos

1. **Infraestructura**: regiones → AZ → ubicaciones de borde (del mayor al menor alcance)
2. **Estrategia de alta disponibilidad**: usar siempre varias AZ dentro de la misma región
3. **Estrategia de recuperación de desastres**: copia de seguridad en una región distinta
4. **Well-Architected**: 6 pilares (OSCRPS)
5. **Responsabilidad compartida**: AWS = infraestructura; usted = datos y configuración
6. **Selección de región**: Compliance → Proximity → Availability → Spending (CPAS)

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)
1. ¿Cuántas AZ como mínimo por región? __
2. ¿Qué proporciona una CDN de baja latencia? __
3. ¿Quién protege el hipervisor? __
4. Para alta disponibilidad, implementar en varias __.
5. ¿IAM es global o regional? __

---

**Respuestas**: 1) 3  2) CloudFront/ubicaciones de borde  3) AWS  4) AZ  5) Global

## ⏱️ Próximos pasos
- Tiempo dedicado: ~30 min
- Listo para: preguntas de práctica
- Continúa con: [Módulo 02: IAM](../02-IAM/FAST-LEARN.md)

---

> **Nota de revisión:** en el original, los puntos «Multi-AZ = High Availability» y «Multi-Region = Disaster Recovery» aparecen sueltos después del ejemplo de facturación consolidada, sin un encabezado que los agrupe; se han conservado en la misma posición para no alterar la estructura del original. Además, este documento usa la regla mnemotécnica **OSCRPS**, mientras que el [README del módulo](README.es.md) usa **CROPSS**; ambas incluyen los mismos seis pilares, pero conviene no mezclarlas al estudiar.
