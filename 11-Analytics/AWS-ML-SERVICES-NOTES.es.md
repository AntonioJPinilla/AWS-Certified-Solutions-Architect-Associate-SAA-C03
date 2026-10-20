# Servicios de aprendizaje automático de AWS (enfoque SAA-C03)

> 🌐 **Idioma:** Español | [English version](AWS-ML-SERVICES-NOTES.md)

### Amazon Comprehend
- Servicio NLP totalmente administrado para el análisis de texto (sentimiento, entidades, idioma, frases clave).
- Admite reconocimiento y clasificación de entidades personalizados.
- Se integra con S3, Lambda y otros servicios de AWS.
- Casos de uso: comentarios de clientes, análisis de documentos, moderación de contenido.

**Preguntas de ejemplo:**
1. ¿Qué servicio de AWS es el más adecuado para extraer el sentimiento y las entidades de las reseñas de clientes? (R: Amazon Comprehend)
2. ¿Cómo se puede automatizar la moderación de contenido para grandes volúmenes de texto en S3? (R: usar Amazon Comprehend con activadores de Lambda)

### Amazon Forecast
- Servicio administrado para la previsión de series temporales (ventas, inventario, demanda).
- Usa aprendizaje automático para generar previsiones precisas.
- Se integra con S3 para la entrada y salida de datos.
- No requiere experiencia en ML; automatiza la selección y el ajuste de modelos.

**Preguntas de ejemplo:**
1. ¿Qué servicio de AWS se debería usar para predecir ventas futuras a partir de datos históricos? (R: Amazon Forecast)
2. ¿Cuál es un beneficio clave de Amazon Forecast para los usuarios de negocio? (R: no requiere experiencia en ML)

### Amazon Fraud Detector
- Detecta fraude en línea mediante modelos de ML (por ejemplo, fraude en cuentas nuevas o en transacciones).
- Se integra con S3, Lambda y API Gateway.
- Reglas y modelos personalizables para necesidades concretas del negocio.
- Casos de uso: comercio electrónico, transacciones financieras, creación de cuentas.

**Preguntas de ejemplo:**
1. ¿Qué servicio de AWS ayuda a detectar transacciones fraudulentas en línea? (R: Amazon Fraud Detector)
2. ¿Cómo se puede personalizar la detección de fraude para el negocio? (R: crear reglas y modelos personalizados en Amazon Fraud Detector)

### Amazon Kendra
- Servicio de búsqueda inteligente basado en ML para datos empresariales.
- Admite consultas en lenguaje natural y clasificación por relevancia.
- Se integra con S3, SharePoint, bases de datos y otros sistemas.
- Casos de uso: búsqueda de documentos, gestión del conocimiento, búsqueda en intranets.

**Preguntas de ejemplo:**
1. ¿Qué servicio de AWS permite la búsqueda en lenguaje natural en documentos empresariales? (R: Amazon Kendra)
2. ¿Cómo mejora Amazon Kendra la precisión de las búsquedas? (R: usa ML para la clasificación por relevancia)

### Amazon Lex
- IA conversacional para chatbots y asistentes de voz.
- Admite reconocimiento de voz y comprensión del lenguaje natural.
- Se integra con Lambda, Connect y otros servicios de AWS.
- Casos de uso: bots de atención al cliente, sistemas IVR, asistentes virtuales.

**Preguntas de ejemplo:**
1. ¿Qué servicio de AWS se usa para crear chatbots con entrada de voz y texto? (R: Amazon Lex)
2. ¿Cómo se puede automatizar la atención al cliente con AWS? (R: implementar un chatbot con Amazon Lex)

### Amazon Polly
- Servicio de conversión de texto a voz con voces realistas.
- Admite varios idiomas y léxicos personalizados.
- Se integra con S3, Lambda y Connect.
- Casos de uso: aplicaciones con voz, accesibilidad, sistemas IVR.

**Preguntas de ejemplo:**
1. ¿Qué servicio de AWS convierte texto en voz de sonido natural? (R: Amazon Polly)
2. ¿Cómo se puede añadir salida de voz a una aplicación web? (R: usar la API de Amazon Polly)

### Amazon Rekognition
- Análisis de imágenes y vídeo (detección de etiquetas, reconocimiento facial, moderación).
- Admite etiquetas personalizadas y reconocimiento de celebridades.
- Se integra con S3, Lambda y otros servicios de AWS.
- Casos de uso: seguridad, análisis de medios, moderación de contenido.

**Preguntas de ejemplo:**
1. ¿Qué servicio de AWS es el más adecuado para detectar objetos y rostros en imágenes? (R: Amazon Rekognition)
2. ¿Cómo se puede automatizar la moderación de contenido de vídeo? (R: usar Amazon Rekognition con Lambda)

### Amazon SageMaker
- Plataforma ML de extremo a extremo: crear, entrenar e implementar modelos a escala.
- Admite cuadernos Jupyter, algoritmos integrados e infraestructura administrada.
- Se integra con S3, Lambda y otros servicios de AWS.
- Casos de uso: soluciones de ML personalizadas, flujos de trabajo de ciencia de datos, implementación en producción.

**Preguntas de ejemplo:**
1. ¿Qué servicio de AWS proporciona una plataforma administrada para crear e implementar modelos de ML? (R: Amazon SageMaker)
2. ¿Cómo se puede automatizar el entrenamiento y la implementación de modelos de ML? (R: usar las canalizaciones de Amazon SageMaker)

### Amazon Textract
- Extrae texto, tablas y formularios de documentos escaneados.
- Admite OCR y extracción de datos estructurados.
- Se integra con S3, Lambda y otros servicios de AWS.
- Casos de uso: automatización de documentos, cumplimiento, entrada de datos.

**Preguntas de ejemplo:**
1. ¿Qué servicio de AWS extrae datos estructurados de PDF escaneados? (R: Amazon Textract)
2. ¿Cómo se puede automatizar la extracción de datos de formularios en AWS? (R: usar Amazon Textract con Lambda)

### Amazon Transcribe
- Servicio de transcripción automática de voz a texto.
- Admite varios idiomas y vocabulario personalizado.
- Se integra con S3, Lambda y otros servicios de AWS.
- Casos de uso: analítica de centros de llamadas, subtitulado de vídeo, notas de reuniones.

**Preguntas de ejemplo:**
1. ¿Qué servicio de AWS convierte archivos de audio en texto? (R: Amazon Transcribe)
2. ¿Cómo se pueden generar subtítulos para seminarios web grabados? (R: usar Amazon Transcribe)

### Amazon Translate
- Traducción automática neuronal para traducción en tiempo real y por lotes.
- Admite decenas de idiomas.
- Se integra con S3, Lambda y otros servicios de AWS.
- Casos de uso: localización de sitios web, traducción de documentos, aplicaciones multilingües.

**Preguntas de ejemplo:**
1. ¿Qué servicio de AWS proporciona traducción en tiempo real para aplicaciones web? (R: Amazon Translate)
2. ¿Cómo se puede automatizar la traducción de documentos en AWS? (R: usar Amazon Translate con S3 y Lambda)
