# 01: Fundamentos de AWS - Aprendizaje ultra-rápido 🚀

> 🌐 **Idioma:** Español | [English version](ULTRA-FAST-LEARN.md)

## Infraestructura global de AWS
- **Regiones**: áreas geográficas; más de 30 en todo el mundo; los datos permanecen en ellas a menos que usted los mueva
- **AZ**: 2-6 por región, separadas físicamente y conectadas mediante enlaces de baja latencia
- **Ubicaciones de borde**: más de 400 para CloudFront/Route 53; almacenamiento en caché de contenido
- **Cómo elegir la región**: cumplimiento, latencia, precios y disponibilidad de servicios

## Herramientas de administración
- **Consola**: interfaz gráfica basada en web
- **CLI**: acceso por línea de comandos; usa claves de acceso
- **CloudShell**: shell basado en el navegador, gratuito
- **SDK**: acceso programático (Python/Java/Node.js)
- **CloudFormation**: infraestructura como código (IaC)

## Marco de AWS Well-Architected (6 pilares)
1. **Excelencia operativa**: ejecutar, monitorear y mejorar los sistemas
2. **Seguridad**: proteger los datos, cifrado y mínimo privilegio
3. **Fiabilidad**: recuperación de fallos y escalado automático
4. **Eficiencia del rendimiento**: recursos adecuados para la carga de trabajo
5. **Optimización de costos**: evitar costos innecesarios
6. **Sostenibilidad**: minimizar el impacto ambiental

## Modelo de responsabilidad compartida
- **AWS es responsable DE la nube**: seguridad física, hardware y red
- **USTED es responsable EN la nube**: datos, IAM, cifrado, parches del sistema operativo y firewall

## Administración de cuentas de AWS
- **Usuario raíz**: correo electrónico y contraseña; habilite MFA; no lo use a diario
- **Organizations**: facturación centralizada, facturación consolidada y SCP
- **Control Tower**: gobernanza de varias cuentas, barreras de protección
- **Políticas de control de servicios (SCP)**: restringen lo que pueden hacer las cuentas
- **RAM (Resource Access Manager)**: compartir recursos entre cuentas

### AWS Organizations: puntos clave
- **Cuenta de administración**: paga las facturas, no se ve afectada por las SCP y tiene control total
- **Cuentas de miembro**: sujetas a las SCP; heredan de la OU o de la organización
- **OU**: unidades organizativas, hasta 5 niveles de profundidad
- **Facturación consolidada**: descuentos por volumen, pago único y uso compartido de RI

### SCP (políticas de control de servicios): CRÍTICO PARA EL EXAMEN
- ❌ **NO** otorgan permisos (solo los restringen)
- ❌ **NO** afectan a la cuenta de administración
- ✅ **SÍ** establecen los permisos máximos
- ✅ **SÍ** prevalecen sobre IAM en las cuentas de miembro
- ✅ **Fórmula**: permisos efectivos = IAM Y SCP

**Casos de uso habituales:**
- Restringir regiones: denegar las acciones fuera de las regiones permitidas
- Exigir cifrado: denegar EBS/S3 no cifrados
- Proteger los registros: denegar la eliminación de CloudTrail
- Impedir abandonar la organización: denegar LeaveOrganization

### Control Tower
- **Qué es**: configuración automatizada de varias cuentas sobre Organizations
- **Zona de aterrizaje**: base de referencia bien arquitecturada
- **Fábrica de cuentas**: creación automática de cuentas
- **Barreras de protección**: obligatorias (siempre activas) + opcionales (a su elección)
- **Panel**: visibilidad del cumplimiento
- **Cuándo usarlo**: configuración rápida, poca experiencia y necesidad de prácticas recomendadas

### AWS RAM (Resource Access Manager)
- **Comparte**: subredes de VPC, Transit Gateway, reglas de Route 53 Resolver y Aurora
- **Caso más habitual**: compartir subredes de VPC entre cuentas
- **Ventaja**: redes centralizadas y sin duplicación de VPC
- **Gratuito**: RAM no tiene costo de uso

## Categorías de servicios (imprescindibles)
- **Computación**: EC2, Lambda, ECS, EKS, Fargate, Beanstalk
- **Almacenamiento**: S3, EBS, EFS, Storage Gateway
- **Bases de datos**: RDS, DynamoDB, Aurora, ElastiCache, Redshift
- **Redes**: VPC, Route 53, CloudFront, Direct Connect
- **Seguridad**: IAM, KMS, WAF, Shield, GuardDuty
- **Integración**: SQS, SNS, EventBridge, Step Functions
- **Analítica**: Athena, Kinesis, EMR, Glue, QuickSight

## Consejos rápidos para el examen
- **Región** = varias AZ (mínimo 2)
- **AZ** = uno o más centros de datos
- **Ubicación de borde** = almacenamiento en caché de CloudFront
- **Capa gratuita**: 12 meses para la mayoría de los servicios
- **Planes de soporte**: Basic (gratuito), Developer (29 USD), Business (100 USD), Enterprise (15 000 USD)
- **Facturación**: use Cost Explorer, Budgets y etiquetas de asignación de costos

---

> **Nota de revisión:** este archivo indica «2-6» AZ por región y un mínimo de 2, mientras que el [README del módulo](README.es.md) y [FAST-LEARN.es.md](FAST-LEARN.es.md) indican un mínimo de 3 (habitualmente 3-6), y la pregunta de práctica del módulo usa 3 como respuesta. Conviene usar 3 como mínimo en el examen y verificar el dato en la documentación oficial de AWS. Además, «prevalecen sobre IAM» debe entenderse como que las SCP limitan el máximo de permisos: los permisos efectivos son la intersección (IAM Y SCP), no una sustitución de IAM.
