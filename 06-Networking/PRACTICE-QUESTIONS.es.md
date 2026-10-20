# Redes - Preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales del examen** de certificación de AWS.

## Preguntas con estándar de examen (SAA-C03)

---

### Pregunta 1
Una empresa quiere crear una red aislada en AWS donde pueda lanzar recursos. ¿Qué servicio de AWS debería usar?

A. AWS Direct Connect  
B. Amazon VPC  
C. AWS Transit Gateway  
D. Amazon Route 53  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Amazon VPC** (Virtual Private Cloud) proporciona un entorno de red aislado
- Sección lógicamente aislada de AWS Cloud
- Control completo sobre las redes (rangos IP, subredes, tablas de rutas, puertas de enlace)
- Permite crear subredes públicas y privadas

**Componentes clave de VPC**:
- **Bloque CIDR**: rango de direcciones IP (p. ej., 10.0.0.0/16)
- **Subredes**: subdivisiones dentro de la VPC
- **Tablas de rutas**: controlan el enrutamiento del tráfico
- **Puerta de enlace de Internet**: acceso a Internet
- **NAT Gateway**: salida a Internet para subredes privadas

**Referencias:** Amazon VPC, fundamentos de VPC
</details>

---

### Pregunta 2
Una subred privada contiene instancias de EC2 que necesitan descargar actualizaciones de software desde Internet. No se debe poder acceder directamente a las instancias desde Internet. ¿Qué se debería configurar?

A. Puerta de enlace de Internet  
B. NAT Gateway  
C. Virtual Private Gateway  
D. VPC Peering  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **NAT Gateway** permite el acceso saliente a Internet para las subredes privadas
- Las instancias permanecen privadas (sin entrada desde Internet)
- Se implementa en una subred pública
- Se enruta el tráfico de la subred privada al NAT Gateway

**NAT Gateway frente a instancia NAT**:

| Característica | NAT Gateway | Instancia NAT |
|---------|-------------|--------------|
| **Administración** | Administrado por AWS | Administrado por el cliente |
| **Disponibilidad** | Alta disponibilidad (AZ) | Instancia única |
| **Ancho de banda** | Hasta 45 Gbps | Según el tipo de instancia |
| **Costo** | Por hora + transferencia de datos | Costo de la instancia |
| **Mantenimiento** | Lo realiza AWS | Lo realiza el cliente |

**Configuración**:
1. Crear un NAT Gateway en la subred pública
2. Actualizar la tabla de rutas de la subred privada
3. Enrutar 0.0.0.0/0 al NAT Gateway

**Referencias:** NAT Gateway, acceso a Internet desde una subred privada
</details>

---

### Pregunta 3
Una empresa tiene una VPC con CIDR 10.0.0.0/16. Quiere dividirla en subredes. ¿Cuántas direcciones IP hay disponibles en una subred /24?

A. 128  
B. 256  
C. 251  
D. 254  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Una **subred /24** tiene 256 direcciones IP en total (2^8)
- **AWS reserva 5 direcciones IP** en cada subred:
  - .0: dirección de red
  - .1: enrutador de VPC
  - .2: servidor DNS
  - .3: uso futuro
  - .255: difusión

- **Disponibles**: 256 - 5 = **251 direcciones IP**

**Cálculos de CIDR**:
- /16: 65.536 IP (65.531 utilizables)
- /24: 256 IP (251 utilizables)
- /28: 16 IP (11 utilizables)

**Referencias:** CIDR de VPC, dimensionamiento de subredes
</details>

---

### Pregunta 4
Una aplicación que se ejecuta en una VPC necesita conectarse a servicios de AWS (S3, DynamoDB) sin atravesar Internet. ¿Qué se debería configurar?

A. NAT Gateway  
B. Puerta de enlace de Internet  
C. Punto de enlace de VPC  
D. Conexión VPN  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Los **puntos de enlace de VPC** proporcionan conectividad privada a los servicios de AWS
- El tráfico permanece dentro de la red de AWS
- No se requiere puerta de enlace de Internet ni NAT
- Mayor seguridad y rendimiento

**Tipos de puntos de enlace de VPC**:

| Tipo | Servicios | Implementación | Costo |
|------|----------|----------------|------|
| **Puerta de enlace** | S3, DynamoDB | Entrada en la tabla de rutas | Gratis |
| **Interfaz** | La mayoría de los servicios de AWS | ENI en la subred | Por hora + datos |

**Ventajas del punto de enlace de puerta de enlace**:
- Sin cargos por transferencia de datos
- Mejor rendimiento
- Sin exposición a Internet
- Control mediante políticas

**Referencias:** puntos de enlace de VPC, conectividad privada
</details>

---

### Pregunta 5
Una empresa quiere conectar su centro de datos local a AWS con una conexión de red privada y dedicada. ¿Qué servicio debería usar?

A. AWS VPN  
B. AWS Direct Connect  
C. Puerta de enlace de Internet  
D. VPC Peering  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS Direct Connect** proporciona una conexión física dedicada
- Evita Internet pública
- Rendimiento más constante
- Costos de ancho de banda reducidos

**Direct Connect frente a VPN**:

| Característica | Direct Connect | VPN de sitio a sitio |
|---------|----------------|------------------|
| **Conexión** | Fibra dedicada | Basada en Internet |
| **Ancho de banda** | 1 Gbps a 100 Gbps | Hasta 1,25 Gbps |
| **Latencia** | Baja y constante | Variable |
| **Costo** | Mayor (puerto + datos) | Menor |
| **Tiempo de configuración** | Semanas o meses | Minutos |
| **Cifrado** | No de forma predeterminada | Sí (IPSec) |

**Casos de uso**:
- Transferencias de datos de gran volumen
- Necesidad de rendimiento constante
- Arquitecturas de nube híbrida
- Requisitos de cumplimiento

**Referencias:** AWS Direct Connect, conectividad híbrida
</details>

---

### Pregunta 6
Una empresa necesita enrutar el tráfico entre varias VPC en distintas cuentas de AWS. ¿Cuál es la solución MÁS escalable?

A. VPC Peering entre todas las VPC  
B. AWS Transit Gateway  
C. Varias conexiones VPN  
D. Puerta de enlace de Internet  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS Transit Gateway** es el concentrador central para las VPC
- Conecta varias VPC y redes locales
- Simplifica la topología de red
- Escalable (hasta 5000 VPC)

**Transit Gateway frente a VPC Peering**:

| Característica | Transit Gateway | VPC Peering |
|---------|----------------|-------------|
| **Topología** | En estrella (hub-and-spoke) | Malla (1 a 1) |
| **Escalabilidad** | Miles de VPC | Limitada |
| **Enrutamiento** | Centralizado | Por cada interconexión |
| **Costo** | Mayor | Menor (a pequeña escala) |
| **Entre regiones** | Sí | Sí |

**Limitaciones de VPC Peering**:
- No es transitivo (se debe interconectar cada VPC)
- Complejo con muchas VPC (N*(N-1)/2 conexiones)

**Referencias:** AWS Transit Gateway, conectividad de VPC
</details>

---

### Pregunta 7
Una aplicación necesita resolver nombres de dominio. ¿Dónde se debería configurar el servidor DNS en una VPC?

A. Servidor DNS personalizado en EC2  
B. Usar el DNS proporcionado por AWS en la dirección .2  
C. Usar Route 53 Resolver  
D. Tanto B como C  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: D**

**Explicación:**
- El **DNS de VPC** está disponible en la IP base + 2 (p. ej., 10.0.0.2)
- **Route 53 Resolver** proporciona resolución DNS
  - Resuelve recursos de AWS
  - Reenvía al DNS local
  - Puntos de enlace de entrada y salida

**Opciones de DNS**:
- **DNS proporcionado por AWS**: predeterminado, automático
- **Route 53 Resolver**: avanzado, escenarios híbridos
- **DNS personalizado**: control total, más administración

**enableDnsHostnames**: las instancias de EC2 obtienen nombres DNS públicos
**enableDnsSupport**: DNS proporcionado por Amazon habilitado

**Referencias:** DNS de VPC, Route 53 Resolver
</details>

---

### Pregunta 8
Una empresa quiere proteger su aplicación web frente a ataques DDoS y filtrar tráfico malicioso. ¿Qué servicios de AWS se deberían usar? (Elija DOS)

A. AWS WAF  
B. AWS Shield  
C. Grupos de seguridad  
D. AWS GuardDuty  
E. Listas de control de acceso de red  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A, B**

**Explicación:**
- **AWS Shield**: protección DDoS
  - **Standard**: gratis, automática, ataques comunes
  - **Advanced**: de pago, ataques avanzados, soporte 24/7, protección de costos

- **AWS WAF**: Web Application Firewall
  - Filtra solicitudes HTTP/HTTPS
  - Protección contra inyección SQL y XSS
  - Reglas personalizadas
  - Integración con CloudFront, ALB y API Gateway

**Capas de protección DDoS**:
1. **Shield Standard**: capa de red y transporte (gratis)
2. **Shield Advanced**: capa de aplicación, mejorada
3. **WAF**: filtrado a nivel de aplicación
4. **CloudFront**: absorbe el tráfico en el borde

**Otras opciones**:
- **Grupos de seguridad**: firewall a nivel de instancia, no para DDoS
- **NACL**: firewall a nivel de subred, no para DDoS
- **GuardDuty**: detección de amenazas, no prevención

**Referencias:** AWS Shield, AWS WAF, protección DDoS
</details>

---

### Pregunta 9
Una aplicación necesita distribuir el tráfico entre instancias de EC2 en varias zonas de disponibilidad. Las instancias fallan las comprobaciones de estado de forma intermitente. ¿Qué se debería configurar?

A. Aumentar el intervalo de las comprobaciones de estado  
B. Configurar el umbral de estado no saludable  
C. Usar el período de gracia de las comprobaciones de estado  
D. Deshabilitar las comprobaciones de estado  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Umbral de estado no saludable**: número de comprobaciones fallidas consecutivas antes de marcar una instancia como no saludable
- Evita que problemas temporales eliminen instancias
- Equilibrio entre capacidad de respuesta y estabilidad

**Parámetros de las comprobaciones de estado**:
- **HealthCheckIntervalSeconds**: tiempo entre comprobaciones (5-300 s)
- **HealthyThresholdCount**: éxitos consecutivos para marcar como saludable
- **UnhealthyThresholdCount**: fallos consecutivos para marcar como no saludable
- **HealthCheckTimeoutSeconds**: tiempo de espera para la respuesta

**Prácticas recomendadas**:
- Establecer umbrales adecuados para la aplicación
- Supervisar las métricas de las comprobaciones de estado
- Usar comprobaciones de estado de ALB para puntos de enlace HTTP
- Tener en cuenta el tiempo de inicio de la aplicación

**Referencias:** comprobaciones de estado de ELB, configuración de comprobaciones de estado
</details>

---

### Pregunta 10
Una empresa quiere enrutar el tráfico según la ubicación geográfica de los usuarios. ¿Qué política de enrutamiento de Route 53 se debería usar?

A. Enrutamiento simple  
B. Enrutamiento ponderado  
C. Enrutamiento por geolocalización  
D. Enrutamiento por latencia  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- El **enrutamiento por geolocalización** enruta según la ubicación geográfica del usuario
- Enruta por continente, país o estado
- Casos de uso: localización de contenido, cumplimiento, distribución de carga

**Políticas de enrutamiento de Route 53**:

| Política | Caso de uso |
|--------|----------|
| **Simple** | Un único recurso |
| **Ponderada** | Pruebas A/B, despliegue gradual |
| **Por latencia** | Mejor rendimiento para los usuarios |
| **Por conmutación por error** | DR activa-pasiva |
| **Por geolocalización** | Enrutar según la ubicación del usuario |
| **Por geoproximidad** | Enrutar según la ubicación del recurso + sesgo |
| **Multivalor** | Varias IP, comprobaciones de estado |

**Geolocalización frente a latencia**:
- **Geolocalización**: se basa en DÓNDE está el usuario
- **Latencia**: se basa en QUÉ región tiene la menor latencia

**Referencias:** políticas de enrutamiento de Route 53, enrutamiento por geolocalización
</details>

---

### Pregunta 11
Un grupo de seguridad permite el tráfico de entrada en el puerto 443 desde 0.0.0.0/0. ¿Qué regla de salida se necesita para las respuestas?

A. Permitir el puerto 443 de salida a 0.0.0.0/0  
B. Permitir puertos efímeros de salida  
C. No se necesita ninguna regla de salida  
D. Permitir todo el tráfico de salida  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Los grupos de seguridad tienen estado**
- Si se permite la entrada, el tráfico de retorno se permite automáticamente
- No es necesario configurar una regla de salida para las respuestas
- Solo se necesitan reglas de salida para el tráfico iniciado por la instancia

**Grupos de seguridad frente a NACL**:

| Característica | Grupos de seguridad | NACL |
|---------|----------------|-------|
| **Estado** | Con estado | Sin estado |
| **Nivel** | Instancia | Subred |
| **Reglas** | Solo permiso | Permiso y denegación |
| **Tráfico de retorno** | Automático | Se debe configurar |
| **Evaluación** | Todas las reglas | Reglas ordenadas |

**Referencias:** grupos de seguridad, firewalls con estado
</details>

---

### Pregunta 12
Una empresa necesita bloquear direcciones IP específicas para que no accedan a su aplicación. ¿Cuál es la solución MÁS adecuada?

A. Reglas de denegación en grupos de seguridad  
B. Reglas de denegación en listas de control de acceso de red  
C. Reglas de conjuntos de IP en AWS WAF  
D. Filtrado DNS de Route 53  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B o C (según el contexto)**

**Explicación:**

**Para bloqueo a nivel de red**:
- Las **listas de control de acceso de red** admiten reglas de denegación
- Se evalúan antes de que el tráfico llegue a las instancias
- Pueden bloquear rangos de IP a nivel de subred

**Para bloqueo a nivel de aplicación**:
- **AWS WAF** con condiciones de coincidencia de conjuntos de IP
- Filtrado más flexible
- Funciona con CloudFront, ALB y API Gateway

**Limitaciones de los grupos de seguridad**:
- **No se pueden crear reglas de denegación** (solo de permiso)
- No pueden bloquear IP específicas

**Práctica recomendada**:
- **NACL**: bloqueo de IP a nivel de red
- **WAF**: nivel de aplicación, bloqueo geográfico, limitación de velocidad

**Referencias:** listas de control de acceso de red, AWS WAF, bloqueo de IP
</details>

---

### Pregunta 13
Una empresa tiene recursos en dos VPC de la misma región y quiere que se comuniquen de forma privada. ¿Qué se debería configurar?

A. Puerta de enlace de Internet  
B. VPC Peering  
C. AWS Transit Gateway  
D. Conexión VPN  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **VPC Peering** conecta dos VPC de forma privada
- En la misma región o en regiones distintas
- En la misma cuenta o en cuentas distintas
- Usa la red de AWS (sin Internet)

**Requisitos de VPC Peering**:
- Bloques CIDR no superpuestos
- Aceptar la solicitud de interconexión
- Actualizar las tablas de rutas en ambas VPC
- Actualizar los grupos de seguridad si es necesario

**Características de VPC Peering**:
- No es transitiva (VPC A ↔ VPC B, VPC B ↔ VPC C, pero NO A ↔ C)
- Conexión 1 a 1
- Sin punto único de fallo
- Sin cuello de botella de ancho de banda

**Cuándo usar Transit Gateway en su lugar**:
- Muchas VPC (>3-4)
- Enrutamiento complejo
- Necesidad de enrutamiento transitivo

**Referencias:** VPC Peering, conectividad de VPC
</details>

---

### Pregunta 14
Una aplicación que se ejecuta en instancias de EC2 necesita mantener las conexiones de los clientes a la misma instancia para la persistencia de sesión. ¿Qué característica del equilibrador de carga se debería habilitar?

A. Equilibrio de carga entre zonas  
B. Agotamiento de conexiones  
C. Sesiones persistentes  
D. Comprobaciones de estado  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Las **sesiones persistentes** (afinidad de sesión) enrutan las solicitudes del mismo cliente a la misma instancia
- Usan cookies para realizar el seguimiento de las sesiones
- Cookies basadas en duración o generadas por la aplicación

**Tipos de sesiones persistentes en ALB**:
- **Basadas en duración**: cookie generada por el equilibrador de carga (AWSALB)
- **Basadas en la aplicación**: cookie generada por la aplicación

**Limitaciones de las sesiones persistentes**:
- Pueden provocar una distribución desigual de la carga
- Si falla una instancia, se pierden las sesiones

**Mejor alternativa**:
- Almacenar las sesiones en ElastiCache o DynamoDB
- Arquitectura verdaderamente sin estado

**Referencias:** sesiones persistentes, persistencia de sesión
</details>

---

### Pregunta 15
Una empresa quiere usar un nombre de dominio personalizado con una distribución de CloudFront. ¿Qué se debe configurar?

A. Solo un registro CNAME de Route 53  
B. Certificado SSL/TLS en ACM y alias de Route 53  
C. Origen personalizado de CloudFront  
D. Nombre del bucket de S3 que coincida con el dominio  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
**Requisitos para un dominio personalizado**:
1. **Certificado SSL/TLS en ACM** (región us-east-1)
2. **Nombres de dominio alternativos** (CNAME) en CloudFront
3. **Registro Alias de Route 53** que apunte a la distribución de CloudFront

**Pasos de configuración**:
1. Solicitar o importar el certificado en ACM (us-east-1)
2. Añadir nombres de dominio alternativos a CloudFront
3. Asociar el certificado de ACM a la distribución
4. Crear un registro Alias de Route 53

**Requisitos del certificado**:
- Debe estar en us-east-1 para CloudFront
- El nombre de dominio debe coincidir
- Se puede usar un comodín (*.example.com)

**Referencias:** dominios personalizados de CloudFront, ACM con CloudFront
</details>

---

### Pregunta 16
Una empresa necesita una solución de alta disponibilidad para conectar su centro de datos local a AWS. ¿Qué se debería implementar?

A. Una única conexión de Direct Connect  
B. Conexiones de Direct Connect redundantes en ubicaciones distintas  
C. VPN de sitio a sitio como respaldo de Direct Connect  
D. Tanto B como C (máxima redundancia)  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: D**

**Explicación:**
**Máxima alta disponibilidad**:
- Varias conexiones de Direct Connect en ubicaciones distintas
- VPN de sitio a sitio como respaldo
- Enrutadores de cliente redundantes
- Varios túneles VPN

**Capas de la arquitectura de alta disponibilidad**:
1. **Conexiones de DX redundantes**: en ubicaciones distintas
2. **Enrutadores de cliente redundantes**: sin punto único de fallo
3. **Respaldo VPN**: conmutación por error si falla DX
4. **Varios túneles VPN**: AWS proporciona 2 túneles por conexión

**Beneficios**:
- Es posible alcanzar una disponibilidad del 99,99 %
- Conmutación por error automática
- Protección frente a fallos de ubicación o conexión

**Referencias:** alta disponibilidad de Direct Connect, alta disponibilidad de redes híbridas
</details>

---

### Pregunta 17
Una aplicación necesita resolver nombres DNS privados entre la red local y una VPC de AWS. ¿Qué se debería configurar?

A. VPC Peering  
B. Zona alojada privada de Route 53  
C. Puntos de enlace de Route 53 Resolver  
D. AWS PrivateLink  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Los **puntos de enlace de Route 53 Resolver** permiten la resolución DNS entre las instalaciones locales y AWS
- **Puntos de enlace de entrada**: las instalaciones locales consultan recursos de AWS
- **Puntos de enlace de salida**: AWS consulta recursos de las instalaciones locales

**Tipos de puntos de enlace**:
- **Entrada**: instalaciones locales → VPC de AWS
- **Salida**: VPC de AWS → instalaciones locales (con reglas de reenvío)

**Configuración**:
1. Crear puntos de enlace de entrada/salida en la VPC
2. Configurar reglas de reenvío
3. Actualizar el DNS local para reenviar al punto de enlace de entrada
4. Crear reglas para reenviar al DNS local

**Casos de uso**:
- Resolución DNS en la nube híbrida
- Migrar cargas de trabajo con dependencias de DNS
- Nomenclatura unificada entre entornos

**Referencias:** Route 53 Resolver, DNS híbrido
</details>

---

### Pregunta 18
Una empresa quiere compartir servicios (como NLB) de una VPC con otras VPC o cuentas sin VPC Peering. ¿Qué servicio lo permite?

A. VPC Peering  
B. AWS PrivateLink  
C. Transit Gateway  
D. Conexión VPN  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS PrivateLink** proporciona conectividad privada a los servicios
- Expone servicios mediante servicios de punto de enlace de VPC
- Los consumidores acceden mediante puntos de enlace de interfaz de VPC
- No se requiere VPC Peering, puerta de enlace de Internet ni NAT

**Arquitectura de PrivateLink**:
- **Proveedor**: crea un servicio de punto de enlace (respaldado por NLB)
- **Consumidor**: crea un punto de enlace de interfaz de VPC
- **Conexión**: privada, dentro de la red de AWS

**Beneficios**:
- Gestión de red simplificada
- Sin problemas de superposición de CIDR
- Seguridad mejorada (conectividad privada)
- Escalable (miles de consumidores)

**Casos de uso**:
- Aplicaciones SaaS
- Servicios compartidos
- Servicios de terceros
- Aplicaciones de Marketplace

**Referencias:** AWS PrivateLink, servicios de punto de enlace de VPC
</details>

---

### Pregunta 19
Una empresa quiere implementar un acelerador global para su aplicación con direcciones IP estáticas y enrutamiento determinista. ¿Qué servicio debería usar?

A. Amazon CloudFront  
B. AWS Global Accelerator  
C. Route 53 con enrutamiento por latencia  
D. Elastic Load Balancing  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS Global Accelerator** proporciona direcciones IP anycast estáticas
- Enruta el tráfico por la red global de AWS
- Conmutación por error determinista y rápida
- Comprobaciones de estado y conmutación por error instantánea

**Global Accelerator frente a CloudFront**:

| Característica | Global Accelerator | CloudFront |
|---------|-------------------|------------|
| **Caso de uso** | Aplicaciones TCP/UDP | Contenido HTTP/HTTPS |
| **Almacenamiento en caché** | No | Sí |
| **IP estática** | Sí (2 anycast) | No |
| **Conmutación por error** | Instantánea (< 30 s) | Basada en DNS |
| **Protocolo** | TCP, UDP | HTTP, HTTPS, WebSocket |

**Beneficios de Global Accelerator**:
- IP estáticas (sin cambios de DNS)
- Enrutamiento por la red de AWS (mejor rendimiento)
- Enrutamiento basado en el estado
- Ajustes de tráfico para despliegues azul/verde

**Casos de uso**:
- Juegos (UDP)
- IoT
- VoIP
- Aplicaciones que no son HTTP

**Referencias:** AWS Global Accelerator, gestión global del tráfico
</details>

---

### Pregunta 20
Una aplicación web recibe picos repentinos de tráfico. La empresa quiere proteger los servidores backend para que no se vean desbordados. ¿Qué se debería implementar a nivel de lista de control de acceso de red?

A. Permitir todo el tráfico  
B. Limitación de velocidad  
C. Agotamiento de conexiones  
D. Las NACL no admiten limitación de velocidad; use WAF  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: D**

**Explicación:**
- Las **NACL** proporcionan reglas básicas de permiso/denegación
- **No tienen capacidades de limitación de velocidad**
- **AWS WAF** proporciona limitación de velocidad

**Soluciones de limitación de velocidad**:

| Servicio | Nivel | Capacidad |
|---------|-------|------------|
| **AWS WAF** | Aplicación (L7) | Reglas basadas en velocidad |
| **API Gateway** | API | Limitación de solicitudes |
| **Shield Advanced** | Red | Mitigación de DDoS |
| **NACL** | Red (L4) | Sin limitación de velocidad |

**Regla basada en velocidad de WAF**:
- Bloquea las IP que superan el umbral de solicitudes
- Ventana de tiempo de 5 minutos
- Ejemplo: bloquear si hay > 2000 solicitudes en 5 minutos

**Práctica recomendada para picos de tráfico**:
1. Auto Scaling para la capacidad
2. WAF para la limitación de velocidad
3. CloudFront para el almacenamiento en caché
4. ElastiCache para sesiones y datos

**Referencias:** limitación de velocidad de AWS WAF, protección DDoS
</details>

---

### Pregunta 21
Una empresa de juegos móviles necesita ofrecer experiencias multijugador de latencia ultrabaja a usuarios de redes 5G en grandes ciudades. La solución debe ejecutar servicios de computación y almacenamiento de AWS en el borde de las redes de telecomunicaciones. ¿Qué servicio de AWS debería usar?

A. AWS Wavelength  
B. Amazon CloudFront  
C. AWS Outposts  
D. AWS Direct Connect  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- AWS Wavelength lleva la computación y el almacenamiento de AWS al borde de las redes 5G
- Minimiza la latencia ejecutando cargas de trabajo en ubicaciones de proveedores de telecomunicaciones
- Ideal para aplicaciones móviles, juegos, AR/VR e IoT que requieren una latencia <10 ms
- CloudFront es una CDN para contenido estático/dinámico, no computación en el borde
- Outposts es para centros de datos locales, no para el borde de telecomunicaciones
- Direct Connect es para conectividad de red dedicada

**Referencias:** AWS Wavelength, computación en el borde
</details>

---

## Resumen

**Total de preguntas**: 21  
**Temas cubiertos**:
- Amazon VPC (CIDR, subredes, tablas de rutas)
- NAT Gateway frente a instancia NAT
- Puntos de enlace de VPC (puerta de enlace frente a interfaz)
- Grupos de seguridad frente a listas de control de acceso de red
- AWS Direct Connect
- AWS Transit Gateway frente a VPC Peering
- Políticas de enrutamiento de Route 53
- Elastic Load Balancing (características de ALB y NLB)
- CloudFront con dominios personalizados
- AWS PrivateLink
- AWS Global Accelerator
- Route 53 Resolver
- AWS WAF y Shield

**Consejos para el examen**:

**Fundamentos de VPC**:
- **Subred pública**: ruta a la puerta de enlace de Internet
- **Subred privada**: ruta al NAT Gateway
- **AWS reserva 5 IP** por subred (.0, .1, .2, .3, .255)

**Conectividad**:
- **VPC Peering**: 1 a 1, no transitiva
- **Transit Gateway**: en estrella, transitiva
- **Direct Connect**: conexión dedicada
- **VPN**: basada en Internet, cifrada

**Seguridad**:
- **Grupos de seguridad**: con estado, nivel de instancia, solo permiso
- **NACL**: sin estado, nivel de subred, permiso y denegación
- **WAF**: filtrado a nivel de aplicación
- **Shield**: protección DDoS

**Puntos de enlace de VPC**:
- **Puerta de enlace**: S3, DynamoDB (gratis)
- **Interfaz**: la mayoría de los servicios (cargo por hora)

**DNS**:
- **Route 53**: servicio DNS con varias políticas de enrutamiento
- **Resolver**: DNS híbrido entre las instalaciones locales y AWS

**Equilibradores de carga**:
- **ALB**: capa 7, HTTP/HTTPS, enrutamiento avanzado
- **NLB**: capa 4, TCP/UDP, IP estática, rendimiento extremo
- **CLB**: heredado

**Servicios globales**:
- **CloudFront**: CDN, almacenamiento en caché
- **Global Accelerator**: IP estáticas, TCP/UDP, sin almacenamiento en caché

**Siguientes pasos**:
- Comprender cuándo usar cada opción de conectividad
- Conocer la diferencia entre grupos de seguridad y NACL
- Memorizar las políticas de enrutamiento de Route 53 y sus casos de uso
- Practicar escenarios de diseño de VPC

---

> **Nota de revisión (pregunta 2):** la tabla indica hasta 45 Gbps para NAT Gateway. La documentación actual de AWS indica 5 Gbps con escalado automático hasta 100 Gbps.

> **Nota de revisión (pregunta 12):** la pregunta admite dos respuestas válidas según la capa: una NACL para el bloqueo a nivel de red y AWS WAF para el bloqueo a nivel de aplicación. No es una pregunta de respuesta única.
