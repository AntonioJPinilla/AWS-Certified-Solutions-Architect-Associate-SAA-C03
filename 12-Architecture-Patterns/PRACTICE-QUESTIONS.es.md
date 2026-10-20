# Patrones de arquitectura - Preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales del examen** de certificación de AWS.

## Preguntas estándar del examen (SAA-C03)

---

### Pregunta 1
Una empresa necesita desplegar una aplicación web que pueda soportar picos de tráfico impredecibles y minimizar la sobrecarga operativa. La aplicación debe escalar automáticamente y utilizar un modelo de precios de pago por uso. ¿Qué arquitectura es MÁS adecuada?

A. Instancias EC2 con Auto Scaling detrás de un ALB  
B. Arquitectura sin servidor con S3, CloudFront, API Gateway, Lambda y DynamoDB  
C. Contenedores ECS en instancias EC2  
D. Instancias EC2 con escalado manual  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- La arquitectura sin servidor escala automáticamente y es de pago por uso
- S3/CloudFront para contenido estático
- API Gateway/Lambda para computación (escala automáticamente)
- DynamoDB para base de datos (capacidad bajo demanda)
- Cero sobrecarga operativa de infraestructura
- La opción A requiere cierta gestión y costes continuos
- La opción C requiere orquestación de contenedores
- La opción D requiere intervención manual

**Referencias:** Arquitectura sin servidor, Auto Scaling
</details>

---

### Pregunta 2
Un arquitecto de soluciones está diseñando una aplicación de alta disponibilidad que debe sobrevivir al fallo de una zona de disponibilidad completa. El requisito de RTO es inferior a 5 minutos. ¿Qué patrón se debe implementar?

A. Despliegue en una sola AZ con copias de seguridad automatizadas  
B. Despliegue Multi-AZ con Auto Scaling y Application Load Balancer  
C. Replicación entre regiones con conmutación por error manual  
D. Una sola región con instantáneas diarias  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- El despliegue Multi-AZ proporciona conmutación por error automática
- El ALB distribuye el tráfico entre AZ y comprueba el estado de las instancias
- Auto Scaling reemplaza automáticamente las instancias fallidas
- Cumple el requisito de RTO < 5 minutos
- La opción A no protege contra el fallo de una AZ
- La opción C tiene un RTO mayor (conmutación por error manual)
- La opción D no proporciona alta disponibilidad

**Referencias:** Arquitectura Multi-AZ, alta disponibilidad
</details>

---

### Pregunta 3
Una empresa quiere implementar una solución de recuperación ante desastres para su base de datos de producción. Puede tolerar una pérdida de datos de 1 hora (RPO) y un tiempo de recuperación de 4 horas (RTO). ¿Qué estrategia de DR es MÁS rentable?

A. Activo-activo multisitio  
B. Warm standby  
C. Pilot light  
D. Copia de seguridad y restauración  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Pilot Light mantiene los servicios principales (como la replicación de base de datos)
- RPO: minutos (retardo de replicación de la base de datos)
- RTO: horas (tiempo para escalar el resto de servicios)
- Más rentable que warm standby
- Cumple los requisitos de RPO de 1 hora y RTO de 4 horas
- Multisitio es caro y está sobredimensionado
- Warm standby cuesta más de lo necesario
- La copia de seguridad y restauración puede no cumplir el RPO/RTO

**Referencias:** Estrategias de recuperación ante desastres, Pilot Light
</details>

---

### Pregunta 4
Una aplicación experimenta una alta carga de lectura en la base de datos. Los datos se leen con frecuencia pero se actualizan rara vez. ¿Qué estrategia de caché se debe implementar para reducir la carga de la base de datos?

A. Caché write-through  
B. Cache-aside (carga diferida) con ElastiCache  
C. Solo agrupación de conexiones a la base de datos  
D. Aumentar el tamaño de la instancia de base de datos  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- El patrón cache-aside es ideal para cargas con muchas lecturas
- La aplicación comprueba primero la caché y carga desde la BD si hay un fallo de caché
- ElastiCache (Redis/Memcached) reduce la carga de la base de datos
- Solución rentable
- Write-through es mejor para cargas con muchas escrituras
- La agrupación de conexiones ayuda, pero no cachea datos
- Escalar la base de datos es más caro

**Referencias:** Estrategias de caché, ElastiCache
</details>

---

### Pregunta 5
Una empresa está creando una arquitectura de microservicios y necesita desacoplar los servicios para gestionar picos de tráfico sin perder mensajes. ¿Qué patrón de servicios de AWS se debe utilizar?

A. Llamadas API directas entre servicios  
B. Colas SQS entre servicios  
C. Base de datos compartida entre servicios  
D. Comunicación basada en archivos mediante S3  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- SQS proporciona acoplamiento débil y almacenamiento en búfer entre servicios
- Los mensajes se conservan y no se pierden durante los picos de tráfico
- Los servicios procesan a su propio ritmo
- Patrón estándar de microservicios
- Las llamadas API directas crean un acoplamiento fuerte
- Una base de datos compartida viola los principios de microservicios
- La comunicación basada en archivos con S3 es ineficiente en tiempo real

**Referencias:** Arquitectura de microservicios, desacoplamiento con SQS
</details>

---

### Pregunta 6
Un arquitecto de soluciones necesita diseñar un sistema que procese eventos de varias fuentes (S3, DynamoDB, aplicaciones personalizadas) y los enrute a distintos destinos según el contenido del evento. ¿Qué servicio es MÁS adecuado?

A. Amazon SQS  
B. Amazon SNS  
C. Amazon EventBridge  
D. AWS Step Functions  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- EventBridge es un bus de eventos para enrutar eventos
- Admite varias fuentes, incluidos servicios de AWS y aplicaciones personalizadas
- Filtrado y enrutamiento basados en contenido
- Integración integrada con más de 90 servicios de AWS
- SQS es para mensajería punto a punto
- SNS es para publicación/suscripción, pero con filtrado limitado
- Step Functions es para orquestación de flujos de trabajo

**Referencias:** Arquitectura basada en eventos, EventBridge
</details>

---

### Pregunta 7
Una empresa quiere minimizar los costes de una carga de trabajo de procesamiento por lotes que se ejecuta por la noche y puede tolerar interrupciones. ¿Qué opción de computación se debe utilizar?

A. Instancias EC2 bajo demanda  
B. Instancias reservadas  
C. Instancias Spot  
D. Hosts dedicados  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Las instancias Spot pueden ahorrar hasta un 90 % en comparación con las bajo demanda
- El procesamiento por lotes es tolerante a fallos (puede gestionar interrupciones)
- Puede guardar puntos de control del progreso y reanudarlo
- La opción más rentable para este caso de uso
- Bajo demanda es más caro
- Las reservadas requieren un compromiso de 1-3 años
- Los hosts dedicados son los más caros

**Referencias:** Optimización de costes, instancias Spot
</details>

---

### Pregunta 8
Una aplicación requiere una latencia inferior a un milisegundo para las consultas a la base de datos. Se accede a los datos con un patrón clave-valor. ¿Qué solución de base de datos se debe utilizar?

A. Amazon RDS con réplicas de lectura  
B. DynamoDB con DAX (DynamoDB Accelerator)  
C. Amazon Aurora  
D. Amazon Redshift  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- DAX proporciona latencia de microsegundos para DynamoDB
- Caché en memoria específica para DynamoDB
- El patrón de acceso clave-valor es perfecto para DynamoDB
- Cumple el requisito de menos de un milisegundo
- RDS/Aurora tienen latencia de milisegundos
- Redshift es para analítica, no para cargas operativas

**Referencias:** DynamoDB DAX, baja latencia
</details>

---

### Pregunta 9
Una aplicación global necesita servir contenido estático con la menor latencia posible en todo el mundo. ¿Qué arquitectura se debe implementar?

A. Instancias EC2 en varias regiones  
B. S3 con una distribución de CloudFront  
C. S3 con replicación entre regiones  
D. ALB en varias regiones  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- CloudFront es una CDN con más de 400 ubicaciones de borde en todo el mundo
- Cachea contenido cerca de los usuarios de todo el mundo
- Origen S3 para contenido estático
- La menor latencia para la distribución global
- EC2 requiere gestión y no cachea en el borde
- La CRR ayuda a la disponibilidad, pero no reduce la latencia
- El ALB no proporciona caché en el borde

**Referencias:** CloudFront, arquitectura global
</details>

---

### Pregunta 10
Una aplicación web de tres capas tiene capas de presentación, aplicación y base de datos. La base de datos contiene datos confidenciales de clientes. ¿Cómo se deben desplegar las capas por seguridad?

A. Todas las capas en subredes públicas  
B. Todas las capas en subredes privadas  
C. Presentación en subred pública, aplicación y base de datos en subredes privadas  
D. Presentación y aplicación en subredes públicas, base de datos en subred privada  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- La capa de presentación (servidores web) necesita acceso a Internet: subred pública
- La capa de aplicación no necesita acceso directo a Internet: subred privada
- La capa de base de datos debe estar aislada: subred privada
- Sigue el principio de seguridad de defensa en profundidad
- La capa de aplicación accede a Internet mediante NAT Gateway
- La base de datos no tiene acceso a Internet
- Minimiza la superficie de ataque

**Referencias:** Arquitectura de tres capas, prácticas recomendadas de seguridad
</details>

---

### Pregunta 11
Una empresa necesita orquestar un flujo de trabajo complejo con varias funciones Lambda, gestión de errores y lógica de reintentos. ¿Qué servicio se debe utilizar?

A. EventBridge  
B. SNS con suscripciones Lambda  
C. AWS Step Functions  
D. SQS con desencadenadores Lambda  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Step Functions orquesta flujos de trabajo con máquinas de estado
- Gestión de errores y lógica de reintentos integradas
- Diseñador visual de flujos de trabajo
- Se integra con Lambda y otros servicios de AWS
- Ideal para flujos de trabajo complejos de varios pasos
- EventBridge enruta eventos, pero no orquesta
- SNS/SQS no proporcionan orquestación de flujos de trabajo

**Referencias:** Step Functions, orquestación sin servidor
</details>

---

### Pregunta 12
Una aplicación desplegada en varias regiones necesita una base de datos que admita escrituras en varias regiones con resolución automática de conflictos. ¿Qué base de datos se debe utilizar?

A. RDS con réplicas de lectura entre regiones  
B. Aurora Global Database  
C. DynamoDB Global Tables  
D. Redshift con instantáneas entre regiones  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- DynamoDB Global Tables admite escrituras activo-activo en varias regiones
- Resolución automática de conflictos (gana el último escritor)
- Replicación multimáster
- Las réplicas de RDS son de solo lectura
- Aurora Global Database tiene una región primaria para escrituras
- Redshift es para analítica, no para escrituras en varias regiones

**Referencias:** DynamoDB Global Tables, arquitectura multirregión
</details>

---

### Pregunta 13
Una empresa quiere implementar un patrón de mensajería de publicación/suscripción en el que varios consumidores reciban el mismo mensaje. ¿Qué servicio se debe utilizar?

A. Cola estándar de Amazon SQS  
B. Cola FIFO de Amazon SQS  
C. Amazon SNS  
D. Amazon Kinesis Data Streams  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- SNS es un servicio de mensajería de publicación/suscripción
- Se publica un mensaje en un tema y lo reciben varios suscriptores
- Patrón fan-out
- Caso de uso clásico de publicación/suscripción
- SQS es punto a punto (un consumidor por mensaje)
- Kinesis permite varios consumidores, pero es para datos en streaming

**Referencias:** SNS, patrón de publicación/suscripción
</details>

---

### Pregunta 14
Una aplicación necesita procesar imágenes subidas: redimensionarlas, aplicar filtros y actualizar la base de datos. El procesamiento puede tardar varios minutos. ¿Qué arquitectura garantiza un procesamiento fiable?

A. API Gateway → Lambda (procesamiento síncrono)  
B. API Gateway → Lambda → S3 → Lambda (desencadenada por S3) → DynamoDB  
C. Instancias EC2 que sondean S3  
D. Subir directamente a EC2 para su procesamiento  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- La subida desencadena la primera Lambda para guardar en S3
- El evento de S3 desencadena la segunda Lambda para el procesamiento (asíncrono)
- Procesamiento desacoplado y fiable
- Lambda puede ejecutarse hasta 15 minutos
- Opción A: API Gateway tiene un tiempo de espera de 29 segundos
- Opción C: sondeo ineficiente
- Opción D: sin escalado automático, no es sin servidor

**Referencias:** Arquitectura basada en eventos, procesamiento asíncrono
</details>

---

### Pregunta 15
Una aplicación financiera requiere transacciones ACID en varias tablas. La base de datos debe escalar para el tráfico de lectura. ¿Qué solución de base de datos se debe utilizar?

A. DynamoDB  
B. Amazon Aurora con réplicas de lectura  
C. Amazon Redshift  
D. ElastiCache  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Aurora admite transacciones ACID (base de datos relacional)
- Las réplicas de lectura escalan el tráfico de lectura (hasta 15 réplicas)
- Mejor rendimiento que RDS estándar
- DynamoDB no admite ACID tradicional en varios elementos
- Redshift es para analítica, no para cargas transaccionales
- ElastiCache es para caché, no para una base de datos principal

**Referencias:** Aurora, transacciones ACID
</details>

---

### Pregunta 16
Una empresa necesita asegurarse de que su aplicación web pueda gestionar un aumento repentino de tráfico de 10 veces durante los lanzamientos de productos. ¿Qué patrón arquitectónico se debe implementar?

A. Capacidad estática con escalado manual  
B. Auto Scaling con seguimiento de objetivos basado en la utilización de CPU  
C. Precalentamiento con escalado programado  
D. Arquitectura sin servidor con Lambda y DynamoDB bajo demanda  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: D**

**Explicación:**
- Sin servidor escala automáticamente sin precalentamiento
- Lambda escala a miles de ejecuciones simultáneas
- DynamoDB bajo demanda escala con el tráfico
- No se requiere planificación de capacidad
- La opción A no escala
- La opción B tiene un retardo de escalado
- La opción C requiere predecir la hora de lanzamiento
- Sin servidor gestiona mejor los picos impredecibles

**Referencias:** Arquitectura sin servidor, escalado elástico
</details>

---

### Pregunta 17
Una aplicación utiliza CloudFront, ALB, EC2 y RDS. Los usuarios de una región específica experimentan un rendimiento lento. ¿Cuál es la causa MÁS probable y la solución?

A. Aumentar el tamaño de la instancia EC2  
B. Desplegar la pila de aplicaciones en la región del usuario con enrutamiento basado en latencia de Route 53  
C. Habilitar la compresión de CloudFront  
D. Actualizar a IOPS provisionadas para RDS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- El despliegue regional reduce la latencia para los usuarios locales
- El enrutamiento basado en latencia de Route 53 dirige a la región más cercana
- CloudFront cachea contenido estático, pero el contenido dinámico va al origen
- Se necesita un despliegue en varias regiones para el contenido dinámico
- Aumentar el tamaño de la instancia no reduce la latencia de red
- La compresión ayuda, pero no resuelve la latencia regional
- Las IOPS no afectan a la latencia de red

**Referencias:** Arquitectura multirregión, optimización de latencia
</details>

---

### Pregunta 18
Una empresa quiere implementar seguridad de defensa en profundidad para su aplicación web. ¿Qué combinación de servicios se debe utilizar?

A. Solo grupos de seguridad  
B. WAF + Shield + grupos de seguridad + NACL + cifrado KMS  
C. Políticas de IAM y grupos de seguridad  
D. CloudFront solo con HTTPS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- La defensa en profundidad requiere varias capas de seguridad
- WAF: protección de la capa de aplicación (OWASP Top 10)
- Shield: protección contra DDoS
- Grupos de seguridad: cortafuegos a nivel de instancia
- NACL: cortafuegos a nivel de subred
- KMS: cifrado de datos
- El enfoque por capas proporciona una seguridad integral
- La seguridad de una sola capa es insuficiente

**Referencias:** Defensa en profundidad, patrones de seguridad
</details>

---

### Pregunta 19
Una aplicación de procesamiento por lotes necesita leer mensajes de una cola, procesarlos y eliminar los mensajes solo después de un procesamiento exitoso. ¿Qué servicio y patrón se deben utilizar?

A. SNS con eliminación inmediata  
B. SQS con tiempo de espera de visibilidad y eliminación explícita  
C. Kinesis con puntos de control  
D. EventBridge con Lambda  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- SQS admite el tiempo de espera de visibilidad (oculta el mensaje durante el procesamiento)
- El mensaje solo se elimina después de una llamada explícita a DeleteMessage
- Garantiza que el mensaje no se pierda si falla el procesamiento
- Si falla el procesamiento, el mensaje vuelve a ser visible
- SNS no conserva los mensajes
- Kinesis es para streaming, no para el patrón de cola
- EventBridge no proporciona persistencia de mensajes

**Referencias:** SQS, patrones de procesamiento de mensajes
</details>

---

### Pregunta 20
Una empresa quiere optimizar los costes de un entorno de desarrollo que se ejecuta de lunes a viernes, de 9:00 a 18:00. El entorno utiliza EC2, RDS y NAT Gateway. ¿Qué se debe hacer?

A. Usar instancias reservadas  
B. Usar Instance Scheduler para iniciar/detener recursos fuera del horario laboral  
C. Migrar a sin servidor  
D. Usar instancias Spot  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Instance Scheduler inicia/detiene recursos automáticamente según una programación
- Ahorra costes durante las noches y los fines de semana (65 % de la semana)
- Funciona con EC2 y RDS
- Las instancias reservadas requieren un compromiso de 1-3 años y no detienen los recursos
- Sin servidor puede no admitir todas las cargas de trabajo
- Las instancias Spot pueden interrumpirse durante el horario laboral
- La detención/inicio programados son la opción más rentable para entornos de desarrollo

**Referencias:** Optimización de costes, Instance Scheduler
</details>

---

## Resumen

### Conceptos clave evaluados:
1. **Arquitectura sin servidor**: S3, CloudFront, API Gateway, Lambda, DynamoDB
2. **Alta disponibilidad**: Multi-AZ, Auto Scaling, equilibrio de carga
3. **Recuperación ante desastres**: copia de seguridad y restauración, Pilot Light, Warm Standby, multisitio
4. **Microservicios**: desacoplamiento de servicios, SQS, SNS, EventBridge
5. **Caché**: CloudFront, API Gateway, ElastiCache, DAX
6. **Basado en eventos**: EventBridge, SNS, SQS, desencadenadores Lambda
7. **Optimización de costes**: dimensionamiento adecuado, Spot, reservadas, programación
8. **Seguridad**: defensa en profundidad, varias capas
9. **Arquitectura de tres capas**: ubicación en subredes públicas/privadas
10. **Arquitectura global**: varias regiones, CloudFront, Route 53

### Consejos para el examen:
- ✅ Multi-AZ para alta disponibilidad dentro de una región
- ✅ Varias regiones para recuperación ante desastres y rendimiento global
- ✅ Sin servidor minimiza la sobrecarga operativa y los costes
- ✅ Usar SQS para desacoplar componentes y gestionar picos de tráfico
- ✅ El almacenamiento en caché en varias capas reduce la carga y la latencia
- ✅ Las instancias Spot ahorran hasta un 90 % en cargas tolerantes a fallos
- ✅ La defensa en profundidad requiere varias capas de seguridad
- ✅ Pilot Light para RPO/RTO medios a un coste razonable
- ✅ EventBridge para enrutar eventos, Step Functions para orquestar
- ✅ Subredes privadas para las capas de aplicación y base de datos

---

> **Nota de revisión:** en la pregunta 15 se afirma que DynamoDB no admite ACID tradicional en varios elementos; DynamoDB ofrece transacciones ACID con `TransactWriteItems` y `TransactGetItems` (hasta 100 elementos), aunque Aurora sigue siendo la opción relacional adecuada para el escenario. Se conserva la explicación original.

> **Nota de revisión:** en la pregunta 20, Instance Scheduler no admite NAT Gateway, por lo que su coste por horas seguiría acumulándose. Además, el horario indicado (45 de 168 horas semanales) deja fuera aproximadamente el 73 % de la semana, no el 65 %.
