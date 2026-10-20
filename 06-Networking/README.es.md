# Módulo 06: Redes y entrega de contenido

> 🌐 **Idioma:** Español | [English version](README.md)

## Descripción general
Las redes son un componente crítico de la arquitectura de soluciones en AWS. Este módulo abarca VPC, Route 53, CloudFront y otros servicios de redes.

## Objetivos de aprendizaje
- Diseñar e implementar VPC con subredes, tablas de rutas y puertas de enlace
- Configurar Route 53 para la gestión de DNS y las políticas de enrutamiento
- Implementar la entrega de contenido con CloudFront
- Comprender las opciones de Direct Connect y VPN
- Dominar los grupos de seguridad y las NACL

---

## 1. Amazon VPC (Virtual Private Cloud)

### ¿Qué es VPC?
- **Red lógicamente aislada** en la nube de AWS
- **Recurso regional** (abarca todas las AZ de la región)
- Control del rango de direcciones IP, las subredes, las tablas de rutas y las puertas de enlace
- Máximo de **5 VPC por región** (límite flexible)

### CIDR (Classless Inter-Domain Routing)
- Método de asignación de direcciones IP
- Formato: `a.b.c.d/x`, donde x es la máscara de subred (0-32)
- Ejemplo: `10.0.0.0/16` = 65.536 direcciones IP
- **Tamaños de bloque CIDR permitidos**: /16 a /28

**Rangos de IP privadas (RFC 1918)**:
- `10.0.0.0/8` → 10.0.0.0 a 10.255.255.255
- `172.16.0.0/12` → 172.16.0.0 a 172.31.255.255
- `192.168.0.0/16` → 192.168.0.0 a 192.168.255.255

### Componentes de VPC

#### Subredes
- **Específicas de una AZ** (dentro de una sola AZ)
- **Subred pública**: tiene ruta a una puerta de enlace de Internet
- **Subred privada**: sin ruta a Internet
- **AWS reserva 5 IP** en cada subred (las 4 primeras + la última)
  - Ejemplo en `10.0.0.0/24`:
    - `10.0.0.0`: dirección de red
    - `10.0.0.1`: enrutador de VPC
    - `10.0.0.2`: servidor DNS
    - `10.0.0.3`: reservada para uso futuro
    - `10.0.0.255`: difusión (no compatible, pero reservada)

#### Puerta de enlace de Internet (IGW)
- Permite la comunicación entre la VPC e Internet
- **Una IGW por VPC**
- Escalado horizontal, redundante y de alta disponibilidad
- Realiza NAT para las instancias con IPv4 pública

#### NAT Gateway
- **Servicio NAT administrado**
- Permite que las instancias de subredes privadas accedan a Internet
- **Se crea en una AZ específica**
- Usa una dirección IP elástica
- **Pago por hora + datos procesados**
- **5 Gbps de ancho de banda** (escala a 45 Gbps)
- Alta disponibilidad dentro de la AZ (cree uno en varias AZ para tener redundancia)

**NAT Gateway frente a instancia NAT**:
| Característica | NAT Gateway | Instancia NAT |
|---------|-------------|--------------|
| Administración | Administrado por AWS | Autoadministrado |
| Ancho de banda | 5-45 Gbps | Depende del tipo de instancia |
| Alta disponibilidad | Alta disponibilidad dentro de la AZ | Use un script para la conmutación por error |
| Costo | Pago por hora + GB | Costo de la instancia |
| Grupos de seguridad | No se pueden asociar | Se pueden usar |
| Bastión | No se puede usar como bastión | Se puede usar |

#### Tablas de rutas
- Controlan el enrutamiento del tráfico
- Cada subred debe estar asociada a una tabla de rutas
- **Tabla de rutas principal**: predeterminada para las subredes sin asociación explícita

Ejemplo de tabla de rutas de subred pública:
```
Destino           Objetivo
10.0.0.0/16      local
0.0.0.0/0        igw-xxxxx
```

Ejemplo de tabla de rutas de subred privada:
```
Destino           Objetivo
10.0.0.0/16      local
0.0.0.0/0        nat-xxxxx
```

---

## 2. Seguridad de VPC

### Grupos de seguridad (SG)
- Firewall **con estado** (el tráfico de retorno se permite automáticamente)
- Opera a **nivel de instancia**
- **Solo reglas de permiso** (sin reglas de denegación)
- Todo el tráfico de entrada se **deniega de forma predeterminada**
- Todo el tráfico de salida se **permite de forma predeterminada**
- Puede hacer referencia a otros grupos de seguridad

Ejemplo de reglas de un grupo de seguridad:
```
Entrada:
Tipo        Protocolo  Puerto  Origen
HTTP        TCP       80      0.0.0.0/0
HTTPS       TCP       443     0.0.0.0/0
SSH         TCP       22      my-ip/32
Personalizada TCP     3000    sg-xxxxx (SG de la capa de aplicación)

Salida:
Tipo        Protocolo  Puerto  Destino
Todo el tráfico Todos  Todos   0.0.0.0/0
```

### Listas de control de acceso de red (NACL)
- Firewall **sin estado** (el tráfico de retorno debe permitirse explícitamente)
- Opera a **nivel de subred**
- **Reglas de permiso Y denegación**
- Las reglas se evalúan **por orden numérico** (primero el número más bajo)
- La NACL predeterminada **permite todo** el tráfico de entrada y salida
- La NACL personalizada **deniega todo** el tráfico de entrada y salida de forma predeterminada

**NACL frente a grupo de seguridad**:
| Característica | NACL | Grupo de seguridad |
|---------|------|----------------|
| Nivel | Subred | Instancia |
| Reglas | Permiso + denegación | Solo permiso |
| Con estado | No (sin estado) | Sí (con estado) |
| Orden | Numeradas, procesadas en orden | Se evalúan todas las reglas |
| Valor predeterminado | Permitir todo | Denegar toda la entrada |

Ejemplo de NACL:
```
Entrada:
Regla n.º  Tipo        Protocolo  Puerto    Origen          Permitir/Denegar
100        HTTP        TCP       80        0.0.0.0/0       ALLOW
200        HTTPS       TCP       443       0.0.0.0/0       ALLOW
300        SSH         TCP       22        10.0.0.0/16     ALLOW
*          Todo el tráfico Todos   Todos     0.0.0.0/0       DENY

Salida:
Regla n.º  Tipo        Protocolo  Puerto        Destino         Permitir/Denegar
100        Personalizada TCP     1024-65535   0.0.0.0/0       ALLOW (efímero)
*          Todo el tráfico Todos   Todos       0.0.0.0/0       DENY
```

---

## 3. Conectividad de VPC

### VPC Peering
- Conecta **dos VPC** de forma privada mediante la red de AWS
- **No es transitiva** (se debe crear una interconexión para cada conexión)
- Se puede interconectar entre regiones y cuentas
- **No debe haber bloques CIDR superpuestos**
- Actualice las tablas de rutas en ambas VPC

### Puntos de enlace de VPC (VPC Endpoints)
- Acceso a servicios de AWS **sin puerta de enlace de Internet**
- Permanece dentro de la red privada de AWS
- **Basado en AWS PrivateLink**

#### Puntos de enlace de interfaz (basados en PrivateLink)
- **ENI** con IP privada en la subred
- Compatible con la mayoría de los servicios de AWS
- **Pago por hora + datos procesados**
- Se pueden aplicar grupos de seguridad

#### Puntos de enlace de puerta de enlace
- **Puerta de enlace** como objetivo en la tabla de rutas
- **Sin costo**
- Solo para **S3 y DynamoDB**
- Se especifican en la tabla de rutas

Ejemplo de tabla de rutas con punto de enlace de puerta de enlace:
```
Destino                  Objetivo
10.0.0.0/16              local
pl-xxxxx (prefijo de S3) vpce-xxxxx
```

### AWS PrivateLink
- Expone un servicio de forma segura a miles de VPC
- **VPC del servicio**: Network Load Balancer
- **VPC del cliente**: punto de enlace de interfaz (ENI)
- No requiere VPC Peering, IGW, NAT ni tablas de rutas
- **La mejor forma de exponer un servicio a otras VPC**

### Transit Gateway
- Topología de red **en estrella (hub-and-spoke)**
- Conecta **miles de VPC** y redes locales
- **Recurso regional** (se puede interconectar entre regiones)
- Funciona con Direct Connect y VPN
- Tablas de rutas para controlar el flujo de tráfico
- Admite **IP multicast** (único servicio de AWS)

---

## 4. Conectividad híbrida

### AWS Site-to-Site VPN
- Conecta una red local con AWS
- Conexión **cifrada** a través de Internet
- **Dos túneles VPN** para redundancia
- **Rápida de configurar** (minutos)

**Componentes**:
- **Virtual Private Gateway (VGW)**: concentrador VPN del lado de AWS
- **Customer Gateway (CGW)**: dispositivo físico o software del lado del cliente

**Limitaciones**:
- Usa Internet pública (ancho de banda y latencia variables)
- La velocidad está limitada por la conexión a Internet

### AWS Direct Connect (DX)
- **Conexión privada dedicada** desde las instalaciones locales hasta AWS
- **Rendimiento de red constante**
- **Reduce los costos de ancho de banda** para tráfico de gran volumen
- **Tarda más de 1 mes en establecerse**

**Tipos de conexión**:
- **Conexión dedicada**: 1 Gbps, 10 Gbps, 100 Gbps
- **Conexión alojada**: 50 Mbps a 10 Gbps (a través de un AWS Partner)

**Direct Connect Gateway**:
- Conecta **varias VPC** en distintas regiones (misma cuenta)

**Direct Connect + VPN**:
- VPN sobre Direct Connect para una conexión cifrada con IPsec
- Capa adicional de seguridad

### AWS Client VPN
- Servicio **OpenVPN administrado**
- Conecta usuarios individuales con AWS o con las instalaciones locales
- **Conexión TLS segura**
- Usa AWS PrivateLink

---

## 5. Amazon Route 53

### ¿Qué es Route 53?
- **Servicio DNS** de alta disponibilidad y escalable
- **Disponibilidad del 100 % según el SLA**
- Registro de dominios
- Enrutamiento DNS
- Comprobación de estado

### Tipos de registros de Route 53
- **A**: dirección IPv4
- **AAAA**: dirección IPv6
- **CNAME**: nombre de host a nombre de host (no se puede usar en el vértice de la zona)
- **Alias**: recurso de AWS (se puede usar en el vértice de la zona)
- **NS**: servidores de nombres de la zona alojada
- **MX**: servidores de correo
- **TXT**: información de texto
- **SOA**: inicio de autoridad
- **CAA**: autorización de la autoridad de certificación

### Zonas alojadas
- Contenedor de registros DNS
- **Zona alojada pública**: enruta el tráfico de Internet
- **Zona alojada privada**: enruta el tráfico dentro de la VPC
- **0,50 USD por zona alojada al mes**

### Políticas de enrutamiento de Route 53

#### 1. Enrutamiento simple
- Enruta a **un único recurso**
- Puede devolver **varios valores** (el cliente elige aleatoriamente)
- Sin comprobaciones de estado

#### 2. Enrutamiento ponderado
- Distribuye el tráfico entre recursos según **pesos**
- Pesos: 0-255
- Caso de uso: equilibrio de carga, pruebas A/B
- Admite comprobaciones de estado

Ejemplo:
```
Registro 1: 70 % del tráfico (peso 70)
Registro 2: 20 % del tráfico (peso 20)
Registro 3: 10 % del tráfico (peso 10)
```

#### 3. Enrutamiento por latencia
- Enruta según la **latencia más baja**
- AWS mide la latencia desde el usuario hasta las regiones de AWS
- Admite comprobaciones de estado

#### 4. Enrutamiento por conmutación por error
- Conmutación por error activa-pasiva
- Registros **primario** y **secundario**
- Comprobación de estado en el primario
- Conmutación automática al secundario si el primario no está saludable

#### 5. Enrutamiento por geolocalización
- Enruta según la **ubicación geográfica del usuario**
- Se especifica por continente, país o estado de EE. UU.
- **Ubicación predeterminada** para cuando no hay coincidencia
- Caso de uso: localización de contenido, restricción de distribución

#### 6. Enrutamiento por geoproximidad
- Enruta según la **ubicación geográfica** de usuarios y recursos
- **Sesgo** para desplazar el tráfico (1 a 99 = ampliar, -1 a -99 = reducir)
- Se debe usar **Route 53 Traffic Flow**

#### 7. Enrutamiento de respuesta multivalor
- Devuelve **varios valores o recursos** (hasta 8)
- Comprobaciones de estado para cada valor
- **No sustituye a un ELB** (equilibrio de carga del lado del cliente)

### Comprobaciones de estado de Route 53
- Supervisan el estado de un punto de enlace
- **Tipos**:
  - Supervisión de puntos de enlace (IP o dominio)
  - Comprobaciones de estado calculadas (combinan resultados)
  - Alarmas de CloudWatch (recursos privados)
- Comprobadores de estado desde **múltiples ubicaciones del mundo** (15 de forma predeterminada)
- Intervalo: 30 segundos (estándar) o 10 segundos (rápido)
- Integración con alarmas de CloudWatch

### Route 53 Traffic Flow
- Editor visual para configuraciones de enrutamiento complejas
- Compatibilidad con versiones
- Reutilizable en varias zonas alojadas

### DNSSEC
- Protege contra la suplantación de DNS
- Route 53 admite:
  - **DNSSEC para el registro de dominios**
  - **Firma DNSSEC** (no es automática, debe configurarse)

---

## 6. Amazon CloudFront

### ¿Qué es CloudFront?
- **Content Delivery Network (CDN)**
- **Más de 400 puntos de presencia** en todo el mundo
- Protección DDoS, AWS Shield, integración con AWS WAF
- Almacena contenido en caché en ubicaciones de borde
- Reduce la latencia para los usuarios

### Orígenes de CloudFront
- **Bucket de S3**:
  - Distribuye archivos globalmente
  - Seguridad mejorada con Origin Access Control (OAC)
  - Se puede usar como entrada (carga a S3)
- **Origen personalizado (HTTP)**:
  - ALB, instancia de EC2, sitio web de S3
  - Cualquier backend HTTP

### CloudFront frente a la replicación entre regiones de S3

| CloudFront | S3 CRR |
|------------|--------|
| Red global de borde | Selecciona regiones específicas |
| Archivos en caché durante el TTL | Archivos replicados en tiempo real |
| Ideal para contenido estático | Ideal para contenido dinámico |
| Solo lectura | Lectura y escritura |

### Almacenamiento en caché de CloudFront
- **Caché basada en**:
  - Encabezados
  - Cadenas de consulta
  - Cookies
- La caché reside en cada ubicación de borde
- **TTL** (Time To Live): de 0 segundos a 1 año
- Invalidación de caché: rutas completas o parciales

### Seguridad de CloudFront

**Restricción geográfica**
- Lista de países permitidos o bloqueados
- Caso de uso: leyes de derechos de autor

**HTTPS**
- **Política de protocolo del visor**:
  - Redirigir HTTP a HTTPS
  - Solo HTTPS
- **Política de protocolo del origen**:
  - Solo HTTP
  - Solo HTTPS
  - Coincidir con el visor

**URL firmadas / cookies firmadas**
- Controlan el acceso al contenido
- **URL firmada**: acceso a un archivo individual
- **Cookie firmada**: acceso a varios archivos
- Asociar una política (expiración de URL, rangos de IP, firmantes de confianza)
- Usar la cuenta de AWS (raíz) o los pares de claves de CloudFront (no recomendado)

**CloudFront frente a URL prefirmada de S3**:
| URL firmada de CloudFront | URL prefirmada de S3 |
|----------------------|-------------------|
| Acceso a una ruta (varios archivos) | Acceso a un archivo individual |
| Pares de claves de toda la cuenta | Firma con la entidad principal de IAM |
| Filtrado por IP, fecha y expiración | Vida útil limitada |
| Aprovecha el almacenamiento en caché | Acceso directo a S3 |

**Cifrado a nivel de campo**
- Cifra campos específicos en el borde
- Usa cifrado asimétrico
- Hasta 10 campos
- Caso de uso: proteger datos sensibles (tarjetas de crédito)

### Clases de precios de CloudFront
- **Price Class All**: todas las ubicaciones de borde (mejor rendimiento)
- **Price Class 200**: la mayoría de las regiones, excluye las costosas
- **Price Class 100**: solo las regiones menos costosas

### Grupos de origen de CloudFront
- **Alta disponibilidad** y **conmutación por error**
- Origen primario y secundario
- Conmutación por error automática en caso de fallo

### CloudFront Functions frente a Lambda@Edge

| Característica | CloudFront Functions | Lambda@Edge |
|---------------------|---------------------|-------------|
| **Entorno de ejecución** | JavaScript | Node.js, Python |
| **Desencadenadores** | Solicitud/respuesta del visor | Los 4 eventos de CloudFront |
| **Ejecución** | Ubicación de borde | Caché de borde regional |
| **Duración máxima** | < 1 ms | 5-10 segundos |
| **Memoria máxima** | 2 MB | 128 MB - 10 GB |
| **Caso de uso** | Ligero, de alta escala | Intensivo en CPU, acceso a red |
| **Precios** | 0,10 USD por millón | 0,60 USD por millón + duración |

---

## 7. AWS Global Accelerator

### ¿Qué es Global Accelerator?
- Mejora la **disponibilidad y el rendimiento** globales de las aplicaciones
- **2 direcciones IP anycast** (estáticas)
- El tráfico se enruta por la red global de AWS
- Protección DDoS (AWS Shield)

### Global Accelerator frente a CloudFront

| Global Accelerator | CloudFront |
|-------------------|------------|
| Envía el tráfico a las aplicaciones a través de un proxy | Almacena contenido en caché |
| Adecuado para TCP/UDP | Adecuado para HTTP/HTTPS |
| Direcciones IP estáticas | Direcciones IP dinámicas |
| Enrutamiento determinista | Enrutamiento basado en contenido |
| Juegos, IoT, VoIP | Contenido web estático/dinámico |

---

## 8. AWS PrivateLink (servicios de punto de enlace de VPC)

### ¿Qué es AWS PrivateLink?
- Expone servicios de forma segura a otras VPC
- **No requiere VPC Peering, IGW, NAT ni tablas de rutas**
- Requiere un **Network Load Balancer** (VPC del servicio)
- Requiere una **ENI** (VPC del cliente)
- Es la forma más segura de exponer un servicio

---

## Preguntas de práctica

1. **¿Qué componente de VPC permite el acceso saliente a Internet para las subredes privadas?**
   - A. Puerta de enlace de Internet
   - B. NAT Gateway
   - C. Virtual Private Gateway
   - D. VPC Peering
   
   **Respuesta**: B

2. **¿Cuál es el tamaño máximo de un bloque CIDR en una VPC?**
   - A. /8
   - B. /16
   - C. /24
   - D. /28
   
   **Respuesta**: B

3. **¿Qué política de enrutamiento de Route 53 usaría para una conmutación por error activa-pasiva?**
   - A. Simple
   - B. Ponderada
   - C. Por conmutación por error
   - D. Por latencia
   
   **Respuesta**: C

4. **¿Cuál es la diferencia entre los grupos de seguridad y las NACL?**
   - A. Los SG tienen estado; las NACL no tienen estado
   - B. Los SG no tienen estado; las NACL tienen estado
   - C. Ambos tienen estado
   - D. Ambos no tienen estado
   
   **Respuesta**: A

---

## Laboratorios prácticos

### Laboratorio 1: VPC con subredes públicas y privadas
1. Crear una VPC con CIDR 10.0.0.0/16
2. Crear una subred pública (10.0.1.0/24)
3. Crear una subred privada (10.0.2.0/24)
4. Crear y asociar una puerta de enlace de Internet
5. Crear un NAT Gateway en la subred pública
6. Configurar las tablas de rutas
7. Lanzar una instancia de EC2 en cada subred

### Laboratorio 2: grupos de seguridad y NACL
1. Crear un grupo de seguridad para la capa web (permitir 80, 443)
2. Crear un grupo de seguridad para la capa de aplicación (permitir 3000 desde el SG web)
3. Configurar la NACL de la subred
4. Probar la conectividad

### Laboratorio 3: políticas de enrutamiento de Route 53
1. Registrar un dominio (o usar uno existente)
2. Crear una zona alojada
3. Crear registros A con distintas políticas de enrutamiento
4. Probar el enrutamiento ponderado
5. Configurar comprobaciones de estado
6. Probar el enrutamiento por conmutación por error

### Laboratorio 4: distribución de CloudFront
1. Crear un bucket de S3 con un sitio web estático
2. Crear una distribución de CloudFront
3. Configurar OAC para el origen de S3
4. Probar la entrega de contenido
5. Configurar la invalidación de caché

---

## Puntos clave

✅ VPC es regional; las subredes son específicas de una AZ  
✅ Puerta de enlace de Internet para subredes públicas; NAT Gateway para subredes privadas  
✅ Los grupos de seguridad tienen estado (nivel de instancia); las NACL no tienen estado (nivel de subred)  
✅ VPC Peering no es transitivo; se debe crear para cada conexión  
✅ Puntos de enlace de puerta de enlace (sin costo) para S3/DynamoDB; puntos de enlace de interfaz para otros servicios  
✅ Transit Gateway para conectividad en estrella (hub-and-spoke)  
✅ Direct Connect para una conexión privada dedicada (más de 1 mes de configuración)  
✅ Los registros Alias de Route 53 pueden apuntar a recursos de AWS (se admite el vértice de la zona)  
✅ CloudFront para almacenar en caché contenido estático; Global Accelerator para rendimiento TCP/UDP  
✅ Use comprobaciones de estado de Route 53 para la conmutación por error automática  

---

## Recursos adicionales

- [Documentación de Amazon VPC](https://docs.aws.amazon.com/vpc/)
- [Guía para desarrolladores de Route 53](https://docs.aws.amazon.com/route53/)
- [Guía para desarrolladores de CloudFront](https://docs.aws.amazon.com/cloudfront/)
- [Escenarios de VPC](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Scenarios.html)

---

**Módulo anterior**: [Módulo 05: Servicios de bases de datos](../05-Database/README.md)  
**Módulo siguiente**: [Módulo 07: Seguridad y cumplimiento](../07-Security/README.md)

---

> **Nota de revisión:** la velocidad de NAT Gateway se indica como 5 Gbps con escalado hasta 45 Gbps. La documentación actual de AWS indica 5 Gbps con escalado automático hasta 100 Gbps.

> **Nota de revisión:** AWS Client VPN no utiliza AWS PrivateLink. Se asocia a subredes de la VPC y crea interfaces de red elásticas para terminar las sesiones VPN.

> **Nota de revisión:** la tabla «CloudFront frente a la replicación entre regiones de S3» califica CloudFront como «solo lectura», pero la propia sección de orígenes indica que también puede usarse para cargas hacia S3. CloudFront no es estrictamente de solo lectura.
