# Monitorización y gestión - Preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales del examen** de certificación de AWS.

## Preguntas estándar del examen (SAA-C03)

---

### Pregunta 1
Una empresa quiere monitorizar la utilización de memoria de sus instancias EC2 y activar una alarma cuando el uso de memoria supere el 80 %. ¿Qué combinación de acciones debería tomar el arquitecto de soluciones?

A. Habilitar la monitorización detallada en las instancias EC2 y crear una alarma de CloudWatch sobre la métrica de memoria predeterminada  
B. Instalar CloudWatch Agent en las instancias EC2, configurarlo para enviar métricas de memoria y crear una alarma de CloudWatch  
C. Usar AWS Systems Manager Session Manager para ver las métricas de memoria y crear alertas manualmente  
D. Habilitar el registro de CloudTrail y usar CloudWatch Logs Insights para consultar el uso de memoria  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Las instancias EC2 NO envían métricas de memoria de forma predeterminada
- Hay que instalar CloudWatch Agent para recopilar métricas de memoria
- Una vez que el agente envía métricas a CloudWatch, se pueden crear alarmas
- La opción A es incorrecta porque la memoria no es una métrica predeterminada
- La opción C no proporciona alertas automatizadas
- La opción D sirve para auditar llamadas a la API, no métricas de rendimiento

**Referencias:** CloudWatch Agent, monitorización de EC2, métricas personalizadas
</details>

---

### Pregunta 2
Un equipo de seguridad necesita identificar qué usuario de IAM terminó una instancia EC2 crítica la semana pasada. ¿Qué servicio de AWS debería usar?

A. Amazon CloudWatch Logs  
B. AWS Config  
C. AWS CloudTrail  
D. AWS Systems Manager  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- CloudTrail registra las llamadas a la API, incluido QUIÉN las realizó
- Realiza un seguimiento de eventos de administración como TerminateInstances
- Los registros de CloudTrail incluyen la identidad del usuario, la marca de tiempo y la acción
- La opción A (CloudWatch Logs) monitoriza registros de aplicaciones, no llamadas a la API
- La opción B (Config) realiza un seguimiento de la configuración de recursos, no de quién hizo los cambios
- La opción D (Systems Manager) sirve para la gestión operativa

**Referencias:** CloudTrail, auditoría de llamadas a la API, gobernanza
</details>

---

### Pregunta 3
Una empresa necesita garantizar que todos los buckets de S3 tengan el versionado habilitado y recibir notificaciones automáticas cuando se incumpla este requisito. ¿Qué servicio de AWS se debería usar?

A. AWS CloudTrail con CloudWatch Logs  
B. Amazon CloudWatch con métricas personalizadas  
C. AWS Config con reglas administradas por AWS  
D. AWS Systems Manager State Manager  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- AWS Config evalúa las configuraciones de recursos según reglas
- La regla administrada `s3-bucket-versioning-enabled` comprueba el versionado
- Config puede enviar notificaciones a SNS cuando un recurso no es compatible
- CloudTrail realiza un seguimiento de quién hizo los cambios, pero no evalúa el cumplimiento
- CloudWatch monitoriza métricas de rendimiento, no el cumplimiento de la configuración
- Systems Manager State Manager sirve para la configuración de instancias EC2

**Referencias:** AWS Config, reglas de Config, auditoría de cumplimiento
</details>

---

### Pregunta 4
Un arquitecto de soluciones necesita acceder a instancias EC2 para solucionar problemas sin abrir el puerto 22 ni gestionar claves SSH. ¿Qué servicio de AWS proporciona esta capacidad?

A. AWS CloudShell  
B. AWS Systems Manager Session Manager  
C. Amazon EC2 Instance Connect  
D. AWS Direct Connect  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Session Manager proporciona acceso seguro por shell sin claves SSH ni puertos abiertos
- Usa permisos de IAM para el control de acceso
- Los registros de sesión se pueden enviar a S3 o CloudWatch Logs
- EC2 Instance Connect sigue necesitando que el puerto 22 esté abierto
- CloudShell sirve para ejecutar comandos de AWS CLI, no para acceder a instancias
- Direct Connect sirve para la conectividad de red

**Referencias:** Systems Manager Session Manager, acceso seguro
</details>

---

### Pregunta 5
Una empresa quiere aplicar parches automáticamente a todas las instancias EC2 de su parque durante una ventana de mantenimiento programada. ¿Qué servicio de AWS debería usar?

A. AWS CloudFormation con scripts personalizados  
B. AWS Systems Manager Patch Manager  
C. Amazon EventBridge con Lambda  
D. AWS Config con acciones de remediación  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Patch Manager automatiza la aplicación de parches del sistema operativo y de las aplicaciones
- Las ventanas de mantenimiento definen cuándo aplicar los parches
- Las líneas base de parches especifican qué parches instalar
- CloudFormation sirve para infraestructura como código, no para aplicar parches
- EventBridge podría activar la aplicación de parches, pero no está diseñado específicamente para ello
- Config evalúa el cumplimiento, pero no aplica parches

**Referencias:** Systems Manager Patch Manager, ventanas de mantenimiento
</details>

---

### Pregunta 6
Una aplicación escribe datos de registro en CloudWatch Logs. El equipo de operaciones necesita recibir una alerta cuando la palabra «ERROR» aparezca más de 10 veces en 5 minutos. ¿Cómo se debería configurar?

A. Usar CloudWatch Logs Insights para buscar errores y comprobarlos manualmente  
B. Crear un filtro de métricas para contar las apariciones de «ERROR» y después crear una alarma sobre esa métrica  
C. Exportar los registros a S3 y usar Athena para buscar errores  
D. Usar CloudTrail para realizar un seguimiento de los eventos de error y crear notificaciones de SNS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Los filtros de métricas extraen métricas de los datos de registro
- El patrón de filtro puede contar las apariciones de «ERROR»
- La alarma de CloudWatch puede activarse sobre la métrica personalizada
- Esto proporciona alertas automatizadas en tiempo real
- La opción A requiere intervención manual
- La opción C añade complejidad innecesaria y no es en tiempo real
- CloudTrail sirve para llamadas a la API, no para registros de aplicaciones

**Referencias:** CloudWatch Logs, filtros de métricas, alarmas de CloudWatch
</details>

---

### Pregunta 7
Una empresa necesita realizar un seguimiento de todos los cambios de configuración de los grupos de seguridad en varias cuentas y regiones de AWS. ¿Cuál es la solución MÁS eficiente?

A. Habilitar CloudTrail en cada cuenta y región  
B. Crear funciones de Lambda para monitorizar los cambios en los grupos de seguridad  
C. Usar AWS Config con un Config Aggregator  
D. Usar CloudWatch Events en cada región  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- AWS Config registra los cambios de configuración de recursos
- Config Aggregator proporciona una vista centralizada entre cuentas y regiones
- Realiza un seguimiento del historial de configuración y de las relaciones
- CloudTrail realiza un seguimiento de quién hizo los cambios, pero no agrega configuraciones
- Lambda requeriría desarrollo y mantenimiento personalizados
- CloudWatch Events podría detectar cambios, pero no proporciona un seguimiento histórico

**Referencias:** AWS Config, Config Aggregator, gestión de varias cuentas
</details>

---

### Pregunta 8
Un arquitecto de soluciones necesita ejecutar un script en todas las instancias EC2 del parque sin acceso SSH. El script debe instalar actualizaciones de seguridad. ¿Qué servicio proporciona esta capacidad?

A. AWS Systems Manager Run Command  
B. AWS Lambda con la API de EC2  
C. Amazon CloudWatch Events  
D. AWS Config Remediation  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Run Command ejecuta comandos en instancias administradas de forma remota
- No requiere SSH y usa permisos de IAM
- Proporciona control de tasa y gestión de errores
- El historial de comandos se registra en CloudTrail
- Lambda podría invocar Run Command, pero no es la solución directa
- CloudWatch Events puede activar Run Command, pero no es el servicio de ejecución
- Config Remediation usa documentos de automatización de SSM

**Referencias:** Systems Manager Run Command, gestión de parques de instancias
</details>

---

### Pregunta 9
Una organización quiere detectar actividad de API inusual, como un aumento repentino de la creación de instancias EC2. ¿Qué característica de CloudTrail se debería habilitar?

A. Eventos de datos de CloudTrail  
B. Eventos de administración de CloudTrail  
C. Eventos de Insights de CloudTrail  
D. Rastros multirregión de CloudTrail  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- CloudTrail Insights usa aprendizaje automático para detectar actividad inusual
- Identifica anomalías como aumentos en el aprovisionamiento de recursos o en acciones de IAM
- Los eventos de administración registran llamadas a la API, pero no detectan anomalías
- Los eventos de datos registran operaciones de gran volumen (objetos de S3, invocaciones de Lambda)
- Los rastros multirregión recopilan registros, pero no analizan patrones

**Referencias:** CloudTrail Insights, detección de anomalías
</details>

---

### Pregunta 10
Una empresa necesita almacenar registros de CloudWatch Logs durante 10 años para cumplir requisitos de cumplimiento. ¿Cuál es el enfoque MÁS rentable?

A. Mantener los registros en CloudWatch Logs con una retención de 10 años  
B. Exportar los registros a S3 y después transferirlos a S3 Glacier Deep Archive  
C. Exportar los registros a S3 y usar S3 Intelligent-Tiering  
D. Transmitir los registros a Kinesis Data Firehose y almacenarlos en Redshift  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- La retención de CloudWatch Logs es costosa para el almacenamiento a largo plazo
- Exportar a S3 proporciona un almacenamiento a largo plazo rentable
- S3 Glacier Deep Archive es la opción más económica para archivo (0,00099 USD por GB al mes)
- S3 Intelligent-Tiering es más costoso que Glacier Deep Archive
- Redshift sirve para analítica, no para archivo rentable

**Referencias:** exportación de CloudWatch Logs, S3 Glacier Deep Archive, optimización de costos
</details>

---

### Pregunta 11
Un equipo de desarrollo necesita consultar registros de aplicaciones para solucionar problemas. Los registros están almacenados en CloudWatch Logs. ¿Qué característica debería usar para el análisis ad hoc de registros?

A. Métricas de CloudWatch  
B. CloudWatch Logs Insights  
C. Paneles de control de CloudWatch  
D. Alarmas de CloudWatch  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- CloudWatch Logs Insights proporciona analítica interactiva de registros
- Lenguaje de consulta específico para buscar y analizar registros
- Puede encontrar errores, contar eventos y calcular percentiles
- Las métricas sirven para datos numéricos de rendimiento
- Los paneles de control visualizan, pero no consultan
- Las alarmas se activan según umbrales

**Referencias:** CloudWatch Logs Insights, analítica de registros
</details>

---

### Pregunta 12
Una empresa quiere corregir automáticamente recursos que no cumplen las reglas. Por ejemplo, cuando se crea un bucket de S3 sin cifrado, debería cifrarse automáticamente. ¿Qué solución lo consigue?

A. Reglas de AWS Config con remediación automática mediante documentos de automatización de SSM  
B. CloudWatch Events con funciones de Lambda  
C. AWS CloudTrail con notificaciones de SNS  
D. Systems Manager State Manager  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- Las reglas de Config evalúan el cumplimiento
- La remediación automática usa documentos de automatización de SSM
- Puede activar la remediación cuando los recursos dejan de ser compatibles
- CloudWatch Events podría funcionar, pero Config está diseñado específicamente para el cumplimiento
- CloudTrail solo registra cambios, no aplica remediaciones
- State Manager mantiene la configuración de EC2, no la de S3

**Referencias:** AWS Config, remediación automática, automatización de SSM
</details>

---

### Pregunta 13
Un arquitecto de soluciones necesita almacenar datos de configuración sensibles, como contraseñas de bases de datos, a los que puedan acceder instancias EC2 y funciones de Lambda. La solución debe admitir cifrado e historial de versiones. ¿Qué servicio se debería usar?

A. AWS Secrets Manager  
B. AWS Systems Manager Parameter Store  
C. Amazon S3 con versionado  
D. AWS Config  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Parameter Store almacena de forma segura datos de configuración y secretos
- Admite cifrado con KMS
- Mantiene un historial de versiones
- Se integra con EC2, Lambda y CloudFormation
- Secrets Manager también sería válido, pero es más costoso (incluye rotación automática)
- En el contexto del examen, Parameter Store forma parte de Systems Manager
- S3 no está diseñado para la gestión de configuración
- Config sirve para el seguimiento del cumplimiento

**Referencias:** Systems Manager Parameter Store, gestión de secretos
</details>

> **Nota de revisión:** la pregunta 13 no especifica rotación automática ni prioridad de costo; tanto Parameter Store como Secrets Manager admiten cifrado e historial de versiones. Secrets Manager está orientado específicamente a secretos y rotación automática, mientras que Parameter Store suele ser más económico para configuración. La explicación ya reconoce que Secrets Manager también sería válido.

---

### Pregunta 14
Una empresa tiene una aplicación multirregión y necesita crear un panel de control unificado que muestre métricas de CloudWatch de todas las regiones. ¿Es posible?

A. No, los paneles de control de CloudWatch solo son específicos de una región  
B. Sí, los paneles de control de CloudWatch admiten métricas entre regiones  
C. Sí, pero solo con CloudWatch Logs, no con métricas  
D. Sí, pero requiere CloudWatch Events para agregar datos  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Los paneles de control de CloudWatch admiten vistas entre regiones y entre cuentas
- Se pueden añadir gráficos de varias regiones a un único panel de control
- Vista global de aplicaciones distribuidas
- No se necesita ningún servicio de agregación adicional

**Referencias:** paneles de control de CloudWatch, monitorización entre regiones
</details>

---

### Pregunta 15
Un equipo de operaciones necesita recopilar metadatos de todas las instancias EC2, incluidas las aplicaciones instaladas, los detalles del sistema operativo y la configuración de red. ¿Qué característica de Systems Manager debería usar?

A. Systems Manager Session Manager  
B. Systems Manager Inventory  
C. Systems Manager Patch Manager  
D. Systems Manager Run Command  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Systems Manager Inventory recopila metadatos de instancias administradas
- Reúne información sobre el sistema operativo, las aplicaciones y la configuración de red
- Se puede consultar y visualizar con el panel de control de Inventory
- Session Manager sirve para el acceso por shell
- Patch Manager sirve para aplicar parches
- Run Command ejecuta comandos

**Referencias:** Systems Manager Inventory, recopilación de metadatos
</details>

---

### Pregunta 16
Una empresa necesita garantizar que los registros de CloudTrail no se hayan manipulado para las auditorías de cumplimiento. ¿Qué característica se debería habilitar?

A. Rastros multirregión de CloudTrail  
B. Validación de integridad de archivos de registro de CloudTrail  
C. CloudTrail Insights  
D. Eventos de datos de CloudTrail  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- La validación de integridad de archivos de registro usa firmas digitales
- Garantiza que los registros no se han modificado después de la entrega
- Es necesaria para el cumplimiento y las investigaciones forenses
- Los rastros multirregión permiten el registro en varias regiones
- Insights detecta actividad inusual
- Los eventos de datos registran operaciones sobre recursos

**Referencias:** CloudTrail, integridad de registros, cumplimiento
</details>

---

### Pregunta 17
Un arquitecto de soluciones necesita procesar registros de CloudWatch Logs en tiempo real y enviar los datos filtrados a una aplicación de analítica. ¿Qué solución se debería usar?

A. Exportar los registros a S3 y usar Athena  
B. Usar suscripciones de CloudWatch Logs con Kinesis Data Streams  
C. Usar CloudWatch Logs Insights con consultas programadas  
D. Exportar los registros a S3 y usar Lambda  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Las suscripciones de CloudWatch Logs permiten el procesamiento en tiempo real
- Se puede enviar a Kinesis Data Streams para analítica en tiempo real
- También admite Kinesis Data Firehose y Lambda
- La exportación a S3 no es en tiempo real (proceso por lotes)
- Logs Insights sirve para consultas ad hoc, no para streaming

**Referencias:** suscripciones de CloudWatch Logs, procesamiento en tiempo real
</details>

---

### Pregunta 18
Una empresa quiere saber cuándo se adjuntó una política de IAM específica a un rol y ver el historial completo de configuración. ¿Qué servicio proporciona esta capacidad?

A. Solo AWS CloudTrail  
B. Solo AWS Config  
C. Tanto CloudTrail como Config  
D. IAM Access Analyzer  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- CloudTrail muestra QUIÉN adjuntó la política y CUÁNDO (detalles de la llamada a la API)
- Config muestra el historial de configuración y la cronología de cambios
- Ambos servicios se complementan para obtener una visibilidad completa
- CloudTrail: "quién hizo qué y cuándo"
- Config: "cómo es ahora y cómo ha cambiado a lo largo del tiempo"
- IAM Access Analyzer analiza políticas de recursos en busca de acceso externo

**Referencias:** CloudTrail frente a Config, historial de configuración
</details>

---

### Pregunta 19
Una aplicación necesita mantener un estado deseado en instancias EC2, garantizando que un software específico esté siempre instalado y en ejecución. ¿Qué característica de Systems Manager se debería usar?

A. Systems Manager Run Command  
B. Systems Manager State Manager  
C. Systems Manager Automation  
D. Systems Manager Patch Manager  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- State Manager mantiene la configuración del estado deseado
- Crea asociaciones entre documentos e instancias
- Aplica la configuración de forma continua
- Run Command ejecuta comandos puntuales
- Automation ejecuta flujos de trabajo
- Patch Manager se encarga de la aplicación de parches

**Referencias:** Systems Manager State Manager, gestión de configuración
</details>

---

### Pregunta 20
Una empresa necesita consultar 5 años de registros de CloudTrail para investigar incidentes de seguridad. ¿Cuál es la solución MÁS eficiente?

A. Descargar todos los registros de S3 y usar herramientas locales  
B. Usar Amazon Athena para consultar los registros de CloudTrail en S3  
C. Usar CloudTrail Lake para consultar los registros con SQL  
D. Importar los registros en Elasticsearch  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- CloudTrail Lake está diseñado específicamente para consultar registros de CloudTrail
- Usa SQL para consultar eventos
- Puede retener eventos hasta 7 años
- Agrega registros de varias cuentas y regiones
- Athena podría funcionar, pero CloudTrail Lake está optimizado para este caso de uso
- La opción A es ineficiente y no escala
- Elasticsearch añade complejidad innecesaria

**Referencias:** CloudTrail Lake, consulta y análisis de registros
</details>

---

## Resumen

### Conceptos clave evaluados:
1. **CloudWatch**: métricas, registros, alarmas, paneles de control, agente
2. **CloudTrail**: auditoría de API, quién/qué/cuándo, integridad de registros
3. **AWS Config**: seguimiento de configuración, reglas de cumplimiento, remediación
4. **Systems Manager**: Session Manager, Patch Manager, Run Command, State Manager, Parameter Store, Inventory
5. **Comparaciones de servicios**: CloudTrail frente a Config frente a CloudWatch

### Consejos para el examen:
- ✅ Las métricas de memoria de EC2 requieren CloudWatch Agent
- ✅ CloudTrail para "quién hizo los cambios"
- ✅ Config para "cómo es el recurso"
- ✅ Session Manager elimina la necesidad de claves SSH y puertos abiertos
- ✅ Los filtros de métricas crean métricas a partir de datos de registro
- ✅ Config Aggregator para el cumplimiento entre cuentas y regiones
- ✅ CloudTrail Insights detecta actividad de API inusual
- ✅ Parameter Store para la gestión de configuración y secretos
