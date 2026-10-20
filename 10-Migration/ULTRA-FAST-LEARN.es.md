# 10: Migración y transferencia - Aprendizaje ultrarrápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

- **Transfer Family**: SFTP/FTPS/FTP a S3/EFS
- **DR**: copia de seguridad y restauración (la más barata) → multisitio (la más rápida)
- **AWS Backup**: copias de seguridad centralizadas y multiservicio
- **Migration Hub**: seguimiento centralizado (no es una herramienta de migración)
- **MGN**: sustituye a SMS, replicación continua
- **Snowmobile**: transferencia de datos de más de 10 PB
- **Snow**: datos de más de 10 TB, ancho de banda limitado
- **DMS**: mantiene el origen operativo; usar SCT para migraciones heterogéneas
- **DataSync**: automatizado, programado, 10 veces más rápido
- **6 R**: Rehost (la más rápida), Refactor (la que más beneficios aporta)
## Consejos rápidos para el examen

- **RPO (Recovery Point Objective)**: pérdida de datos aceptable
- **RTO (Recovery Time Objective)**: tiempo para recuperarse
### RTO frente a RPO

4. **Multisitio/Hot-Site**: producción completa, conmutación por error instantánea (tiempo real)
3. **Warm Standby**: versión reducida en ejecución (minutos)
2. **Pilot Light**: servicios principales en ejecución, escalar cuando sea necesario (decenas de minutos)
1. **Copia de seguridad y restauración**: la más barata y la más lenta (horas/días)
### Estrategias de DR (costo → tiempo de recuperación)

## Estrategias de recuperación ante desastres

- **Instantáneas**: específicas del servicio, manuales o automatizadas
- **Copia de seguridad**: centralizada, basada en políticas, multiservicio
### Copia de seguridad frente a instantáneas

- **PITR** (Point-in-Time Recovery)
- Copias de seguridad **entre regiones y entre cuentas**
- **Almacenes de copias de seguridad**: organizar las copias
- **Planes de copia de seguridad**: programaciones, retención, ciclo de vida
- **Compatible con**: EC2, EBS, RDS, Aurora, DynamoDB, EFS, FSx, Storage Gateway
- **Copia de seguridad centralizada** en los servicios de AWS
## AWS Backup

- **Compatible con**: servidores físicos, virtuales y en la nube
- **Tiempo de inactividad mínimo**, ventana de conmutación
- **Replicación continua**
- **Lift-and-shift** (rehost)
- **Sustituye a SMS**
## Application Migration Service (MGN)

- Automatizar, programar y realizar un seguimiento de las migraciones de VM
- **Heredado** (usar Application Migration Service en su lugar)
## Server Migration Service (SMS)

- **Integración**: Migration Hub
- **Basado en agente**: información detallada (procesos, conexiones)
- **Sin agente**: VMware vCenter
- **Descubrir** servidores locales
## Application Discovery Service

- **No es una herramienta de migración** (solo seguimiento y planificación)
- **Se integra con**: MGN, DMS, Server Migration Service
- **Seguir las migraciones** desde un único lugar
## Migration Hub

- **Tiempo**: `(Data Size / Network Speed) > Ship Time`
- **Red**: ancho de banda limitado, transferencia de datos costosa
- **> 10 TB**: considerar dispositivos Snow
### ¿Cuándo usar Snow?

- **Caso de uso**: migración de centros de datos, más de 10 PB de datos
- **Camión físico** hasta el centro de datos
- **100 PB** por camión
### Snowmobile

- **Clúster**: 5-10 dispositivos
- **Caso de uso**: procesamiento local + transferencia de datos
- **Compute Optimized**: 42 TB, 52 vCPU, GPU opcional
- **Storage Optimized**: 80 TB, 24 vCPU
### Snowball Edge

- **Caso de uso**: computación en el borde, transferencia de datos pequeña
- **Agente de DataSync** preinstalado
- **Pequeño**, resistente y portátil
- **8 TB** de almacenamiento utilizable
### Snowcone

## Snow Family

- Ejemplo: SQL Server → PostgreSQL
- **No se necesita** para el mismo motor (homogénea)
- Convertir el esquema para migraciones heterogéneas
### Schema Conversion Tool (SCT)

- **Tarea de replicación**: trabajo de migración
- **Punto de conexión de destino**: base de datos de destino
- **Punto de conexión de origen**: base de datos de origen
- **Instancia de replicación**: EC2 que ejecuta DMS
### Componentes de DMS

- **Solo CDC**: solo cambios continuos
- **Carga completa + CDC**: cambios iniciales y continuos
- **Carga completa**: migración puntual
### Tipos de migración

- **Heterogénea**: Oracle → Aurora (necesita SCT)
- **Homogénea**: Oracle → Oracle
- **La base de datos de origen permanece operativa** durante la migración
- Migrar bases de datos a AWS
### Conceptos básicos de DMS

## Database Migration Service (DMS)

- **Integración**: autenticación existente (AD, LDAP)
- **Caso de uso**: migrar flujos de trabajo de transferencia de archivos
- **Almacenar en**: S3, EFS
- **Servicio administrado de SFTP/FTPS/FTP**
## AWS Transfer Family

- **Velocidad**: 10 veces más rápido que las herramientas de código abierto
- **Agente**: instalar en las instalaciones
- **Programación**: por hora, diaria, semanal
- **Destinos**: S3, EFS, FSx
- **Optimización del ancho de banda**, compresión, cifrado
- **Transferencia automatizada de datos** (local ↔ AWS)
## AWS DataSync

**Consejo de examen**: ¡asociar cada escenario con la estrategia adecuada!

   - Migrar más adelante
   - Mantener en las instalaciones (por ahora)
6. **Retain (Revisit)**

   - Reducir costos y complejidad
   - Apagar aplicaciones no utilizadas
5. **Retire**

   - **La más costosa**, la que más beneficios aporta
   - Ejemplo: monolito → microservicios/Lambda
   - Rediseñar para la nube
4. **Refactor/Re-architect**

   - Ejemplo: Exchange → Office 365
   - Cambiar a SaaS
3. **Repurchase (Drop-and-Shop)**

   - Ejemplo: base de datos autogestionada → RDS
   - Optimizaciones menores, sin cambios de código
2. **Replatform (Lift-Tinker-Shift)**

   - Uso: AWS Application Migration Service (MGN)
   - **La más rápida**, menos cambios
   - Trasladar tal cual a AWS (VM → EC2)
1. **Rehost (Lift-and-Shift)**

## 6 R de las estrategias de migración

---

> **Nota de revisión:** la fuente de este resumen presenta las secciones en orden inverso y la lista de las 6 R aparece en orden descendente, de 6 a 1; se conserva el orden original. Además, la lista de estrategias de DR aparece como 4, 3, 2, 1.
