# Servicios de almacenamiento: preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales del examen** de certificación de AWS.

## Preguntas con nivel de examen (SAA-C03)

---

### Pregunta 1
Una empresa necesita almacenar datos de acceso frecuente con la menor latencia y el mayor rendimiento. El costo no es la principal preocupación. ¿Qué clase de almacenamiento de S3 debería utilizarse?

A. S3 Standard  
B. S3 Intelligent-Tiering  
C. S3 Standard-IA  
D. S3 One Zone-IA  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- **S3 Standard** proporciona:
  - Latencia de milisegundos
  - Alto rendimiento
  - 99,99 % de disponibilidad
  - Durabilidad de 11 nueves
  - Diseñada para datos de acceso frecuente

**Comparación de clases de almacenamiento de S3**:
- **Standard**: acceso frecuente, costo más alto
- **Intelligent-Tiering**: patrones desconocidos/cambiantes, niveles automáticos
- **Standard-IA**: acceso poco frecuente, menor costo, cargos por recuperación
- **One Zone-IA**: poco frecuente, una sola AZ, costo de IA más bajo
- **Glacier**: archivo, recuperación de minutos a horas
- **Glacier Deep Archive**: archivo a largo plazo, recuperación de 12+ horas

**Referencias:** clases de almacenamiento de S3, S3 Standard
</details>

---

### Pregunta 2
Una empresa almacena datos de acceso poco frecuente en S3 Standard-IA. Necesita acceder a estos datos inmediatamente cuando sea necesario. ¿Cuál es el tiempo de recuperación?

A. 12 horas  
B. 3-5 horas  
C. 1-5 minutos  
D. Milisegundos (inmediato)  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: D**

**Explicación:**
- **S3 Standard-IA** proporciona acceso inmediato (milisegundos)
- «IA» significa acceso poco frecuente, no acceso lento
- Menor costo de almacenamiento que Standard
- Se aplican cargos por recuperación por GB
- Duración mínima de almacenamiento: 30 días
- Tamaño mínimo de objeto: 128 KB

**Tiempos de recuperación de S3**:
- **Standard/Standard-IA/One Zone-IA**: milisegundos
- **Intelligent-Tiering**: milisegundos
- **Glacier Instant Retrieval**: milisegundos
- **Glacier Flexible Retrieval**:
  - Expedited: 1-5 minutos
  - Standard: 3-5 horas
  - Bulk: 5-12 horas
- **Glacier Deep Archive**:
  - Standard: 12 horas
  - Bulk: 48 horas

**Referencias:** S3 Standard-IA, tiempos de recuperación de S3
</details>

---

### Pregunta 3
Una empresa necesita almacenar datos de cumplimiento que deben conservarse durante 7 años y a los que se accede una o dos veces al año. La optimización de costos es crítica. ¿Qué solución de almacenamiento es la MÁS rentable?

A. S3 Standard  
B. S3 Glacier Flexible Retrieval  
C. S3 Glacier Deep Archive  
D. S3 Intelligent-Tiering  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **S3 Glacier Deep Archive** es la clase de almacenamiento de S3 más barata
- Diseñada para retención a largo plazo (7-10+ años)
- Tiempo de recuperación: 12-48 horas (aceptable para acceso poco frecuente)
- Menor costo por GB
- Perfecta para cumplimiento y archivos normativos

**Comparación de costos (aproximada)**:
- **Deep Archive**: $0,00099/GB/mes (la más barata)
- **Glacier Flexible**: $0,0036/GB/mes
- **Standard-IA**: $0,0125/GB/mes
- **Standard**: $0,023/GB/mes

**Cuándo usar cada una**:
- **Deep Archive**: acceso muy poco frecuente, retención de 7+ años
- **Glacier Flexible**: archivos a los que se accede ocasionalmente
- **Standard-IA**: acceso mensual
- **Standard**: acceso frecuente

**Referencias:** S3 Glacier Deep Archive, almacenamiento de archivo
</details>

---

### Pregunta 4
Una aplicación web sirve contenido estático (imágenes, CSS, JS) a usuarios de todo el mundo. El contenido está almacenado en S3. ¿Cuál es la MEJOR forma de mejorar el rendimiento y reducir la latencia?

A. Habilitar S3 Transfer Acceleration  
B. Usar CloudFront con S3 como origen  
C. Habilitar S3 Cross-Region Replication  
D. Usar la clase de almacenamiento S3 Standard  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **CloudFront** es la CDN (red de distribución de contenido) de AWS
- Almacena contenido en caché en más de 400 ubicaciones de borde en todo el mundo
- Reduce la latencia para usuarios de todo el mundo
- Reduce la carga sobre el bucket de S3 de origen

**Ventajas de CloudFront**:
- Baja latencia (el contenido se sirve desde la ubicación de borde más cercana)
- Altas velocidades de transferencia
- Protección DDoS (AWS Shield)
- Compatibilidad con SSL/TLS
- Menores costos de transferencia de datos de S3

**Otras opciones**:
- **Transfer Acceleration**: acelera las cargas a S3, no las descargas
- **Cross-Region Replication**: redundancia en varias regiones, no una CDN
- **Clase de almacenamiento**: no afecta al rendimiento de entrega

**Referencias:** Amazon CloudFront, S3 con CloudFront
</details>

---

### Pregunta 5
Una empresa necesita almacenamiento en bloque para una instancia EC2 que ejecuta una base de datos que requiere IOPS altas y constantes. ¿Qué opción de almacenamiento debería utilizarse?

A. Instance Store  
B. EBS General Purpose SSD (gp3)  
C. EBS Provisioned IOPS SSD (io2)  
D. Amazon EFS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **EBS Provisioned IOPS SSD (io2/io2 Block Express)** para bases de datos de alto rendimiento
- Rendimiento de IOPS constante
- Hasta 64.000 IOPS por volumen (io2)
- Hasta 256.000 IOPS (io2 Block Express)
- 99,999 % de durabilidad

**Tipos de volumen EBS**:

| Tipo | Caso de uso | IOPS | Rendimiento |
|------|----------|------|------------|
| **gp3** | Uso general | 16.000 | 1.000 MB/s |
| **io2** | Bases de datos de alto rendimiento | 64.000 | 1.000 MB/s |
| **io2 Block Express** | Bases de datos más grandes | 256.000 | 4.000 MB/s |
| **st1** | Big data, almacenes de datos | 500 | 500 MB/s |
| **sc1** | Almacenamiento frío | 250 | 250 MB/s |

**Cuándo usar cada tipo**:
- **io2**: bases de datos que necesitan IOPS altas y constantes
- **gp3**: la mayoría de las cargas de trabajo, rentable
- **st1**: cargas intensivas en rendimiento secuencial
- **Instance Store**: temporal, máximo rendimiento

**Referencias:** tipos de volumen EBS, IOPS aprovisionadas
</details>

---

### Pregunta 6
Una aplicación requiere almacenamiento de archivos compartido al que puedan acceder varias instancias EC2 en varias zonas de disponibilidad mediante el protocolo NFS. ¿Qué servicio debería utilizarse?

A. Amazon EBS  
B. Amazon S3  
C. Amazon EFS  
D. Instance Store  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Amazon EFS** (Elastic File System) proporciona:
  - Sistema de archivos NFS compartido
  - Acceso Multi-AZ
  - Escalado automático
  - Compatible con Linux (NFS v4)
  - Acceso simultáneo desde miles de instancias

**Comparación de servicios de almacenamiento**:

| Servicio | Protocolo | Varias instancias | Multi-AZ | Caso de uso |
|---------|----------|----------------|----------|----------|
| **EBS** | Bloque | No (una sola instancia) | No | Bases de datos, volúmenes de arranque |
| **EFS** | NFS | Sí | Sí | Almacenamiento de archivos compartido |
| **FSx for Windows** | SMB | Sí | Sí | Recursos compartidos de archivos Windows |
| **S3** | HTTP/S | Sí | Sí | Almacenamiento de objetos |

**Modos de rendimiento de EFS**:
- **General Purpose**: baja latencia, la mayoría de las cargas de trabajo
- **Max I/O**: mayor latencia, acceso masivo en paralelo

**Modos de rendimiento de transferencia de EFS**:
- **Bursting**: el rendimiento escala con el tamaño
- **Provisioned**: rendimiento configurado independientemente del tamaño

**Referencias:** Amazon EFS, almacenamiento de archivos compartido
</details>

---

### Pregunta 7
Una empresa quiere mover automáticamente objetos de S3 a clases de almacenamiento más baratas según los patrones de acceso. No quiere gestionarlo manualmente. ¿Qué debería utilizar?

A. Políticas de ciclo de vida de S3  
B. S3 Intelligent-Tiering  
C. Scripts manuales  
D. Funciones AWS Lambda  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **S3 Intelligent-Tiering** mueve automáticamente los objetos entre niveles
- Supervisa los patrones de acceso
- Sin cargos por recuperación (a diferencia de las clases IA)
- Pequeña tarifa mensual de supervisión por objeto

**Niveles de acceso de Intelligent-Tiering**:
1. **Acceso frecuente**: nivel predeterminado, se accede con frecuencia
2. **Acceso poco frecuente**: 30 días sin acceso
3. **Acceso instantáneo a archivo**: 90 días sin acceso
4. **Acceso a archivo** (opcional): 90-270 días sin acceso
5. **Acceso a archivo profundo** (opcional): 180-730 días sin acceso

**Intelligent-Tiering frente a ciclo de vida**:
- **Intelligent-Tiering**: automático según el acceso, sin cargos por recuperación
- **Ciclo de vida**: transiciones basadas en reglas, con un calendario definido

**Cuándo usar cada uno**:
- **Intelligent-Tiering**: patrones de acceso desconocidos o cambiantes
- **Ciclo de vida**: patrones conocidos (por ejemplo, mover a Glacier después de 90 días)

**Referencias:** S3 Intelligent-Tiering, optimización automática de costos
</details>

---

### Pregunta 8
Una empresa necesita asegurar que los objetos de S3 estén cifrados en reposo. Quiere que AWS administre las claves de cifrado. ¿Qué método de cifrado debería utilizarse?

A. SSE-C (claves proporcionadas por el cliente)  
B. SSE-S3 (claves administradas por S3)  
C. SSE-KMS (claves administradas por KMS)  
D. Cifrado del lado del cliente  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **SSE-S3** utiliza claves de cifrado administradas por S3
- AWS se encarga de toda la gestión de claves
- Cifrado AES-256
- Sin costo adicional
- La opción de cifrado más sencilla

**Opciones de cifrado de S3**:

| Método | Gestión de claves | Costo | Caso de uso |
|--------|----------------|------|----------|
| **SSE-S3** | AWS administra | Gratis | Cifrado sencillo |
| **SSE-KMS** | AWS KMS | Costos de API de KMS | Registro de auditoría, rotación de claves |
| **SSE-C** | El cliente proporciona | Gratis | El cliente controla las claves |
| **Del lado del cliente** | El cliente | Gratis | Cifrar antes de la carga |

**Ventajas de SSE-KMS** (cuando se necesitan):
- Registro de auditoría (CloudTrail)
- Rotación de claves
- Permisos granulares
- Cifrado de sobres

**Para el examen**: si la pregunta dice «AWS administra las claves, lo más sencillo», elija SSE-S3

**Referencias:** cifrado de S3, SSE-S3, SSE-KMS
</details>

---

### Pregunta 9
Una empresa necesita replicar objetos de S3 desde us-east-1 a eu-west-1 para la recuperación de desastres. ¿Qué característica debería habilitarse?

A. S3 Versioning  
B. S3 Cross-Region Replication (CRR)  
C. S3 Same-Region Replication (SRR)  
D. S3 Transfer Acceleration  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **S3 Cross-Region Replication (CRR)** replica objetos entre regiones
- Replicación automática y asíncrona
- Requiere el versionado habilitado en ambos buckets
- Casos de uso: cumplimiento, recuperación de desastres, reducción de latencia

**Requisitos de CRR**:
1. Versionado habilitado en el origen y el destino
2. Permisos de IAM adecuados
3. Regiones de AWS diferentes

**CRR frente a SRR**:
- **CRR**: regiones diferentes, recuperación de desastres, cumplimiento
- **SRR**: misma región, agregación de registros, replicación entre cuentas

**Opciones de replicación**:
- **Replication Time Control (RTC)**: 99,99 % replicado en 15 minutos
- **Replicación de marcadores de eliminación**: opcional
- **Replicación de objetos existentes**: operación por lotes manual

**Referencias:** S3 Cross-Region Replication, recuperación de desastres
</details>

---

### Pregunta 10
Una aplicación genera datos temporales que necesitan almacenamiento de alto rendimiento. Los datos pueden perderse si la instancia se detiene. ¿Qué almacenamiento debería utilizarse?

A. EBS General Purpose SSD  
B. EBS Provisioned IOPS SSD  
C. Instance Store  
D. Amazon EFS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Instance Store** proporciona:
  - Almacenamiento efímero (temporal)
  - Conectado físicamente al host
  - Máximo rendimiento de IOPS
  - Sin costo adicional
  - Los datos se pierden al detener o terminar la instancia

**Características de Instance Store**:
- **Rendimiento**: puede alcanzar millones de IOPS
- **Persistencia**: los datos se pierden al detener o terminar
- **Tamaño**: varía según el tipo de instancia
- **Casos de uso**: caché, búferes, datos temporales, datos de trabajo temporal

**Instance Store frente a EBS**:
- **Instance Store**: temporal, máximo rendimiento, gratuito
- **EBS**: persistente, conectado por red, sobrevive a la detención y el inicio

**Consejo para el examen**: busque palabras clave:
- «Temporal», «puede perderse», «caché» → Instance Store
- «Persistente», «base de datos», «sobrevive al reinicio» → EBS

**Referencias:** EC2 Instance Store, almacenamiento efímero
</details>

---

### Pregunta 11
Una empresa quiere asegurar que los objetos eliminados de S3 puedan recuperarse durante 30 días. ¿Qué debería habilitarse?

A. Políticas de ciclo de vida de S3  
B. S3 Versioning  
C. S3 Object Lock  
D. MFA Delete  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **S3 Versioning** conserva todas las versiones de los objetos
- Los objetos eliminados se convierten en marcadores de eliminación (recuperables)
- Las versiones anteriores se conservan
- Protección frente a eliminaciones accidentales

**Características de S3 Versioning**:
- Almacena todas las versiones (incluidas las eliminadas)
- Recuperación de eliminaciones accidentales
- Recuperación de fallos de aplicaciones
- Se puede suspender (no deshabilitar por completo)
- Cada versión cuenta para los costos de almacenamiento

**Características relacionadas**:
- **MFA Delete**: exige MFA para eliminar versiones o suspender el versionado
- **Object Lock**: WORM (Write Once Read Many), cumplimiento
- **Ciclo de vida**: transferir o eliminar versiones después de un periodo

**Práctica recomendada**: habilitar versionado + ciclo de vida para eliminar versiones antiguas

**Referencias:** S3 Versioning, protección de datos
</details>

---

### Pregunta 12
Una aplicación Windows que se ejecuta en EC2 necesita almacenamiento de archivos compartido accesible mediante el protocolo SMB. ¿Qué servicio debería utilizarse?

A. Amazon EFS  
B. Amazon FSx for Windows File Server  
C. Amazon EBS  
D. Amazon S3  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Amazon FSx for Windows File Server**:
  - Sistema de archivos Windows nativo
  - Compatibilidad con el protocolo SMB
  - Integración con Active Directory
  - Características de Windows NTFS
  - Implementación Multi-AZ

**Familia FSx**:
- **FSx for Windows**: cargas de trabajo Windows, SMB, AD
- **FSx for Lustre**: HPC, ML, alto rendimiento
- **FSx for NetApp ONTAP**: NAS empresarial, multiprotocolo
- **FSx for OpenZFS**: cargas de trabajo Linux, instantáneas

**Opciones de almacenamiento de archivos**:
- **Aplicaciones Windows**: FSx for Windows (SMB)
- **Aplicaciones Linux**: EFS (NFS)
- **HPC/ML**: FSx for Lustre
- **Almacenamiento en bloque**: EBS

**Referencias:** Amazon FSx for Windows, recursos compartidos de archivos SMB
</details>

---

### Pregunta 13
Una empresa necesita almacenar petabytes de datos para el entrenamiento de aprendizaje automático con el mayor rendimiento posible. ¿Qué servicio de almacenamiento es el MÁS adecuado?

A. Amazon S3  
B. Amazon EFS  
C. Amazon FSx for Lustre  
D. Amazon EBS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **FSx for Lustre** está diseñado para:
  - Computación de alto rendimiento (HPC)
  - Aprendizaje automático
  - Procesamiento de medios
  - Latencias inferiores al milisegundo
  - Cientos de GB/s de rendimiento
  - Millones de IOPS

**Características de FSx for Lustre**:
- Se integra con S3 (carga diferida)
- Sistema de archivos compatible con POSIX
- Tipos de implementación Scratch y Persistent
- Escala a petabytes

**Tipos de implementación**:
- **Scratch**: temporal, máximo rendimiento, sin replicación
- **Persistent**: largo plazo, replicación, conmutación por error automática

**Almacenamiento para ML/HPC**:
- **Entrenamiento**: FSx for Lustre (desde S3)
- **Inferencia**: EFS o S3
- **Almacenamiento de conjuntos de datos**: S3
- **Procesamiento**: FSx for Lustre

**Referencias:** Amazon FSx for Lustre, almacenamiento HPC
</details>

---

### Pregunta 14
Una empresa quiere mover automáticamente instantáneas de EBS de acceso poco frecuente a un almacenamiento más barato. ¿Qué característica debería utilizarse?

A. Políticas de ciclo de vida de S3  
B. EBS Snapshot Archive  
C. Volúmenes EBS Cold HDD  
D. Amazon Glacier  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Nivel **EBS Snapshot Archive**:
  - 75 % más barato que las instantáneas estándar
  - Para instantáneas almacenadas 90+ días
  - Tiempo de restauración: 24-72 horas
  - Almacenamiento mínimo de 90 días

**Gestión de instantáneas de EBS**:
- **Standard**: restauración rápida (minutos), mayor costo
- **Archive**: más barato, restauración más lenta (24-72 horas)
- Archivado automático con políticas de ciclo de vida

**Características de las instantáneas de EBS**:
- Copias de seguridad incrementales (solo los bloques modificados)
- Almacenadas en S3 (administradas por AWS)
- Copia entre regiones disponible
- Fast Snapshot Restore (FSR) para recuperación instantánea

**Casos de uso**:
- **Standard**: restauraciones frecuentes, DR
- **Archive**: cumplimiento, retención a largo plazo

**Referencias:** instantáneas de EBS, Snapshot Archive
</details>

---

### Pregunta 15
Una aplicación escribe datos en S3 con frecuencia. La empresa quiere recibir una notificación inmediata cuando se creen objetos. ¿Qué debería configurarse?

A. Notificaciones de eventos de S3  
B. CloudWatch Logs  
C. AWS Config  
D. CloudTrail  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- **Las notificaciones de eventos de S3** se activan ante eventos del bucket
- Notificaciones casi en tiempo real
- Destinos: SNS, SQS, Lambda

**Eventos de S3**:
- Objeto creado (PUT, POST, COPY, CompleteMultipartUpload)
- Objeto eliminado
- Objeto restaurado desde Glacier
- Eventos de replicación
- Transiciones de ciclo de vida

**Configuración de notificaciones de eventos**:
```json
{
  "Event": "s3:ObjectCreated:*",
  "Queue": "arn:aws:sqs:us-east-1:123456789012:MyQueue"
}
```

**Patrones habituales**:
- **S3 → Lambda**: procesar archivos cargados
- **S3 → SQS**: procesamiento en cola
- **S3 → SNS**: notificaciones a varios suscriptores

**Alternativa**: EventBridge (filtrado más avanzado)

**Referencias:** notificaciones de eventos de S3, arquitectura basada en eventos
</details>

---

### Pregunta 16
Una empresa necesita asegurar que los objetos de S3 nunca se eliminen ni se sobrescriban por cumplimiento normativo. ¿Qué característica debería utilizarse?

A. S3 Versioning  
B. S3 Object Lock  
C. MFA Delete  
D. Políticas de ciclo de vida de S3  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **S3 Object Lock** proporciona WORM (Write Once Read Many)
- Impide la eliminación y sobrescritura durante el periodo de retención especificado
- Modos Compliance y Governance

**Modos de Object Lock**:
- **Compliance**: nadie puede sobrescribir ni eliminar (ni siquiera la cuenta raíz)
- **Governance**: los usuarios con permisos especiales pueden anular la protección
- **Legal Hold**: protección indefinida, se retira manualmente

**Object Lock frente a versionado**:
- **Versionado**: protege, pero las versiones se pueden eliminar
- **Object Lock**: aplica la retención, verdaderamente inmutable

**Requisitos**:
- El versionado debe estar habilitado
- Se configura al crear el bucket
- Periodo de retención o Legal Hold

**Casos de uso**:
- Registros financieros
- Datos sanitarios (HIPAA)
- Documentos legales
- Cumplimiento normativo

**Referencias:** S3 Object Lock, cumplimiento WORM
</details>

---

### Pregunta 17
Una aplicación necesita cargar archivos grandes (100 GB+) a S3 con un rendimiento óptimo. ¿Qué debería utilizarse?

A. Una sola operación PUT  
B. S3 Multipart Upload  
C. S3 Transfer Acceleration  
D. AWS DataSync  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **S3 Multipart Upload**:
  - Cargar objetos grandes por partes
  - Partes cargadas en paralelo (mejor rendimiento)
  - Se puede pausar y reanudar
  - Recomendado para archivos > 100 MB
  - Obligatorio para archivos > 5 GB

**Ventajas de Multipart Upload**:
- Mejor rendimiento (cargas en paralelo)
- Recuperación rápida de problemas de red
- Pausar y reanudar cargas
- Cargar antes de conocer el tamaño final

**Prácticas recomendadas**:
- Usarlo para archivos > 100 MB
- Obligatorio para archivos > 5 GB
- Cargar las partes en paralelo
- Configurar el ciclo de vida para abortar cargas incompletas

**Transfer Acceleration**:
- Característica diferente (usa ubicaciones de borde de CloudFront)
- Acelera las cargas mediante ubicaciones de borde
- Se puede combinar con Multipart Upload

**Referencias:** S3 Multipart Upload, cargas de archivos grandes
</details>

---

### Pregunta 18
Una empresa quiere acceder a S3 desde instancias EC2 sin usar una puerta de enlace de internet ni NAT. ¿Qué debería configurarse?

A. Conexión VPN  
B. AWS Direct Connect  
C. Punto de enlace de VPC para S3 (Gateway Endpoint)  
D. VPC Peering  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Punto de enlace de VPC para S3** (Gateway Endpoint):
  - Conexión privada desde la VPC a S3
  - No requiere internet
  - Sin cargos por transferencia de datos
  - El tráfico permanece dentro de la red de AWS

**Tipos de punto de enlace de VPC**:

| Tipo | Servicios | Costo | Implementación |
|------|----------|------|----------------|
| **Gateway** | S3, DynamoDB | Gratis | Entrada en la tabla de rutas |
| **Interface** | La mayoría de los servicios de AWS | Por hora + datos | ENI en la subred |

**Ventajas del punto de enlace de S3**:
- Mayor seguridad (sin exposición a internet)
- Mejor rendimiento
- Sin costos de NAT Gateway
- Control del acceso mediante políticas del punto de enlace

**Configuración**:
1. Crear un Gateway Endpoint para S3
2. Seleccionar la VPC y las tablas de rutas
3. Configurar la política del punto de enlace (opcional)
4. El tráfico de S3 se enruta automáticamente

**Referencias:** puntos de enlace de VPC, S3 Gateway Endpoint, conectividad privada
</details>

---

### Pregunta 19
Una copia de seguridad de una base de datos está almacenada en S3. La empresa quiere asegurar que la copia pueda restaurarse rápidamente si es necesario. ¿Qué característica debería habilitarse?

A. S3 Transfer Acceleration  
B. S3 Versioning  
C. S3 Cross-Region Replication  
D. Habilitar la recuperación de S3 directamente  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **S3 Versioning** para proteger las copias de seguridad:
  - Acceso inmediato a todas las versiones
  - Protección frente a eliminaciones o sobrescrituras accidentales
  - Recuperación rápida (en milisegundos)
  - Conservar varias versiones de la copia de seguridad

**Prácticas recomendadas para copias de seguridad**:
1. Habilitar el versionado
2. Usar políticas de ciclo de vida para transferir versiones antiguas
3. Habilitar Cross-Region Replication para DR
4. Etiquetar los objetos de copia de seguridad
5. Probar los procedimientos de restauración

**Protección adicional**:
- **CRR**: redundancia geográfica
- **Object Lock**: copias de seguridad inmutables
- **MFA Delete**: evitar eliminaciones accidentales

**Clase de almacenamiento**: usar Standard o Standard-IA para una restauración rápida

**Referencias:** S3 para copias de seguridad, versionado, estrategias de copia de seguridad
</details>

---

### Pregunta 20
Una empresa tiene datos en el almacenamiento S3 Standard. Los objetos a los que se accede dentro de los 30 días deben permanecer en Standard, pero los objetos más antiguos deben moverse a S3 Glacier. ¿Cómo se puede automatizar?

A. S3 Intelligent-Tiering  
B. Políticas de ciclo de vida de S3  
C. Función AWS Lambda  
D. Migración manual  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Las políticas de ciclo de vida de S3** automatizan las transiciones y la expiración
- Transiciones basadas en reglas entre clases de almacenamiento
- Se pueden filtrar por prefijo o etiquetas
- No requiere código

**Ejemplo de política de ciclo de vida**:
```json
{
  "Rules": [
    {
      "Id": "MoveToGlacier",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "GLACIER"
        }
      ]
    }
  ]
}
```

**Acciones del ciclo de vida**:
- **Transition**: mover a una clase de almacenamiento diferente
- **Expiration**: eliminar objetos
- **NoncurrentVersionTransition**: transferir versiones anteriores
- **NoncurrentVersionExpiration**: eliminar versiones anteriores
- **AbortIncompleteMultipartUpload**: limpiar cargas incompletas

**Reglas de transición**:
- Standard → Standard-IA (mínimo 30 días)
- Standard → Glacier (mínimo 0 días)
- No se puede retroceder (Glacier → Standard)

**Referencias:** políticas de ciclo de vida de S3, transiciones entre clases de almacenamiento
</details>

---

## Resumen

**Total de preguntas**: 20  
**Temas tratados**:
- Clases de almacenamiento de S3 y casos de uso
- Cifrado de S3 (SSE-S3, SSE-KMS, SSE-C)
- Versionado y Object Lock de S3
- Replicación de S3 (CRR, SRR)
- Políticas de ciclo de vida de S3
- Notificaciones de eventos de S3
- Tipos de volumen EBS (gp3, io2, st1, sc1)
- Instantáneas y archivado de EBS
- Amazon EFS (almacenamiento de archivos NFS compartido)
- Amazon FSx (Windows, Lustre)
- Instance Store
- Puntos de enlace de VPC para S3
- CloudFront con S3

**Consejos para el examen**:

**Árbol de decisión de clases de almacenamiento de S3**:
1. **Acceso frecuente** → S3 Standard
2. **Acceso poco frecuente (inmediato)** → Standard-IA o One Zone-IA
3. **Archivo (acceso inmediato)** → Glacier Instant Retrieval
4. **Archivo (minutos-horas)** → Glacier Flexible Retrieval
5. **Archivo (12+ horas)** → Glacier Deep Archive
6. **Patrón desconocido** → Intelligent-Tiering

**Tipos de volumen EBS**:
- **Bases de datos (IOPS altas)** → io2/io2 Block Express
- **Uso general** → gp3
- **Big data (rendimiento)** → st1
- **Acceso poco frecuente** → sc1
- **Temporal** → Instance Store

**Almacenamiento de archivos**:
- **Windows (SMB)** → FSx for Windows
- **Linux (NFS), compartido** → EFS
- **HPC/ML** → FSx for Lustre
- **Una sola instancia** → EBS

**Características de S3**:
- **Versionado**: protección frente a eliminaciones, habilita CRR
- **Object Lock**: cumplimiento WORM
- **Ciclo de vida**: automatizar transiciones y expiración
- **CRR**: recuperación de desastres entre regiones
- **Notificaciones de eventos**: activar Lambda/SQS/SNS

**Optimización de costos**:
- Usar Intelligent-Tiering para patrones desconocidos
- Políticas de ciclo de vida para patrones conocidos
- Nivel de archivo para retención a largo plazo
- Punto de enlace de VPC para evitar costos de NAT

**Rendimiento**:
- CloudFront para distribución global
- Multipart Upload para archivos grandes
- Transfer Acceleration para distancias largas
- Punto de enlace de VPC para conectividad privada

**Siguientes pasos**:
- Memorizar los casos de uso y costos de las clases de almacenamiento de S3
- Entender cuándo usar cada tipo de volumen EBS
- Conocer las opciones de almacenamiento de archivos (EFS frente a FSx)
- Practicar la configuración de políticas de ciclo de vida

---

> **Nota de revisión (pregunta 6):** la explicación omite el modo de rendimiento de transferencia Elastic, que sí figura en el README del módulo. Los modos de EFS son Bursting, Provisioned y Elastic.

> **Nota de revisión (pregunta 7):** el rango de Archive Access se indica como 90-270 días, pero el valor configurable es 90-730 días. Deep Archive Access es 180-730 días.

> **Nota de revisión (pregunta 16):** el requisito «se configura al crear el bucket» está desactualizado. AWS permite habilitar Object Lock en un bucket existente que tenga el versionado habilitado; después no se puede deshabilitar Object Lock ni suspender el versionado.

> **Nota de revisión (pregunta 19):** el enunciado es ambiguo. El versionado no acelera la restauración; permite recuperar versiones anteriores. La respuesta B sigue siendo la mejor de las opciones, pero la velocidad de recuperación depende de la clase de almacenamiento y de la estrategia de replicación.
