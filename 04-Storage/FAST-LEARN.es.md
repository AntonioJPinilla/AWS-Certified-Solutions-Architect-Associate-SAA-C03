# ⚡ Aprendizaje rápido - Servicios de almacenamiento

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)

> **Tiempo para completar**: 60-75 minutos | **Ponderación en el examen**: ~15-20 %

## 🎯 Conceptos imprescindibles (5 minutos)

### Selector de servicio de almacenamiento (la regla SEFI)
```
¿ALMACENAMIENTO DE OBJETOS? → S3 (archivos, contenido estático)
¿ALMACENAMIENTO EN BLOQUE? → EBS (bases de datos, SO)
¿ALMACENAMIENTO DE ARCHIVOS? → EFS/FSx (sistemas de archivos compartidos)
¿ARCHIVO? → S3 Glacier (copia de seguridad a largo plazo)
```

**Truco de memoria**: "SEF-I store data" = S3, EBS, EFS/FSx, Ice (Glacier)

## 📊 Tablas de referencia rápida

### Clases de almacenamiento de S3 (¡crítico para el examen!)
| Clase | Recuperación | Disponibilidad | Duración mínima | Caso de uso | Costo |
|-------|-----------|--------------|--------------|----------|------|
| **Standard** | Instantánea | 99,99 % | Ninguna | Acceso frecuente | $$$$ |
| **Intelligent-Tiering** | Instantánea | 99,9 % | 30 días | Acceso desconocido | $$$ |
| **Standard-IA** | Instantánea | 99,9 % | 30 días | Acceso poco frecuente | $$ |
| **One Zone-IA** | Instantánea | 99,5 % | 30 días | No crítico, poco frecuente | $ |
| **Glacier Instant** | Instantánea | 99,9 % | 90 días | Archivo, acceso instantáneo | $ |
| **Glacier Flexible** | Minutos-horas | 99,99 % | 90 días | Archivo, acceso poco frecuente | $ |
| **Glacier Deep** | 12 horas | 99,99 % | 180 días | Archivo a largo plazo | $ |

**Truco de memoria**: "SISO-GGG" = Standard, Intelligent, Standard-IA, One Zone-IA, Glacier x3

### Tipos de volumen EBS (GISP)
| Tipo | Nombre | IOPS | Rendimiento | Caso de uso | ¿Arranque? |
|------|------|------|------------|----------|-------|
| **gp3** | SSD de uso general | 16.000 | 1.000 MB/s | La mayoría de las cargas de trabajo | ✅ |
| **gp2** | SSD de uso general | 16.000 | 250 MB/s | Uso general heredado | ✅ |
| **io2** | SSD con IOPS aprovisionadas | 64.000+ | 1.000 MB/s | Bases de datos de misión crítica | ✅ |
| **io1** | SSD con IOPS aprovisionadas | 64.000 | 1.000 MB/s | Alto rendimiento heredado | ✅ |
| **st1** | HDD de rendimiento | 500 | 500 MB/s | Big data, registros | ❌ |
| **sc1** | HDD frío | 250 | 250 MB/s | Acceso poco frecuente | ❌ |

**Truco de memoria**: "GP = General Purpose, IO = Input/Output intensive, ST = Streaming Throughput, SC = Slow/Cold"

## 🔥 Temas clave del examen

### 1. Matriz rápida de características de S3
| Característica | Propósito | Escenario de examen |
|---------|---------|---------------|
| **Versionado** | Conservar todas las versiones | Proteger frente a eliminaciones |
| **Cifrado** | Proteger los datos | Requisitos de cumplimiento |
| **MFA Delete** | Exigir MFA para eliminar | Protección de datos críticos |
| **Reglas de ciclo de vida** | Transición/eliminación automática | Optimización de costos |
| **Replicación** | Copiar a otro bucket | DR, cumplimiento |
| **Transfer Acceleration** | Cargas globales rápidas | Usuarios en todo el mundo |
| **Alojamiento estático** | Alojar sitios web | Sitios estáticos sencillos |

### 2. Opciones de cifrado de S3 (SSEC)
```
SSE-S3 (claves administradas por AWS)
└── AWS lo administra todo
└── Cifrado AES-256
└── Opción predeterminada

SSE-KMS (claves administradas por KMS)
└── Más control, registro de auditoría
└── CloudTrail registra el uso de claves
└── Permite configurar políticas de claves

SSE-C (claves proporcionadas por el cliente)
└── Usted administra las claves
└── AWS cifra/descifra
└── Las claves se envían con cada solicitud

Cifrado del lado del cliente
└── Cifrar antes de la carga
└── Usted lo administra todo
```

**Truco de memoria**: SSE-S3 = Simple, SSE-KMS = control de claves, SSE-C = claves del cliente, Client = control total

### 3. EBS frente a EFS frente a Instance Store
| Característica | EBS | EFS | Instance Store |
|---------|-----|-----|----------------|
| **Tipo** | Bloque | Archivo | Bloque |
| **Conexión** | Una instancia* | Varias instancias | Una instancia |
| **AZ** | Una sola AZ | Multi-AZ | Una sola AZ |
| **Persistencia** | Sí | Sí | NO (efímero) |
| **Rendimiento** | Alto | Compartido | Muy alto |
| **Caso de uso** | BD, arranque | Archivos compartidos | Caché, temporal |

*Multi-Attach disponible para io1/io2 en la misma AZ

**Truco de memoria**: "BEI" = Block (EBS), Everyone shares (EFS), Instance-ephemeral (Instance Store)

### 4. Modelo de consistencia de S3
```
✅ CONSISTENCIA FUERTE DE LECTURA TRAS ESCRITURA
└── PUT de objeto nuevo → legible inmediatamente
└── DELETE de objeto → desaparece inmediatamente
└── UPDATE de objeto → refleja inmediatamente la nueva versión

TODAS LAS OPERACIONES: consistentes desde diciembre de 2020
```

## 💡 Escenarios habituales del examen

### Escenario 1: Optimización de costos para datos antiguos
**P**: datos a los que se accede con frecuencia durante los primeros 30 días y raramente después de 90 días
**✅ RESPUESTA**: política de ciclo de vida: Standard → Standard-IA (30 días) → Glacier (90 días)

### Escenario 2: Proteger datos críticos de S3
**P**: evitar la eliminación accidental de archivos críticos
**✅ RESPUESTA**: habilitar versionado + MFA Delete + política de bucket con denegación explícita

### Escenario 3: Compartir archivos entre instancias EC2
**P**: varias instancias EC2 necesitan leer y escribir los mismos archivos
**✅ RESPUESTA**: EFS (no EBS, que solo se monta en una instancia)

### Escenario 4: Rendimiento de volumen para base de datos
**P**: la base de datos necesita 50.000 IOPS
**✅ RESPUESTA**: volumen EBS io2 (hasta 64.000+ IOPS)

### Escenario 5: Cargas globales rápidas a S3
**P**: usuarios de todo el mundo cargan en S3 y necesitan velocidad
**✅ RESPUESTA**: S3 Transfer Acceleration

### Escenario 6: Cumplimiento: conservar 7 años
**P**: requisito normativo de conservar 7 años, con acceso poco frecuente
**✅ RESPUESTA**: S3 Glacier Deep Archive (la opción más barata para largo plazo)

### Escenario 7: Almacenamiento temporal de alta velocidad
**P**: EC2 necesita almacenamiento temporal muy rápido para procesamiento
**✅ RESPUESTA**: Instance Store (efímero, el más rápido)

## 🎓 Consejos para aprender rápido

### Reglas de nombres de bucket de S3
- 3-63 caracteres
- Solo minúsculas
- Sin mayúsculas ni guiones bajos
- Debe empezar por letra o número
- Único a nivel global

### Clave de objeto de S3 = ruta completa
```
Bucket: my-bucket
Key: folder/subfolder/file.txt
URL: https://my-bucket.s3.amazonaws.com/folder/subfolder/file.txt
```

### Datos clave de las instantáneas de EBS
- Copias de seguridad incrementales
- Almacenadas en S3 (administradas por AWS)
- Se pueden copiar entre regiones
- Se puede crear una AMI a partir de una instantánea
- Se pueden cifrar durante la copia
- La primera instantánea es completa; el resto, incremental

### Tipos de replicación de S3
```
CRR (replicación entre regiones)
└── Regiones diferentes
└── Cumplimiento, menor latencia
└── Recuperación de desastres

SRR (replicación en la misma región)
└── Misma región
└── Agregación de registros
└── Sincronización producción/pruebas
```

**Requisitos**: versionado habilitado en ambos buckets

## 📝 Datos rápidos

### Límites de S3
- Tamaño máximo de objeto: **5 TB**
- PUT individual: **5 GB**
- Carga multiparte: obligatoria para > **5 GB**, recomendada para > **100 MB**
- Partes máximas: **10.000**
- Tamaño de parte: **5 MB a 5 GB**

### Datos clave de EBS
- Solo una AZ (se puede crear una instantánea → restaurar en otra AZ)
- Se puede desconectar y volver a conectar (excepto los volúmenes de arranque)
- Se puede redimensionar en caliente
- Instantáneas almacenadas en S3 (multi-AZ)
- Se puede cifrar un volumen sin cifrar existente mediante una instantánea

### Características de EFS
- Multi-AZ de forma predeterminada
- Escala automáticamente (sin aprovisionamiento)
- Pago por uso
- Protocolo NFSv4.1
- Solo Linux
- Miles de conexiones simultáneas

### Comparación rápida de FSx
| Tipo | SO | Protocolo | Caso de uso |
|------|-----|----------|----------|
| **FSx for Windows** | Windows | SMB | Aplicaciones Windows, AD |
| **FSx for Lustre** | Linux | Lustre | HPC, ML, big data |
| **FSx for NetApp ONTAP** | Cualquiera | NFS/SMB | Multiprotocolo |
| **FSx for OpenZFS** | Linux | NFS | Cargas de trabajo Linux |

## 🚀 Repaso maestro de 5 minutos

### Árbol de decisión de almacenamiento
```
1. ¿Qué tipo de datos?
   OBJETOS (archivos, imágenes) → S3
   BLOQUES (SO, BD) → EBS o Instance Store
   ARCHIVOS (compartidos) → EFS o FSx
   
2. Para S3, ¿con qué frecuencia se accede?
   FRECUENTE → S3 Standard
   POCO FRECUENTE → Standard-IA
   ARCHIVO → Glacier
   DESCONOCIDO → Intelligent-Tiering
   
3. Para EBS, ¿qué rendimiento?
   GENERAL → gp3
   IOPS ALTAS → io2
   RENDIMIENTO → st1
   FRÍO → sc1
   
4. Para almacenamiento de archivos, ¿qué SO?
   LINUX → EFS
   WINDOWS → FSx for Windows
   HPC → FSx for Lustre
```

### Ejemplos de reglas de ciclo de vida de S3
```
Transición:
Standard → Standard-IA (30 días)
Standard-IA → Glacier (90 días)
Glacier → Deep Archive (180 días)

Expiración:
Eliminar objetos después de 365 días
Eliminar cargas multiparte incompletas después de 7 días
```

### Errores habituales que evitar
❌ Usar EBS para almacenamiento compartido (use EFS)
❌ Olvidar que EBS es de una sola AZ
❌ No usar políticas de ciclo de vida para ahorrar costos
❌ Elegir la clase de almacenamiento de S3 incorrecta
❌ Olvidar habilitar el versionado antes de la replicación
❌ Usar Standard para datos de acceso poco frecuente
❌ Usar Instance Store para datos persistentes (¡es efímero!)
❌ No cifrar datos sensibles

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)

1. ¿Tamaño máximo de objeto en S3? __
2. ¿Qué tipo de EBS usar para 50.000 IOPS? __
3. ¿EFS funciona con Windows? __
4. ¿Clase de almacenamiento de S3 para patrones de acceso desconocidos? __
5. ¿Puede EBS conectarse a varias instancias? __
6. ¿Qué protocolo usa EFS? __
7. ¿Dónde se almacenan las instantáneas de EBS? __
8. ¿Duración mínima de almacenamiento para Glacier Deep Archive? __

---

### URL prefirmadas de S3
- **Finalidad**: acceso temporal a objetos privados
- **Validez**: configurable (segundos a días)
- **Caso de uso**: descargar archivos privados, cargar en un bucket
- **Ejemplo**: compartir un archivo durante 1 hora sin hacerlo público

### Notificaciones de eventos de S3
**Desencadenantes**:
- Objeto creado (PUT, POST, COPY)
- Objeto eliminado (DELETE)
- Objeto restaurado (desde Glacier)
- Eventos de replicación

**Destinos**:
- Funciones Lambda
- Colas SQS
- Temas SNS
- EventBridge

## 🔒 Capas de seguridad de S3
```
1. Políticas de IAM (permisos de usuario/rol)
2. Políticas de bucket (basadas en recursos)
3. ACL (heredadas, no recomendadas)
4. Cifrado (en reposo)
5. SSL/TLS (en tránsito)
6. Puntos de enlace de VPC (acceso privado)
7. Bloqueo de acceso público (nivel de cuenta)
```

## ⏱️ Siguientes pasos
- Tiempo empleado: ~60-75 min
- Práctica: crear un bucket de S3, reglas de ciclo de vida y un volumen EBS
- Listo para: preguntas de práctica de almacenamiento
- Continuar con: [Módulo 05 - Bases de datos](../05-Database/FAST-LEARN.md)

---

**Respuestas rápidas**: 
1) 5 TB
2) io2 o io1 (SSD con IOPS aprovisionadas)
3) No (solo Linux)
4) S3 Intelligent-Tiering
5) No (excepto Multi-Attach de io1/io2 en la misma AZ)
6) NFSv4.1
7) S3 (administrado por AWS)
8) 180 días

---

> **Nota de revisión:** la tabla asigna 30 días de duración mínima a Intelligent-Tiering, pero la clase no tiene una duración mínima global. Los 30 días corresponden al nivel de acceso poco frecuente (IA) y 90 días al nivel Archive Instant Access; el README y Ultra-Fast indican «None»/«Ninguno».

> **Nota de revisión:** la excepción de los volúmenes de arranque se refiere a la instancia en ejecución. Un volumen de arranque se puede desconectar y volver a conectar cuando la instancia está detenida.
