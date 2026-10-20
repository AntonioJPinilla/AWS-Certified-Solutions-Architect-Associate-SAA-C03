# Módulo 04: Servicios de almacenamiento

> 🌐 **Idioma:** Español | [English version](README.md)

## 📚 Descripción general

Servicios de almacenamiento de AWS para el examen SAA-C03: S3, EBS, EFS, Storage Gateway y Snow Family.

**Ponderación en el examen**: ~15-20 %

---

## 🎯 Servicios clave

1. **Amazon S3** - Almacenamiento de objetos
2. **Amazon EBS** - Almacenamiento en bloque para EC2
3. **Amazon EFS** - Almacenamiento de archivos (NFS)
4. **AWS Storage Gateway** - Almacenamiento en la nube híbrida
5. **AWS Snow Family** - Transferencia física de datos
6. **Amazon FSx** - Sistemas de archivos administrados

---

## 1. Amazon S3

### Descripción general
- **Simple Storage Service** - Almacenamiento de objetos
- Almacenamiento ilimitado
- Objetos de hasta 5 TB
- Durabilidad de 11 nueves (99,999999999 %)
- Nombres de bucket únicos a nivel global

### Clases de almacenamiento

| Clase | Caso de uso | Durabilidad | Disponibilidad | Almacenamiento mínimo |
|-------|----------|------------|--------------|-------------|
| **Standard** | Acceso frecuente | 11 nueves | 99,99 % | Ninguno |
| **Intelligent-Tiering** | Patrones desconocidos/cambiantes | 11 nueves | 99,9 % | Ninguno |
| **Standard-IA** | Acceso poco frecuente | 11 nueves | 99,9 % | 30 días |
| **One Zone-IA** | Poco frecuente, no crítico | 11 nueves | 99,5 % | 30 días |
| **Glacier Instant** | Archivo, recuperación instantánea | 11 nueves | 99,9 % | 90 días |
| **Glacier Flexible** | Archivo, minutos-horas | 11 nueves | 99,99 % | 90 días |
| **Glacier Deep Archive** | Archivo a largo plazo | 11 nueves | 99,99 % | 180 días |

**Mnemotecnia: "SIG-GIZ-OD"**
- Standard, Intelligent, Glacier (3 tipos), One Zone, Deep Archive

### Características de S3

**Versionado:**
- Conservar varias versiones de los objetos
- Protege frente a eliminaciones accidentales
- Una vez habilitado, solo se puede suspender (no deshabilitar)

**Políticas de ciclo de vida:**
- Transferir objetos entre clases de almacenamiento
- Expirar objetos después de un tiempo especificado
- Ejemplos:
  - Mover a IA después de 30 días
  - Mover a Glacier después de 90 días
  - Eliminar después de 365 días

**Replicación:**
- **CRR** (replicación entre regiones): regiones diferentes
- **SRR** (replicación en la misma región): misma región
- Requiere el versionado habilitado
- Casos de uso: cumplimiento, menor latencia, recuperación de desastres

**Cifrado:**
- **SSE-S3**: claves administradas por AWS
- **SSE-KMS**: claves administradas por AWS KMS
- **SSE-C**: claves proporcionadas por el cliente
- **Del lado del cliente**: cifrar antes de la carga

**Control de acceso:**
- Políticas de bucket (JSON)
- Políticas de IAM
- ACL (heredadas)
- Bloqueo de acceso público (predeterminado)

**S3 Transfer Acceleration:**
- Carga a una ubicación de borde → CloudFront → S3
- Transferencias más rápidas a larga distancia
- Usa la red troncal de AWS

**Notificaciones de eventos de S3:**
- Activar Lambda, SQS, SNS
- Eventos: objeto creado, eliminado, restaurado

### Rendimiento de S3

**Carga multiparte:**
- Obligatoria para objetos > 5 GB
- Recomendada para objetos > 100 MB
- Cargar las partes en paralelo

**S3 Select:**
- Recuperar un subconjunto de datos mediante SQL
- Filtrar en S3 (menos transferencia de datos)
- Hasta un 400 % más rápido y un 80 % más barato

**Tasas de solicitudes:**
- 3.500 PUT/COPY/POST/DELETE por segundo y prefijo
- 5.500 GET/HEAD por segundo y prefijo

---

## 2. Amazon EBS

### Descripción general
**Elastic Block Store** - Almacenamiento a nivel de bloque para EC2

**Características:**
- Específico de la AZ (solo se puede adjuntar a EC2 en la misma AZ)
- Persiste independientemente de la instancia EC2
- Se replica automáticamente dentro de la AZ
- Se puede desconectar y volver a conectar
- Tamaño máximo: 64 TB por volumen

### Tipos de volumen EBS

| Tipo | Nombre | IOPS | Rendimiento | Caso de uso |
|------|------|------|------------|----------|
| **gp3** | SSD de uso general | 3.000-16.000 | 125-1.000 MB/s | Volúmenes de arranque, escritorios virtuales |
| **gp2** | SSD de uso general | 3-16.000 | Según el tamaño | Uso general heredado |
| **io2** | SSD con IOPS aprovisionadas | 64.000 | 1.000 MB/s | Bases de datos, aplicaciones críticas |
| **io1** | SSD con IOPS aprovisionadas | 64.000 | 1.000 MB/s | IOPS aprovisionadas heredadas |
| **st1** | HDD optimizado para rendimiento | 500 | 500 MB/s | Big data, almacenes de datos |
| **sc1** | HDD frío | 250 | 250 MB/s | Acceso poco frecuente, costo más bajo |

**Guía de decisión:**
- **SSD (gp3/io2)**: cargas de trabajo transaccionales, volúmenes de arranque
- **HDD (st1/sc1)**: cargas intensivas en rendimiento, big data (no pueden ser de arranque)

### Características de EBS

**Instantáneas:**
- Copias de seguridad incrementales en S3
- La primera instantánea es una copia completa
- Las siguientes solo incluyen los cambios
- Se pueden copiar entre regiones
- Se puede crear una AMI a partir de una instantánea

**Cifrado:**
- Cifrado en reposo y en tránsito
- Usa AWS KMS
- Impacto mínimo en el rendimiento
- Cifrar un volumen existente mediante una instantánea

**Multi-Attach (solo io1/io2):**
- Adjuntar el mismo volumen a varias instancias EC2
- Todas las instancias en la misma AZ
- Máximo 16 instancias
- Uso: aplicaciones en clúster

---

## 3. Amazon EFS

### Descripción general
**Elastic File System** - Sistema de archivos NFS administrado

**Características:**
- Multi-AZ, servicio regional
- Escala automáticamente (petabytes)
- Protocolo NFSv4.1
- Solo Linux
- Se puede montar en miles de instancias EC2

### Modos de rendimiento de EFS

**1. General Purpose (uso general):**
- Baja latencia
- Modo predeterminado
- Uso: servidores web, CMS

**2. Max I/O:**
- Mayor latencia
- Mayor rendimiento agregado
- Uso: big data, procesamiento de medios

### Modos de rendimiento de transferencia de EFS

**1. Bursting (ráfagas):**
- El rendimiento escala con el tamaño del sistema de archivos
- Modo predeterminado

**2. Provisioned (aprovisionado):**
- Rendimiento configurado independientemente del tamaño
- Pago por el rendimiento aprovisionado

**3. Elastic (elástico):**
- Escala el rendimiento automáticamente
- Pago por uso

### Clases de almacenamiento de EFS

- **Standard**: acceso frecuente
- **IA (Infrequent Access)**: optimizada en costos para archivos a los que no se accede a diario
- **Gestión del ciclo de vida**: mover archivos automáticamente a IA

---

## 4. AWS Storage Gateway

### Descripción general
**Almacenamiento en la nube híbrida** - Puente entre las instalaciones y AWS

### Tipos

**1. File Gateway (NFS/SMB):**
- Almacenar archivos como objetos en S3
- Caché local para datos de acceso frecuente
- Uso: recursos compartidos de archivos, copias de seguridad

**2. Volume Gateway:**
- Volúmenes de almacenamiento en bloque
- Dos modos:
  - **Cached Volumes (volúmenes en caché)**: los datos de acceso frecuente se almacenan en caché local
  - **Stored Volumes (volúmenes almacenados)**: el conjunto de datos completo es local; copia de seguridad asíncrona en S3
- Uso: recuperación de desastres, copias de seguridad

**3. Tape Gateway:**
- Biblioteca de cintas virtual (VTL)
- Sustituir la infraestructura de cintas físicas
- Almacenar cintas en Glacier
- Uso: archivo, cumplimiento

---

## 5. AWS Snow Family

### Descripción general
**Dispositivos físicos** para migración de datos y computación en el borde

### Dispositivos

**1. Snowcone:**
- Dispositivo más pequeño
- Almacenamiento de **8 TB** (HDD) o **14 TB** (SSD)
- 4 GB de RAM, 2 CPU
- Puede ejecutar instancias EC2
- Portátil y resistente
- Uso: computación en el borde, ubicaciones remotas

**2. Snowball Edge:**
- **Optimizado para almacenamiento**: 80 TB de almacenamiento
- **Optimizado para computación**: 42 TB de almacenamiento + más capacidad de computación
- Puede ejecutar EC2 y Lambda localmente
- Agrupar varios dispositivos
- Uso: migraciones de datos a gran escala, procesamiento en el borde

**3. Snowmobile:**
- Capacidad de **100 PB**
- Contenedor de transporte en un camión
- Seguimiento GPS, seguridad armada
- Uso: migración de centros de datos, conjuntos de datos masivos

### Cuándo usar Snow Family

**Use Snow Family cuando:**
- El ancho de banda sea limitado
- Los costos de red sean elevados
- El tiempo de transferencia por red sea > 1 semana
- Se necesite transferencia de datos sin conexión
- Se requiera computación en el borde

**Fórmula**: si la transferencia tarda más de 1 semana por red, use Snow

---

## 6. Amazon FSx

### FSx for Windows File Server
- Sistema de archivos Windows administrado
- Protocolo **SMB**
- Integración con Active Directory
- Copias de seguridad totalmente administradas
- Opciones SSD y HDD
- Uso: aplicaciones Windows, directorios de inicio

### FSx for Lustre
- Sistema de archivos de alto rendimiento
- **Compatible con POSIX**
- Latencias inferiores al milisegundo
- Se integra con S3
- Escala a cientos de GB/s de rendimiento
- Uso: HPC, aprendizaje automático, procesamiento de vídeo

---

## 🎯 Matriz de decisión de almacenamiento

```
¿Necesita almacenamiento?
├─ ¿Almacenamiento de objetos para archivos/copias? → S3
├─ ¿Almacenamiento en bloque para EC2? → EBS
├─ ¿Sistema de archivos compartido (Linux)? → EFS
├─ ¿Sistema de archivos compartido (Windows)? → FSx for Windows
├─ ¿Computación de alto rendimiento? → FSx for Lustre
├─ ¿Integración de nube híbrida? → Storage Gateway
└─ ¿Transferencia de datos sin conexión/física? → Snow Family
```

---

## 📊 Comparación de almacenamiento

| Característica | S3 | EBS | EFS | FSx Windows |
|---------|----|----|-----|-------------|
| **Tipo** | Objeto | Bloque | Archivo (NFS) | Archivo (SMB) |
| **Acceso** | HTTP/API | Montaje en EC2 | Montaje (NFS) | Montaje (SMB) |
| **Ámbito** | Regional | AZ | Regional | Regional/Multi-AZ |
| **Uso compartido** | Mediante URL/API | Una sola EC2* | Varias EC2 | Varias instancias |
| **Tamaño máximo** | Ilimitado | 64 TB/volumen | Ilimitado | 64 TB |
| **Caso de uso** | Archivos, copias de seguridad | Disco de arranque, BD | Archivos compartidos | Aplicaciones Windows |

*Excepto Multi-Attach de io1/io2 (máximo 16 EC2)

---

## 🎯 Consejos para el examen

### Escenarios habituales

**Escenario**: *Almacenar millones de imágenes cargadas por usuarios*
→ **S3 Standard** (almacenamiento ilimitado, acceso HTTP)

**Escenario**: *Sistema de archivos compartido para instancias EC2 Linux en varias AZ*
→ **Amazon EFS**

**Escenario**: *Almacenamiento en bloque persistente para una base de datos EC2*
→ **EBS (io2 para alto rendimiento)**

**Escenario**: *Datos de archivo, acceso poco frecuente, costo más bajo*
→ **S3 Glacier Deep Archive**

**Escenario**: *Transferir 50 TB desde las instalaciones a AWS, ancho de banda limitado*
→ **AWS Snowball Edge**

**Escenario**: *Recursos compartidos de archivos Windows con Active Directory*
→ **FSx for Windows File Server**

**Escenario**: *Carga de trabajo HPC que necesita latencia inferior al milisegundo*
→ **FSx for Lustre**

**Escenario**: *Copiar archivos locales a AWS como copia de seguridad*
→ **File Gateway**

### Puntos clave que recordar

**S3:**
- Nombres de bucket = únicos a nivel global
- Objetos de hasta 5 TB (multiparte para > 5 GB)
- Durabilidad de 11 nueves, 99,99 % de disponibilidad (Standard)
- El versionado protege frente a eliminaciones
- Transfer Acceleration para cargas a larga distancia

**EBS:**
- Específico de la AZ (no regional)
- Instantáneas almacenadas en S3 (incrementales)
- gp3/io2 = SSD (volúmenes de arranque, bases de datos)
- st1/sc1 = HDD (big data, no pueden arrancar)
- Máximo 64 TB por volumen

**EFS:**
- Regional, Multi-AZ de forma predeterminada
- Escala automáticamente a petabytes
- Pago por uso
- Solo Linux (NFSv4.1)
- Se puede montar en miles de instancias

**Snow Family:**
- Snowcone: 8-14 TB
- Snowball: 42-80 TB
- Snowmobile: 100 PB
- Úselo cuando la transferencia por red supere 1 semana

### Asociación de palabras clave del examen

| Palabra clave | Servicio |
|---------|---------|
| "Almacenamiento de objetos" | S3 |
| "Almacenamiento en bloque para EC2" | EBS |
| "Sistema de archivos compartido (Linux)" | EFS |
| "Recursos compartidos de archivos Windows" | FSx for Windows |
| "HPC, alto rendimiento" | FSx for Lustre |
| "Archivo, costo más bajo" | S3 Glacier Deep Archive |
| "Transferencia de datos sin conexión" | Snow Family |
| "Almacenamiento en nube híbrida" | Storage Gateway |
| "Carga multiparte" | S3 (objetos > 100 MB) |
| "Durabilidad de 11 nueves" | S3 |
| "IOPS aprovisionadas" | EBS io2/io1 |

---

## 📝 Preguntas de práctica

### Pregunta 1
**Una empresa necesita almacenar 500 TB de datos de archivo a los que se accede una vez al año. El costo es la principal preocupación. ¿Qué solución de almacenamiento debería utilizar?**

A) S3 Standard  
B) S3 Glacier Flexible Retrieval  
C) S3 Glacier Deep Archive  
D) EBS Cold HDD

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

S3 Glacier Deep Archive es la clase de almacenamiento de menor costo, perfecta para datos a los que se accede raramente (una o dos veces al año). El tiempo de recuperación es de 12-48 horas, lo cual es aceptable para el caso de uso.
</details>

### Pregunta 2
**Una aplicación requiere un sistema de archivos compartido al que puedan acceder varias instancias EC2 Linux en diferentes zonas de disponibilidad. ¿Qué servicio debería utilizarse?**

A) Amazon S3  
B) Amazon EBS  
C) Amazon EFS  
D) Instance Store

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

Amazon EFS proporciona un sistema de archivos NFS compartido que se puede montar en varias instancias EC2 en diferentes AZ. EBS es específico de la AZ y normalmente se adjunta a una sola instancia.
</details>

### Pregunta 3
**Una empresa necesita transferir 50 TB de datos desde su centro de datos local a AWS. Tiene un ancho de banda limitado (10 Mbps). ¿Cuál es la solución más adecuada?**

A) Usar AWS Direct Connect  
B) Cargar mediante S3 Transfer Acceleration  
C) Usar AWS Snowball Edge  
D) Usar AWS DataSync

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

A 10 Mbps, transferir 50 TB tardaría aproximadamente 46 días. AWS Snowball Edge está diseñado para este escenario: se envía un dispositivo físico al cliente, los datos se cargan localmente y después se envían a AWS.
</details>

---

## 🔗 Recursos adicionales

- [Guía del usuario de S3](https://docs.aws.amazon.com/s3/)
- [Guía del usuario de EBS](https://docs.aws.amazon.com/ebs/)
- [Guía del usuario de EFS](https://docs.aws.amazon.com/efs/)
- [Guía de Storage Gateway](https://docs.aws.amazon.com/storagegateway/)

---

**Tiempo estimado de estudio**: 6-8 horas  
**Dificultad**: ⭐⭐⭐

[⬅️ Anterior: Computación](../03-Compute/README.md) | [Siguiente: Bases de datos ➡️](../05-Database/README.md) | [📚 Principal](../README.md)

---

> **Nota de revisión (pregunta 3):** el cálculo del tiempo de transferencia es incorrecto. A 10 Mbps, 50 TB tardan aproximadamente 463 días, no 46 días; 46 días correspondería a un ancho de banda de 100 Mbps. La respuesta C sigue siendo correcta.
