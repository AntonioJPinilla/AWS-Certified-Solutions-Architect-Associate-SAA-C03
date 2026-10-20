# ⚡ Aprendizaje rápido - Migración y transferencia

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)

> **Tiempo para completar**: 40-50 minutos | **Peso en el examen**: ~8-12 %

## 🎯 Conceptos imprescindibles (5 minutos)

### Selector de servicios de migración (SDASMAD)
```
¿BASE DE DATOS? → DMS (Database Migration Service)
¿SERVIDORES? → Application Discovery Service, SMS
¿GRANDES VOLÚMENES DE DATOS? → Snowball, Snowmobile, DataSync
¿ALMACENAMIENTO? → Storage Gateway, Transfer Family
¿APLICACIONES? → Application Migration Service (MGN)
```

**Truco mnemotécnico**: "Snow Delivers, DMS Migrates, DataSync Syncs, Storage Gateway Gates" (Snow entrega, DMS migra, DataSync sincroniza, Storage Gateway hace de puerta)

## 📊 Tablas de referencia rápida

### Snow Family (transferencia física de datos)
| Dispositivo | Capacidad | Caso de uso | Velocidad de transferencia |
|--------|----------|----------|----------------|
| **Snowcone** | 8 TB | Computación en el borde, transferencias pequeñas | Portátil (cabe en una mochila) |
| **Snowball Edge Storage** | 80 TB | Migraciones grandes, almacenamiento en el borde | Escala de petabytes |
| **Snowball Edge Compute** | 42 TB + GPU | ML, procesamiento en el borde | Cómputo + almacenamiento |
| **Snowmobile** | 100 PB | Migraciones a escala de exabytes | Camión (¡literalmente!) |

**Decisión**: Internet < 1 semana → transferencia directa; en caso contrario → dispositivo Snow

### Matriz de servicios de migración
| Servicio | Qué migra | Dirección | Caso de uso |
|---------|------------------|-----------|----------|
| **DMS** | Bases de datos | Cualquiera ↔ AWS | Bases de datos homogéneas o heterogéneas |
| **DataSync** | Archivos | Local ↔ AWS | NFS/SMB a S3/EFS/FSx |
| **Transfer Family** | Archivos por SFTP/FTP | Internet → S3/EFS | Cargas SFTP a la nube |
| **Storage Gateway** | Almacenamiento híbrido | Local ↔ S3 | Almacenamiento híbrido en la nube |
| **MGN** | Servidores/VM | Local → EC2 | Migración lift-and-shift |

## 🔥 Temas frecuentes del examen

### 1. AWS DMS (Database Migration Service)
```
CAPACIDADES:
├── Homogénea (Oracle → Oracle)
├── Heterogénea (Oracle → PostgreSQL)
│   └── Requiere SCT (Schema Conversion Tool)
├── Migración puntual
├── Replicación continua (CDC - Change Data Capture)
└── Migración + replicación continua

ORÍGENES (20+):
├── Bases de datos locales
├── Instancias EC2
├── RDS
├── S3
└── Azure SQL, MongoDB, etc.

DESTINOS:
├── RDS, Aurora
├── Redshift
├── DynamoDB
├── S3
├── Elasticsearch
└── Kinesis, DocumentDB

CONSEJO DE EXAMEN: migración con cero tiempo de inactividad
└── La base de datos de origen permanece en línea durante la migración
```

### 2. Snow Family en profundidad
```
SNOWCONE (el más pequeño)
├── 8 TB (HDD) o 14 TB (SSD)
├── 4 GB de memoria, 2 vCPU
├── Alimentación por USB-C (muy portátil)
├── Agente de DataSync preinstalado
└── Uso: IoT, datos de drones, ubicaciones remotas

SNOWBALL EDGE (mediano)
├── Storage Optimized: 80 TB
├── Compute Optimized: 42 TB + GPU
├── Se pueden agrupar hasta 15 nodos
├── EC2/Lambda en el borde
└── Uso: migraciones de centros de datos, procesamiento en el borde

SNOWMOBILE (masivo)
├── Capacidad de 100 PB
├── Contenedor de transporte reforzado
├── Seguimiento GPS, videovigilancia
├── Equipo de seguridad dedicado
└── Uso: escala de exabytes, cierre de centros de datos
```

**Cálculo del tiempo de transferencia**: 
- 100 TB a 100 Mbps = ~100 días
- Lo mismo con Snowball = ~1 semana (incluido el envío)

### 3. Tipos de AWS Storage Gateway
| Tipo | Interfaz | Caso de uso | Caché local |
|------|-----------|----------|-------------|
| **File Gateway** | NFS/SMB | Almacenamiento de archivos en S3 | Sí |
| **Volume Gateway** | iSCSI | Almacenamiento en bloques | Sí |
| **Tape Gateway** | iSCSI VTL | Copias de seguridad (sustitución de cintas) | Sí |

```
FILE GATEWAY
├── Archivos almacenados como objetos en S3
├── Protocolos SMB/NFS
├── Caché local para acceso frecuente
├── Políticas de ciclo de vida a Glacier
└── Uso: copia de seguridad de recursos compartidos en la nube

VOLUME GATEWAY (2 modos)
├── Volúmenes en caché: principal en S3, caché local
└── Volúmenes almacenados: principal local, copia de seguridad en S3

TAPE GATEWAY
├── Biblioteca de cintas virtual (VTL)
├── Se integra con software de copia de seguridad
├── Cintas archivadas en Glacier
└── Uso: sustituir cintas físicas
```

### 4. AWS DataSync
```
QUÉ ES: servicio automatizado de transferencia de datos
PROTOCOLOS: NFS, SMB
DESTINOS: S3, EFS, FSx

CARACTERÍSTICAS:
├── Cifrado automático (en tránsito)
├── Validación de datos y comprobaciones de integridad
├── Limitación del ancho de banda
├── Programación de transferencias
├── Hasta 10 Gbps
└── Transferencias incrementales

AGENTE: necesario en las instalaciones
USOS: migración puntual o sincronización programada

FRENTE A STORAGE GATEWAY:
├── DataSync: transferencias puntuales o programadas
└── Storage Gateway: almacenamiento híbrido continuo
```

## 💡 Escenarios habituales del examen

### Escenario 1: migrar Oracle a PostgreSQL
**P**: migrar una base de datos Oracle a RDS PostgreSQL con el mínimo tiempo de inactividad
**✅ RESPUESTA**: DMS + SCT (Schema Conversion Tool) para migraciones heterogéneas

### Escenario 2: transferir 80 TB con Internet lenta
**P**: transferir 80 TB de datos con Internet de 100 Mbps (llevaría meses)
**✅ RESPUESTA**: AWS Snowball Edge (1 semana, incluido el envío)

### Escenario 3: sincronización continua de archivos a S3
**P**: un servidor de archivos local debe sincronizarse continuamente con S3
**✅ RESPUESTA**: AWS Storage Gateway (modo File Gateway)

### Escenario 4: carga por SFTP a S3
**P**: terceros cargan archivos por SFTP y deben terminar en S3
**✅ RESPUESTA**: AWS Transfer Family (SFTP, FTPS, FTP a S3)

### Escenario 5: migración puntual de NFS
**P**: migrar 10 TB de un recurso compartido NFS a EFS, una sola vez
**✅ RESPUESTA**: AWS DataSync

### Escenario 6: migración de un centro de datos completo
**P**: migrar 500 servidores locales a AWS
**✅ RESPUESTA**: AWS Application Migration Service (MGN)

### Escenario 7: base de datos con replicación continua
**P**: MySQL local con necesidad de replicación continua a RDS
**✅ RESPUESTA**: DMS con CDC (Change Data Capture)

### Escenario 8: transferencia a escala de exabytes
**P**: migrar 10 EB (exabytes) de datos
**✅ RESPUESTA**: AWS Snowmobile (100 PB cada uno; se necesitan ~100)

## 🎓 Consejos de aprendizaje rápido

### Instancia de replicación de DMS
```
QUÉ ES: instancia EC2 que ejecuta el software de DMS
TAMAÑO: elegir según el volumen de datos y la complejidad
MULTI-AZ: opcional (para alta disponibilidad)

TIPOS DE MIGRACIÓN:
├── Carga completa (puntual)
├── Carga completa + CDC (continua)
└── Solo CDC (replicar cambios)
```

### Schema Conversion Tool (SCT)
```
CUÁNDO SE NECESITA: migraciones heterogéneas
├── Oracle → PostgreSQL ✅
├── SQL Server → MySQL ✅
├── Oracle → Aurora ✅
└── MySQL → MySQL ❌ (no se necesita)

CAPACIDADES:
├── Convierte el esquema
├── Convierte procedimientos almacenados
├── Convierte vistas
├── Informe de evaluación (compatibilidad)
└── Sugiere alternativas nativas de la nube
```

### Decisión sobre Transfer Acceleration
```
Cuándo usar cada opción:

DIRECT CONNECT:
✅ Ancho de banda dedicado y constante
✅ 1-100 Gbps
✅ Conexión privada
❌ Semanas o meses de configuración
❌ Costoso

SNOWBALL:
✅ Más de 10 TB de datos
✅ Internet deficiente
✅ Migración puntual
❌ Tiempo de envío (días)

DATASYNC:
✅ Transferencias programadas
✅ Orígenes NFS/SMB
✅ Automatizado
❌ Limitado a 10 Gbps

TRANSFER FAMILY:
✅ Se necesita el protocolo SFTP/FTP
✅ Usuarios externos que cargan archivos
❌ Mayor costo
```

## 📝 Datos rápidos

### Comparación de Snow Family
```
ELEGIR SNOWCONE SI:
├── < 8-14 TB
├── Se necesita extrema portabilidad
├── Computación en el borde (IoT)
└── Entornos hostiles

ELEGIR SNOWBALL SI:
├── 10 TB - 10 PB
├── Se necesita agrupación en clúster
├── Cómputo en el borde (EC2/Lambda)
└── Migración estándar de centros de datos

ELEGIR SNOWMOBILE SI:
├── > 10 PB
├── Centro de datos completo
└── No importa que llegue un camión
```

### Application Migration Service (MGN)
```
ANTES: CloudEndure Migration

PROCESO:
1. Instalar el agente en los servidores de origen
2. Comienza la replicación continua
3. Probar en AWS (sin interrupciones)
4. Conmutar cuando esté listo
5. Apagar los servidores de origen

CARACTERÍSTICAS:
├── Replicación a nivel de bloque
├── Tiempo de inactividad mínimo (minutos)
├── Amplio soporte de sistemas operativos
├── Conversión automatizada
└── Gratis (se paga solo por los recursos de AWS)

FRENTE A SERVER MIGRATION SERVICE (SMS):
└── MGN es más reciente y recomendado (SMS está obsoleto)
```

### Características de Transfer Family
```
PROTOCOLOS:
├── SFTP (SSH File Transfer Protocol)
├── FTPS (FTP over SSL)
└── FTP (File Transfer Protocol)

AUTENTICACIÓN:
├── Usuarios gestionados por el servicio
├── Proveedor de identidad personalizado (Lambda)
└── Active Directory/LDAP

DESTINOS:
├── Amazon S3
└── Amazon EFS

CASOS DE USO:
├── Cargas de archivos de terceros
├── Sustituir servidores SFTP locales
└── Transferencia segura de archivos a la nube
```

## 🚀 Repaso maestro de 5 minutos

### Árbol de decisión de migración
```
1. ¿Qué estás migrando?
   BASE DE DATOS → DMS (+ SCT si es necesario)
   ARCHIVOS → DataSync o Storage Gateway
   SERVIDORES → Application Migration Service
   GRANDES VOLÚMENES DE DATOS → Snow Family
   
2. Para bases de datos, ¿mismo motor?
   SÍ → solo DMS
   NO → DMS + SCT
   
3. Para transferencia de datos, ¿cuánto?
   < 10 TB + buen Internet → carga directa/DataSync
   10 TB - 10 PB + Internet lenta → Snowball
   > 10 PB → Snowmobile
   
4. ¿Se necesita sincronización continua?
   SÍ → Storage Gateway o DMS (CDC)
   NO → DataSync o Snow Family
```

### Patrones de migración habituales
```
1. MIGRACIÓN DE BASE DE DATOS (cero tiempo de inactividad)
   Base de datos local → DMS (CDC) → RDS → conmutación
   
2. LIFT-AND-SHIFT (servidores)
   Servidores locales → MGN → EC2
   
3. RECURSO COMPARTIDO DE ARCHIVOS A LA NUBE
   NFS local → DataSync → EFS → conmutación
   
4. TRANSFERENCIA DE GRANDES VOLÚMENES DE DATOS
   Centro de datos → Snowball → S3 → procesamiento
   
5. ALMACENAMIENTO HÍBRIDO
   Aplicaciones locales ←→ Storage Gateway ←→ S3
```

### Buenas prácticas de DMS
✅ Usar Multi-AZ en producción
✅ Habilitar el registro en CloudWatch
✅ Probar con la validación habilitada
✅ Usar CDC para minimizar el tiempo de inactividad
✅ Dimensionar la instancia de replicación adecuadamente
✅ Usar la evaluación de SCT antes de migrar
✅ Migrar a Aurora cuando sea posible (mejor rendimiento)

### Errores comunes que hay que evitar
❌ Usar Internet para transferencias masivas de datos (usar Snow)
❌ No probar la migración de DMS antes de la conmutación
❌ Olvidar SCT para migraciones heterogéneas
❌ Elegir el dispositivo Snow equivocado para el tamaño de los datos
❌ No considerar el ancho de banda para calcular el tiempo de transferencia
❌ Usar SMS, que está obsoleto (usar MGN)
❌ No habilitar la validación en DMS
❌ Subestimar el tamaño de la instancia de replicación

## 🎯 Práctica rápida para el examen

**Preguntas rápidas** (respuestas al final)

1. ¿Herramienta para migraciones de bases de datos heterogéneas? __
2. ¿Capacidad de almacenamiento de Snowball Edge? __
3. ¿Servicio para migrar NFS a EFS? __
4. ¿Puede DMS realizar replicación continua? __
5. ¿Capacidad de Snowmobile? __
6. ¿Qué protocolos admite Transfer Family? __
7. ¿Tipo de Storage Gateway para almacenamiento de archivos? __
8. ¿Se necesita SCT para MySQL a MySQL? __

---

### Cronologías de migración
```
FASE DE PLANIFICACIÓN:
├── Descubrimiento (Application Discovery Service)
├── Cálculo del TCO (AWS Pricing Calculator)
├── Estrategia de migración (6 R)
└── Prueba de concepto

6 R DE LA MIGRACIÓN:
├── Rehost (lift-and-shift) - MGN
├── Replatform (lift-tinker-shift) - Alguna optimización
├── Repurchase (SaaS) - Producto nuevo
├── Refactor (re-architect) - Nativo de la nube
├── Retire (apagar) - Retirar
└── Retain (mantener local) - No está listo
```

### Application Discovery Service
```
TIPOS:
├── Sin agente (VMware vCenter)
│   └── Inventario de VM, configuración, rendimiento
└── Basado en agente (cualquier servidor)
    └── Dependencias detalladas, rendimiento

SALIDAS:
├── Inventario de servidores
├── Dependencias de aplicaciones
├── Datos de rendimiento
└── Datos para planificar la migración

SE INTEGRA CON:
├── AWS Migration Hub
├── Athena (consultar datos)
└── S3 (exportar datos)
```

## ⏱️ Próximos pasos
- Tiempo dedicado: ~40-50 min
- Práctica: comprender DMS y la selección de dispositivos Snow
- Listo para: preguntas de práctica de Migración
- Continuar con: [Módulo 11 - Analítica](../11-Analytics/FAST-LEARN.md)

---

**Respuestas rápidas**: 
1) SCT (Schema Conversion Tool) + DMS
2) 80 TB (Storage Optimized)
3) AWS DataSync
4) Sí (CDC - Change Data Capture)
5) 100 PB
6) SFTP, FTPS, FTP
7) File Gateway
8) No (mismo motor = homogénea)

---

> **Nota de revisión:** DMS no garantiza cero tiempo de inactividad; permite migraciones con tiempo de inactividad mínimo, especialmente al combinar carga completa y CDC. La fuente presenta «cero tiempo de inactividad» como consejo de examen.
