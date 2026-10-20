# Fundamentos de AWS: preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales** del examen de certificación de AWS.

## Preguntas con formato de examen (SAA-C03)

---

### Pregunta 1
Una empresa está implementando una nueva aplicación en AWS y necesita garantizar el máximo nivel de disponibilidad y tolerancia a fallos. La aplicación debe seguir funcionando aunque falle un centro de datos completo. ¿Qué componente de la infraestructura de AWS debería utilizarse?

A. Implementar en varias ubicaciones de borde  
B. Implementar en varias zonas de disponibilidad dentro de una única región  
C. Implementar en varias regiones  
D. Implementar usando zonas locales de AWS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Las zonas de disponibilidad (AZ) son centros de datos separados dentro de una región
- Implementar en varias AZ protege frente al fallo de un centro de datos
- Es el enfoque estándar para la alta disponibilidad dentro de una región
- La opción C (varias regiones) es para la recuperación de desastres, no solo para el fallo de un centro de datos
- Las ubicaciones de borde son para la entrega de contenido, no para alojar aplicaciones
- Las zonas locales son para latencia ultrabaja, pero no ofrecen la misma tolerancia a fallos

**Referencias:** Infraestructura global de AWS; Marco de AWS Well-Architected: pilar de fiabilidad
</details>

---

### Pregunta 2
Un arquitecto de soluciones necesita diseñar una solución que minimice la latencia para los usuarios que acceden a contenido estático en todo el mundo. ¿Qué combinación de servicios de AWS debería utilizarse?

A. Amazon S3 con replicación entre regiones  
B. Amazon CloudFront con S3 como origen  
C. Amazon S3 con Transfer Acceleration  
D. Varias instancias EC2 en regiones diferentes  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- CloudFront es la red de entrega de contenido (CDN) de AWS, con más de 400 ubicaciones de borde en todo el mundo
- Almacena el contenido en caché cerca de los usuarios, lo que minimiza la latencia
- S3 actúa como origen del contenido estático
- La opción A proporciona redundancia, pero no optimiza la latencia
- La opción C acelera las cargas, no las descargas
- La opción D no es rentable y es compleja de administrar

**Referencias:** CloudFront, ubicaciones de borde e infraestructura global
</details>

---

### Pregunta 3
Según el modelo de responsabilidad compartida de AWS, ¿cuál de las siguientes es responsabilidad de AWS?

A. El cifrado de los datos en reposo en S3  
B. La gestión de parches de los sistemas operativos invitados en EC2  
C. La seguridad física de los centros de datos  
D. La configuración de los grupos de seguridad  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- AWS es responsable de la «seguridad DE la nube»: infraestructura física
- Esto incluye centros de datos, hardware e instalaciones
- Los clientes son responsables de la «seguridad EN la nube»
- Las opciones A, B y D son responsabilidades del cliente
- Los clientes deciden si cifran, aplican parches al sistema operativo y configuran la seguridad

**Referencias:** Modelo de responsabilidad compartida de AWS
</details>

---

### Pregunta 4
Una empresa emergente quiere implementar una aplicación sin administrar servidores, sistemas operativos ni entornos de ejecución. ¿Qué categoría de servicios de AWS se ajusta mejor a este requisito?

A. Infrastructure as a Service (IaaS)  
B. Platform as a Service (PaaS)  
C. Software as a Service (SaaS)  
D. Function as a Service (FaaS)  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Los servicios PaaS (como Elastic Beanstalk) abstraen la administración de la infraestructura
- Los usuarios implementan código sin administrar servidores ni sistemas operativos
- IaaS (como EC2) requiere administrar máquinas virtuales
- SaaS son aplicaciones totalmente administradas (como Amazon Chime)
- FaaS (como Lambda) está basado en eventos y no suele usarse para aplicaciones completas
- PaaS es la mejor opción para implementar aplicaciones sin administrar la infraestructura

**Referencias:** Categorías de servicios de AWS y modelos de computación en la nube
</details>

---

### Pregunta 5
Una empresa tiene requisitos normativos que exigen que los datos almacenados en AWS no salgan de una ubicación geográfica específica. ¿Cómo se puede lograr?

A. Habilitar AWS GuardDuty  
B. Elegir la región de AWS adecuada y no habilitar funciones entre regiones  
C. Usar AWS Organizations con políticas de control de servicios  
D. Habilitar AWS CloudTrail  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Los datos de una región de AWS permanecen en esa región a menos que usted configure explícitamente lo contrario
- No configurar replicación, copias de seguridad ni transferencia de datos entre regiones garantiza la residencia de los datos
- GuardDuty es para la detección de amenazas, no para la residencia de los datos
- Las SCP pueden aplicar políticas, pero la clave es elegir la región adecuada
- CloudTrail es para el registro, no para la residencia de los datos
- Control principal: seleccionar la región y no configurar servicios entre regiones

**Referencias:** Regiones de AWS, soberanía de los datos y cumplimiento
</details>

---

### Pregunta 6
¿Qué pilar del Marco de AWS Well-Architected se centra en la capacidad de recuperarse de los fallos y adquirir recursos de computación dinámicamente para satisfacer la demanda?

A. Excelencia operativa  
B. Seguridad  
C. Fiabilidad  
D. Eficiencia del rendimiento  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- El pilar de fiabilidad se centra en la recuperación de fallos y en mantener la funcionalidad de la carga de trabajo
- Aspectos clave: tolerancia a fallos, recuperación de desastres y autocorrección
- La excelencia operativa se centra en las operaciones y el monitoreo
- La seguridad se centra en proteger la información y los sistemas
- La eficiencia del rendimiento se centra en usar los recursos de forma eficiente

**Referencias:** Marco de AWS Well-Architected: pilar de fiabilidad
</details>

---

### Pregunta 7
Una empresa quiere estimar el costo de ejecutar su infraestructura de AWS planificada antes de la implementación. ¿Qué herramienta de AWS debería usar?

A. AWS Cost Explorer  
B. AWS Budgets  
C. AWS Pricing Calculator  
D. AWS Cost and Usage Report  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- AWS Pricing Calculator estima los costos de arquitecturas planificadas
- Cost Explorer analiza los costos existentes o históricos
- AWS Budgets establece alertas de presupuesto
- Cost and Usage Report proporciona datos de facturación detallados
- Para estimar ANTES de la implementación, la respuesta correcta es Pricing Calculator

**Referencias:** Herramientas de precios de AWS y gestión de costos
</details>

---

### Pregunta 8
Una aplicación requiere una latencia de 15 milisegundos o menos para los usuarios de un área metropolitana específica. ¿Qué componente de la infraestructura de AWS debería utilizarse?

A. Región de AWS  
B. Zona de disponibilidad  
C. Zona local de AWS  
D. Zona de Wavelength de AWS  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Las zonas locales de AWS acercan la computación, el almacenamiento y las bases de datos a los usuarios finales
- Diseñadas para requisitos de latencia de un solo dígito de milisegundos
- Se ubican en áreas metropolitanas para aplicaciones de latencia ultrabaja
- Las zonas de Wavelength son para computación de borde 5G
- Las regiones y AZ convencionales pueden no cumplir los requisitos de latencia ultrabaja

**Referencias:** Zonas locales de AWS e infraestructura global
</details>

---

### Pregunta 9
¿Qué servicio de AWS proporciona una interfaz unificada para administrar varias cuentas de AWS dentro de una organización?

A. AWS IAM  
B. AWS Organizations  
C. AWS Control Tower  
D. AWS Systems Manager  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- AWS Organizations administra varias cuentas de AWS de forma centralizada
- Proporciona facturación consolidada, creación de cuentas y administración de políticas
- IAM administra los permisos dentro de una cuenta
- Control Tower configura entornos de varias cuentas (utiliza Organizations por debajo)
- Systems Manager administra recursos de AWS, no cuentas
- Respuesta directa para la administración de varias cuentas: Organizations

**Referencias:** AWS Organizations y administración de cuentas
</details>

---

### Pregunta 10
Según el Marco de AWS Well-Architected, ¿qué principio de diseño se recomienda para el pilar de seguridad?

A. Implementar una base sólida de identidades  
B. Expandirse globalmente en minutos  
C. Dejar de gastar dinero en operaciones de centros de datos  
D. Implementar bucles de retroalimentación  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A**

**Explicación:**
- «Implementar una base sólida de identidades» es un principio del pilar de seguridad
- Incluye: mínimo privilegio, separación de funciones y administración centralizada de identidades
- La opción B se relaciona con la implementación global (un beneficio general de AWS)
- La opción C es una ventaja de la nube, no un principio de seguridad
- La opción D se relaciona con el pilar de excelencia operativa

**Referencias:** Marco de AWS Well-Architected: principios de diseño del pilar de seguridad
</details>

---

### Pregunta 11
Una empresa quiere usar AWS CLI para administrar recursos, pero quiere evitar incorporar credenciales a largo plazo en sus scripts. ¿Cuál es la MEJOR práctica?

A. Usar las credenciales de la cuenta raíz  
B. Crear un usuario de IAM y almacenar las credenciales en el script  
C. Usar roles de IAM con credenciales de seguridad temporales  
D. Usar claves de acceso sin claves secretas  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Los roles de IAM proporcionan credenciales de seguridad temporales mediante AWS STS
- Las credenciales rotan automáticamente, lo que mejora la seguridad
- Nunca use las credenciales de la cuenta raíz para tareas diarias
- Nunca codifique credenciales directamente en los scripts
- Las claves de acceso siempre requieren claves secretas
- Práctica recomendada: roles de IAM con credenciales temporales

**Referencias:** Prácticas recomendadas de IAM y seguridad de AWS CLI
</details>

---

### Pregunta 12
¿Cuál de las siguientes es una ventaja de usar regiones de AWS? (Elija DOS)

A. Menor latencia para los usuarios de áreas geográficas específicas  
B. Replicación automática de datos en todas las regiones  
C. Cumplimiento de los requisitos de soberanía de los datos  
D. Costos más bajos en comparación con usar una sola región  
E. Conmutación por error automática entre regiones  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: A, C**

**Explicación:**
- **A es correcta**: implementar en regiones más cercanas a los usuarios reduce la latencia
- **C es correcta**: las regiones permiten cumplir los requisitos de residencia y soberanía de los datos
- B es incorrecta: la replicación NO es automática, debe configurarse
- D es incorrecta: varias regiones suelen aumentar los costos
- E es incorrecta: la conmutación por error NO es automática, requiere diseñar la arquitectura

**Referencias:** Regiones de AWS y ventajas de la infraestructura global
</details>

---

### Pregunta 13
Un arquitecto de soluciones necesita diseñar un sistema que siga el principio «diseñar para el fallo» (Design for Failure) del Marco de Well-Architected. ¿Qué enfoque debería adoptarse?

A. Usar solo los tipos de instancia EC2 más grandes para evitar fallos  
B. Diseñar la aplicación para gestionar los fallos de componentes de forma controlada  
C. Implementar todos los recursos en una sola zona de disponibilidad por simplicidad  
D. Confiar en AWS Support para gestionar todos los fallos  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- «Diseñar para el fallo» significa asumir que los componentes fallarán y planificar en consecuencia
- Las aplicaciones deben gestionar los fallos de forma controlada con lógica de reintentos, comprobaciones de estado, etc.
- Las instancias más grandes no evitan los fallos
- La implementación en una sola AZ aumenta el riesgo de fallo
- Debe diseñar para el fallo, no depender únicamente del soporte
- Enfoque adecuado: degradación controlada y recuperación automática

**Referencias:** Marco de AWS Well-Architected: pilar de fiabilidad
</details>

---

### Pregunta 14
¿Qué afirmación sobre las ubicaciones de borde de AWS es correcta?

A. Las ubicaciones de borde solo se usan para la entrega de contenido de CloudFront  
B. Hay menos ubicaciones de borde que regiones  
C. Las ubicaciones de borde pueden usarse tanto para la entrega de contenido como para la computación de borde  
D. Las ubicaciones de borde son lo mismo que las zonas de disponibilidad  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Las ubicaciones de borde admiten CloudFront (CDN), Lambda@Edge y otros servicios de borde
- Hay más de 400 ubicaciones de borde frente a más de 30 regiones
- Las ubicaciones de borde no son zonas de disponibilidad (tienen propósitos diferentes)
- Se usan para la entrega de contenido Y para la computación de borde (Lambda@Edge, CloudFront Functions)

**Referencias:** Infraestructura global de AWS: ubicaciones de borde
</details>

---

### Pregunta 15
Una empresa quiere recibir alertas cuando sus costos mensuales de AWS superen un umbral. ¿Qué servicio debería usar?

A. AWS Cost Explorer  
B. AWS Budgets  
C. AWS Pricing Calculator  
D. AWS Trusted Advisor  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- AWS Budgets permite establecer presupuestos personalizados de costos y uso con alertas
- Puede enviar notificaciones mediante SNS cuando se superan los umbrales
- Cost Explorer visualiza los costos históricos, pero no envía alertas
- Pricing Calculator estima los costos futuros
- Trusted Advisor proporciona recomendaciones de prácticas recomendadas
- Para alertas de umbral: AWS Budgets

**Referencias:** AWS Budgets y gestión de costos
</details>

---

### Pregunta 16
Según el modelo de responsabilidad compartida de AWS, ¿quién es responsable de aplicar parches al hipervisor subyacente de las instancias EC2?

A. Cliente  
B. AWS  
C. Tanto AWS como el cliente  
D. Proveedores externos  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- AWS administra la capa del hipervisor (seguridad DE la nube)
- Los clientes administran los parches del sistema operativo invitado (seguridad EN la nube)
- El hipervisor es infraestructura y es responsabilidad de AWS
- El cliente aplica parches al sistema operativo y a las aplicaciones, y cifra los datos

**Referencias:** Modelo de responsabilidad compartida de AWS: EC2
</details>

---

### Pregunta 17
Una empresa quiere implementar aplicaciones más cerca de los usuarios móviles 5G para lograr una latencia ultrabaja. ¿Qué servicio de AWS debería usarse?

A. Zonas locales de AWS  
B. AWS Wavelength  
C. AWS Outposts  
D. AWS Direct Connect  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- AWS Wavelength integra la computación en el borde de la red 5G
- Proporciona una latencia de un solo dígito de milisegundos a los dispositivos móviles
- Las zonas locales son para áreas metropolitanas, pero no son específicas para 5G
- Outposts es para infraestructura de AWS en las instalaciones
- Direct Connect es para conexiones de red dedicadas
- Para móviles 5G: Wavelength

**Referencias:** AWS Wavelength y computación de borde
</details>

---

### Pregunta 18
¿Qué pilar del Marco de AWS Well-Architected incluye el principio «Stop guessing your capacity needs» («dejar de adivinar sus necesidades de capacidad»)?

A. Optimización de costos  
B. Eficiencia del rendimiento  
C. Fiabilidad  
D. Excelencia operativa  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- El pilar de eficiencia del rendimiento incluye principios de planificación de la capacidad
- «Dejar de adivinar la capacidad»: usar Auto Scaling y servicios elásticos
- Permite ajustar el tamaño de los recursos y la capacidad de forma dinámica
- La optimización de costos se centra en eliminar el desperdicio
- La fiabilidad se centra en la recuperación y las pruebas
- La excelencia operativa se centra en la ejecución y el monitoreo

**Referencias:** Marco de AWS Well-Architected: pilar de eficiencia del rendimiento
</details>

---

### Pregunta 19
Una empresa tiene varios equipos de desarrollo que necesitan cuentas de AWS separadas para aislarse. Quieren facturación consolidada. ¿Qué deberían implementar?

A. AWS Control Tower  
B. AWS Organizations con facturación consolidada  
C. Varios usuarios de IAM en una cuenta  
D. AWS Resource Groups  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- AWS Organizations proporciona facturación consolidada entre varias cuentas
- Cada equipo obtiene una cuenta aislada con recursos separados
- Una única factura para toda la organización
- Control Tower ayuda a configurar Organizations, pero la respuesta directa es Organizations
- Los usuarios de IAM no proporcionan aislamiento a nivel de cuenta
- Resource Groups organiza recursos, no la facturación

**Referencias:** AWS Organizations y facturación consolidada
</details>

---

### Pregunta 20
¿Cuál es el propósito principal de las zonas de disponibilidad dentro de una región de AWS?

A. Proporcionar distintos niveles de precios  
B. Permitir la tolerancia a fallos y la alta disponibilidad  
C. Admitir distintos servicios de AWS  
D. Reducir los costos de transferencia de datos  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Las zonas de disponibilidad son ubicaciones aisladas dentro de una región
- Propósito principal: tolerancia a fallos y alta disponibilidad
- Cada AZ tiene energía, refrigeración y red independientes
- Implementar en varias AZ protege frente a un punto único de fallo
- No es para precios, disponibilidad de servicios ni reducción de costos
- Propósito fundamental: resistencia y disponibilidad

**Referencias:** Zonas de disponibilidad de AWS y arquitectura de alta disponibilidad
</details>

---

### Pregunta 21
Una empresa tiene 50 cuentas de AWS y quiere administrar la facturación de forma centralizada y aplicar políticas de seguridad en toda la organización. ¿Qué servicio de AWS debería usar?

A. AWS IAM  
B. AWS Organizations  
C. AWS Control Tower  
D. AWS Systems Manager  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS Organizations** es el servicio para administrar varias cuentas de AWS
- Proporciona facturación consolidada entre todas las cuentas
- Permite usar políticas de control de servicios (SCP) para políticas de toda la organización
- Puede crear unidades organizativas (OU) para agruparlas de forma lógica
- Control Tower (C) se basa en Organizations, pero sirve para la configuración automatizada
- IAM (A) es para administrar usuarios y roles dentro de una sola cuenta
- Systems Manager (D) es para operaciones, no para administrar varias cuentas

**Referencias:** AWS Organizations y estrategia de varias cuentas
</details>

---

### Pregunta 22
Un equipo de seguridad quiere impedir que todas las cuentas de miembro de su organización de AWS creen recursos en cualquier región excepto us-east-1 y eu-west-1. ¿Cómo debería implementarse?

A. Crear políticas de IAM en cada cuenta que restrinjan las regiones  
B. Usar reglas de AWS Config para detectar recursos que no cumplen  
C. Crear una política de control de servicios (SCP) que deniegue las acciones en otras regiones  
D. Usar AWS Firewall Manager para bloquear el acceso a las regiones  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Las políticas de control de servicios (SCP)** proporcionan controles centralizados y preventivos
- Las SCP pueden restringir qué regiones de AWS se pueden usar
- Se aplican a nivel de organización, OU o cuenta
- Los usuarios de las cuentas de miembro no pueden anularlas
- Las políticas de IAM (A) pueden ser modificadas por los administradores de cada cuenta
- Las reglas de Config (B) son de detección, no preventivas
- Firewall Manager (D) es para reglas de grupos de seguridad y WAF, no para restricciones de región

**Ejemplo de SCP:**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": "*",
    "Resource": "*",
    "Condition": {
      "StringNotEquals": {
        "aws:RequestedRegion": ["us-east-1", "eu-west-1"]
      }
    }
  }]
}
```

**Referencias:** Políticas de control de servicios, AWS Organizations y restricciones de región
</details>

---

### Pregunta 23
¿Cuál de las siguientes afirmaciones sobre las políticas de control de servicios (SCP) es VERDADERA?

A. Las SCP otorgan permisos a usuarios y roles  
B. Las SCP afectan a la cuenta de administración de una organización de AWS  
C. Las SCP definen los permisos máximos de las cuentas de miembro  
D. Las SCP solo pueden aplicarse a cuentas individuales, no a OU  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **Las SCP definen los permisos máximos**: actúan como barreras de protección
- Las SCP NO otorgan permisos (A es incorrecta)
- Solo restringen lo que es posible
- Las SCP NO afectan a la cuenta de administración (B es incorrecta)
- Las SCP pueden aplicarse a la raíz de la organización, a las OU o a las cuentas (D es incorrecta)
- Permisos efectivos = política de IAM Y SCP

**Reglas clave de las SCP:**
- ❌ No otorgan permisos
- ❌ No afectan a la cuenta de administración
- ✅ Establecen los límites máximos de permisos
- ✅ Se pueden aplicar a las OU
- ✅ Se heredan por la jerarquía

**Referencias:** Políticas de control de servicios y límites de permisos
</details>

---

### Pregunta 24
Una empresa quiere configurar rápidamente un entorno de AWS seguro con varias cuentas que siga las prácticas recomendadas, con aprovisionamiento automatizado de cuentas y barreras de protección de gobernanza preconfiguradas. ¿Qué servicio debería usar?

A. AWS Organizations  
B. AWS Control Tower  
C. AWS CloudFormation StackSets  
D. AWS Service Catalog  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **AWS Control Tower** proporciona una configuración automatizada de varias cuentas
- Incluye una zona de aterrizaje (base de referencia bien arquitecturada)
- Barreras de protección preconfiguradas (preventivas y de detección)
- Fábrica de cuentas para el aprovisionamiento automatizado
- Se basa en AWS Organizations
- AWS Organizations (A) requiere una configuración manual
- CloudFormation StackSets (C) implementa plantillas, no gobernanza
- Service Catalog (D) es para recursos de TI de autoservicio

**Características de Control Tower:**
- ✅ Configuración automatizada (minutos en lugar de días)
- ✅ Barreras de protección predefinidas
- ✅ Fábrica de cuentas
- ✅ Panel de cumplimiento
- ✅ Integrado con Organizations, IAM Identity Center y CloudTrail

**Cuándo usarlo:**
- Configuración rápida con prácticas recomendadas
- Se requiere menos experiencia en AWS
- Se desea gobernanza predefinida

**Cuándo usar Organizations directamente:**
- Se necesita la máxima flexibilidad
- Se tienen requisitos personalizados
- Equipo con experiencia en AWS

**Referencias:** AWS Control Tower, zona de aterrizaje y gobernanza de varias cuentas
</details>

---

### Pregunta 25
Una empresa tiene una cuenta de red centralizada y quiere compartir subredes de VPC con varias cuentas de aplicaciones sin duplicar la infraestructura de VPC. ¿Qué servicio de AWS lo permite?

A. VPC Peering  
B. AWS Transit Gateway  
C. AWS Resource Access Manager (RAM)  
D. AWS PrivateLink  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- **AWS Resource Access Manager (RAM)** permite compartir recursos entre cuentas
- Puede compartir subredes de VPC entre cuentas
- Los recursos permanecen en la cuenta propietaria, pero son accesibles para las cuentas con las que se comparten
- No es necesario duplicar las VPC
- VPC Peering (A) conecta VPC, pero no comparte subredes
- Transit Gateway (B) conecta redes, pero no comparte subredes
- PrivateLink (D) es para la conectividad entre servicios y VPC

**Ventajas del uso compartido de subredes con RAM:**
- ✅ Administración de red centralizada
- ✅ Menor proliferación de VPC
- ✅ Uso eficiente de las direcciones IP
- ✅ Arquitectura de red simplificada
- ✅ Menor sobrecarga operativa

**Otros recursos que se pueden compartir mediante RAM:**
- Subredes de VPC (el más habitual)
- Conexiones de Transit Gateway
- Reglas de Route 53 Resolver
- Configuraciones de License Manager
- Clústeres de bases de datos Aurora
- Listas de prefijos

**Referencias:** AWS Resource Access Manager, uso compartido de subredes de VPC y redes centralizadas
</details>

---

### Pregunta 26
Una empresa usa AWS Organizations con facturación consolidada. Observa que recibe descuentos por volumen en el almacenamiento de S3 aunque ninguna cuenta individual usa suficiente almacenamiento para calificar. ¿Por qué?

A. AWS proporciona descuentos automáticos para Organizations  
B. La facturación consolidada combina el uso de todas las cuentas para aplicar precios por volumen  
C. La cuenta de administración recibe todos los descuentos  
D. Las SCP permiten ahorrar costos automáticamente  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **La facturación consolidada** combina el uso de todas las cuentas
- AWS trata toda la organización como una única entidad de facturación
- Los descuentos por volumen se aplican al uso combinado
- Ejemplo: 3 cuentas con 500 GB cada una = 1500 GB en total → se aplica el nivel de precios superior
- No son descuentos automáticos (A), sino la agregación del uso
- Todas las cuentas se benefician, no solo la cuenta de administración (C)
- Las SCP son para permisos, no para costos (D)

**Ventajas de la facturación consolidada:**
- ✅ Descuentos por volumen entre cuentas
- ✅ Un único método de pago
- ✅ Seguimiento de costos más sencillo
- ✅ Etiquetas de asignación de costos en toda la organización
- ✅ Uso compartido de instancias reservadas

**Referencias:** AWS Organizations, facturación consolidada y precios por volumen
</details>

---

### Pregunta 27
¿Qué característica de AWS Organizations permite crear políticas que impiden que las cuentas abandonen la organización?

A. Política de IAM  
B. Política de control de servicios (SCP)  
C. Política de control de recursos  
D. Bloqueo organizativo  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- **Las políticas de control de servicios (SCP)** pueden impedir que las cuentas abandonen la organización
- La SCP puede denegar la acción `organizations:LeaveOrganization`
- Se aplican a nivel de organización o de OU
- Las cuentas de miembro no pueden anularlas

**Ejemplo de SCP:**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": "organizations:LeaveOrganization",
    "Resource": "*"
  }]
}
```

**Otros casos de uso preventivos de las SCP:**
- Impedir la eliminación de CloudTrail
- Denegar los buckets de S3 públicos
- Restringir a los tipos de instancia aprobados
- Aplicar requisitos de cifrado
- Restringir las acciones del usuario raíz

**Referencias:** Políticas de control de servicios y gobernanza de la organización
</details>

---

## Resumen

**Total de preguntas**: 27  
**Temas cubiertos**:
- Infraestructura global de AWS (regiones, AZ, ubicaciones de borde, zonas locales y Wavelength)
- Marco de AWS Well-Architected (los 6 pilares)
- Modelo de responsabilidad compartida
- Administración de cuentas de AWS (Organizations y facturación consolidada)
- **Políticas de control de servicios (SCP)**: NUEVO
- **AWS Control Tower**: NUEVO
- **AWS Resource Access Manager (RAM)**: NUEVO
- Herramientas de gestión de costos (Pricing Calculator, Budgets y Cost Explorer)
- Categorías de servicios y modelos de computación en la nube

**Consejos para el examen**:
1. ✅ Comprenda la diferencia entre regiones, AZ, ubicaciones de borde, zonas locales y Wavelength
2. ✅ Memorice los 6 pilares del Marco de AWS Well-Architected
3. ✅ Sepa qué administra AWS y qué administra el cliente en el modelo de responsabilidad compartida
4. ✅ **CRÍTICO**: comprenda las SCP: NO otorgan permisos, solo los restringen
5. ✅ **CRÍTICO**: las SCP NO afectan a la cuenta de administración
6. ✅ Sepa cuándo usar Control Tower frente a una configuración manual de Organizations
7. ✅ Comprenda RAM para el uso compartido de subredes de VPC (escenario habitual del examen)
8. ✅ La facturación consolidada permite descuentos por volumen entre cuentas
9. ✅ Comprenda cuándo usar cada herramienta de gestión de costos
10. ✅ Conozca AWS Organizations para la administración de varias cuentas

**Conceptos clave del examen: AWS Organizations:**
- **Cuenta de administración**: no puede ser restringida por las SCP y paga todas las facturas
- **Cuentas de miembro**: sujetas a las SCP; heredan de la OU o de la organización
- **Unidades organizativas (OU)**: agrupaciones lógicas, hasta 5 niveles de profundidad
- **SCP**: permisos máximos, no otorgan acceso, control preventivo
- **Facturación consolidada**: descuentos por volumen, pago único y uso compartido de RI
- **Control Tower**: configuración automatizada, zona de aterrizaje y barreras de protección
- **RAM**: compartir recursos (especialmente subredes de VPC) entre cuentas

**Escenarios habituales del examen:**
- «Impedir que las cuentas usen servicios en regiones específicas» → SCP
- «Centralizar la facturación de 50 cuentas» → AWS Organizations
- «Configuración rápida de varias cuentas con gobernanza» → Control Tower
- «Compartir subredes de VPC entre cuentas» → RAM
- «Aplicar cifrado en todas las cuentas» → SCP
- «Obtener descuentos por volumen entre cuentas» → Facturación consolidada

**Próximos pasos**:
- Repase las respuestas incorrectas
- Estudie los temas referenciados en el README principal
- Practique con preguntas basadas en escenarios
- Realice el cuestionario del módulo para reforzar el aprendizaje
- **ENFOQUE**: dedique tiempo adicional a las SCP, ¡se evalúan con frecuencia!

---

> **Nota de revisión:** la pregunta 18 presenta «Stop guessing your capacity needs» como un principio del pilar de **eficiencia del rendimiento** (respuesta B). En el Marco de AWS Well-Architected, ese principio pertenece al pilar de **fiabilidad** (respuesta C), y así aparece también en el README del módulo («Dejar de adivinar la capacidad», sección de fiabilidad). Se ha traducido la pregunta tal como está en el original; para el examen, la respuesta coherente con el marco es **C**.
