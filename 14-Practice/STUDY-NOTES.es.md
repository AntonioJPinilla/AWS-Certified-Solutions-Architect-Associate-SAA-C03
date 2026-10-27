# Notas de estudio de AWS SAA-C03

> 🌐 **Idioma:** Español | [English version](STUDY-NOTES.md)

> Notas de estudio consolidadas para áreas débiles y refuerzo del examen

## 📚 Índice
- [Conceptos clave para revisar](#conceptos-clave-para-revisar)
- [Notas específicas de servicios](#notas-específicas-de-servicios)
- [Errores comunes y correcciones](#errores-comunes-y-correcciones)
- [Buenas prácticas](#buenas-prácticas)

---

## Conceptos clave para revisar

### Auto Scaling y alta disponibilidad
- **Períodos de enfriamiento**: evitan el escalado rápido; suprimen acciones adicionales de escalado horizontal hasta que termina el enfriamiento
- **Seguimiento de objetivos**: ajusta la capacidad hacia una métrica (por ejemplo, % de CPU), combinado con el reequilibrio entre AZ para una distribución uniforme
- **Comprobaciones de estado**: las comprobaciones de estado del ELB sondean los destinos continuamente; el ASG sustituye automáticamente las instancias no sanas

### Redes y conectividad
- **Endpoints de VPC**:
  - Endpoints de puerta de enlace: S3 y DynamoDB (gratuitos, basados en tablas de rutas)
  - Endpoints de interfaz: otros servicios mediante PrivateLink (basados en ENI, con coste)
- **Grupos de ubicación**:
  - Cluster: misma AZ, baja latencia (cargas de trabajo HPC)
  - Spread: hardware diferente, alta disponibilidad
  - Partition: instancias agrupadas, fallos distribuidos

### Almacenamiento y gestión de datos
- **Consistencia de S3**: consistencia fuerte de lectura tras escritura para todas las operaciones
- **Versionado de S3**: conserva todas las versiones; marcadores de eliminación en lugar de eliminación permanente
- **EBS Multi-Attach**: solo io1/io2, misma AZ, casos de uso limitados

---

## Notas específicas de servicios

### Amazon S3
- **Object Lock**: modelo WORM, requiere versionado, se configura al crear el bucket
- **Políticas de ciclo de vida**: automatizan transiciones y caducidad
- **Replicación entre regiones**: requiere versionado en el origen y el destino
- **Cifrado del lado del servidor**: opciones SSE-S3, SSE-KMS y SSE-C

### Amazon CloudFront
- **URL firmadas frente a cookies**: URL para archivos individuales, cookies para varios archivos
- **Páginas de error personalizadas**: se configuran en los ajustes de la distribución y se almacenan en caché en el borde
- **Invalidación**: elimina objetos en caché inmediatamente (solución de emergencia para actualizaciones urgentes)

### AWS Lambda
- **Permisos del rol de ejecución**:
  - logs:CreateLogGroup, logs:CreateLogStream, logs:PutLogEvents
  - Permisos específicos del servicio (S3, DynamoDB, etc.)
- **Configuración de memoria**: afecta a la CPU, la red y el coste
- **Concurrencia**: concurrencia reservada frente a aprovisionada

### Amazon RDS y Aurora
- **Multi-AZ**: conmutación por error automática; la instancia en espera no se usa para lecturas
- **Réplicas de lectura**: escalan el tráfico de lectura; pueden estar en regiones diferentes
- **Aurora Serverless**: unidades de capacidad con escalado automático (ACU)

---

## Errores comunes y correcciones

### ❌ Incorrecto: usar réplicas Multi-AZ para tráfico de lectura
### ✅ Correcto: usar réplicas de lectura para escalar las lecturas; Multi-AZ es solo para HA

### ❌ Incorrecto: asumir consistencia eventual en S3
### ✅ Correcto: S3 proporciona consistencia fuerte de lectura tras escritura

### ❌ Incorrecto: intentar adjuntar volúmenes EBS entre AZ
### ✅ Correcto: snapshot → restaurar en la AZ de destino

### ❌ Incorrecto: usar grupos de seguridad para reglas de denegación explícitas
### ✅ Correcto: usar NACL para reglas de denegación; los grupos de seguridad solo permiten

---

## Buenas prácticas

### Optimización de costes
1. Usar tipos y tamaños de instancia adecuados
2. Aprovechar Reserved Instances y Savings Plans
3. Implementar políticas de ciclo de vida de S3
4. Usar AWS Cost Explorer y Trusted Advisor

### Seguridad
1. Habilitar el cifrado en reposo y en tránsito
2. Usar roles de IAM en lugar de claves de acceso
3. Implementar el acceso de mínimo privilegio
4. Habilitar MFA para operaciones sensibles
5. Usar AWS Secrets Manager para la rotación de credenciales

### Rendimiento
1. Usar ElastiCache para datos de acceso frecuente
2. Implementar CloudFront para la entrega global de contenido
3. Usar tipos de instancia de base de datos adecuados
4. Habilitar la monitorización mejorada

### Resiliencia
1. Desplegar en varias AZ
2. Implementar comprobaciones de estado y recuperación automática
3. Usar Auto Scaling para capacidad dinámica
4. Probar periódicamente las copias de seguridad y la recuperación ante desastres

---

*Última actualización: marzo de 2026*
