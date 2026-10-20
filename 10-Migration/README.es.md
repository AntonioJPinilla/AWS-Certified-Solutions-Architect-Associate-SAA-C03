# Módulo 10: Servicios de migración y transferencia

> 🌐 **Idioma:** Español | [English version](README.md)

## Descripción general
AWS ofrece un conjunto completo de servicios para migrar aplicaciones, bases de datos y datos a la nube. Este módulo abarca estrategias de migración, herramientas y buenas prácticas para trasladar cargas de trabajo a AWS.

## Objetivos de aprendizaje
- Comprender las 6 R de la estrategia de migración
- Usar AWS DataSync para la transferencia de datos
- Migrar bases de datos con AWS Database Migration Service (DMS)
- Realizar un seguimiento de las migraciones con AWS Migration Hub
- Planificar y ejecutar migraciones a la nube de forma eficaz

---

## 1. Estrategias de migración (6 R)

### Las 6 R de la migración

1. **Rehost (Lift and Shift)**
   - Trasladar las aplicaciones tal cual a AWS
   - El enfoque de migración más rápido
   - Usar AWS Application Migration Service (MGN)
   - Ejemplo: mover aplicaciones basadas en VM a EC2

2. **Replatform (Lift, Tinker, and Shift)**
   - Realizar algunas optimizaciones para la nube
   - Sin cambios en la arquitectura principal
   - Ejemplo: migrar una base de datos a RDS en lugar de EC2

3. **Repurchase (Drop and Shop)**
   - Cambiar a un producto diferente (normalmente SaaS)
   - Ejemplo: migrar el CRM a Salesforce

4. **Refactor/Re-architect**
   - Replantear la arquitectura de la aplicación
   - Usar características nativas de la nube
   - Ejemplo: pasar de un monolito a microservicios en ECS/Lambda

5. **Retire**
   - Identificar recursos de TI que ya no son útiles
   - Apagar aplicaciones innecesarias
   - Reducir costos y complejidad

6. **Retain (Revisit)**
   - Mantener las aplicaciones en el entorno de origen
   - Aplicaciones que no están listas para migrar
   - Planificar la migración para más adelante

---

## 2. AWS DataSync

### ¿Qué es AWS DataSync?
- **Servicio automatizado de transferencia de datos**
- Mover datos entre el almacenamiento local y AWS
- Transferir datos entre servicios de almacenamiento de AWS
- Migración de datos segura, rápida y sencilla

### Características clave
- **Rápido**: hasta 10 veces más rápido que las herramientas de código abierto
- **Automatizado**: gestiona la transferencia, el cifrado y la validación de datos
- **Seguro**: cifrado en tránsito con TLS
- **Rentable**: se paga solo por los datos copiados

### Arquitectura de DataSync

```
┌─────────────────────┐         ┌──────────────────┐         ┌─────────────────┐
│  En las             │         │   AWS DataSync   │         │  Almacenamiento │
│  instalaciones      │         │                  │         │  de AWS         │
│                     │         │                  │         │                 │
│  - NFS              │◄───────►│  - Agente        │◄───────►│  - S3           │
│  - SMB              │         │  - Tarea         │         │  - EFS          │
│  - HDFS             │         │  - Programación  │         │  - FSx          │
└─────────────────────┘         └──────────────────┘         └─────────────────┘
```

### Casos de uso
1. **Migración de datos**: mover datos locales a AWS
2. **Replicación de datos**: replicar datos para copias de seguridad o DR
3. **Flujos de procesamiento de datos**: transferir datos para su procesamiento
4. **Archivar datos fríos**: mover datos de acceso poco frecuente a S3 Glacier

### Sistemas de almacenamiento compatibles

**Ubicaciones de origen:**
- Recursos compartidos NFS (Network File System)
- Recursos compartidos SMB (Server Message Block)
- HDFS (Hadoop Distributed File System)
- Almacenamiento de objetos autogestionado
- AWS Snowcone
- Amazon S3
- Amazon EFS
- Amazon FSx for Windows File Server
- Amazon FSx for Lustre
- Amazon FSx for OpenZFS
- Amazon FSx for NetApp ONTAP

**Ubicaciones de destino:**
- Amazon S3 (todas las clases de almacenamiento)
- Amazon EFS
- Amazon FSx for Windows File Server
- Amazon FSx for Lustre
- Amazon FSx for OpenZFS
- Amazon FSx for NetApp ONTAP

### Agente de DataSync
- **Máquina virtual** implementada en las instalaciones o en la nube
- Se conecta al sistema de almacenamiento
- Se comunica con el servicio AWS DataSync
- Se descarga desde la consola de AWS como imagen de VMware, Hyper-V o KVM

### Creación de una tarea de DataSync

**Paso 1: Implementar el agente**
```bash
# Agent installed on-premises as VM
# Agent activated through AWS Console
```

**Paso 2: Configurar el origen y el destino**
- Ubicación de origen: servidor NFS/SMB local
- Ubicación de destino: S3, EFS, FSx

**Paso 3: Configurar los ajustes de la tarea**
- Opciones de verificación de datos
- Limitación del ancho de banda
- Filtrado (patrones de inclusión y exclusión)
- Programación

**Paso 4: Ejecutar y monitorizar**
- Ejecutar la tarea manualmente o según una programación
- Monitorizar el progreso en CloudWatch

### Características de DataSync

**Verificación de integridad de datos:**
- Comprueba la coherencia de los datos en el origen y el destino
- Verifica los datos después de la transferencia

**Gestión del ancho de banda:**
- Limitar el ancho de banda para reducir el impacto en la red
- Configurar límites por tarea

**Filtrado:**
```bash
# Include only specific file patterns
Include: *.log, *.txt

# Exclude directories
Exclude: /temp/*, /cache/*
```

**Programación:**
- Programaciones por hora, diarias, semanales o personalizadas
- Transferencias recurrentes automatizadas

### Precios
- **Por GB transferido**: 0,0125 USD por GB
- Sin cargos iniciales ni licencias de software
- Sin cargo por la transferencia de datos dentro de la misma región de AWS

### Consejos para el examen
✅ **DataSync frente a Snow Family**
   - DataSync: para transferencias continuas o periódicas por red
   - Snow Family: para migraciones grandes puntuales o con ancho de banda limitado

✅ **DataSync frente a S3 Transfer Acceleration**
   - DataSync: para sistemas de archivos (NFS, SMB) a AWS
   - S3 Transfer Acceleration: para cargas directas a S3

✅ **DataSync frente a Storage Gateway**
   - DataSync: migración y transferencia de datos
   - Storage Gateway: almacenamiento híbrido con caché local

---

## 3. AWS Database Migration Service (DMS)

### ¿Qué es AWS DMS?
- **Servicio administrado de migración de bases de datos**
- Migrar bases de datos a AWS de forma rápida y segura
- La base de datos de origen sigue operativa durante la migración
- Admite migraciones homogéneas y heterogéneas

### Características clave
- **Tiempo de inactividad mínimo**: la base de datos de origen sigue operativa
- **Replicación continua de datos**: mantener las bases de datos sincronizadas
- **Amplio soporte de bases de datos**: más de 20 motores de bases de datos
- **Bajo costo**: se paga solo por los recursos de cálculo y el almacenamiento de registros

### Arquitectura de DMS

```
┌─────────────────────────────────────────────────────────────┐
│                     Proceso de AWS DMS                      │
│                                                             │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────┐ │
│  │   Base de    │─────►│  Instancia   │─────►│  Base de │ │
│  │   datos de   │      │    de        │      │   datos  │ │
│  │   origen     │      │ replicación  │      │  destino │ │
│  │              │      │   (EC2)      │      │          │ │
│  └──────────────┘      └──────────────┘      └──────────┘ │
│                              │                             │
│                              ▼                             │
│                        ┌──────────┐                        │
│                        │ Tarea de │                        │
│                        │   DMS    │                        │
│                        └──────────┘                        │
└─────────────────────────────────────────────────────────────┘
```

### Tipos de migración

**1. Migración homogénea**
- Mismo motor de base de datos (Oracle → Oracle)
- El origen y el destino son del mismo tipo
- Migración sencilla de esquema y datos

**2. Migración heterogénea**
- Motores de base de datos diferentes (Oracle → PostgreSQL)
- Requiere AWS Schema Conversion Tool (SCT)
- Más compleja; necesita conversión de esquema

### Bases de datos compatibles

**Bases de datos de origen:**
- Oracle
- Microsoft SQL Server
- MySQL
- MariaDB
- PostgreSQL
- MongoDB
- SAP ASE
- IBM Db2
- Azure SQL Database
- Amazon RDS
- Amazon Aurora
- Amazon S3
- Amazon DocumentDB

**Bases de datos de destino:**
- Oracle
- Microsoft SQL Server
- MySQL
- MariaDB
- PostgreSQL
- Amazon RDS
- Amazon Aurora
- Amazon Redshift
- Amazon DynamoDB
- Amazon S3
- Amazon OpenSearch Service
- Amazon Kinesis Data Streams
- Amazon DocumentDB
- Amazon Neptune
- Redis

### Componentes de DMS

**1. Instancia de replicación**
- Instancia EC2 que ejecuta las tareas de DMS
- Realiza la migración de datos propiamente dicha
- El tamaño depende de la carga de trabajo y el volumen de datos

**2. Puntos de conexión**
- Punto de conexión de origen: conexión con la base de datos de origen
- Punto de conexión de destino: conexión con la base de datos de destino
- Configurar los detalles de conexión y las credenciales

**3. Tareas de replicación**
- Definen qué tablas migrar
- Configuran el tipo de migración
- Establecen reglas de transformación

### Tipos de tareas de migración

**1. Carga completa (migrar los datos existentes)**
- Migración puntual de todos los datos
- Toma una instantánea de la base de datos de origen y la carga en el destino
- Adecuada para datos estáticos o para la carga inicial

**2. CDC (Change Data Capture)**
- Replicar los cambios continuos
- Captura los cambios posteriores a la carga completa
- Mantiene sincronizados el origen y el destino

**3. Carga completa + CDC**
- Carga completa inicial seguida de replicación continua
- Patrón de migración más habitual
- Minimiza el tiempo de inactividad

### AWS Schema Conversion Tool (SCT)

**Propósito:**
- Convertir el esquema de una base de datos de un motor a otro
- Gestionar migraciones heterogéneas
- Convertir procedimientos almacenados, funciones y vistas

**Casos de uso:**
- Oracle → PostgreSQL
- SQL Server → MySQL
- Oracle → Amazon Aurora

**Proceso:**
```
1. Conectarse a la base de datos de origen
2. Analizar y evaluar la compatibilidad
3. Convertir el esquema automáticamente
4. Corregir manualmente el código incompatible
5. Aplicar el esquema a la base de datos de destino
6. Usar DMS para la migración de datos
```

**Informe de evaluación:**
- Identifica lo que se puede convertir automáticamente
- Destaca los cambios manuales necesarios
- Proporciona estimaciones de complejidad

### Configuración de tareas de DMS

**Asignaciones de tablas:**
```json
{
  "rules": [
    {
      "rule-type": "selection",
      "rule-id": "1",
      "rule-name": "include-all-tables",
      "object-locator": {
        "schema-name": "myschema",
        "table-name": "%"
      },
      "rule-action": "include"
    }
  ]
}
```

**Reglas de transformación:**
```json
{
  "rule-type": "transformation",
  "rule-id": "2",
  "rule-name": "rename-schema",
  "rule-action": "rename",
  "rule-target": "schema",
  "object-locator": {
    "schema-name": "myschema"
  },
  "value": "newschema"
}
```

### Implementación Multi-AZ
- Alta disponibilidad para la instancia de replicación
- Conmutación por error automática
- Replicación síncrona con la instancia en espera
- Se usa en migraciones de producción

### Monitorización de DMS
- **Métricas de CloudWatch**: CPU, memoria, uso de disco
- **Registros de tareas**: registros detallados de la migración
- **Estadísticas de tablas**: recuentos de filas, errores
- **Validación**: comparar los datos de origen y destino

### Buenas prácticas

1. **Dimensionar correctamente la instancia de replicación**
   - Instancias T3 para pruebas
   - Instancias C5 para migraciones de producción
   - Instancias R5 para tablas grandes

2. **Usar Multi-AZ en producción**
   - Alta disponibilidad
   - Tiempo de inactividad mínimo

3. **Habilitar la validación**
   - Verificar la integridad de los datos
   - Detectar discrepancias

4. **Optimizar el rendimiento**
   - Usar carga paralela para tablas grandes
   - Aplicación por lotes para mejorar el caudal
   - Optimización de LOB (objetos grandes)

5. **Probar antes de producción**
   - Ejecutar migraciones de prueba
   - Validar datos y rendimiento
   - Planificar la estrategia de conmutación

### Precios
- **Instancia de replicación**: precio por hora según el tipo de instancia
- **Almacenamiento**: 0,115 USD por GB-mes para registros de cambios
- **Transferencia de datos**: tarifas estándar de transferencia de datos

### Consejos para el examen
✅ **DMS para replicación continua**: replicación continua de datos con CDC

✅ **SCT para migraciones heterogéneas**: los motores de bases de datos diferentes requieren Schema Conversion Tool

✅ **Multi-AZ para producción**: alta disponibilidad para migraciones críticas

✅ **Snowball + DMS**: usar Snowball Edge para la carga inicial de datos grandes y después DMS para CDC

---

## 4. AWS Migration Hub

### ¿Qué es AWS Migration Hub?
- **Punto único para realizar un seguimiento de las migraciones**
- Panel de control centralizado del progreso de la migración
- Se integra con herramientas de migración de AWS y de socios
- Servicio gratuito (se paga solo por las herramientas subyacentes)

### Características clave
- **Seguimiento de migraciones de aplicaciones**: monitorizar servidores y bases de datos
- **Visualizar el progreso**: vista unificada entre herramientas
- **Integración**: funciona con CloudEndure, DMS y Server Migration Service
- **Agrupación**: organizar servidores en aplicaciones

### Arquitectura de Migration Hub

```
┌──────────────────────────────────────────────────────────────┐
│              Consola de AWS Migration Hub                    │
│                                                              │
│  ┌────────────┐  ┌────────────┐  ┌─────────────────────┐   │
│  │ Agrupación │  │ Descubri-  │  │ Panel de estado     │   │
│  │    de      │  │ miento de  │  │ de la migración     │   │
│  │ aplicaciones│ │ servidores │  │                     │   │
│  └────────────┘  └────────────┘  └─────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
           │                 │                    │
           ▼                 ▼                    ▼
    ┌────────────┐    ┌─────────────┐    ┌──────────────┐
    │    DMS     │    │   Server    │    │  CloudEndure │
    │            │    │  Migration  │    │   Migration  │
    └────────────┘    │   Service   │    └──────────────┘
                      └─────────────┘
```

### Componentes principales

**1. Descubrimiento de aplicaciones**
- Descubrir servidores locales
- Comprender las dependencias
- Agrupar servidores en aplicaciones

**2. Integración con herramientas de migración**
- AWS Application Migration Service (MGN)
- AWS Database Migration Service (DMS)
- AWS Server Migration Service (SMS)
- Herramientas de socios (CloudEndure, ATADATA, etc.)

**3. Seguimiento de migraciones**
- Estado de la migración a nivel de servidor
- Estado de la migración a nivel de aplicación
- Cronología y seguimiento del progreso

### AWS Application Discovery Service

**Propósito:**
- Planificar migraciones recopilando datos sobre la infraestructura local
- Descubrir servidores, VM y aplicaciones

**Tipos de descubrimiento:**

**Descubrimiento sin agente (VMware vCenter)**
- Información de las VM (CPU, memoria, disco)
- No requiere instalar software
- Limitado a entornos VMware

**Descubrimiento basado en agente**
- Información detallada (procesos, conexiones de red)
- Instalar AWS Discovery Agent en los servidores
- Funciona en servidores físicos y virtuales

**Datos de descubrimiento recopilados:**
- Especificaciones del servidor (CPU, memoria, disco)
- Dependencias y conexiones de red
- Procesos en ejecución y datos de rendimiento
- Utilización de recursos a lo largo del tiempo

### Migration Hub Strategy Recommendations

**Propósito:**
- Recomendaciones automatizadas de estrategia de migración
- Analizar el portfolio de aplicaciones
- Recomendar la estrategia óptima de las 6 R

**Características:**
- Evaluar la preparación de las aplicaciones para migrar
- Recomendar patrones de migración (rehost, replatform, etc.)
- Estimar el esfuerzo y el costo de la migración
- Priorizar las aplicaciones para la migración

### Configuración de Migration Hub

**Paso 1: Elegir la región principal**
- Seleccionar una única región principal para Migration Hub
- Todos los datos de migración se almacenan en esa región

**Paso 2: Conectar las herramientas de migración**
- Autorizar las herramientas para enviar datos a Migration Hub
- Configurar DMS, MGN o SMS

**Paso 3: Agrupar aplicaciones**
- Crear grupos de aplicaciones
- Añadir servidores y bases de datos a los grupos

**Paso 4: Seguir el progreso**
- Monitorizar el estado de la migración
- Ver las actualizaciones de las herramientas integradas

### Agrupación de aplicaciones

**¿Por qué agrupar aplicaciones?**
- Seguir los recursos relacionados en conjunto
- Comprender las dependencias entre aplicaciones
- Coordinar la migración de aplicaciones completas

**Ejemplo de grupo de aplicaciones:**
```
Aplicación: sitio web de comercio electrónico
├── Servidor web (3 instancias)
├── Servidor de aplicaciones (2 instancias)
├── Servidor de base de datos (MySQL)
└── Servidor de caché (Redis)
```

### Seguimiento del estado de la migración

**Estado del servidor:**
- No iniciado
- En curso
- Completado
- Fallido

**Fases de la migración:**
1. **Descubrimiento**: identificar y evaluar servidores
2. **Planificación**: agrupar y planificar las migraciones
3. **Migración**: ejecutar con las herramientas adecuadas
4. **Validación**: verificar que la migración se ha realizado correctamente

### AWS Server Migration Service (SMS): legado

**Nota:** está siendo sustituido por AWS Application Migration Service (MGN)

**Características:**
- Automatizar la migración de VM a AWS
- Replicación incremental
- Programar ventanas de migración
- Tiempo de inactividad mínimo

### AWS Application Migration Service (MGN)

**Propósito:**
- Migración lift-and-shift (rehost)
- Sustituye a CloudEndure y SMS
- Conversión automatizada de infraestructura

**Cómo funciona:**
```
1. Instalar AWS Replication Agent en los servidores de origen
2. Replicación continua a nivel de bloque hacia AWS
3. Lanzar instancias de prueba para validar
4. Conmutar a las instancias de producción
5. Retirar los servidores de origen
```

**Características clave:**
- Replicación continua de datos
- Pruebas sin interrupciones
- Recuperación a un punto en el tiempo
- Orquestación automatizada

**Casos de uso:**
- Migraciones lift-and-shift a gran escala
- Recuperación ante desastres
- Pruebas y desarrollo en la nube

### Integración con otros servicios de AWS

**AWS CloudFormation:**
- Infraestructura como código para los recursos migrados
- Despliegue basado en plantillas

**AWS Systems Manager:**
- Gestionar las instancias migradas
- Gestión de parches y automatización

**Amazon CloudWatch:**
- Monitorizar el rendimiento de la migración
- Configurar alarmas para las tareas de migración

### Buenas prácticas

1. **Comenzar por el descubrimiento**
   - Usar Application Discovery Service
   - Comprender las dependencias antes de migrar

2. **Agrupar los recursos relacionados**
   - Crear grupos de aplicaciones
   - Migrar aplicaciones completas juntas

3. **Elegir la herramienta de migración adecuada**
   - DMS para bases de datos
   - MGN para servidores (lift-and-shift)
   - DataSync para sistemas de archivos

4. **Probar antes de la conmutación**
   - Validar en un entorno de pruebas
   - Probar el rendimiento
   - Probar la funcionalidad de la aplicación

5. **Monitorizar el progreso**
   - Usar el panel de control de Migration Hub
   - Seguir el porcentaje de finalización
   - Resolver los problemas con rapidez

### Precios de Migration Hub
- **Servicio gratuito**
- Se paga solo por las herramientas de migración subyacentes
- Sin cargo adicional por el seguimiento y la monitorización

### Consejos para el examen
✅ **Seguimiento centralizado**: Migration Hub proporciona un único panel para todas las migraciones

✅ **Application Discovery Service**: descubrir servidores y dependencias antes de migrar

✅ **Integración**: funciona con DMS, MGN y herramientas de socios

✅ **Agrupación de aplicaciones**: agrupar servidores y bases de datos por aplicación

✅ **Strategy Recommendations**: recomendaciones automatizadas para la estrategia de migración de las 6 R

---

## 5. Otros servicios de migración

### AWS Transfer Family
- **Servicio administrado de transferencia de archivos**
- Admite protocolos SFTP, FTPS, FTP y AS2
- Transferir archivos directamente a S3 o EFS
- Sin gestión de infraestructura

**Casos de uso:**
- Sustituir sistemas heredados de transferencia de archivos
- Compartir archivos con socios
- Ingesta en lagos de datos

### AWS Snow Family

**AWS Snowcone**
- Dispositivo pequeño y portátil de computación en el borde y transferencia de datos
- 8 TB de almacenamiento utilizable
- Se usa para computación en el borde y transferencia de datos
- Puede ejecutar instancias EC2 y funciones Lambda

**AWS Snowball Edge**
- 80 TB o 210 TB de almacenamiento utilizable
- Capacidades de cálculo (EC2, Lambda)
- Opciones Storage Optimized o Compute Optimized
- Para migraciones grandes de datos y computación en el borde

**AWS Snowmobile**
- Transferencia de datos a escala de exabytes
- 100 PB por Snowmobile
- Camión físico para migraciones masivas
- Para migraciones de centros de datos

**Cuándo usar:**
- Ancho de banda limitado
- Grandes volúmenes de datos (> 10 TB)
- Migraciones puntuales
- Transferencia segura de datos

### AWS Application Discovery Service
- Ya se ha tratado en la sección de Migration Hub
- Descubre la infraestructura local
- Descubrimiento sin agente o basado en agente

### AWS Migration Evaluator
- **Evaluar la infraestructura local**
- Crear un caso de negocio para la migración a la nube
- Analizar costo y rendimiento
- Antiguamente TSO Logic

**Características:**
- Información rápida sobre el estado actual
- Proyecciones de costo para AWS
- Recomendaciones de dimensionamiento
- Análisis de ROI

### AWS Mainframe Modernization
- Migrar y modernizar aplicaciones de mainframe
- Refactorización o replatforming automatizados
- Entorno de ejecución administrado
- Admite COBOL, PL/I y JCL

---

## 6. Buenas prácticas de migración

### Fases de la migración

**1. Evaluar**
- Descubrir la infraestructura actual
- Identificar dependencias
- Crear un caso de negocio
- Estimar costos

**2. Movilizar**
- Crear el plan de migración
- Configurar la zona de destino (landing zone)
- Formar el equipo de migración
- Planificar seguridad y cumplimiento

**3. Migrar y modernizar**
- Ejecutar la migración con las herramientas adecuadas
- Validar y probar
- Optimizar y modernizar
- Retirar los recursos locales

### AWS Cloud Adoption Framework (CAF)

**6 perspectivas:**

**Negocio:**
- Alinear TI con los objetivos de negocio
- Crear un caso de negocio
- Justificar el ROI

**Personas:**
- Formación y cambio organizativo
- Desarrollo de habilidades
- Gestión del cambio

**Gobernanza:**
- Modelo de gobernanza de la nube
- Gestión de costos
- Gestión de riesgos

**Plataforma:**
- Diseño de la arquitectura
- Configuración de la landing zone
- Capacidades nativas de la nube

**Seguridad:**
- Gestión de identidades y accesos
- Protección de datos
- Cumplimiento

**Operaciones:**
- Monitorización y registro
- Gestión de incidentes
- Continuidad del negocio

### Seguridad durante la migración

1. **Cifrado en tránsito**: TLS/SSL para la transferencia de datos
2. **Cifrado en reposo**: cifrar los datos en el almacenamiento de AWS
3. **Políticas de IAM**: acceso con mínimo privilegio
4. **VPN/Direct Connect**: conectividad de red segura
5. **Cumplimiento**: mantener el cumplimiento durante la migración

### Optimización del rendimiento

1. **Optimización de red**
   - Usar AWS Direct Connect para transferencias grandes
   - Habilitar la carga multiparte para S3
   - Usar DataSync para obtener el mejor rendimiento

2. **Procesamiento en paralelo**
   - Migrar varios servidores simultáneamente
   - Cargas de tablas en paralelo en DMS

3. **Compresión**
   - Comprimir los datos antes de la transferencia
   - Reducir el tiempo y el costo de transferencia

---

## 7. Resumen de consejos para el examen

### Conceptos clave que hay que recordar

✅ **Las 6 R de la migración**
   - Rehost, Replatform, Repurchase, Refactor, Retire, Retain
   - Elegir según las necesidades del negocio y la complejidad

✅ **DataSync**
   - Transferencia automatizada de datos (NFS/SMB a AWS)
   - 10 veces más rápido que las herramientas de código abierto
   - Usar el agente para orígenes locales

✅ **DMS (Database Migration Service)**
   - Migración de bases de datos con tiempo de inactividad mínimo
   - Admite migraciones homogéneas y heterogéneas
   - Usar SCT para la conversión de esquemas (motores diferentes)
   - CDC para replicación continua

✅ **Migration Hub**
   - Panel de control centralizado de seguimiento
   - Se integra con DMS, MGN y herramientas de socios
   - Agrupación de aplicaciones y seguimiento del progreso
   - Servicio gratuito

✅ **Snow Family**
   - Snowcone: 8 TB, computación en el borde
   - Snowball: 80-210 TB, migraciones grandes
   - Snowmobile: 100 PB, migraciones de centros de datos
   - Usar cuando el ancho de banda es limitado

✅ **Application Migration Service (MGN)**
   - Migraciones lift-and-shift (rehost)
   - Replicación continua
   - Conmutación automatizada
   - Sustituye a CloudEndure y SMS

✅ **AWS Backup**
   - Gestión centralizada de copias de seguridad
   - Copias de seguridad entre regiones y entre cuentas
   - Políticas de copia de seguridad y cumplimiento
   - Esencial para DR y protección de datos

---

## 7. AWS Backup

### ¿Qué es AWS Backup?

**AWS Backup** es un servicio de copia de seguridad totalmente administrado y basado en políticas que centraliza y automatiza la protección de datos en los servicios de AWS.

**Beneficios clave:**
- ✅ **Gestión centralizada**: una única consola para todas las copias de seguridad
- ✅ **Basado en políticas**: programación y retención automatizadas
- ✅ **Entre regiones y entre cuentas**: copiar copias de seguridad para recuperación ante desastres
- ✅ **Cumplimiento**: políticas de ciclo de vida y auditoría de copias de seguridad
- ✅ **Rentable**: se paga solo por el almacenamiento de copias de seguridad utilizado

### Servicios de AWS compatibles

**Cómputo:**
- Amazon EC2 (instancias y volúmenes EBS)
- VMware on AWS

**Almacenamiento:**
- Volúmenes Amazon EBS
- Sistemas de archivos Amazon EFS
- Amazon FSx (Windows File Server, Lustre, OpenZFS, NetApp ONTAP)
- Volúmenes de AWS Storage Gateway

**Bases de datos:**
- Amazon RDS (todos los motores)
- Amazon Aurora
- Amazon DynamoDB
- Amazon DocumentDB
- Amazon Neptune

**Otros:**
- Amazon S3
- Pilas de AWS CloudFormation

### Componentes de AWS Backup

#### 1. Planes de copia de seguridad

**¿Qué es un plan de copia de seguridad?**
- Define **CUÁNDO** y **CON QUÉ FRECUENCIA** se hace copia de seguridad de los recursos
- Especifica el **período de retención** de las copias
- Define el **ciclo de vida** de las copias (mover a almacenamiento frío)
- Puede copiar las copias de seguridad a otras regiones

**Ejemplo de plan de copia de seguridad:**
```json
{
  "BackupPlanName": "DailyBackupPlan",
  "Rules": [
    {
      "RuleName": "DailyBackup",
      "ScheduleExpression": "cron(0 2 * * ? *)",
      "StartWindowMinutes": 60,
      "CompletionWindowMinutes": 120,
      "Lifecycle": {
        "MoveToColdStorageAfterDays": 30,
        "DeleteAfterDays": 365
      },
      "CopyActions": [
        {
          "DestinationBackupVaultArn": "arn:aws:backup:us-west-2:123456789012:backup-vault:DRVault",
          "Lifecycle": {
            "DeleteAfterDays": 90
          }
        }
      ]
    }
  ]
}
```

**Opciones de frecuencia de copia de seguridad:**
- Continua (recuperación a un punto en el tiempo)
- Cada hora
- Cada 12 horas
- Diaria
- Semanal
- Mensual
- Expresiones cron personalizadas

#### 2. Almacenes de copias de seguridad

**¿Qué es un almacén de copias de seguridad?**
- Contenedor para almacenar y organizar copias de seguridad
- Puede habilitar Vault Lock para el **cumplimiento** (WORM: Write Once Read Many)
- Aplicar políticas de acceso basadas en recursos
- Habilitar el cifrado con KMS

**Vault Lock:**
- Aplicar políticas de retención
- Impedir la eliminación de copias de seguridad (incluso por el usuario raíz)
- Cumplir requisitos normativos (SEC, HIPAA, etc.)
- Establecer períodos mínimos y máximos de retención

#### 3. Asignación de recursos

**Cómo asignar recursos:**
- **Por etiquetas**: hacer copia de seguridad de todos los recursos con la etiqueta `Backup:Daily`
- **Por ID de recurso**: recursos específicos (ARN)
- **Por tipo de recurso**: todas las instancias RDS, todos los volúmenes EBS

**Ejemplo de asignación basada en etiquetas:**
```json
{
  "ResourceType": "*",
  "Tags": {
    "Environment": "Production",
    "Backup": "Required"
  }
}
```

### Características de AWS Backup

#### Copias de seguridad entre regiones

**Propósito:**
- Recuperación ante desastres
- Requisitos de cumplimiento
- Redundancia geográfica

**Cómo funciona:**
1. Copia de seguridad principal en la región de origen
2. Copia automática a la región o regiones de destino
3. Gestionada por el plan de copia de seguridad
4. Retención diferente en cada región

**Ejemplo:**
```
Producción (us-east-1)
  └── Almacén de copias: PrimaryVault
      └── Copias diarias (retención de 30 días)
          ↓ Copiar a la región de DR
Región de DR (us-west-2)
  └── Almacén de copias: DRVault
      └── Copias de seguridad (retención de 90 días)
```

#### Copias de seguridad entre cuentas

**Caso de uso:**
- Gestión centralizada de copias de seguridad
- Aislamiento de seguridad
- Requisitos de cumplimiento

**Arquitectura:**
```
Cuenta de producción (111111111111)
  └── Recursos (RDS, EC2, EFS)
      └── Copia de seguridad en el almacén local
          ↓ Copiar a la cuenta de copias de seguridad
Cuenta de copias de seguridad (222222222222)
  └── Almacén centralizado de copias de seguridad
      └── Todas las copias de seguridad de la organización
```

**Pasos de configuración:**
1. Habilitar AWS Organizations
2. Habilitar las copias de seguridad entre cuentas en la configuración de Backup
3. Compartir el almacén de copias de seguridad con AWS RAM
4. Configurar el plan de copia de seguridad con una acción de copia

#### Políticas de copia de seguridad (AWS Organizations)

**¿Qué son las políticas de copia de seguridad?**
- Políticas de copia de seguridad para toda la organización
- Aplicar requisitos de copia de seguridad en todas las cuentas
- Se aplican a nivel de OU o de cuenta
- Se heredan por la jerarquía

**Ejemplo de política de copia de seguridad:**
```json
{
  "plans": {
    "ProdBackupPlan": {
      "regions": ["us-east-1", "us-west-2"],
      "rules": {
        "DailyBackupRule": {
          "schedule_expression": "cron(0 2 * * ? *)",
          "start_backup_window_minutes": 60,
          "complete_backup_window_minutes": 120,
          "lifecycle": {
            "move_to_cold_storage_after_days": 30,
            "delete_after_days": 365
          }
        }
      },
      "selections": {
        "tags": {
          "ProdBackupTag": {
            "iam_role_arn": "arn:aws:iam::$account:role/BackupRole",
            "tag_key": "Backup",
            "tag_value": ["Required", "Daily"]
          }
        }
      }
    }
  }
}
```

### Gestión del ciclo de vida de las copias de seguridad

**Niveles de almacenamiento:**
1. **Almacenamiento caliente**: acceso rápido, mayor costo
2. **Almacenamiento frío**: Glacier, menor costo, acceso más lento

**Transición del ciclo de vida:**
```
Día 0-30: almacenamiento caliente (acceso frecuente)
    ↓
Día 30-90: almacenamiento frío (cumplimiento)
    ↓
Día 90+: eliminar (retención caducada)
```

**Optimización de costos:**
- Pasar a almacenamiento frío después de 30-90 días
- Establecer políticas de eliminación adecuadas
- Usar copias continuas solo cuando sea necesario

### AWS Backup frente a las copias de seguridad nativas del servicio

| Característica | AWS Backup | Nativo del servicio (p. ej., instantáneas de RDS) |
|---------|------------|--------------------------------------|
| Gestión centralizada | ✅ Sí | ❌ Por servicio |
| Automatización basada en políticas | ✅ Sí | ⚠️ Limitada |
| Copia entre regiones | ✅ Automatizada | ⚠️ Manual |
| Copia entre cuentas | ✅ Sí | ❌ Compleja |
| Informes de cumplimiento | ✅ Integrados | ❌ Manuales |
| Gestión del ciclo de vida | ✅ Automatizada | ⚠️ Manual |
| Varios servicios | ✅ Más de 15 servicios | ❌ Un solo servicio |
| Costo | 💰 Costo de almacenamiento de copias | 💰 Costo de almacenamiento de instantáneas |

**Cuándo usar AWS Backup:**
- ✅ Hay que hacer copia de seguridad de varios servicios de AWS
- ✅ Se necesita gestión centralizada
- ✅ Hay requisitos entre regiones o entre cuentas
- ✅ Hay requisitos de cumplimiento y auditoría
- ✅ Se desea automatización basada en políticas

**Cuándo usar las copias nativas del servicio:**
- ✅ Copias de seguridad sencillas de un único servicio
- ✅ Integración estrecha con las características del servicio
- ✅ Requisitos de scripting personalizado

### Monitorización de AWS Backup

**Métricas de CloudWatch:**
- Número de trabajos de copia de seguridad correctos y fallidos
- Duración de los trabajos de copia de seguridad
- Recuento de puntos de recuperación

**Integración con EventBridge:**
- Activar al completarse un trabajo de copia de seguridad
- Alertar sobre fallos de copia de seguridad
- Automatizar las pruebas de restauración

**AWS Backup Audit Manager:**
- Informes de cumplimiento
- Detección de infracciones de políticas
- Hallazgos automatizados

### Precios de AWS Backup

**Componentes del costo:**
1. **Almacenamiento de copias de seguridad**: precio por GB-mes
   - Almacenamiento caliente: ~0,05 USD/GB-mes
   - Almacenamiento frío: ~0,01 USD/GB-mes
2. **Solicitudes de restauración**: precio por GB restaurado
3. **Transferencia de datos**: cargos por copia entre regiones

**Consejos de optimización de costos:**
- Usar políticas de ciclo de vida para pasar a almacenamiento frío
- Establecer períodos de retención adecuados
- Eliminar las copias de seguridad innecesarias
- Usar copias de seguridad incrementales (automáticas)

### Consejos para el examen sobre AWS Backup

✅ **Puntos clave del examen:**
- AWS Backup proporciona copias de seguridad **centralizadas** y **basadas en políticas**
- Admite **más de 15 servicios de AWS**
- Copias de seguridad **entre regiones** y **entre cuentas** para DR
- **Vault Lock** para cumplimiento (WORM)
- Integración con **AWS Organizations** para aplicar políticas
- **Gestión del ciclo de vida** (caliente → frío → eliminar)

✅ **Escenarios habituales del examen:**
- "Copia de seguridad centralizada de varios servicios" → **AWS Backup**
- "Copia de seguridad entre regiones para recuperación ante desastres" → **AWS Backup con acciones de copia**
- "Aplicar políticas de copia de seguridad en todas las cuentas" → **políticas de AWS Backup con Organizations**
- "Impedir la eliminación de copias de seguridad por cumplimiento" → **Backup Vault Lock**
- "Retención a largo plazo rentable" → **ciclo de vida a almacenamiento frío**

---

## 8. Estrategias de recuperación ante desastres

### RTO y RPO

**Objetivo de tiempo de recuperación (RTO):**
- Con qué rapidez hay que recuperarse después de un desastre
- Tiempo desde el evento de desastre hasta la recuperación completa
- Ejemplo: RTO = 4 horas significa que el sistema debe estar operativo en 4 horas

**Objetivo de punto de recuperación (RPO):**
- Cuánta pérdida de datos es aceptable
- Tiempo entre la última copia de seguridad y el evento de desastre
- Ejemplo: RPO = 1 hora significa que se acepta una pérdida máxima de 1 hora de datos

**RTO frente a RPO:**
```
Última copia    Evento de desastre    Sistema recuperado
     |                    |                      |
     |<---- RPO (datos) ->|<---- RTO (tiempo) --->|
     |                    |                      |
   Copia             Desastre              Recuperación
   (8:00)             (9:00)                (11:00)

RPO = 1 hora (se pierden los datos de 8:00 a 9:00)
RTO = 2 horas (de 9:00 a 11:00 para recuperarse)
```

### Cuatro estrategias de DR

#### 1. Copia de seguridad y restauración (menor costo, mayor RTO/RPO)

**Arquitectura:**
- Copias de seguridad periódicas en S3/Glacier
- Restaurar cuando se produce un desastre
- Ningún recurso en ejecución en la región de DR

**Características:**
- 💰 **Costo**: el más bajo (solo almacenamiento de copias)
- ⏱️ **RTO**: de horas a días
- 💾 **RPO**: horas (según la frecuencia de las copias)

**Caso de uso:** aplicaciones no críticas, RTO largo aceptable

**Implementación:**
```
Región de producción (us-east-1)
  └── Aplicación + base de datos
      └── AWS Backup (diario)
          ↓
Región de DR (us-west-2)
  └── Almacén de copias en S3 (solo copias)
  
Desastre:
  1. Desplegar la infraestructura (CloudFormation)
  2. Restaurar desde la copia de seguridad
  3. Actualizar el DNS
```

#### 2. Pilot Light (bajo costo, RTO/RPO medio)

**Arquitectura:**
- Los componentes principales siempre están en ejecución en la región de DR
- Recursos mínimos (solo lo suficiente para restaurar con rapidez)
- Escalar los recursos durante el desastre

**Características:**
- 💰 **Costo**: bajo (recursos mínimos en ejecución)
- ⏱️ **RTO**: de minutos a horas
- 💾 **RPO**: minutos (replicación continua)

**Caso de uso:** aplicaciones críticas, requisitos de RTO moderados

**Implementación:**
```
Región de producción (us-east-1)
  ├── Pila completa de la aplicación
  └── RDS principal
      ↓ Replicación continua
Región de DR (us-west-2)
  ├── AMI preparadas
  ├── Réplica de lectura de RDS (o réplica de Aurora)
  └── Pocas instancias de cálculo o ninguna
  
Desastre:
  1. Promover la réplica de lectura de RDS a principal
  2. Escalar los recursos de cálculo (Auto Scaling)
  3. Actualizar el DNS de Route 53
```

#### 3. Warm Standby (costo medio, RTO/RPO bajo)

**Arquitectura:**
- Versión reducida del entorno completo en ejecución
- Todos los componentes activos, pero con capacidad mínima
- Escalar durante el desastre

**Características:**
- 💰 **Costo**: medio (recursos reducidos en ejecución)
- ⏱️ **RTO**: minutos
- 💾 **RPO**: de segundos a minutos

**Caso de uso:** aplicaciones críticas para el negocio

**Implementación:**
```
Región de producción (us-east-1)
  ├── Aplicación a escala completa (100 % de capacidad)
  └── RDS Multi-AZ principal
      ↓ Replicación síncrona
Región de DR (us-west-2)
  ├── Pila de aplicación más pequeña (30 % de capacidad)
  ├── Réplica de lectura de RDS o Aurora Global Database
  └── Auto Scaling preparado para escalar
  
Desastre:
  1. Promover la base de datos
  2. Escalar al 100 % de capacidad
  3. Conmutación por error automática con comprobación de estado de Route 53
```

#### 4. Multisitio activo/activo (mayor costo, menor RTO/RPO)

**Arquitectura:**
- Entorno de producción completo en varias regiones
- Ambos sitios atienden tráfico activamente
- Conmutación por error inmediata

**Características:**
- 💰 **Costo**: el más alto (duplicación completa)
- ⏱️ **RTO**: en tiempo real (automático)
- 💾 **RPO**: casi cero (sincronización continua)

**Caso de uso:** aplicaciones de misión crítica, requisitos de cero tiempo de inactividad

**Implementación:**
```
Región de producción 1 (us-east-1)
  ├── Pila completa de la aplicación (50 % del tráfico)
  ├── Aurora Global Database (principal)
  └── DynamoDB Global Tables
      ↕ Replicación bidireccional
Región de producción 2 (us-west-2)
  ├── Pila completa de la aplicación (50 % del tráfico)
  ├── Aurora Global Database (secundaria)
  └── DynamoDB Global Tables
  
Route 53: enrutamiento por geoproximidad o ponderado
Desastre: conmutación por error automática, sin intervención
```

### Comparación de estrategias de DR

| Estrategia | RTO | RPO | Costo | Caso de uso |
|----------|-----|-----|------|----------|
| **Copia de seguridad y restauración** | Horas-días | Horas | 💰 El más bajo | No crítico, sensible al costo |
| **Pilot Light** | 10 min-horas | Minutos | 💰💰 Bajo | Aplicaciones importantes, tiempo de inactividad aceptable |
| **Warm Standby** | Minutos | Segundos | 💰💰💰 Medio | Aplicaciones críticas para el negocio |
| **Multisitio** | Tiempo real | Casi cero | 💰💰💰💰 El más alto | Misión crítica, cero tiempo de inactividad |

### Buenas prácticas de DR

✅ **Definir los requisitos:**
- Documentar el RTO y el RPO aceptables
- Comprender el impacto del tiempo de inactividad en el negocio
- Equilibrar costo y disponibilidad

✅ **Automatizar todo:**
- Usar CloudFormation para la infraestructura
- Automatizar la conmutación por error con comprobaciones de estado de Route 53
- Probar la automatización con regularidad

✅ **Probar con regularidad:**
- Programar simulacros de DR
- Documentar los procedimientos
- Actualizar los runbooks

✅ **Monitorizar y alertar:**
- Alarmas de CloudWatch para el retraso de replicación
- Comprobaciones de estado de Route 53
- AWS Health Dashboard

✅ **Replicación de datos:**
- **RDS**: réplicas de lectura, Multi-AZ, Aurora Global Database
- **DynamoDB**: Global Tables
- **S3**: replicación entre regiones (CRR)
- **EBS**: instantáneas copiadas a la región de DR
- **EFS**: copia de seguridad en S3, replicación con DataSync

### Consejos para el examen sobre recuperación ante desastres

✅ **Correspondencia de palabras clave del examen:**
- "DR de menor costo" → **copia de seguridad y restauración**
- "Componentes principales siempre en ejecución" → **Pilot Light**
- "Versión reducida en ejecución" → **Warm Standby**
- "Cero tiempo de inactividad, ambos sitios activos" → **multisitio activo/activo**
- "RTO en minutos, RPO en segundos" → **Warm Standby o multisitio**
- "Pérdida de datos aceptable de 1 hora" → **RPO = 1 hora** → copia de seguridad y restauración o Pilot Light
- "Recuperarse en 10 minutos" → **RTO = 10 minutos** → Warm Standby o multisitio

---

## 9. Resumen para el examen



**Escenario 1: migración de una base de datos grande**
- Solución: DMS con Multi-AZ, carga completa + CDC
- Para migraciones heterogéneas: usar SCT primero

**Escenario 2: sincronización continua de archivos**
- Solución: DataSync con tareas programadas
- Alternativa: Storage Gateway para acceso híbrido

**Escenario 3: migrar 500 servidores**
- Solución: Application Migration Service (MGN)
- Seguimiento con Migration Hub

**Escenario 4: ancho de banda limitado, 50 TB de datos**
- Solución: AWS Snowball Edge
- Continuar con DataSync para los cambios incrementales

**Escenario 5: seguimiento de varias herramientas de migración**
- Solución: AWS Migration Hub
- Panel de control centralizado para todas las herramientas

---

## 8. Prácticas

### Laboratorio 1: migración de bases de datos con DMS
1. Crear las bases de datos de origen y destino (RDS)
2. Crear una instancia de replicación de DMS
3. Configurar los puntos de conexión de origen y destino
4. Crear una tarea de migración (carga completa + CDC)
5. Monitorizar el progreso de la migración
6. Validar los datos

### Laboratorio 2: transferencia de archivos con DataSync
1. Configurar un recurso compartido NFS de origen (o usar S3)
2. Implementar el agente de DataSync (si es local)
3. Crear una tarea de DataSync
4. Configurar el destino (S3, EFS)
5. Ejecutar la tarea y monitorizarla

### Laboratorio 3: configuración de Migration Hub
1. Elegir la región principal
2. Conectar las herramientas de migración
3. Descubrir servidores (Application Discovery Service)
4. Crear grupos de aplicaciones
5. Seguir el progreso de la migración

---

## 9. Recursos adicionales

### Documentación de AWS
- [AWS Migration Hub](https://docs.aws.amazon.com/migrationhub/)
- [AWS Database Migration Service](https://docs.aws.amazon.com/dms/)
- [AWS DataSync](https://docs.aws.amazon.com/datasync/)
- [AWS Application Migration Service](https://docs.aws.amazon.com/mgn/)

### Documentos técnicos de AWS
- AWS Cloud Adoption Framework
- AWS Migration Best Practices
- Database Migration Guide

### Formación de AWS
- AWS Migration Learning Plan
- Deep Dive on AWS Migration Services
- Hands-on DMS Workshop

---

## Referencia rápida

| Servicio | Propósito | Característica clave |
|---------|---------|-------------|
| **DataSync** | Transferencia automatizada de datos | 10 veces más rápido, basado en agente |
| **DMS** | Migración de bases de datos | Tiempo de inactividad mínimo, CDC |
| **Migration Hub** | Seguimiento de migraciones | Panel de control centralizado |
| **SCT** | Conversión de esquemas | Migraciones de bases de datos heterogéneas |
| **MGN** | Migración de servidores | Lift-and-shift, replicación continua |
| **Snow Family** | Transferencia física de datos | Escenarios con ancho de banda limitado |
| **Transfer Family** | Transferencia de archivos administrada | SFTP/FTPS a S3/EFS |

---

**Módulo siguiente:** [11-Analytics →](../11-Analytics/README.md)

**Módulo anterior:** [← 09-Monitoring](../09-Monitoring/README.es.md)

---

> **Nota de revisión:** La fuente numera dos secciones como «7» y reutiliza «8» y «9» para las prácticas y los recursos; se conserva la numeración original. Además, el diagrama de Warm Standby indica «synchronous replication» entre regiones; las réplicas entre regiones de RDS y Aurora son asíncronas. La replicación síncrona de RDS Multi-AZ se produce dentro de la región.
