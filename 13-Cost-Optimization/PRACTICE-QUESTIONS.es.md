# Optimización de costes - Preguntas de práctica

> 🌐 **Idioma:** Español | [English version](PRACTICE-QUESTIONS.md)

> **⚠️ AVISO:** Estas son **preguntas de práctica originales** creadas con fines educativos a partir de la documentación de AWS. **NO son preguntas reales** del examen de certificación de AWS.

## Preguntas con formato de examen (SAA-C03)

---

### Pregunta 1
Una empresa tiene una aplicación web que se ejecuta en 20 instancias EC2 que funcionan 24/7 con un uso constante. Las instancias llevan 2 años en funcionamiento y se espera que sigan funcionando al menos 2 años más. ¿Cuál es el modelo de precios MÁS rentable?

A. Instancias On-Demand  
B. Instancias Reserved a 1 año con pago No Upfront  
C. Instancias Reserved a 3 años con pago All Upfront  
D. Instancias Spot  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Una carga estable que se ejecuta 24/7 es perfecta para Reserved Instances
- El plazo de 3 años ofrece el mayor descuento (hasta 72 %)
- El pago All Upfront ofrece el máximo ahorro
- Se espera que se ejecute 2 años o más, por lo que el compromiso de 3 años está justificado
- On-Demand es la opción más cara
- Las Spot Instances pueden interrumpirse
- Las RI de 1 año ofrecen un descuento menor que las de 3 años

**Referencias:** Reserved Instances, optimización de costes
</details>

---

### Pregunta 2
Una empresa ejecuta trabajos de procesamiento por lotes que pueden interrumpirse y reanudarse sin pérdida de datos. Los trabajos se ejecutan de 4 a 6 horas al día. ¿Cuál es la opción de computación MÁS rentable?

A. Instancias On-Demand  
B. Instancias Reserved  
C. Instancias Spot  
D. Dedicated Hosts  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Las Spot Instances ofrecen hasta un 90 % de ahorro frente a On-Demand
- El procesamiento por lotes tolera fallos (puede soportar interrupciones)
- Los trabajos pueden guardar puntos de control y reanudarse
- Es un caso de uso perfecto para Spot
- On-Demand es demasiado caro
- Reserved requiere un compromiso (innecesario para 4-6 horas al día)
- Los Dedicated Hosts son la opción más cara

**Referencias:** Spot Instances, cargas tolerantes a fallos
</details>

---

### Pregunta 3
Un arquitecto de soluciones necesita reducir los costes de almacenamiento de S3 para 500 TB de datos de registro. Los registros de más de 30 días se consultan rara vez, pero deben conservarse durante 7 años por motivos de cumplimiento. ¿Qué se debe hacer?

A. Mantener todos los datos en S3 Standard  
B. Usar políticas de ciclo de vida de S3 para transferir los datos a S3 Glacier Deep Archive después de 30 días  
C. Eliminar los registros después de 30 días  
D. Usar S3 Intelligent-Tiering para todos los datos  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- S3 Glacier Deep Archive es la clase de almacenamiento más barata (0,00099 $/GB/mes)
- Las políticas de ciclo de vida transfieren los objetos automáticamente
- Cumple el requisito de conservación durante 7 años
- La transferencia se realiza después de 30 días, cuando el acceso pasa a ser poco frecuente
- S3 Standard cuesta 0,023 $/GB/mes (23 veces más)
- Eliminar los registros incumple la normativa
- Intelligent-Tiering cuesta más que Glacier Deep Archive

**Ahorro:** 500 TB × (0,023 $ - 0,00099 $) × 12 meses = ~132.000 $/año

**Referencias:** Políticas de ciclo de vida de S3, S3 Glacier Deep Archive
</details>

---

### Pregunta 4
Una aplicación utiliza una mezcla de instancias EC2 (diferentes familias y tamaños) en varias regiones, junto con Fargate y Lambda. El uso es constante y predecible. ¿Qué modelo de precios ofrece la MAYOR flexibilidad y el mayor ahorro?

A. EC2 Reserved Instances  
B. Compute Savings Plans  
C. EC2 Instance Savings Plans  
D. Instancias On-Demand  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Compute Savings Plans se aplica a EC2, Fargate y Lambda
- Es la opción más flexible (cualquier familia de instancias, región y tamaño)
- Ofrece hasta un 66 % de descuento
- Se aplica automáticamente al uso elegible
- Las EC2 RI solo cubren EC2, no Fargate ni Lambda
- EC2 Instance Savings Plans se limita a una familia de instancias específica
- On-Demand no ofrece descuento

**Referencias:** Compute Savings Plans, precios flexibles
</details>

---

### Pregunta 5
Una empresa quiere identificar qué instancias EC2 están infrautilizadas y podrían reducir su tamaño para disminuir los costes. ¿Qué herramienta de AWS ofrece esta recomendación?

A. AWS Budgets  
B. AWS Cost Explorer con recomendaciones de ajuste de tamaño  
C. AWS Trusted Advisor  
D. Tanto B como C  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: D**

**Explicación:**
- Cost Explorer ofrece recomendaciones de ajuste de tamaño
- Trusted Advisor también ofrece recomendaciones sobre instancias infrautilizadas
- Ambas analizan métricas de CloudWatch (CPU, memoria, red)
- Ambas sugieren tipos de instancia más pequeños y estiman el ahorro
- Budgets establece límites de gasto, pero no analiza la utilización
- Usar ambas herramientas proporciona una visión completa

**Referencias:** Cost Explorer, Trusted Advisor, ajuste de tamaño
</details>

---

### Pregunta 6
Un equipo de desarrollo ejecuta instancias EC2 de lunes a viernes, de 9:00 a 18:00. Las instancias están inactivas fuera del horario laboral. ¿Cuál es el enfoque MÁS rentable?

A. Usar Reserved Instances  
B. Usar Spot Instances  
C. Usar Instance Scheduler para detener automáticamente las instancias fuera del horario laboral  
D. Detener las instancias manualmente cada día  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Instance Scheduler automatiza el inicio y la detención según programaciones
- Ejecutar solo 45 horas a la semana en lugar de 168 ahorra ~73 %
- No requiere intervención manual
- Las Reserved Instances se cobran 24/7, tanto si se ejecutan como si no
- Las Spot Instances podrían interrumpirse durante el horario laboral
- La detención manual es propensa a errores y requiere esfuerzo

**Ahorro:** Ejecutar 45/168 horas = 73 % de ahorro de tiempo

**Referencias:** Instance Scheduler, optimización de costes
</details>

---

### Pregunta 7
Una empresa tiene varias cuentas de AWS y quiere obtener descuentos por volumen y facturación consolidada. ¿Qué debería implementar?

A. AWS Budgets  
B. AWS Cost Explorer  
C. AWS Organizations con facturación consolidada  
D. AWS Marketplace  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- AWS Organizations permite la facturación consolidada
- Combina el uso de todas las cuentas para obtener descuentos por volumen
- Una sola factura para todas las cuentas
- Compartición de Reserved Instances y Savings Plans
- Cost Explorer y Budgets son herramientas de informes
- Marketplace se utiliza para comprar software

**Referencias:** AWS Organizations, facturación consolidada
</details>

---

### Pregunta 8
Una aplicación almacena 1 PB de datos en S3 con patrones de acceso impredecibles. Algunos objetos se consultan con frecuencia y otros rara vez. ¿Cuál es la solución de almacenamiento MÁS rentable?

A. S3 Standard para todos los objetos  
B. S3 Intelligent-Tiering  
C. Mover manualmente los objetos a diferentes clases de almacenamiento  
D. S3 Glacier para todos los objetos  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- S3 Intelligent-Tiering mueve automáticamente los objetos entre niveles de acceso
- Optimiza los costes sin intervención manual
- Tarifa de monitorización: 0,0025 $/1.000 objetos
- Sin tarifas de recuperación para los niveles Frequent/Infrequent
- S3 Standard desperdicia dinero en datos de acceso poco frecuente
- La gestión manual exige mucha carga operativa
- Glacier tiene demoras de recuperación para el acceso frecuente

**Referencias:** S3 Intelligent-Tiering, patrones de acceso desconocidos
</details>

---

### Pregunta 9
Una empresa quiere pronosticar sus costes de AWS para los próximos 6 meses basándose en las tendencias de uso actuales. ¿Qué herramienta debería usar?

A. AWS Budgets  
B. AWS Cost Explorer con previsión  
C. AWS Trusted Advisor  
D. AWS Cost and Usage Report  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Cost Explorer ofrece previsión de costes de hasta 12 meses
- Se basa en patrones de uso históricos
- Gráficos interactivos que muestran las predicciones
- Intervalo de confianza del 80 %
- Budgets establece alertas, pero no pronostica
- Trusted Advisor ofrece recomendaciones
- Cost and Usage Report sirve para análisis detallados

**Referencias:** Cost Explorer, previsión de costes
</details>

---

### Pregunta 10
Una empresa tiene 50 instancias m5.large en ejecución continua en us-east-1 con un uso constante. Quiere comprar Reserved Instances. ¿Qué tipo ofrece el mayor descuento?

A. Standard RI, 1 año, No Upfront  
B. Standard RI, 3 años, All Upfront  
C. Convertible RI, 3 años, All Upfront  
D. Convertible RI, 1 año, Partial Upfront  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Las Standard RI ofrecen un descuento mayor que las Convertible (hasta 72 %)
- El plazo de 3 años ofrece un descuento mayor que el de 1 año
- El pago All Upfront ofrece el mayor descuento
- El uso constante hace viable el compromiso de 3 años
- Las Convertible RI tienen un descuento menor (hasta 54 %)
- Los pagos Partial/No Upfront tienen descuentos menores

**Referencias:** Reserved Instances, maximización de descuentos
</details>

---

### Pregunta 11
Una base de datos RDS se ejecuta de forma continua, pero solo necesita Multi-AZ durante el horario laboral para alta disponibilidad. ¿Cómo se pueden optimizar los costes?

A. No es posible; Multi-AZ no se puede activar y desactivar  
B. Desactivar Multi-AZ fuera del horario laboral y volver a activarlo durante el horario laboral  
C. Usar Aurora Serverless  
D. Usar réplicas de lectura en lugar de Multi-AZ  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Multi-AZ se puede activar y desactivar (provoca una breve interrupción)
- Para bases de datos que no son de producción, se puede desactivar fuera del horario laboral
- Reduce los costes en ~50 % cuando está desactivado
- Se puede automatizar con Lambda
- Aurora Serverless tiene un caso de uso diferente
- Las réplicas de lectura no ofrecen conmutación por error automática

**Nota:** Esto solo es adecuado para cargas que no sean de producción

**Referencias:** RDS Multi-AZ, optimización de costes
</details>

---

### Pregunta 12
Una empresa quiere hacer un seguimiento de los costes por departamento (Ingeniería, Marketing, Finanzas). ¿Cómo debería implementarlo?

A. Crear cuentas de AWS separadas para cada departamento  
B. Usar etiquetas de asignación de costes y activarlas en la consola de Billing  
C. Usar regiones diferentes para cada departamento  
D. Crear VPC separadas para cada departamento  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Las etiquetas de asignación de costes permiten hacer un seguimiento por dimensiones personalizadas
- Etiquetar los recursos con la clave "Department" y sus valores
- Activar las etiquetas en la consola de Billing para que aparezcan en los informes
- Ver los costes agrupados por departamento en Cost Explorer
- Las cuentas separadas añaden sobrecarga de gestión
- Las regiones no afectan al seguimiento de costes
- Las VPC no permiten el seguimiento de costes

**Referencias:** Etiquetas de asignación de costes, seguimiento de costes
</details>

---

### Pregunta 13
Una función Lambda está configurada con 3008 MB de memoria, pero solo utiliza 512 MB. La función se ejecuta 10 millones de veces al mes. ¿Qué se debe hacer para optimizar los costes?

A. Aumentar la memoria a 10 GB  
B. Reducir la asignación de memoria a 512 MB  
C. Cambiar a EC2  
D. Mantener la configuración actual  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Lambda cobra por GB-segundos (memoria × duración)
- Asignar 3008 MB cuando solo se utilizan 512 MB desperdicia dinero
- Reducir a 512 MB reduce los costes ~6 veces
- Ajustar la memoria es fundamental para optimizar los costes de Lambda
- Aumentar la memoria incrementa los costes
- EC2 añade sobrecarga operativa
- La configuración actual desperdicia recursos

**Cálculo:** 3008 MB frente a 512 MB = reducción de costes de 5,86 veces

**Referencias:** Precios de Lambda, ajuste de tamaño
</details>

---

### Pregunta 14
Una empresa tiene Reserved Instances que caducan pronto. Quiere saber si debe renovarlas. ¿Qué función de Cost Explorer ayuda con esta decisión?

A. Previsión de costes  
B. Informe de utilización de Reserved Instances  
C. Recomendaciones de ajuste de tamaño  
D. Recomendaciones de Savings Plans  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- El informe de utilización de RI muestra cuánta capacidad reservada se utiliza
- Una utilización alta (>80 %) indica que la RI debe renovarse
- Una utilización baja sugiere reducir el tamaño o no renovar
- También muestra la cobertura de RI (qué porcentaje de uso está cubierto)
- La previsión de costes predice costes futuros
- El ajuste de tamaño sirve para optimizar el tamaño de las instancias
- Las recomendaciones de Savings Plans se comparan con las RI

**Referencias:** Utilización de Reserved Instances, Cost Explorer
</details>

---

### Pregunta 15
Los costes de transferencia de datos son elevados para una aplicación web que sirve contenido estático a nivel mundial. ¿Cómo se pueden reducir los costes de transferencia de datos?

A. Usar S3 Transfer Acceleration  
B. Usar CloudFront como CDN  
C. Mover los datos a Glacier  
D. Usar instancias EC2 más grandes  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- CloudFront reduce la transferencia de datos desde el origen
- Almacena en caché el contenido en ubicaciones de borde de todo el mundo
- La transferencia de datos de CloudFront a los usuarios es más barata que desde EC2/S3
- La transferencia de datos de S3/EC2 a CloudFront es gratuita
- S3 Transfer Acceleration acelera las cargas, no reduce los costes
- Glacier sirve para archivar, no para contenido activo
- El tamaño de la instancia no afecta a los costes de transferencia

**Referencias:** CloudFront, costes de transferencia de datos
</details>

---

### Pregunta 16
Una empresa quiere establecer un presupuesto de 10.000 $/mes y recibir alertas al 80 % y al 100 % del presupuesto. ¿Qué servicio debería usar?

A. AWS Cost Explorer  
B. AWS Budgets  
C. CloudWatch Alarms  
D. AWS Trusted Advisor  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- AWS Budgets crea presupuestos personalizados de costes y uso
- Establecer umbrales (80 %, 100 %) para las alertas
- Envía notificaciones de SNS cuando se superan los umbrales
- Permite configurar presupuestos mensuales, trimestrales o anuales
- Cost Explorer analiza los costes, pero no envía alertas
- CloudWatch monitoriza recursos, no costes
- Trusted Advisor ofrece recomendaciones

**Referencias:** AWS Budgets, alertas de costes
</details>

---

### Pregunta 17
Una empresa tiene una mezcla de Reserved Instances Convertible y Standard. Quiere cambiar de familia de instancias debido a cambios en la aplicación. ¿Qué RI se pueden modificar?

A. Solo las Standard RI  
B. Solo las Convertible RI  
C. Ambas se pueden modificar  
D. Ninguna se puede modificar  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Las Convertible RI pueden cambiar de familia de instancias, sistema operativo y tenencia
- Ofrecen flexibilidad ante cambios de requisitos
- Las Standard RI no pueden cambiar de familia de instancias
- Las Standard RI solo pueden cambiar el tamaño de instancia dentro de la misma familia
- Compensación: las Convertible RI tienen un descuento menor (54 % frente a 72 %)

**Referencias:** Reserved Instances, Convertible frente a Standard
</details>

---

### Pregunta 18
Una base de datos requiere 3000 IOPS de forma constante. Actualmente utiliza GP3 con 16.000 IOPS aprovisionadas. ¿Qué se debe hacer para optimizar los costes?

A. Cambiar a GP2  
B. Reducir las IOPS aprovisionadas a 3000 en GP3  
C. Cambiar a almacenamiento Magnetic  
D. Mantener la configuración actual  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- GP3 permite aprovisionar IOPS de forma independiente
- Reducir de 16.000 a 3.000 IOPS para disminuir los costes
- Sigue ofreciendo el rendimiento necesario
- Las IOPS de GP2 escalan con el tamaño del volumen (menos flexibles)
- El almacenamiento Magnetic tiene un rendimiento impredecible
- La configuración actual está sobredimensionada 5 veces

**Referencias:** EBS GP3, optimización de costes
</details>

---

### Pregunta 19
Una empresa quiere identificar volúmenes EBS no utilizados y snapshots antiguos para reducir costes. ¿Qué herramientas pueden ayudar?

A. Solo AWS Trusted Advisor  
B. Solo AWS Cost Explorer  
C. Tanto Trusted Advisor como scripts personalizados/AWS Config  
D. AWS Budgets  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: C**

**Explicación:**
- Trusted Advisor identifica volúmenes EBS no conectados
- Los scripts personalizados pueden identificar snapshots antiguos
- Las reglas de AWS Config pueden detectar volúmenes no conectados
- Combinar varios enfoques permite una limpieza completa
- Cost Explorer muestra los costes, pero no identifica recursos no utilizados
- Budgets establece límites, pero no identifica desperdicio

**Referencias:** Trusted Advisor, limpieza de recursos
</details>

---

### Pregunta 20
Una empresa ejecuta una aplicación web con tráfico impredecible que puede multiplicarse por 10 al instante. Quiere minimizar los costes y garantizar el rendimiento. ¿Qué arquitectura debería usar?

A. Un número fijo de instancias EC2 On-Demand  
B. EC2 Auto Scaling con target tracking + Spot Instances  
C. Reserved Instances grandes  
D. Escalado manual con alarmas de CloudWatch  

<details>
<summary>Mostrar respuesta</summary>

**Respuesta: B**

**Explicación:**
- Auto Scaling ajusta automáticamente la capacidad según la demanda
- Target tracking escala según métricas (CPU, solicitudes, etc.)
- Las Spot Instances reducen los costes (hasta 90 %) de la capacidad de escala horizontal
- Se puede combinar On-Demand (base) + Spot (picos)
- La capacidad fija desperdicia dinero durante el tráfico bajo
- Las Reserved Instances se cobran aunque no se utilicen
- El escalado manual es lento y propenso a errores

**Referencias:** Auto Scaling, Spot Instances, optimización de costes
</details>

---

## Resumen

### Conceptos clave evaluados:
1. **Modelos de precios de EC2**: On-Demand, Reserved, Savings Plans, Spot, Dedicated
2. **Reserved Instances**: Standard frente a Convertible, opciones de pago, descuentos
3. **Savings Plans**: Compute frente a EC2 Instance, flexibilidad
4. **Spot Instances**: Casos de uso, gestión de interrupciones, ahorro
5. **Optimización de costes de S3**: Clases de almacenamiento, políticas de ciclo de vida
6. **Herramientas de gestión de costes**: Cost Explorer, Budgets, Trusted Advisor
7. **Ajuste de tamaño**: Identificación de recursos infrautilizados
8. **Etiquetas de asignación de costes**: Seguimiento por departamento/proyecto
9. **Costes de transferencia de datos**: CloudFront, transferencias entre regiones
10. **Instance Scheduler**: Detener recursos fuera del horario laboral

### Consejos para el examen:
- ✅ Cargas estables 24/7 → Reserved Instances o Savings Plans (hasta 72 % de ahorro)
- ✅ Procesamiento por lotes tolerante a fallos → Spot Instances (hasta 90 % de ahorro)
- ✅ Cargas impredecibles/mixtas → Compute Savings Plans (la opción más flexible)
- ✅ Entornos de desarrollo/pruebas → Instance Scheduler (detener fuera del horario)
- ✅ Acceso poco frecuente después de 30 días → S3 Glacier Deep Archive
- ✅ Patrones de acceso desconocidos → S3 Intelligent-Tiering
- ✅ Seguimiento de costes por departamento → Etiquetas de asignación de costes
- ✅ Identificar recursos infrautilizados → ajuste de tamaño de Cost Explorer + Trusted Advisor
- ✅ Alertas de presupuesto → AWS Budgets
- ✅ Descuento de Standard RI (72 %) frente a Convertible RI (54 %)
- ✅ CloudFront reduce los costes de transferencia de datos
- ✅ El pago All Upfront a 3 años ofrece el máximo descuento de RI

---

> **Nota de revisión:** en la pregunta 13 se afirma que reducir la memoria de Lambda de 3008 MB a 512 MB reduce los costes ~6 veces; el cálculo solo es válido si la duración de ejecución no aumenta al reducir la memoria. En Lambda, menos memoria puede alargar la duración, por lo que el ahorro debe validarse con pruebas de carga. Se conserva la explicación original.

> **Nota de revisión:** en la pregunta 20, las Spot Instances pueden interrumpirse y no garantizan por sí solas el rendimiento durante un pico; la respuesta presupone una base On-Demand y capacidad Spot adicional, tal como se describe en la explicación. Se conserva el enunciado original.
