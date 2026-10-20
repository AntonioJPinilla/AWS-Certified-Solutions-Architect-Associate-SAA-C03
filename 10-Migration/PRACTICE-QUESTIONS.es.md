# Servicios de migración y transferencia - Preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales del examen** de certificación de AWS.

## Preguntas estándar del examen (SAA-C03)

---

### Pregunta 1
Una empresa quiere migrar una aplicación local grande a AWS con rapidez y cambios mínimos. La aplicación se ejecuta en máquinas virtuales y debe estar operativa en un plazo de 2 semanas. ¿Qué estrategia de migración se debería usar?

A. Refactorizar la aplicación para usar Lambda y DynamoDB  
B. Rehost (Lift and Shift) con AWS Application Migration Service  
C. Repurchase, trasladándose a una solución SaaS  
D. Replatform, migrando a contenedores en ECS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Rehost (Lift and Shift) es la estrategia de migración más rápida
- AWS Application Migration Service (MGN) automatiza la migración de servidores
- Traslada VM a EC2 con cambios mínimos
- Cumple el requisito del plazo de 2 semanas
- La opción A (Refactor) requiere meses de desarrollo
- La opción C (Repurchase) requiere encontrar y adoptar software nuevo
- La opción D (Replatform) requiere un esfuerzo de contenedorización

**Referencias:** 6 R de la migración, AWS Application Migration Service
</details>

---

### Pregunta 2
Un arquitecto de soluciones necesita migrar 50 TB de datos desde un servidor NFS local a Amazon S3. La empresa tiene una conexión a Internet de 100 Mbps. ¿Qué servicio es el MÁS adecuado?

A. AWS DataSync  
B. AWS Snowball  
C. AWS Direct Connect  
D. AWS Transfer Family  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- 50 TB a 100 Mbps tardarían aproximadamente 46 días
- Snowball está diseñado para transferencias grandes de datos con ancho de banda limitado
- Puede transferir 50-80 TB por dispositivo en aproximadamente una semana
- DataSync funciona por red, pero sería demasiado lento
- Direct Connect es para conectividad continua, no para migraciones puntuales
- Transfer Family es para acceso SFTP/FTPS a S3

**Cálculo:** 50 TB = 400.000 Gb ÷ 100 Mbps = 4.000.000 segundos ≈ 46 días

**Referencias:** AWS Snowball, servicios de transferencia de datos
</details>

---

### Pregunta 3
Una empresa quiere migrar una base de datos Oracle a Amazon Aurora PostgreSQL. Es necesario convertir los esquemas y los procedimientos almacenados. ¿Qué combinación de servicios se debería usar?

A. Solo AWS DMS  
B. Solo AWS Schema Conversion Tool (SCT)  
C. AWS SCT para convertir el esquema y después AWS DMS para migrar los datos  
D. AWS DataSync para transferir la base de datos  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Es una migración heterogénea (motores de bases de datos diferentes)
- SCT convierte esquemas, procedimientos almacenados y funciones
- DMS migra los datos reales con un tiempo de inactividad mínimo
- DMS por sí solo no convierte esquemas en migraciones heterogéneas
- SCT por sí solo no migra datos
- DataSync es para sistemas de archivos, no para bases de datos

**Referencias:** AWS DMS, Schema Conversion Tool, migración heterogénea
</details>

---

### Pregunta 4
Una empresa necesita replicar continuamente datos desde una base de datos MySQL local a Amazon RDS for MySQL para fines analíticos. La base de datos de origen debe seguir operativa. ¿Qué servicio de AWS se debería usar?

A. AWS DataSync  
B. AWS Database Migration Service (DMS) con CDC  
C. AWS Snowball Edge  
D. Amazon S3 Transfer Acceleration  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- DMS admite replicación continua de datos mediante Change Data Capture (CDC)
- La base de datos de origen permanece operativa durante la migración
- Es una migración homogénea (MySQL a MySQL)
- Mantiene sincronizados el origen y el destino
- DataSync es para sistemas de archivos, no para bases de datos
- Snowball es para transferencias puntuales
- S3 Transfer Acceleration es para cargas a S3

**Referencias:** AWS DMS, Change Data Capture, replicación de bases de datos
</details>

---

### Pregunta 5
Un arquitecto de soluciones necesita transferir datos entre Amazon EFS en us-east-1 y Amazon S3 en us-west-2 a diario. ¿Qué servicio proporciona transferencias automatizadas y programadas?

A. AWS DataSync  
B. AWS Snow Family  
C. AWS Transfer Family  
D. Amazon S3 Cross-Region Replication  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- DataSync admite transferencias entre servicios de almacenamiento de AWS
- Puede programar tareas (por hora, diarias, semanales)
- Admite transferencias de EFS a S3
- Es un servicio automatizado y administrado
- Snow Family es para transferencias con dispositivos físicos
- Transfer Family es para acceso SFTP/FTPS
- S3 CRR solo funciona de S3 a S3

**Referencias:** AWS DataSync, transferencia de datos programada
</details>

---

### Pregunta 6
Una empresa está migrando una aplicación heredada a AWS, pero quiere minimizar los cambios. La aplicación usa una versión específica del sistema operativo y controladores personalizados que no son compatibles con los servicios nativos de la nube. ¿Qué estrategia de migración es la MÁS adecuada?

A. Refactorizar a una arquitectura sin servidor  
B. Replatform a servicios administrados  
C. Rehost (Lift and Shift) a EC2  
D. Repurchase de una solución SaaS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Rehost (Lift and Shift) traslada la aplicación tal cual
- EC2 admite sistemas operativos y controladores personalizados
- Se requieren cambios mínimos
- Es una ruta de migración rápida
- Refactor requiere rediseñar la arquitectura
- Replatform puede no admitir los requisitos personalizados
- Repurchase requiere encontrar un SaaS compatible

**Referencias:** estrategias de migración, patrón Rehost
</details>

---

### Pregunta 7
Una organización quiere seguir el progreso de la migración de 200 aplicaciones en varias cuentas y regiones de AWS. ¿Qué servicio proporciona visibilidad centralizada?

A. AWS CloudWatch  
B. AWS Migration Hub  
C. AWS Systems Manager  
D. AWS Config  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Migration Hub proporciona seguimiento centralizado de las migraciones
- Agrega el progreso de varias herramientas de migración
- Admite seguimiento en varias cuentas y regiones
- Se integra con DMS, Application Migration Service, etc.
- CloudWatch monitoriza recursos, no migraciones
- Systems Manager gestiona infraestructura
- Config realiza un seguimiento del cumplimiento de la configuración

**Referencias:** AWS Migration Hub, seguimiento de migraciones
</details>

---

### Pregunta 8
Una empresa necesita migrar datos desde un clúster HDFS local a Amazon S3. Los datos deben cifrarse en tránsito. ¿Qué servicio se debería usar?

A. AWS Snowball  
B. AWS DataSync  
C. AWS Direct Connect  
D. AWS Storage Gateway  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- DataSync admite HDFS como origen
- Cifra los datos en tránsito con TLS
- Transferencia de datos automatizada y rápida
- Puede transferir a S3
- Snowball no admite HDFS directamente
- Direct Connect es para conectividad de red
- Storage Gateway es para almacenamiento híbrido, no para migración

**Referencias:** AWS DataSync, migración de HDFS
</details>

---

### Pregunta 9
Una migración de bases de datos con AWS DMS debe gestionar transacciones grandes y minimizar el impacto en el rendimiento de la base de datos de origen. ¿Cómo se debería dimensionar la instancia de replicación?

A. Usar la instancia más pequeña para minimizar costos  
B. Usar un tipo de instancia basado en la carga de trabajo de la base de datos de origen y el volumen de datos  
C. Usar siempre la instancia más grande disponible  
D. El tamaño de la instancia no afecta al rendimiento de DMS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- El tamaño de la instancia de replicación afecta al rendimiento
- Debe basarse en la carga de trabajo, el volumen de datos y la complejidad
- Las instancias más grandes gestionan más caudal y transformaciones complejas
- Un dimensionamiento insuficiente provoca migraciones lentas y puede afectar al origen
- Un dimensionamiento excesivo desperdicia dinero
- Un dimensionamiento adecuado requiere analizar la carga de trabajo

**Referencias:** AWS DMS, dimensionamiento de la instancia de replicación
</details>

---

### Pregunta 10
Una empresa quiere migrar una base de datos Microsoft SQL Server local a AWS. Quiere minimizar la sobrecarga de gestión y mantener la compatibilidad. ¿Qué destino debería elegir?

A. Amazon RDS for SQL Server  
B. Microsoft SQL Server en EC2  
C. Amazon Aurora PostgreSQL  
D. Amazon DynamoDB  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- RDS for SQL Server es un servicio administrado (sobrecarga mínima)
- Mantiene la compatibilidad con SQL Server
- Es una estrategia de «Replatform»
- La opción B requiere gestionar EC2 y el sistema operativo (más sobrecarga)
- La opción C requiere una migración heterogénea y cambios de código
- La opción D es NoSQL y requiere rediseñar la aplicación

**Referencias:** AWS RDS, estrategia Replatform
</details>

---

### Pregunta 11
Durante una migración de bases de datos con AWS DMS, ¿qué tipo de tarea se debería usar para realizar una carga inicial de datos seguida de replicación continua?

A. Solo carga completa  
B. Solo CDC (Change Data Capture)  
C. Carga completa + CDC  
D. Varias tareas de carga completa  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Carga completa + CDC es el patrón de migración más habitual
- La carga completa transfiere los datos existentes
- CDC replica los cambios continuos
- Minimiza el tiempo de inactividad
- La carga completa sola no captura los cambios posteriores a la carga inicial
- CDC solo no transfiere los datos existentes
- Varias cargas completas no capturan los cambios

**Referencias:** AWS DMS, tipos de tareas de migración
</details>

---

### Pregunta 12
Una empresa tiene 500 TB de datos para migrar desde sus instalaciones a AWS. La conexión a Internet es de 1 Gbps, pero los requisitos del negocio prohíben usar todo el ancho de banda. ¿Cuál es la solución MÁS rentable?

A. Usar AWS DataSync con limitación del ancho de banda  
B. Pedir varios dispositivos AWS Snowball  
C. Actualizar la conexión a Internet a 10 Gbps  
D. Usar AWS Direct Connect con una conexión de 10 Gbps  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- 500 TB es un volumen muy grande; Snowball está diseñado para ello
- Incluso con 1 Gbps, la transferencia tardaría meses
- No se puede usar todo el ancho de banda por requisitos del negocio
- Snowball es más rápido y rentable para migraciones grandes
- DataSync con limitación sería demasiado lento
- Actualizar la conexión es costoso
- Direct Connect requiere tiempo de aprovisionamiento

**Referencias:** AWS Snowball, migración de grandes volúmenes de datos
</details>

---

### Pregunta 13
Una aplicación almacena datos en un recurso compartido SMB local. La empresa quiere migrar estos datos a AWS y seguir accediendo a ellos mediante el protocolo SMB. ¿Qué solución se debería implementar?

A. Usar DataSync para transferir a S3 y después usar S3 File Gateway  
B. Usar DataSync para transferir a FSx for Windows File Server  
C. Usar Snowball para transferir a EFS  
D. Usar Storage Gateway Volume Gateway  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- DataSync admite SMB como origen
- FSx for Windows File Server proporciona el protocolo SMB nativo
- Es una ruta de migración sencilla para recursos compartidos de Windows
- S3 File Gateway presenta S3 como NFS/SMB, pero usa almacenamiento S3
- EFS no admite SMB de forma nativa (usa NFS)
- Volume Gateway es para almacenamiento en bloques

**Referencias:** AWS DataSync, FSx for Windows File Server
</details>

> **Nota de revisión:** la pregunta 13 no especifica «MÁS adecuada» ni excluye otras opciones; la opción A (DataSync a S3 + S3 File Gateway) también permitiría seguir accediendo por SMB, aunque FSx for Windows File Server ofrece SMB nativo. Se conserva la respuesta del original.

---

### Pregunta 14
Una empresa está usando AWS DMS para migrar una base de datos. Necesita garantizar que los datos estén cifrados tanto en tránsito como en reposo. ¿Cómo se puede conseguir?

A. DMS no admite cifrado  
B. Habilitar SSL/TLS para las conexiones y usar instancias RDS cifradas  
C. Usar VPN para todas las conexiones  
D. El cifrado es automático y no se puede configurar  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- DMS admite cifrado en tránsito mediante SSL/TLS
- Las instancias RDS de destino pueden usar cifrado en reposo
- La instancia de replicación también se puede cifrar
- Las conexiones de origen y destino deben usar SSL
- Una VPN añade seguridad, pero no es necesaria para el cifrado
- El cifrado debe configurarse explícitamente

**Referencias:** seguridad de AWS DMS, cifrado
</details>

---

### Pregunta 15
Un arquitecto de soluciones necesita programar una tarea de DataSync para que se ejecute todos los días a las 2:00 UTC. ¿Cómo se puede configurar?

A. DataSync no admite programación  
B. Usar la programación de tareas integrada en DataSync  
C. Usar EventBridge para activar tareas de DataSync  
D. Usar Lambda con expresiones cron  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- DataSync tiene programación de tareas integrada
- Se puede programar por hora, a diario, semanalmente o con intervalos personalizados
- No se necesitan servicios adicionales
- EventBridge también podría activar tareas, pero no es necesario
- Lambda añade complejidad innecesaria
- La programación es una característica nativa de DataSync

**Referencias:** AWS DataSync, programación de tareas
</details>

---

### Pregunta 16
Una empresa quiere retirar aplicaciones heredadas que ya no se usan como parte de su migración a la nube. ¿Qué estrategia de migración representa esto?

A. Rehost  
B. Replatform  
C. Retire  
D. Retain  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- La estrategia Retire identifica y apaga las aplicaciones no utilizadas
- Reduce costos y complejidad
- Forma parte del marco de migración de las 6 R
- Rehost traslada las aplicaciones a la nube
- Replatform optimiza durante la migración
- Retain mantiene las aplicaciones en las instalaciones

**Referencias:** 6 R de la migración, estrategia Retire
</details>

---

### Pregunta 17
Durante una migración de bases de datos, la instancia de replicación de AWS DMS está en la misma VPC que la base de datos RDS de destino, pero no puede conectarse. ¿Cuál es la causa MÁS probable?

A. La instancia de replicación es demasiado pequeña  
B. El grupo de seguridad de RDS de destino no permite tráfico de entrada desde la instancia de replicación  
C. DMS no admite RDS como destino  
D. SSL debe deshabilitarse en RDS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Los grupos de seguridad deben permitir el tráfico entre DMS y RDS
- Es una configuración incorrecta habitual durante la configuración de DMS
- Hay que añadir una regla de entrada al grupo de seguridad de RDS
- El tamaño de la instancia no afecta a la conectividad
- DMS admite plenamente RDS como destino
- SSL es opcional, no un bloqueo

**Referencias:** AWS DMS, grupos de seguridad de VPC
</details>

---

### Pregunta 18
Una empresa está planificando una migración a gran escala a AWS y necesita evaluar su entorno actual, planificar la migración y seguir el progreso. ¿Qué servicio de AWS proporciona este enfoque integral?

A. AWS Migration Hub  
B. AWS Application Discovery Service  
C. Tanto Migration Hub como Application Discovery Service  
D. AWS CloudEndure  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Application Discovery Service descubre los recursos locales
- Recopila especificaciones de servidores, datos de rendimiento y dependencias
- Migration Hub sigue el progreso de la migración
- Juntos proporcionan una solución completa de migración
- Application Discovery alimenta de datos a Migration Hub
- CloudEndure es ahora AWS Application Migration Service

**Referencias:** Migration Hub, Application Discovery Service
</details>

---

### Pregunta 19
Una empresa quiere usar AWS DataSync para transferir datos, pero necesita verificar que los archivos son idénticos en el origen y el destino. ¿Qué característica de DataSync lo garantiza?

A. DataSync no verifica los datos  
B. Verificación de integridad de datos integrada  
C. Comparación manual de sumas de comprobación MD5  
D. Usar CloudWatch para monitorizar las transferencias  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- DataSync verifica automáticamente la integridad de los datos
- Comprueba los datos en el origen y el destino
- Garantiza la coherencia de los datos después de la transferencia
- Es una característica integrada; no requiere intervención manual
- CloudWatch monitoriza el progreso, pero no verifica la integridad

**Referencias:** AWS DataSync, integridad de datos
</details>

---

### Pregunta 20
Una organización está migrando aplicaciones a AWS y quiere refactorizar una aplicación monolítica en microservicios. ¿Qué estrategia de migración está usando?

A. Rehost  
B. Replatform  
C. Refactor/Re-architect  
D. Repurchase  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Refactor/Re-architect replantea la arquitectura de la aplicación
- Dividir un monolito en microservicios es un refactoring clásico
- Usa características nativas de la nube (ECS, Lambda, etc.)
- Es la estrategia más compleja, pero aporta el máximo beneficio de la nube
- Rehost traslada tal cual
- Replatform hace optimizaciones mínimas
- Repurchase cambia a SaaS

**Referencias:** 6 R de la migración, estrategia Refactor
</details>

---

## Resumen

### Conceptos clave evaluados:
1. **6 R de la migración**: Rehost, Replatform, Repurchase, Refactor, Retire, Retain
2. **AWS DataSync**: transferencia de archivos, programación, verificación de integridad
3. **AWS DMS**: migración de bases de datos, CDC, homogénea frente a heterogénea
4. **AWS Schema Conversion Tool**: conversión de esquemas de bases de datos
5. **AWS Migration Hub**: seguimiento del progreso de la migración
6. **AWS Snowball**: transferencias grandes de datos con ancho de banda limitado
7. **Estrategias de migración**: cuándo usar cada enfoque

### Consejos para el examen:
- ✅ Rehost (Lift and Shift) es la migración más rápida
- ✅ Las migraciones heterogéneas requieren SCT + DMS
- ✅ Las migraciones homogéneas usan solo DMS
- ✅ Usar Snowball cuando los datos superan los 10 TB o el ancho de banda es limitado
- ✅ DataSync para transferencias continuas o programadas por red
- ✅ DMS admite replicación continua con CDC
- ✅ Carga completa + CDC es el tipo de tarea de DMS más habitual
- ✅ Migration Hub realiza un seguimiento de migraciones en varias cuentas y regiones
- ✅ DataSync admite NFS, SMB, HDFS y S3
