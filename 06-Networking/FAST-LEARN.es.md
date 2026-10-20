# ⚡ Aprendizaje rápido - Redes y entrega de contenido

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)

> **Tiempo para completar**: 75-90 minutos | **Ponderación en el examen**: ~20-25 %

## 🎯 Conceptos imprescindibles (5 minutos)

### Fundamentos de redes (VPC-SING)
```
VPC → Virtual Private Cloud (su red privada)
SUBNETS (subredes) → Dividen la VPC en segmentos (públicos/privados)
INTERNET GATEWAY (puerta de enlace de Internet) → Conexión a Internet
NAT GATEWAY → Salida a Internet para subredes privadas
ROUTE TABLES (tablas de rutas) → Reglas de enrutamiento del tráfico
SECURITY GROUPS (grupos de seguridad) → Firewall a nivel de instancia (con estado)
NACLs → Firewall a nivel de subred (sin estado)
```

**Ayuda memorística**: «VPC Secures Internet Networks Globally»

## 📊 Tablas de referencia rápida

### Matriz rápida de componentes de VPC
| Componente | Nivel | Estado | Valor predeterminado | Permiso/Denegación |
|-----------|-------|-------|---------|------------|
| **Grupo de seguridad** | Instancia | Con estado | Denegar toda la entrada | Solo permiso |
| **NACL** | Subred | Sin estado | Permitir todo | Permiso y denegación |
| **Tabla de rutas** | Subred | N/A | Rutas locales | Solo rutas |
| **Puerta de enlace de Internet** | VPC | N/A | Ninguno | Todo el tráfico |
| **NAT Gateway** | AZ | N/A | Ninguno | Solo salida |

### Grupo de seguridad frente a NACL (¡crítico!)
| Característica | Grupo de seguridad | NACL |
|---------|----------------|------|
| **Nivel** | Instancia (ENI) | Subred |
| **Reglas** | Solo permiso | Permiso y denegación |
| **Estado** | Con estado (retorno automático) | Sin estado (se necesitan ambos sentidos) |
| **Orden** | Se evalúan todas | Orden numérico |
| **Valor predeterminado** | Denegar entrada, permitir salida | Permitir todo |
| **Asociación** | Varios por instancia | Una por subred |

**Ayuda memorística**: «SG = Stateful Good guy (solo permite), NACL = Stateless Number rules (permite/deniega)»

## 🔥 Temas frecuentes del examen

### 1. Bloques CIDR de VPC
```
RANGOS VÁLIDOS: /16 a /28
Ejemplo: 10.0.0.0/16 = 65.536 IP

RANGOS DE IP PRIVADAS (RFC 1918)
├── 10.0.0.0/8      (10.0.0.0 - 10.255.255.255)
├── 172.16.0.0/12   (172.16.0.0 - 172.31.255.255)
└── 192.168.0.0/16  (192.168.0.0 - 192.168.255.255)

IP RESERVADAS (por subred, primeras 4 + última 1)
ejemplo 10.0.0.0/24:
├── 10.0.0.0   - Dirección de red
├── 10.0.0.1   - Enrutador de VPC
├── 10.0.0.2   - Servidor DNS
├── 10.0.0.3   - Uso futuro
└── 10.0.0.255 - Difusión (no se usa, pero está reservada)
```

**IP utilizables** = total - 5 (p. ej., /24 = 256 - 5 = 251 utilizables)

### 2. Subred pública frente a subred privada
```
SUBRED PÚBLICA
├── Tiene ruta a la puerta de enlace de Internet (0.0.0.0/0 → IGW)
├── Las instancias obtienen IP públicas
├── Uso: servidores web, equilibradores de carga
└── Accesible desde Internet

SUBRED PRIVADA
├── Sin ruta directa a la puerta de enlace de Internet
├── Usa NAT Gateway para la salida a Internet
├── Uso: bases de datos, servidores de aplicaciones
└── No es accesible directamente desde Internet
```

**Clave**: ¡la tabla de rutas determina si una subred es pública o privada!

### 3. Opciones de conectividad de VPC
| Opción | Caso de uso | Ancho de banda | Costo |
|--------|----------|-----------|------|
| **Puerta de enlace de Internet** | Acceso a Internet pública | Sin límite | Sin costo |
| **NAT Gateway** | Privada → Internet (salida) | 45 Gbps | $$$ |
| **VPC Peering** | Conectar 2 VPC | Sin límite de ancho de banda | $ |
| **Transit Gateway** | Concentrador para varias VPC | 50 Gbps por asociación | $$ |
| **VPN** | Local a AWS (cifrada) | Hasta 1,25 Gbps | $ |
| **Direct Connect** | Conexión dedicada local a AWS | 1-100 Gbps | $$$ |
| **PrivateLink** | Acceso privado a servicios | 10 Gbps | $$ |

### 4. Políticas de enrutamiento de Route 53
| Política | Caso de uso | Cómo funciona |
|--------|----------|--------------|
| **Simple** | Un único recurso | Devuelve un valor |
| **Ponderada** | Pruebas A/B, migración gradual | % a cada recurso |
| **Latencia** | Mejor rendimiento | Región con menor latencia |
| **Conmutación por error** | DR activa-pasiva | Basada en comprobaciones de estado |
| **Geolocalización** | Contenido por ubicación | Según la ubicación del usuario |
| **Geoproximidad** | Flujo de tráfico según geografía | Distancia + sesgo |
| **Multivalor** | Varias IP con comprobaciones de estado | Devuelve varios valores |

## 💡 Escenarios habituales del examen

### Escenario 1: EC2 no puede acceder a Internet
**Lista de comprobación**:
1. ✅ ¿Es pública la subred? (ruta a IGW)
2. ✅ ¿Tiene la instancia una IP pública?
3. ✅ ¿El grupo de seguridad permite la salida?
4. ✅ ¿La NACL permite la salida y el retorno de entrada?
5. ✅ ¿La tabla de rutas tiene 0.0.0.0/0 → IGW?

### Escenario 2: una subred privada necesita acceso a Internet
**P**: la base de datos de una subred privada necesita descargar parches
**✅ RESPUESTA**: implementar un NAT Gateway en la subred pública + ruta 0.0.0.0/0 → NAT

### Escenario 3: conectar varias VPC
**P**: 3 VPC necesitan comunicarse
**❌ INCORRECTO**: 3 interconexiones de VPC peering independientes (no escala)
**✅ CORRECTO**: AWS Transit Gateway (en estrella)

### Escenario 4: desde las instalaciones locales hasta AWS
**P**: se necesita una conexión segura desde el centro de datos a la VPC
- **Configuración rápida y cifrada**: VPN de sitio a sitio
- **Dedicada y de gran ancho de banda**: Direct Connect
- **Ambas (redundancia)**: Direct Connect + VPN de respaldo

### Escenario 5: bloquear una dirección IP específica
**P**: se necesita bloquear el acceso de una IP maliciosa a los recursos
**❌ INCORRECTO**: grupo de seguridad (no puede denegar)
**✅ CORRECTO**: NACL (admite reglas de denegación) o AWS WAF

### Escenario 6: enrutar según la ubicación del usuario
**P**: usuarios de la UE → recursos de la UE; usuarios de EE. UU. → recursos de EE. UU.
**✅ RESPUESTA**: política de enrutamiento por geolocalización de Route 53

### Escenario 7: exponer un servicio a otras cuentas de AWS
**P**: proporcionar acceso privado al servicio para los clientes
**✅ RESPUESTA**: AWS PrivateLink (servicio de punto de enlace de VPC)

## 🎓 Consejos para aprender rápido

### VPC Flow Logs
```
CAPTURA: tráfico IP hacia y desde las ENI
ALMACENAMIENTO: CloudWatch Logs o S3
NIVELES: VPC, subred o ENI
USO: solución de problemas, análisis de seguridad

NO captura:
❌ Metadatos (169.254.169.254)
❌ DHCP
❌ DNS de AWS
❌ Activación de licencias de Windows
```

### Reglas de VPC Peering
✅ Se puede interconectar entre regiones
✅ Se puede interconectar entre cuentas
✅ Sin interconexión transitiva (A-B-C: A no puede llegar a C)
✅ Los bloques CIDR no pueden superponerse
❌ Sin superposición de CIDR
❌ Sin enrutamiento de borde a borde

### Conceptos clave de CloudFront
```
QUÉ: Content Delivery Network (CDN)
DÓNDE: más de 400 ubicaciones de borde en todo el mundo
CASOS DE USO:
├── Contenido estático (S3)
├── Contenido dinámico (API, vídeo)
├── HTTPS obligatorio
└── Protección DDoS (AWS Shield)

ORÍGENES:
├── Bucket de S3 (estático)
├── Instancia de EC2
├── ALB/ELB
├── Servidor HTTP personalizado
└── MediaPackage

SEGURIDAD:
├── OAI (Origin Access Identity) - Solo S3 a través de CloudFront
├── URL/cookies firmadas - Restringen el acceso
├── Restricción geográfica - Bloquea países
└── WAF - Firewall de aplicaciones web
```

## 📝 Datos rápidos

### Guía de tamaño CIDR de subredes
| CIDR | Total de IP | IP utilizables | Uso habitual |
|------|-----------|------------|------------|
| /28 | 16 | 11 | Subred muy pequeña |
| /27 | 32 | 27 | Subred pequeña |
| /26 | 64 | 59 | Subred mediana |
| /25 | 128 | 123 | Subred mediana |
| /24 | 256 | 251 | **La más habitual** |
| /20 | 4.096 | 4.091 | Subred grande |
| /16 | 65.536 | 65.531 | **Tamaño máximo de VPC** |

### Instancia NAT frente a NAT Gateway
| Característica | NAT Gateway | Instancia NAT |
|---------|-------------|--------------|
| **Administración** | AWS | Usted |
| **Disponibilidad** | Alta disponibilidad en la AZ | Use un script para la conmutación por error |
| **Ancho de banda** | 45 Gbps | Depende del tipo de instancia |
| **Costo** | Mayor | Menor |
| **Grupo de seguridad** | N/A | Sí (lo administra usted) |
| **Bastión** | No | Se puede usar como bastión |
| **Preferido** | ✅ Sí | ❌ Heredado |

### Tipos de puntos de enlace de VPC
```
PUNTO DE ENLACE DE INTERFAZ (PrivateLink)
├── ENI en la subred
├── La mayoría de los servicios de AWS
├── Coste por hora + datos
└── Ejemplo: EC2, SNS, CloudWatch

PUNTO DE ENLACE DE PUERTA DE ENLACE
├── Objetivo en la tabla de rutas
├── Solo S3 y DynamoDB
├── ¡SIN COSTO!
└── Preferido para S3/DynamoDB
```

**Ayuda memorística**: «Gateway para S3 y DynamoDB = gratis; Interface para todo lo demás = de pago»

### Direct Connect
- **Velocidad**: 1 Gbps, 10 Gbps, 100 Gbps
- **Tiempo de configuración**: de semanas a meses
- **Cifrado**: no cifrado (use VPN sobre DX)
- **Caso de uso**: rendimiento constante y alto caudal
- **Interfaces virtuales**: Public VIF, Private VIF, Transit VIF

## 🚀 Repaso maestro de 5 minutos

### Árbol de decisión de redes
```
1. ¿Necesita acceso a Internet desde una subred pública?
   → Puerta de enlace de Internet + IP pública + ruta
   
2. ¿Necesita acceso a Internet desde una subred privada?
   → NAT Gateway (en la subred pública)
   
3. ¿Necesita conectar VPC?
   2 VPC → VPC Peering
   3 o más VPC → Transit Gateway
   
4. ¿Necesita conectar las instalaciones locales?
   Rápido/cifrado → VPN
   Dedicado/rápido → Direct Connect
   
5. ¿Necesita bloquear IP?
   → NACL o AWS WAF
   
6. ¿Necesita enrutamiento DNS?
   Por ubicación → Geolocalización
   Por latencia → Por latencia
   Recuperación de desastres → Conmutación por error
```

### Prácticas recomendadas de seguridad
✅ Usar subredes privadas para las bases de datos
✅ Usar grupos de seguridad como firewall principal
✅ Usar las NACL como capa adicional
✅ Habilitar VPC Flow Logs
✅ Usar puntos de enlace de VPC para los servicios de AWS
✅ No colocar nunca bases de datos en una subred pública
✅ Usar NAT Gateway (no una instancia NAT)
✅ Implementar defensa en profundidad

### Errores habituales que se deben evitar
❌ Olvidar las 5 IP reservadas por subred
❌ Usar una instancia NAT en lugar de NAT Gateway
❌ Colocar el NAT Gateway en la subred privada
❌ Pensar que VPC Peering es transitivo (¡no lo es!)
❌ Usar bloques CIDR superpuestos para la interconexión
❌ Configurar solo reglas de salida en la NACL (¡no tiene estado!)
❌ Usar grupos de seguridad para denegar (use una NACL)
❌ No usar puntos de enlace de VPC para S3/DynamoDB (¡costes!)

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)

1. ¿Cuántas IP se reservan por subred? __
2. ¿Los grupos de seguridad tienen estado o no? __
3. ¿Pueden los grupos de seguridad denegar tráfico? __
4. ¿Tamaño máximo del CIDR de una VPC? __
5. ¿Qué es gratis: el punto de enlace de interfaz o el de puerta de enlace? __
6. ¿VPC Peering es transitivo? __
7. ¿Qué proporciona alta disponibilidad NAT? __
8. ¿Política de Route 53 para DR? __

---

### Global Accelerator frente a CloudFront
| Característica | CloudFront | Global Accelerator |
|---------|------------|-------------------|
| **Propósito** | Almacenar contenido en caché | Enrutar al punto de enlace óptimo |
| **Caso de uso** | Contenido estático/dinámico | No HTTP (TCP/UDP) |
| **Almacenamiento en caché** | Sí | No |
| **IP** | Cambian | Estáticas (2 anycast) |
| **Protocolos** | HTTP/HTTPS | Cualquiera (TCP/UDP) |

### Datos sobre las IP elásticas
- Dirección IPv4 pública estática
- Persiste cuando se detiene la instancia
- Se puede reasignar a otra instancia
- Máximo de 5 por región (límite flexible)
- Se cobra si no está asociada a una instancia en ejecución
- Sin costo si está asociada a una instancia en ejecución

## ⏱️ Siguientes pasos
- Tiempo dedicado: ~75-90 min
- Práctica: crear una VPC, subredes, tablas de rutas y grupos de seguridad
- Listo para: preguntas de práctica de redes
- Continuar con: [Módulo 07 - Seguridad](../07-Security/FAST-LEARN.md)

---

**Respuestas rápidas**: 
1) 5 (las 4 primeras + la última)
2) Con estado
3) No (solo permiten)
4) /16 (65.536 IP)
5) Punto de enlace de puerta de enlace (S3/DynamoDB)
6) No
7) NAT Gateway
8) Política de enrutamiento por conmutación por error

---

> **Nota de revisión:** la tabla de conectividad y la comparación de NAT indican 45 Gbps. La documentación actual de AWS indica que NAT Gateway admite 5 Gbps y escala automáticamente hasta 100 Gbps.

> **Nota de revisión:** el diagrama de CloudFront menciona OAI (Origin Access Identity). AWS recomienda OAC (Origin Access Control) para las nuevas distribuciones; OAI es el mecanismo anterior.
