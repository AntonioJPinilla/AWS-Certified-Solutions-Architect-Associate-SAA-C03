# ⚡ Aprendizaje rápido - Práctica y estrategias de examen

> 🌐 **Idioma:** Español | [English version](FAST-LEARN.md)

> **Tiempo para completar**: 30-45 minutos | **Objetivo**: preparación final y tácticas de examen

## 🎯 Visión general del examen (5 minutos)

### Detalles del examen SAA-C03
```
FORMATO: Elección múltiple y respuesta múltiple
PREGUNTAS: 65 preguntas
DURACIÓN: 130 minutos (2 horas y 10 minutos)
PUNTUACIÓN PARA APROBAR: 720/1000 (72 %)
COSTE: 150 USD
VALIDEZ: 3 años
ENTREGA: Pearson VUE (centro de pruebas u online)
```

**Tiempo por pregunta**: ~2 minutos de media

### Dominios y pesos del examen
| Dominio | Peso | Preguntas (~) |
|--------|--------|---------------|
| **Diseñar arquitecturas seguras** | 30% | 20 |
| **Diseñar arquitecturas resilientes** | 26% | 17 |
| **Diseñar arquitecturas de alto rendimiento** | 24% | 16 |
| **Diseñar arquitecturas optimizadas en costes** | 20% | 13 |

## 📊 Estrategias por tipo de pregunta

### Preguntas basadas en escenarios (las más habituales)
```
FORMATO:
"Una empresa tiene [situación]. La solución debe [requisitos].
¿Qué enfoque proporciona [objetivo]?"

ESTRATEGIA:
1. Identificar los requisitos clave (HA, coste, rendimiento, seguridad)
2. Eliminar las respuestas que no cumplen los requisitos
3. Elegir la opción MÁS rentable O MÁS adecuada
4. Leer con atención: "MOST", "LEAST", "BEST"

PALABRAS CLAVE HABITUALES:
├── "MOST cost-effective" → opción válida más barata
├── "MOST secure" → defensa en profundidad, mínimo privilegio
├── "LEAST operational overhead" → servicios administrados, sin servidor
├── "HIGH availability" → Multi-AZ
└── "LOW latency" → caché, CDN, despliegue regional
```

### Respuestas distractoras (qué evitar)
```
OJO CON:
❌ Soluciones demasiado complicadas (AWS prefiere la simplicidad)
❌ Procesos manuales (se prefiere la automatización)
❌ Puntos únicos de fallo
❌ Servicios obsoletos (CloudFormation > configuración de Elastic Beanstalk)
❌ Opciones más caras cuando existe una más barata
❌ Soluciones que no son de AWS (quieren servicios de AWS)
```

## 🔥 Temas candentes del examen (¡críticos!)

### Los 20 servicios principales (¡domínalos!)
```
IMPRESCINDIBLES (80 % del examen):
1. EC2 (tipos de instancia, precios, grupos de ubicación)
2. S3 (clases de almacenamiento, ciclo de vida, versionado, cifrado)
3. VPC (subredes, grupos de seguridad, NACL, enrutamiento)
4. IAM (usuarios, roles, políticas, evaluación de políticas)
5. RDS (Multi-AZ, réplicas de lectura, Aurora)
6. Route 53 (políticas de enrutamiento, comprobaciones de estado)
7. CloudFront (caché, orígenes, URL firmadas)
8. ALB/NLB (tipos, características, casos de uso)
9. Auto Scaling (políticas, comprobaciones de estado)
10. DynamoDB (claves, GSI, LSI, DAX)
11. Lambda (límites, desencadenadores, casos de uso)
12. CloudWatch (métricas, logs, alarmas)
13. CloudTrail (registro de API, validación)
14. EBS (tipos de volumen, snapshots, cifrado)
15. ElastiCache (Redis frente a Memcached)
16. SQS/SNS (tipos de cola, patrón fan-out)
17. KMS (tipos de clave, cifrado de sobre)
18. EFS (frente a EBS, casos de uso)
19. AWS Organizations (SCP, facturación consolidada)
20. Estrategias de copia de seguridad (snapshots, AMI, ciclo de vida)
```

### Patrones habituales del examen
```
PATRÓN 1: Elegir entre servicios
P: "¿Base de datos para búsquedas clave-valor con latencia de milisegundos?"
R: DynamoDB (no RDS)

PATRÓN 2: Optimización de costes
P: "¿Reducir costes para una carga de trabajo EC2 predecible?"
R: Reserved Instances o Savings Plans

PATRÓN 3: Alta disponibilidad
P: "¿La aplicación debe sobrevivir a un fallo de AZ?"
R: Despliegue Multi-AZ (ALB, RDS, etc.)

PATRÓN 4: Seguridad
P: "¿Impedir el acceso público a datos sensibles?"
R: Subredes privadas + grupos de seguridad + cifrado

PATRÓN 5: Rendimiento
P: "¿Reducir la latencia para usuarios globales?"
R: CloudFront + multirregión + Route 53

PATRÓN 6: Recuperación ante desastres
P: "¿RTO de 1 hora, RPO de 15 minutos?"
R: Pilot Light o Warm Standby
```

## 💡 La estrategia de eliminación

### Enfoque paso a paso
```
PASO 1: Identificar los requisitos
├── Leer la pregunta dos veces
├── Destacar: "MOST", "LEAST", "cost-effective", "secure"
├── Anotar: necesidades de HA, rendimiento, cumplimiento
└── Identificar: ¿qué problema hay que resolver?

PASO 2: Eliminar lo obviamente incorrecto
❌ No cumple el requisito indicado
❌ Servicio equivocado para la tarea
❌ Vulnera la seguridad o el cumplimiento
❌ Punto único de fallo (cuando se necesita HA)

PASO 3: Comparar las opciones restantes
├── Coste: si varias funcionan, elegir la más barata
├── Simplicidad: normalmente mejor con menos componentes
├── Administrado: preferir administrado frente a autoadministrado
└── Nativo de AWS: preferir servicios de AWS frente a terceros

PASO 4: Elegir la mejor respuesta
├── Volver a leer la pregunta
├── Verificar que la respuesta cumple TODOS los requisitos
└── Seleccionar y continuar (¡no pensar demasiado!)
```

### Árboles de decisión rápidos

#### Selección de base de datos
```
1. ¿Necesitas SQL?
   SÍ → RDS o Aurora
   NO → Continuar
   
2. ¿Necesitas NoSQL?
   Clave-valor → DynamoDB
   Documentos → DocumentDB
   Grafos → Neptune
   
3. Para RDS, ¿necesitas rendimiento?
   5 veces MySQL → Aurora
   Estándar → RDS MySQL/PostgreSQL
   
4. ¿Para análisis?
   Almacén de datos → Redshift
   Consultar S3 → Athena
```

#### Selección de almacenamiento
```
1. ¿Qué tipo?
   Objetos → S3
   Bloques → EBS
   Archivos → EFS/FSx
   
2. Para S3, ¿con qué frecuencia se accede?
   Con frecuencia → Standard
   Con poca frecuencia → Standard-IA
   Se desconoce → Intelligent-Tiering
   Archivo → Glacier
   
3. Para EBS, ¿qué rendimiento?
   General → gp3
   Muchas IOPS → io2
   Rendimiento de transferencia → st1
```

## 🎓 Estrategias de estudio

### Última semana antes del examen
```
DÍA 1-2: Repasar las áreas débiles
├── Identificar los temas que te cuestan
├── Volver a leer esos módulos
└── Hacer preguntas de práctica sobre los temas débiles

DÍA 3-4: Exámenes de práctica
├── Exámenes de práctica completos
├── Revisar TODAS las respuestas (acertadas o falladas)
└── Entender POR QUÉ la respuesta es correcta

DÍA 5-6: Repaso rápido
├── Repasar todos los materiales FAST-LEARN
├── Flashcards para los datos clave
└── Patrones de arquitectura

DÍA 7: Repaso ligero y descanso
├── Repasar las estrategias de examen (esta página)
├── Revisión rápida de los datos clave
└── ¡Dormir bien!
```

### Durante el examen
```
GESTIÓN DEL TIEMPO:
├── Primera pasada: responder lo que sabes (60-90 min)
├── Marcar las preguntas dudosas para revisar
├── Segunda pasada: revisar las preguntas marcadas (30-40 min)
└── Margen: comprobación final (10 min)

ESTRATEGIAS:
✅ Leer la pregunta con atención (dos veces si hace falta)
✅ Identificar los requisitos clave antes de leer las respuestas
✅ Eliminar primero las respuestas obviamente incorrectas
✅ Marcar las preguntas sobre las que tengas dudas
✅ No cambiar respuestas salvo que estés seguro
✅ No hay penalización por respuesta incorrecta (adivina si hace falta)
✅ Vigilar las palabras clave "MOST", "LEAST", "BEST"

ACTITUD:
├── Mantén la calma, ¡lo sabes!
├── Salta las preguntas difíciles y vuelve después
├── Confía en tu preparación
└── Cada pregunta es independiente
```

## 📝 Datos que hay que memorizar

### Números críticos
```
EC2:
├── Spot: hasta un 90 % de descuento
├── Reserved 3 años: hasta un 72 % de descuento
├── Grupo de ubicación Spread: máximo 7 instancias/AZ

S3:
├── Tamaño máximo por objeto: 5 TB
├── Multipart obligatorio: > 5 GB
├── Mínimo de Glacier Deep Archive: 180 días

RDS:
├── Réplicas de lectura de Aurora: hasta 15
├── Réplicas de lectura de RDS: hasta 5
├── Retención de copias de seguridad: 0-35 días

LAMBDA:
├── Tiempo de espera máximo: 15 minutos
├── Memoria máxima: 10 GB
├── Despliegue máximo: 50 MB comprimido

SQS:
├── Retención de mensajes: 4 días por defecto, 14 como máximo
├── Tiempo de visibilidad: 30 s por defecto, 12 h como máximo
├── Tamaño de mensaje: 256 KB como máximo

VPC:
├── CIDR máximo: /16 (65.536 IP)
├── CIDR mínimo: /28 (16 IP)
├── IP reservadas por subred: 5
```

### Referencia rápida de límites de servicio
```
IAM:
├── Usuarios: 5.000/cuenta
├── Grupos: 300/cuenta
├── Usuario en grupos: máximo 10

VPC:
├── VPC por región: 5 (límite flexible)
├── Subredes por VPC: 200
├── Grupos de seguridad por instancia: 5

EBS:
├── Snapshots: ilimitados
├── Volúmenes: 5.000/región

ROUTE 53:
├── Zonas alojadas: 500
├── Registros por zona: 10.000
```

### Palabras clave de decisión
```
"MOST cost-effective" → opción válida más barata
├── S3 Glacier > S3 Standard
├── Spot > Reserved > On-Demand
├── Sin servidor > aprovisionado
└── Servicio administrado > autoadministrado

"LEAST operational overhead" → administrado/sin servidor
├── RDS > base de datos en EC2
├── Lambda > EC2
├── Aurora Serverless > aprovisionado
└── Siempre servicio administrado

"HIGH availability" → Multi-AZ
├── RDS Multi-AZ
├── ALB en varias AZ
├── Auto Scaling multi-AZ
└── Aurora (multi-AZ por defecto)

"LOW latency" → caché/CDN/regional
├── CloudFront
├── ElastiCache
├── DAX para DynamoDB
└── Desplegar más cerca de los usuarios
```

## 🚀 Lista de comprobación final

### El día antes del examen
```
□ Confirmar la hora y el lugar o la configuración del examen
□ Probar la conexión a internet (si es online)
□ Preparar un documento de identidad (emitido por el gobierno)
□ Repasar las estrategias de examen (esta página)
□ Repaso rápido de las áreas débiles
□ Dormir bien (¡es importante!)
□ Hacer ejercicio ligero (reduce el estrés)
□ Evitar estudiar a última hora (confía en tu preparación)
```

### El día del examen
```
□ Comer algo ligero
□ Llegar 15 min antes (o iniciar sesión antes)
□ Ir al baño antes de empezar
□ Despejar el espacio de trabajo (si es online con supervisor)
□ Respirar hondo y mantener la calma
□ Recordar: ¡puedes hacerlo! 💪
```

## 🎯 Trampas habituales que evitar

### Trucos clásicos del examen
```
TRAMPA 1: "Todas las respuestas parecen correctas"
→ Buscar el calificador "MOST" o "LEAST"
→ Elegir la que mejor encaje con el escenario

TRAMPA 2: Se menciona un servicio desconocido
→ Normalmente es un distractor
→ Elegir un servicio de AWS conocido

TRAMPA 3: Solución demasiado complicada
→ AWS prefiere la simplicidad
→ Elegir la solución administrada más sencilla

TRAMPA 4: Enfoque obsoleto
→ Evitar servicios obsoletos
→ Elegir servicios modernos de AWS

TRAMPA 5: Pregunta con varios requisitos
→ La respuesta debe cumplir TODOS los requisitos
→ Un requisito incumplido = respuesta incorrecta

TRAMPA 6: Servicios que suenan parecido
→ Kinesis Data Streams frente a Firehose
→ ¡Conocer las diferencias!
```

### Señales de alarma (normalmente respuestas incorrectas)
```
❌ "Configura tu propio ______" (cuando existe un servicio administrado)
❌ Una sola AZ cuando se menciona HA
❌ Instance Store de EC2 para datos persistentes
❌ Subred pública para una base de datos
❌ Reglas DENY en grupos de seguridad (no existen)
❌ VPC Peering es transitivo (¡no lo es!)
❌ Olvidar Multi-AZ para la HA de RDS
❌ Usar CLB (obsoleto; usar ALB/NLB)
❌ Escalado manual cuando Auto Scaling funciona
❌ No usar roles para EC2 (incrustar credenciales)
```

## 💪 Refuerzos de confianza

### Sabes esto si puedes responder:
```
1. ¿Multi-AZ frente a réplicas de lectura? (HA frente a escalado de lectura)
2. ¿Grupo de seguridad frente a NACL? (con estado frente a sin estado)
3. ¿S3 Standard frente a Glacier? (acceso frecuente frente a archivo)
4. ¿EC2 Reserved frente a Spot? (estable frente a flexible)
5. ¿RDS frente a DynamoDB? (SQL frente a NoSQL)
6. ¿ALB frente a NLB? (capa 7 frente a capa 4)
7. ¿Subred pública frente a privada? (ruta a IGW frente a NAT)
8. ¿Rol de IAM frente a usuario? (temporal frente a permanente)
9. ¿CloudWatch frente a CloudTrail? (métricas frente a registros de API)
10. ¿SNS frente a SQS? (publicación/suscripción frente a cola)

Si has respondido correctamente a todas: ¡estás preparado! ✅
```

### Recuerda
```
✅ Has estudiado el material
✅ Has hecho preguntas de práctica
✅ Entiendes los conceptos básicos
✅ Puedes eliminar respuestas incorrectas
✅ Tienes estrategias de gestión del tiempo
✅ El 72 % para aprobar (no el 100 %)
✅ Miles de personas han aprobado antes que tú
✅ ¡Tú también puedes!

¡BUENA SUERTE! 🍀
¡Puedes hacerlo! 💪
```

## ⏱️ Tiempo dedicado a los materiales Fast-Learn

```
Módulo 01: Fundamentos de AWS             ~30-45 min  ✅
Módulo 02: IAM                             ~45-60 min  ✅
Módulo 03: Computación                     ~60-90 min  ✅
Módulo 04: Almacenamiento                  ~60-75 min  ✅
Módulo 05: Bases de datos                  ~60-75 min  ✅
Módulo 06: Redes                           ~75-90 min  ✅
Módulo 07: Seguridad                       ~60-75 min  ✅
Módulo 08: Integración de aplicaciones     ~45-60 min  ✅
Módulo 09: Monitorización                  ~45-60 min  ✅
Módulo 10: Migración                       ~40-50 min  ✅
Módulo 11: Análisis                        ~45-60 min  ✅
Módulo 12: Patrones de arquitectura        ~60-75 min  ✅
Módulo 13: Optimización de costes          ~40-50 min  ✅
Módulo 14: Práctica y preparación          ~30-45 min  ✅
                                       ─────────────
TIEMPO TOTAL FAST-LEARN:                 ~11-14 horas

COMPARACIÓN:
└── Estudio detallado completo: 40-60 horas
└── Tiempo ahorrado: ¡75 % más rápido! ⚡
```

---

**¡Ya tienes los materiales de aprendizaje rápido para TODOS los módulos!**
**¡A por ese examen! 🎯**

---

Para las notas sobre servicios de aprendizaje automático de AWS y preguntas de examen, consulta:
[AWS-ML-SERVICES-NOTES.es.md](../11-Analytics/AWS-ML-SERVICES-NOTES.es.md)

---

> **Nota de revisión:** el límite de réplicas de lectura de RDS no es universal: depende del motor. Aurora permite hasta 15 y otras ediciones tienen límites distintos. Se conserva la cifra original de 5.
