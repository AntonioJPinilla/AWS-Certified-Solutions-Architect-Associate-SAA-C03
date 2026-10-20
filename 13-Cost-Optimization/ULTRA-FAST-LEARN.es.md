# 13: Optimización de costes - Aprendizaje ultrarrápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## Fundamentos de precios de AWS

### Modelo de pago por uso
- **Sin costes iniciales**: Iniciar/detener en cualquier momento
- **Pago por uso**: Por segundo/hora/GB
- **Sin gastos de cancelación**: Cancelar en cualquier momento

### Dimensiones de precio
1. **Computación**: Por segundo/hora (EC2, Lambda)
2. **Almacenamiento**: Por GB almacenado (S3, EBS)
3. **Transferencia de datos**:
   - **ENTRADA**: Gratis (en la mayoría de los casos)
   - **SALIDA**: Se aplican cargos
   - **Misma región**: A menudo gratis
   - **Entre regiones**: Se aplican cargos

## AWS Free Tier

### Tres tipos

**1. Siempre gratis**
- **Lambda**: 1M solicitudes/mes
- **DynamoDB**: 25 GB de almacenamiento, 25 RCU/WCU
- **SNS**: 1M publicaciones/mes
- **CloudWatch**: 10 métricas, 10 alarmas
- **Cognito**: 50K MAU

**2. 12 meses gratis** (cuentas nuevas)
- **EC2**: 750 h/mes t2.micro (Linux/Windows)
- **S3**: 5 GB de almacenamiento Standard
- **RDS**: 750 h/mes db.t2.micro
- **EBS**: 30 GB

**3. Pruebas**
- **Inspector**: 90 días
- **QuickSight**: 30 días
- **Lightsail**: 1 mes

## Optimización de costes de EC2

### Modelos de precios
| Modelo | Descuento | Compromiso | Caso de uso |
|-------|----------|------------|----------|
| On-Demand | 0 % | Ninguno | Corto plazo, impredecible |
| Savings Plans | Hasta 72 % | 1-3 años | Cargas flexibles |
| Reserved | Hasta 72 % | 1-3 años | Estado estable |
| Spot | Hasta 90 % | Ninguno | Tolerante a fallos |
| Dedicated | 0 % | Ninguno | Cumplimiento |

### Savings Plans
- **Compute Savings Plans**: Más flexibles (EC2, Fargate, Lambda) - hasta 66 %
- **EC2 Instance Savings Plans**: Familia de instancias/región específica - hasta 72 %
- **1 o 3 años**: Mayor descuento para plazos más largos
- **Pago**: All upfront (máximo descuento), partial upfront, no upfront

### Reserved Instances
- **Standard**: Hasta 72 % de descuento, no se puede cambiar
- **Convertible**: Hasta 66 % de descuento, se puede cambiar el tipo de instancia
- **Scheduled**: Programación recurrente predecible
- **Alcance**: Regional o zonal
- **Marketplace**: Vender reservas no utilizadas

### Spot Instances
- **Hasta 90 % de descuento**
- **Aviso de 2 minutos** antes de la terminación
- **Casos de uso**: Trabajos por lotes, big data, cargas sin estado
- **Spot Fleet**: Mezcla de Spot + On-Demand
- **Spot Block**: 1-6 horas (obsoleto)

### Ajuste de tamaño
- Ajustar el tipo de instancia a la carga de trabajo
- Usar métricas de **CloudWatch** para identificar recursos infrautilizados
- **Compute Optimizer**: Recomendaciones basadas en ML
- Empezar pequeño y escalar según sea necesario

## Optimización de costes de almacenamiento

### Clases de almacenamiento de S3 (coste: barato → caro)
1. **S3 Glacier Deep Archive**: 1 $/TB/mes
2. **S3 Glacier Flexible**: 4 $/TB/mes
3. **S3 Glacier Instant**: 4 $/TB/mes
4. **S3 One Zone-IA**: 10 $/TB/mes
5. **S3 Standard-IA**: 12,5 $/TB/mes
6. **S3 Intelligent-Tiering**: 12,5-23 $/TB/mes
7. **S3 Standard**: 23 $/TB/mes

**Optimización**:
- **Políticas de ciclo de vida**: Transición automática a clases más baratas
- **Intelligent-Tiering**: Patrones de acceso desconocidos
- **Eliminar datos antiguos**: Políticas de expiración

### Optimización de EBS
- **gp3**: Más barato que gp2, mejor rendimiento
- **Eliminar volúmenes no conectados**
- **Snapshots**: Incrementales, comprimir, eliminar los antiguos
- **Cold HDD (sc1)**: La opción más barata para datos fríos

## Optimización de costes de bases de datos

### RDS
- **Reserved Instances**: Hasta 69 % de descuento
- **Detener instancias**: Entornos de desarrollo/pruebas
- **Ajustar tamaño**: Usar métricas de CloudWatch
- **Aurora Serverless**: Pago por segundo utilizado
- **Read Replicas**: Más baratas que escalar el maestro

### DynamoDB
- **On-Demand**: Cargas impredecibles
- **Provisioned**: Más barato para cargas predecibles (usar auto scaling)
- **Capacidad reservada**: Hasta 76 % de descuento
- **Eliminar datos antiguos**: TTL (gratis)

## Optimización de transferencia de datos

### Minimizar costes
- **Misma región**: Gratis para la mayoría de los servicios
- **Usar CloudFront**: Más barato que acceder directamente a S3
- **VPC Endpoints**: Evitar cargos de NAT/IGW
- **Direct Connect**: Más barato para volúmenes grandes
- **S3 Transfer Acceleration**: Más rápido, pero cuesta más

### Precios de transferencia de datos
- **ENTRADA**: Gratis
- **S3 → Internet**: 0,09 $/GB
- **S3 → CloudFront**: 0,00 $/GB
- **CloudFront → Internet**: 0,085 $/GB (¡más barato!)

## Herramientas de gestión de costes de AWS

### Cost Explorer
- **Visualizar el gasto** a lo largo del tiempo
- **Filtrar**: Por servicio, etiqueta, cuenta
- **Previsión**: Próximos 12 meses
- **Recomendaciones de Reserved Instances**
- **Recomendaciones de Savings Plans**

### AWS Budgets
- **Crear presupuestos personalizados**: Coste, uso, utilización de RI/SP
- **Alertas**: Notificaciones de SNS cuando se supera el umbral
- **Tipos**: Coste, uso, reserva, Savings Plans
- **Los 2 primeros presupuestos son gratis**, 0,02 $/día por cada uno adicional

### Cost and Usage Report (CUR)
- **El informe de facturación más detallado**
- Granularidad **horaria/diaria/mensual**
- **Almacenar en S3**: Consultar con Athena
- **Integración**: QuickSight para visualización

### Etiquetas de asignación de costes
- **Seguir costes** por proyecto, equipo, entorno
- **Etiquetas definidas por el usuario**: `project:website`
- **Etiquetas generadas por AWS**: `aws:createdBy`
- **Activar etiquetas** en la consola de Billing
- **Etiquetar recursos** de forma coherente

### AWS Compute Optimizer
- **Recomendaciones basadas en ML** para EC2, EBS, Lambda
- **Ajuste de tamaño**: Identificar recursos sobredimensionados
- **Gratis** (requiere opt-in)
- **Compatible con**: EC2, Auto Scaling, EBS, Lambda

### Trusted Advisor
- **Comprobaciones de optimización de costes** (soporte Business/Enterprise)
- RDS inactivas, ELB sin asociar, EC2 infrautilizadas
- **Comprobaciones principales gratis** (Basic/Developer)

## Estrategias de optimización de costes

### 1. Apagar recursos no utilizados
- Detener instancias EC2 (desarrollo/pruebas)
- Eliminar volúmenes EBS no conectados
- Eliminar snapshots antiguos
- Eliminar Elastic IPs no utilizadas

### 2. Ajustar el tamaño de los recursos
- Usar Compute Optimizer
- Monitorizar métricas de CloudWatch
- Empezar pequeño y escalar

### 3. Comprar compromisos
- Savings Plans (los más flexibles)
- Reserved Instances (específicas)
- Capacidad reservada (DynamoDB, RDS, Redshift)

### 4. Usar Spot Instances
- Procesamiento por lotes
- Cargas de big data
- Aplicaciones sin estado

### 5. Optimizar el almacenamiento
- Políticas de ciclo de vida (S3)
- Eliminar datos antiguos
- Comprimir archivos
- Usar clases de almacenamiento más baratas

### 6. Optimizar la transferencia de datos
- CloudFront para la distribución de contenido
- VPC Endpoints para servicios de AWS
- Direct Connect para volúmenes grandes

### 7. Usar arquitecturas sin servidor
- Lambda (sin capacidad inactiva)
- DynamoDB On-Demand
- Aurora Serverless
- Fargate (sin gestionar EC2)

### 8. Monitorizar y alertar
- Cost Explorer (visualizar)
- Budgets (alertar)
- Cost Anomaly Detection (ML)

## Facturación y precios

### Facturación consolidada (Organizations)
- **Una factura** para todas las cuentas
- **Descuentos por volumen**: Uso combinado
- **Compartición de Reserved Instances**: Entre cuentas
- Función **gratuita**

### AWS Pricing Calculator
- **Estimar costes** antes del despliegue
- **Configurar servicios**: Tipos de instancia, almacenamiento, transferencia
- **Exportar**: CSV, PDF
- **URL**: calculator.aws

### Planes de soporte
| Plan | Coste | Caso de uso |
|------|------|----------|
| Basic | Gratis | Todos |
| Developer | 29 $/mes | Desarrollador individual |
| Business | 100 $/mes | Cargas de producción |
| Enterprise | 15K $/mes | Aplicaciones críticas |

## Consejos rápidos para el examen
- **Savings Plans**: Los más flexibles (hasta 72 %)
- **Reserved Instances**: Instancia específica (hasta 72 %)
- **Spot**: Hasta 90 %, puede terminarse
- **Ciclo de vida de S3**: Transición automática a clases más baratas
- **Cost Explorer**: Visualizar, pronosticar, recomendaciones
- **Budgets**: Establecer alertas, 0,02 $/día después de los 2 primeros
- **CUR**: Datos de facturación más detallados
- **Etiquetas**: Seguir costes por proyecto/equipo
- **Compute Optimizer**: Ajuste de tamaño basado en ML
- **Facturación consolidada**: Uso combinado, descuentos por volumen
- **CloudFront**: Transferencia de datos más barata que S3 directo
- **VPC Endpoints**: Evitar cargos de NAT/IGW
- **Trusted Advisor**: Comprobaciones de optimización de costes (Business+)
- **Detener recursos no utilizados**: ¡El mayor ahorro!
- **Free Tier**: 12 meses para cuentas nuevas

---

> **Nota de revisión:** la sección de Reserved Instances indica que las Convertible ofrecen hasta un 66 % de descuento, mientras que el README del módulo y la pregunta 17 de práctica indican un 54 %; se conserva el valor original de este archivo. Además, la tabla de modelos de precios de EC2 muestra «Dedicated» con 0 % de descuento y sin compromiso, pero los Dedicated Hosts también pueden reservarse por 1 o 3 años.
