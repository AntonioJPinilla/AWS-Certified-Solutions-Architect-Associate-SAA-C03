# 03: Servicios de computación - Aprendizaje ultra-rápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## Tipos de instancia EC2 (CRAMFGPDI)
- **C**: optimizadas para computación (uso intensivo de CPU)
- **R**: optimizadas para RAM (bases de datos en memoria, big data)
- **A**: basadas en ARM (rentables)
- **M**: Medium/uso general (equilibradas)
- **T**: ampliables (créditos para ráfagas de CPU)
- **F**: FPGA (aceleración de hardware)
- **G**: GPU (gráficos, ML)
- **P**: GPU (procesamiento en paralelo, ML)
- **D**: almacenamiento denso (almacenes de datos)
- **I**: optimizadas para E/S (NoSQL, bases de datos)

## Precios de EC2
| Modelo | Descuento | Caso de uso |
|-------|----------|----------|
| Bajo demanda | 0 % | Corto plazo, imprevisible |
| Reservadas (1-3 años) | Hasta 72 % | Estado estable |
| Savings Plans | Hasta 66 % | Compromiso flexible |
| Spot | Hasta 90 % | Tolerante a fallos, flexible |
| Host dedicado | 0 % | Cumplimiento, BYOL |
| Instancia dedicada | 0 % | Aislamiento de hardware |

## Almacenamiento de EC2
- **Instance Store**: efímero, se pierde al detener o terminar, IOPS altas
- **EBS**: conectado por red, persistente, vinculado a una AZ
- **EFS**: sistema de archivos en red, varias AZ, solo Linux

## Grupos de colocación
- **Cluster**: misma AZ, baja latencia (10 Gbps), HPC
- **Spread**: máximo 7 por AZ, aplicaciones críticas, hardware distinto
- **Partition**: divide las instancias en particiones, Hadoop/Kafka

## Auto Scaling
- **Target Tracking**: mantener una métrica (p. ej., CPU al 50 %)
- **Step Scaling**: añadir o quitar instancias según alarmas de CloudWatch
- **Scheduled**: patrones predecibles
- **Cooldown**: 300 s predeterminados (espera antes del siguiente escalado)
- **Health Checks**: EC2 (predeterminado) o ELB (mejor)

## Equilibradores de carga
| Tipo | Capa | Caso de uso | Características |
|------|-------|----------|----------|
| ALB | 7 (HTTP/HTTPS) | Aplicaciones web | Enrutamiento por ruta/host, WebSocket |
| NLB | 4 (TCP/UDP) | Alto rendimiento | Millones de solicitudes/s, IP estática |
| GLB | 3 (IP) | Firewall/IDS | Protocolo GENEVE |
| CLB | 4 y 7 | Legado | Obsoleto |

### Características de los equilibradores de carga
- **Cross-Zone**: distribuir de forma uniforme entre todas las AZ (ALB: siempre activado; NLB: desactivado de forma predeterminada)
- **Sesiones persistentes**: la misma instancia para la sesión (ALB: grupo de destino; NLB: IP de origen)
- **Connection Draining**: esperar a las solicitudes en curso (1-3600 s)

## Lambda
- **Tiempo máximo de ejecución**: 15 minutos
- **Memoria máxima**: 10 GB
- **Paquete de despliegue máximo**: 50 MB (comprimido), 250 MB (descomprimido)
- **Variables de entorno**: 4 KB máximo
- **Concurrencia**: 1000 de forma predeterminada (se puede aumentar)
- **Precios**: solicitudes + duración (GB-segundos)
- **Nivel gratuito**: 1 M de solicitudes + 400.000 GB-s al mes

### Prácticas recomendadas para Lambda
- Reutilizar el contexto de ejecución (variables globales)
- Usar variables de entorno para la configuración
- Usar /tmp para archivos temporales (512 MB - 10 GB)
- Usar capas para las dependencias
- Habilitar X-Ray para el rastreo

## ECS (Elastic Container Service)
- **Tipos de lanzamiento**: EC2 (administrar instancias) frente a Fargate (sin servidor)
- **Definición de tarea**: plantilla (imagen de Docker, CPU, memoria)
- **Servicio**: ejecutar y mantener tareas
- **Clúster**: agrupación lógica
- **Usar roles de IAM**: rol de tarea (permisos de la aplicación) + rol de ejecución (agente de ECS)

## EKS (Elastic Kubernetes Service)
- Kubernetes administrado
- **Plano de control**: lo administra AWS
- **Nodos de trabajo**: EC2 o Fargate
- **Casos de uso**: orquestación compleja, nube híbrida

## Elastic Beanstalk
- **PaaS**: cargue el código y Beanstalk gestiona el despliegue
- **Gratuito**: pague solo por los recursos subyacentes
- **Compatible con**: Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker
- **Componentes**: Aplicación → Versión → Entorno

## Consejos rápidos para el examen
- **EC2**: usar roles, no claves de acceso
- **Spot**: se puede terminar con un aviso de 2 minutos
- **Reservadas**: 1 o 3 años; las no utilizadas se pueden vender
- **Auto Scaling**: se combina con ELB para alta disponibilidad
- **ALB**: capa 7, enrutamiento basado en rutas
- **NLB**: capa 4, IP estática, alto rendimiento
- **Lambda**: sin servidor, 15 minutos máximo
- **ECS Fargate**: contenedores sin servidor
- **User Data**: script de bootstrap (se ejecuta una vez al lanzar la instancia)
- **AMI**: específica de la región; hay que copiarla para otras regiones

---

> **Nota de revisión (equilibradores de carga):** la tabla usa «GLB» para el Gateway Load Balancer; la abreviatura oficial de AWS es **GWLB**. Se ha conservado «GLB» en el texto traducido para no alterar el original.

> **Nota de revisión (instancias reservadas):** la opción «Reserved: 1 or 3 years, can sell unused» solo se aplica a las Reserved Instances estándar. Las convertibles no se pueden vender en el Reserved Instance Marketplace y, además, la venta depende de la región y de las condiciones del mercado.
