# 06: Redes - Aprendizaje ultrarrápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## Fundamentos de VPC
- Recurso **regional** (abarca todas las AZ)
- **Máximo de 5 VPC** por región (límite flexible)
- **Rango CIDR**: /16 a /28
- **AWS reserva 5 IP** por subred (las 4 primeras + la última)

### Rangos de IP privadas
- `10.0.0.0/8` → 10.0.0.0 a 10.255.255.255
- `172.16.0.0/12` → 172.16.0.0 a 172.31.255.255
- `192.168.0.0/16` → 192.168.0.0 a 192.168.255.255

## Componentes de VPC

### Subredes
- **Específicas de una AZ** (una subred = una AZ)
- **Pública**: tiene ruta a la puerta de enlace de Internet
- **Privada**: sin ruta a Internet
- **IP reservadas**: .0 (red), .1 (enrutador), .2 (DNS), .3 (futuro), .255 (difusión)

### Puerta de enlace de Internet (IGW)
- **Una por VPC**
- Permite el acceso a Internet de las subredes públicas
- Escalado horizontal, alta disponibilidad

### NAT Gateway
- **Específico de una AZ** (implemente uno por AZ para alta disponibilidad)
- Permite que las subredes **privadas** accedan a Internet (solo salida)
- **Administrado** por AWS
- **Instancia NAT**: basada en EC2, más económica, la administra usted

### Tablas de rutas
- Controlan el enrutamiento de las subredes
- **Tabla de rutas principal**: predeterminada de la VPC
- **Tablas de rutas personalizadas**: asociaciones explícitas
- **Gana la ruta más específica**

## Seguridad

### Grupos de seguridad (SG)
- **Con estado**: el tráfico de retorno se permite automáticamente
- **Solo reglas de permiso** (sin denegación)
- **Nivel de instancia**
- Valor predeterminado: toda la salida permitida, toda la entrada denegada
- Pueden hacer referencia a otros SG

### Lista de control de acceso de red (NACL)
- **Sin estado**: se deben permitir ambos sentidos
- **Reglas de permiso Y denegación**
- **Nivel de subred**
- Reglas numeradas, evaluadas por orden (primero el número más bajo)
- NACL predeterminada: permitir todo el tráfico de entrada y salida
- NACL personalizada: denegar todo el tráfico de entrada y salida

### SG frente a NACL
| Característica | Grupo de seguridad | NACL |
|---------|----------------|------|
| Nivel | Instancia | Subred |
| Estado | Con estado | Sin estado |
| Reglas | Solo permiso | Permiso + denegación |
| Orden | Se evalúan todas | Orden numérico |
| Se aplica a | Asociación explícita | Toda la subred |

## Conectividad de VPC

### VPC Peering
- **Conecta 2 VPC** (en la misma región o entre regiones)
- **No es transitiva** (A-B, B-C ≠ A-C)
- **Sin superposición de CIDR**
- Actualice las tablas de rutas

### Puntos de enlace de VPC
- **Conexión privada** a servicios de AWS (sin IGW/NAT)
- **Punto de enlace de puerta de enlace**: S3, DynamoDB (gratis, tabla de rutas)
- **Punto de enlace de interfaz**: todos los demás (PrivateLink, ENI, $)

### Transit Gateway
- Topología de red **en estrella (hub-and-spoke)**
- Conecta miles de VPC
- Enrutamiento **transitivo**
- Funciona con Direct Connect y VPN

### VPN
- **VPN de sitio a sitio**: de las instalaciones locales a AWS
- **Virtual Private Gateway**: punto de enlace VPN del lado de AWS
- **Customer Gateway**: dispositivo VPN del lado del cliente
- Tráfico **cifrado** por Internet

### Direct Connect
- **Conexión privada dedicada** (no por Internet)
- Red constante, costos reducidos
- 1 Gbps o 10 Gbps
- La configuración tarda **semanas o meses**

## Route 53

### Políticas de enrutamiento
1. **Simple**: un único recurso, sin comprobaciones de estado
2. **Ponderada**: % del tráfico a distintos recursos (pruebas A/B)
3. **Por latencia**: región con menor latencia
4. **Por conmutación por error**: primario/secundario (DR)
5. **Por geolocalización**: según la ubicación del usuario
6. **Por geoproximidad**: según la ubicación del recurso (sesgo)
7. **Multivalor**: hasta 8 registros saludables (simple con comprobaciones de estado)

### Comprobaciones de estado
- Supervisan puntos de enlace (HTTP, HTTPS, TCP)
- **Intervalo**: 30 s (estándar) o 10 s (rápido)
- **Umbral**: 3 comprobaciones consecutivas de forma predeterminada
- Pueden supervisar **alarmas de CloudWatch**

### Tipos de registros
- **A**: dirección IPv4
- **AAAA**: dirección IPv6
- **CNAME**: alias a otro dominio (no en la raíz)
- **Alias**: recurso de AWS (se puede usar para el dominio raíz)

## CloudFront
- **CDN** (Content Delivery Network)
- **Más de 400 ubicaciones de borde**
- Almacena contenido en caché cerca de los usuarios
- **Orígenes**: S3, ALB, EC2, HTTP personalizado
- **TTL**: 24 horas de forma predeterminada
- **Restricción geográfica**: listas de países permitidos/bloqueados
- **URL/cookies firmadas**: restringen el acceso
- **OAI (Origin Access Identity)**: acceso al bucket de S3 solo a través de CloudFront

## Consejos rápidos para el examen
- **VPC**: regional, máximo 5 por región
- **Subred**: específica de una AZ, 5 IP reservadas
- **IGW**: una por VPC, acceso a Internet pública
- **NAT Gateway**: de privada a Internet (solo salida)
- **Grupo de seguridad**: con estado, solo permiso
- **NACL**: sin estado, permiso + denegación, nivel de subred
- **VPC Peering**: no transitiva
- **Transit Gateway**: transitivo, en estrella
- **VPN**: cifrada por Internet
- **Direct Connect**: enlace privado dedicado
- **Route 53**: DNS, 7 políticas de enrutamiento
- **CloudFront**: CDN, más de 400 ubicaciones de borde
- **Punto de enlace**: conexión privada a servicios de AWS

---

> **Nota de revisión:** la sección de Direct Connect indica solo 1 Gbps o 10 Gbps. AWS también ofrece conexiones dedicadas de 100 Gbps y conexiones alojadas de 50 Mbps a 10 Gbps.

> **Nota de revisión:** se menciona OAI (Origin Access Identity). AWS recomienda OAC (Origin Access Control) para las nuevas distribuciones; OAI es el mecanismo anterior.
