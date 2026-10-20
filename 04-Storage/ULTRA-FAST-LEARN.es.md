# 04: Servicios de almacenamiento - Aprendizaje ultra-rápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## Clases de almacenamiento de S3
| Clase | Caso de uso | Recuperación | Almacenamiento mínimo | Disponibilidad |
|-------|----------|-----------|-------------|--------------|
| Standard | Acceso frecuente | Instantánea | Ninguno | 99,99 % |
| Intelligent-Tiering | Patrón desconocido | Instantánea | Ninguno | 99,9 % |
| Standard-IA | Poco frecuente | Instantánea | 30 días | 99,9 % |
| One Zone-IA | No crítico | Instantánea | 30 días | 99,5 % |
| Glacier Instant | Archivo + instantáneo | Instantánea | 90 días | 99,9 % |
| Glacier Flexible | Archivo | 1-5 min a 12 h | 90 días | 99,99 % |
| Glacier Deep Archive | Largo plazo | 12-48 horas | 180 días | 99,99 % |

**Mnemotecnia: S-I-S-O-G³** (Standard, Intelligent, Standard-IA, One Zone, 3 Glacier)

## Características clave de S3

### Versionado
- Conservar varias versiones de los objetos
- Protege frente a eliminaciones accidentales
- Una vez habilitado, solo se puede **suspender** (no deshabilitar)
- Marcador de eliminación al borrar (se puede restaurar)

### Cifrado
- **SSE-S3**: claves administradas por AWS (AES-256)
- **SSE-KMS**: claves administradas por AWS KMS (registro de auditoría)
- **SSE-C**: claves proporcionadas por el cliente
- **Del lado del cliente**: cifrar antes de la carga

### Replicación
- **CRR**: entre regiones (cumplimiento, latencia)
- **SRR**: misma región (agregación de registros, sincronización prueba/producción)
- Requiere el versionado habilitado
- Solo se replican los objetos nuevos (los existentes requieren un trabajo por lotes)

### Políticas de ciclo de vida
- Acciones de transición (mover a una clase más barata)
- Acciones de expiración (eliminar después de X días)
- Se aplican a prefijos o etiquetas

### Rendimiento de S3
- **3.500 PUT/COPY/POST/DELETE** por segundo y prefijo
- **5.500 GET/HEAD** por segundo y prefijo
- **Carga multiparte**: obligatoria > 5 GB, recomendada > 100 MB
- **S3 Transfer Acceleration**: ubicaciones de borde de CloudFront para la carga
- **Byte-Range Fetches**: descargas en paralelo

## EBS (Elastic Block Store)

### Tipos de volumen EBS
| Tipo | IOPS | Rendimiento | Caso de uso |
|------|------|------------|----------|
| gp3 | 16K | 1000 MB/s | Uso general, rentable |
| gp2 | 16K | 250 MB/s | Uso general, ráfagas |
| io2/io1 | 64K/256K | 4000 MB/s | Bases de datos de alto rendimiento |
| st1 | 500 | 500 MB/s | Big data, registros |
| sc1 | 250 | 250 MB/s | Almacenamiento frío |

**SSD (gp, io)**: E/S aleatoria de bloques pequeños, bases de datos  
**HDD (st, sc)**: E/S secuencial grande, big data

### Características de EBS
- **Fijado a la AZ**: debe estar en la misma AZ que EC2
- **Instantáneas**: almacenadas en S3, incrementales, copia entre regiones
- **Cifrado**: usa KMS, transparente, la instantánea también se cifra
- **Multi-Attach**: solo io1/io2, máximo 16 instancias (clúster)

## EFS (Elastic File System)
- **Sistema de archivos en red** (NFS v4.1)
- **Multi-AZ**, se puede montar en varias EC2
- **Solo Linux** (no Windows)
- **Costo 10 veces mayor** que EBS gp2
- **Escalado automático**, pago por uso
- **Modos de rendimiento**: General Purpose, Max I/O
- **Modos de rendimiento de transferencia**: Bursting, Provisioned, Elastic
- **Clases de almacenamiento**: Standard, IA (política de ciclo de vida)

## Storage Gateway
- Almacenamiento **en la nube híbrida**
- **Tipos**:
  - **File Gateway**: S3 mediante NFS/SMB
  - **Volume Gateway**: iSCSI, en caché o almacenado
  - **Tape Gateway**: cintas virtuales en S3/Glacier

## Snow Family
- **Snowcone**: 8 TB, computación en el borde
- **Snowball Edge**: 80 TB de almacenamiento + computación
- **Snowmobile**: 100 PB, camión
- **Caso de uso**: transferencia de datos de TB/PB, ancho de banda limitado

## FSx
- **FSx for Windows**: servidor de archivos Windows, SMB, integración con AD
- **FSx for Lustre**: computación de alto rendimiento, ML, 100+ GB/s
- **FSx for NetApp ONTAP**: NFS, SMB, iSCSI
- **FSx for OpenZFS**: NFS, hasta 1M IOPS

## Consejos rápidos para el examen
- **S3**: almacenamiento de objetos, ilimitado, objeto máximo de 5 TB
- **S3 Standard**: 99,99 % de disponibilidad, durabilidad de 11 nueves
- **Glacier**: recuperación de minutos a horas
- **EBS**: almacenamiento en bloque, bloqueado a la AZ, persistente
- **Instance Store**: efímero, se pierde al detener
- **EFS**: sistema de archivos Multi-AZ, solo Linux
- **Ciclo de vida**: automatizar transiciones entre clases de almacenamiento
- **Versionado**: protege frente a eliminaciones, no se puede deshabilitar una vez habilitado
- **MFA Delete**: protección adicional para buckets versionados
- **Cifrado de S3 en tránsito**: HTTPS (SSL/TLS)
- **URL prefirmada**: acceso temporal (3600 s predeterminados)

---

> **Nota de revisión:** la fila `io2/io1` mezcla límites de ambos tipos. io1 admite hasta 64.000 IOPS y 1.000 MB/s; io2 estándar, hasta 64.000 IOPS y 1.000 MB/s; solo io2 Block Express alcanza 256.000 IOPS y 4.000 MB/s.
