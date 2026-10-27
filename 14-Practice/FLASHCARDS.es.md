# Flashcards de AWS SAA-C03

> 🌐 **Idioma:** Español | [English version](FLASHCARDS.md)

> Flashcards de referencia rápida para conceptos y servicios clave

## 🎯 Cómo usarlas
- Repásalas con regularidad para practicar la repetición espaciada
- Céntrate en las áreas débiles identificadas en los exámenes de práctica
- Úsalas para el repaso de última hora antes del examen

---

## Auto Scaling y equilibrio de carga

**P: ¿Cuál es la función de un período de enfriamiento en Auto Scaling?**
R: Evita eventos de escalado rápidos suprimiendo acciones adicionales de escalado horizontal hasta que termina el período de enfriamiento, lo que permite que las métricas se estabilicen.

**P: ¿Qué equilibradores de carga admiten el mapeo dinámico de puertos para ECS?**
R: Application Load Balancer (ALB) y Network Load Balancer (NLB).

**P: ¿Cómo se evita la sustitución de una instancia durante el mantenimiento en un ASG?**
R: Pon la instancia en estado Standby, realiza el mantenimiento y vuelve a ponerla en InService.

---

## Servicios de almacenamiento

**P: ¿Cuál es el modelo de consistencia de Amazon S3?**
R: Consistencia fuerte de lectura tras escritura para todas las operaciones (PUT, DELETE y LIST).

**P: ¿Cómo se habilita WORM (Write Once Read Many) en S3?**
R: Habilita S3 Object Lock al crear el bucket (requiere versionado).

**P: ¿Cuál es la diferencia entre las URL firmadas y las cookies firmadas de S3?**
R: Las URL firmadas dan acceso a objetos individuales; las cookies firmadas dan acceso a varios objetos sin cambiar las URL.

**P: ¿Se puede adjuntar un volumen EBS entre zonas de disponibilidad?**
R: No. Crea un snapshot y restáuralo en la AZ de destino.

---

## Redes

**P: ¿Cuáles son los dos tipos de endpoints de VPC?**
R: Endpoints de puerta de enlace (S3 y DynamoDB, gratuitos) y endpoints de interfaz (PrivateLink, con coste).

**P: ¿Cuál es la diferencia entre los grupos de seguridad y las NACL?**
R: Los grupos de seguridad tienen estado y solo permiten reglas a nivel de instancia. Las NACL no tienen estado y permiten reglas de permitir y denegar a nivel de subred.

**P: ¿Qué tipo de grupo de ubicación minimiza la latencia para HPC?**
R: El grupo de ubicación Cluster (una sola AZ, instancias agrupadas).

---

## Bases de datos

**P: ¿Cuál es la diferencia entre Multi-AZ y las réplicas de lectura?**
R: Multi-AZ proporciona alta disponibilidad con conmutación por error automática (la instancia en espera no es legible). Las réplicas de lectura escalan el tráfico de lectura.

**P: ¿Cómo escala Aurora Serverless?**
R: Ajusta automáticamente la capacidad mediante ACU (Aurora Capacity Units) según la demanda.

**P: ¿Qué función de RDS requiere versionado?**
R: La promoción de réplicas de lectura entre regiones conserva la información de versión.

---

## Computación y contenedores

**P: ¿Qué permisos de IAM necesita Lambda para CloudWatch Logs?**
R: logs:CreateLogGroup, logs:CreateLogStream y logs:PutLogEvents.

**P: ¿Qué modo de red de ECS proporciona grupos de seguridad a nivel de tarea?**
R: El modo de red awsvpc.

**P: ¿Dónde proporciona ECS en AWS Outposts la menor latencia?**
R: En las instalaciones, usando el tipo de lanzamiento ECS EC2.

---

## Análisis y aprendizaje automático

**P: ¿Qué servicio analiza datos de S3 sin un almacén de datos?**
R: Amazon Athena (consultas SQL sin servidor sobre S3).

**P: ¿Qué servicio crea texto buscable a partir de documentos escaneados?**
R: Amazon Textract (OCR para formularios, tablas y escritura manual).

**P: ¿Qué servicio convierte texto en voz?**
R: Amazon Polly (TTS neuronal, varias voces e idiomas).

---

## Monitorización y seguridad

**P: ¿Qué servicio proporciona trazabilidad distribuida para aplicaciones sin servidor?**
R: AWS X-Ray (con Insights para la detección de anomalías).

**P: ¿Cómo se rotan las claves de API automáticamente?**
R: AWS Secrets Manager con una función Lambda personalizada de rotación.

**P: ¿Qué detecta instancias EC2 infrautilizadas?**
R: AWS Trusted Advisor y las métricas de CloudWatch.

---

## Migración y transferencia

**P: ¿Qué tipo de Storage Gateway almacena datos como objetos de S3?**
R: S3 File Gateway (interfaz SMB/NFS, backend de S3).

**P: ¿Cómo se transfieren datos de Lustre a S3?**
R: AWS DataSync o las tareas de repositorio de datos de FSx for Lustre.

---

## Buenas prácticas

**P: ¿Cómo se garantiza la disponibilidad inmediata de un objeto de S3 a nivel global?**
R: S3 proporciona consistencia fuerte; los objetos están disponibles inmediatamente después de un PUT correcto.

**P: ¿Cuál es la solución de caché más rentable?**
R: Amazon ElastiCache (Redis/Memcached para la caché de consultas a bases de datos).

**P: ¿Cómo se distribuye el tráfico entre AZ de forma uniforme?**
R: Habilita el reequilibrio entre AZ con una política de escalado de seguimiento de objetivos.

---

*¡Revisa estas flashcards a diario para una retención óptima!*

---

> **Nota de revisión:** la pregunta «¿Qué función de RDS requiere versionado?» y la respuesta sobre la promoción de réplicas de lectura entre regiones no encajan técnicamente: RDS no utiliza versionado de objetos; probablemente se refiere a la replicación entre regiones de S3. Se conserva el original.
