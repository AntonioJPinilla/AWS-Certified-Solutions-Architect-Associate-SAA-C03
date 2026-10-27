# Preguntas de práctica de AWS SAA-C03

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> Preguntas de práctica centradas en áreas débiles y escenarios habituales del examen

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos. **NO son preguntas reales del examen** y no representan preguntas del examen de certificación de AWS. Todo el contenido se basa en documentación de AWS disponible públicamente.

## 📋 Categorías
- [Auto Scaling y alta disponibilidad](#auto-scaling-y-alta-disponibilidad)
- [Almacenamiento y gestión de datos](#almacenamiento-y-gestión-de-datos)
- [Redes](#redes)
- [Bases de datos](#bases-de-datos)
- [Sin servidor y contenedores](#sin-servidor-y-contenedores)
- [Seguridad](#seguridad)
- [Optimización de costes](#optimización-de-costes)

---

## Auto Scaling y alta disponibilidad

### Pregunta 1
Un grupo de Auto Scaling no responde a las alarmas de CloudWatch aunque la alarma se active. ¿Cuál es la causa más probable?

**Opciones:**
A. Se ha configurado una métrica de CloudWatch incorrecta
B. El grupo de Auto Scaling está en período de enfriamiento ✓
C. El tamaño mínimo del ASG es 0
D. El tamaño deseado del ASG es 0

**Explicación:** Los períodos de enfriamiento suprimen las acciones de escalado para permitir que las métricas se estabilicen después de un evento de escalado.

---

### Pregunta 2
Necesitas actualizar una instancia EC2 de un ASG sin que reciba tráfico. ¿Qué debes hacer?

**Opciones:**
A. Hibernar la instancia
B. Usar temporizadores de enfriamiento
C. Poner la instancia en Standby, actualizarla y devolverla a InService ✓
D. Usar hooks de ciclo de vida

**Explicación:** Standby desconecta la instancia del equilibrio de carga manteniéndola en el ASG, lo que evita su sustitución.

---

## Almacenamiento y gestión de datos

### Pregunta 3
¿Cómo se consigue WORM (Write Once Read Many) en S3?

**Opciones:**
A. Habilitar el versionado
B. Habilitar Object Lock al crear el bucket ✓
C. Usar S3 Glacier
D. Configurar una política de bucket

**Explicación:** Object Lock aplica WORM con períodos de retención; debe habilitarse al crear el bucket.

---

### Pregunta 4
Después de eliminar un objeto de S3 (sin versionado), ¿qué ves inmediatamente en una llamada list-objects?

**Opciones:**
A. El objeto sigue apareciendo
B. El objeto está eliminado ✓
C. Puede aparecer o no según la consistencia
D. El objeto tiene un marcador de eliminación

**Explicación:** S3 proporciona consistencia fuerte; el objeto desaparece inmediatamente después de una eliminación correcta.

---

## Redes

### Pregunta 5
¿Qué función de VPC proporciona conectividad privada a S3 y DynamoDB sin coste?

**Opciones:**
A. NAT Gateway
B. VPC Peering
C. Endpoints de puerta de enlace ✓
D. Endpoints de interfaz

**Explicación:** Los endpoints de puerta de enlace para S3 y DynamoDB son gratuitos y se basan en tablas de rutas.

---

### Pregunta 6
Las solicitudes a un ALB orientado a internet fallan aunque los destinos estén sanos. ¿Qué es probable que esté mal?

**Opciones:**
A. La tabla de rutas de la subred del ALB no tiene ruta al IGW ✓
B. Los destinos están en una subred pública
C. El ALB no tiene Elastic IP
D. El equilibrio de carga entre zonas está deshabilitado

**Explicación:** El ALB debe estar en subredes públicas con una ruta 0.0.0.0/0 → IGW.

---

## Bases de datos

### Pregunta 7
Tu aplicación con muchas lecturas alcanza el 100 % de CPU en RDS. ¿Qué ayuda a escalar las lecturas? (Elige 3)

**Opciones:**
A. Añadir réplicas de lectura ✓
B. Habilitar Storage Auto Scaling
C. Usar SQS para limitar el tráfico
D. Usar ElastiCache ✓
E. Particionar horizontalmente (sharding) entre varias instancias RDS ✓
F. Habilitar Multi-AZ

**Explicación:** Las réplicas de lectura, la caché y el sharding reducen la carga de lectura sobre el primario.

---

### Pregunta 8
Un despliegue Multi-AZ de RDS proporciona:

**Opciones:**
A. Escalado de lectura
B. Conmutación por error automática para alta disponibilidad ✓
C. Recuperación ante desastres entre regiones
D. Optimización de costes

**Explicación:** Multi-AZ mantiene una instancia en espera síncrona para la conmutación por error automática, no para lecturas.

---

## Sin servidor y contenedores

### Pregunta 9
Lambda necesita escribir en CloudWatch Logs. ¿Qué permisos se requieren? (Elige 3)

**Opciones:**
A. logs:CreateLogGroup ✓
B. logs:GetLogEvents
C. logs:CreateLogStream ✓
D. logs:DescribeLogStreams
E. logs:PutLogEvents ✓

**Explicación:** El entorno de ejecución de Lambda necesita los tres para crear grupos de logs, streams y escribir eventos.

---

### Pregunta 10
¿Qué modo de red de ECS proporciona grupos de seguridad a nivel de tarea?

**Opciones:**
A. Host
B. Bridge
C. awsvpc ✓
D. Default

**Explicación:** awsvpc asigna a cada tarea su propia ENI, lo que permite grupos de seguridad a nivel de tarea.

---

## Seguridad

### Pregunta 11
¿Cómo se restringe el acceso a un bucket de S3 solo a roles de IAM específicos?

**Opciones:**
A. Política de bucket con denegación explícita para todos excepto los roles indicados
B. Política de bucket con denegación explícita para todos los usuarios excepto los indicados
C. Política de bucket que permite solo un rol específico; los usuarios asumen ese rol ✓
D. Política de bucket con NotPrincipal

**Explicación:** Concede acceso al bucket a un rol; los usuarios se autentican y después asumen ese rol.

---

### Pregunta 12
CloudFront sirve contenido privado desde S3. ¿Cómo se concede acceso a varios archivos?

**Opciones:**
A. URL prefirmadas de S3
B. URL firmadas de CloudFront
C. Cookies firmadas de CloudFront ✓
D. Restricciones geográficas de CloudFront

**Explicación:** Las cookies firmadas conceden acceso a varios objetos sin cambiar las URL.

---

## Optimización de costes

### Pregunta 13
¿Qué servicios identifican instancias EC2 infrautilizadas? (Elige 2)

**Opciones:**
A. CloudWatch ✓
B. SNS
C. Trusted Advisor ✓
D. CloudTrail
E. Config

**Explicación:** Las métricas de CloudWatch y las comprobaciones de Trusted Advisor identifican instancias con baja utilización.

---

### Pregunta 14
¿Cuál es la conectividad más rentable para que un equipo pequeño de un proveedor acceda a bases de datos en una VPC?

**Opciones:**
A. AWS Client VPN ✓
B. Direct Connect
C. VPN de sitio a sitio a VGW
D. VPN de sitio a sitio a Transit Gateway

**Explicación:** Client VPN proporciona autenticación a nivel de usuario, precios de pago por uso y una configuración mínima.

---

## Patrones de arquitectura

### Pregunta 15
¿Pipeline de procesamiento de medios sin servidor con flujo de trabajo visual y colas de prioridad?

**Opciones:**
A. S3 → Lambda → SQS → DynamoDB
B. S3 → Lambda → SWF → DynamoDB
C. S3 → Lambda → procesar → DynamoDB
D. S3 → Lambda → Step Functions → DynamoDB ✓

**Explicación:** Step Functions orquesta con una consola visual y permite prioridades mediante puntos de entrada separados.

---

*¡Practica estos escenarios hasta que puedas explicar cada respuesta con confianza!*
