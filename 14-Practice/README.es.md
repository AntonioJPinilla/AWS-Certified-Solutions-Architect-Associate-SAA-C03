# Módulo 14: Práctica y preparación del examen

> 🌐 **Idioma:** Español | [English version](README.md)

## Descripción general
Este módulo es donde conviertes lo aprendido en los módulos 1-13 en preparación para el examen. Reúne en un solo lugar el formato del examen, preguntas de práctica, flashcards, notas de estudio, un seguimiento de resultados y las hojas de repaso de la última semana, y te remite a las revisiones completas de exámenes de práctica y al simulador de examen online.

> **⚠️ Aviso:** Todas las preguntas de este repositorio son **preguntas de práctica originales** escritas con fines de estudio. **No son preguntas reales del examen.** Los detalles del examen que aparecen a continuación proceden de las propias notas de este repositorio, así que confírmalos en la [página oficial del examen de AWS](https://aws.amazon.com/certification/certified-solutions-architect-associate/) antes de inscribirte.

## Objetivos de aprendizaje
- Conocer el formato, los dominios y los tipos de pregunta del examen SAA-C03
- Practicar con preguntas basadas en escenarios y aprender la estrategia de eliminación
- Identificar tus áreas débiles y corregirlas con un repaso específico
- Realizar exámenes de práctica cronometrados y seguir tus puntuaciones a lo largo del tiempo
- Terminar con una lista de comprobación de la última semana y un plan para el día del examen

---

## 1. El examen de un vistazo (SAA-C03)

| Elemento | Detalle |
|------|--------|
| **Preguntas** | 65 (50 puntuadas + 15 no puntuadas, sin marcar) |
| **Tiempo** | 130 minutos |
| **Formatos** | Elección múltiple (1 de 4) y respuesta múltiple (2 o más de 5 o más) |
| **Puntuación para aprobar** | 720 / 1000 |
| **Validez** | 3 años |

| Dominio del examen | Peso | Módulos principales |
|-------------|:------:|--------------|
| 1. Diseñar arquitecturas **seguras** | 30% | [02 IAM](../02-IAM/README.es.md), [07 Seguridad](../07-Security/README.es.md), [06 Redes](../06-Networking/README.es.md) |
| 2. Diseñar arquitecturas **resilientes** | 26% | [08 Integración de aplicaciones](../08-Application-Integration/README.es.md), [12 Patrones de arquitectura](../12-Architecture-Patterns/README.es.md), [05 Bases de datos](../05-Database/README.es.md) |
| 3. Diseñar arquitecturas **de alto rendimiento** | 24% | [03 Computación](../03-Compute/README.es.md), [04 Almacenamiento](../04-Storage/README.es.md), [11 Análisis](../11-Analytics/README.es.md) |
| 4. Diseñar arquitecturas **optimizadas en costes** | 20% | [13 Optimización de costes](../13-Cost-Optimization/README.es.md) |

La asignación de módulos es una guía, no una regla: la mayoría de las preguntas reales combinan servicios de varios módulos.

---

## 2. Qué hay en esta carpeta

| Archivo | Úsalo para | Tiempo |
|------|-----------|------|
| [ULTRA-FAST-LEARN.es.md](ULTRA-FAST-LEARN.es.md) | Formato del examen, temas clave y tácticas en una sola hoja de repaso | 15 min |
| [FAST-LEARN.es.md](FAST-LEARN.es.md) | Estrategias por tipo de pregunta, método de eliminación, datos que hay que memorizar y lista de comprobación final | 30-45 min |
| [PRACTICE-QUESTIONS.es.md](PRACTICE-QUESTIONS.es.md) | 15 preguntas de escenario mixtas con respuestas y explicaciones | 20-30 min |
| [FLASHCARDS.es.md](FLASHCARDS.es.md) | Repaso rápido de servicios y buenas prácticas clave | 10-15 min |
| [STUDY-NOTES.es.md](STUDY-NOTES.es.md) | Notas consolidadas, errores comunes y correcciones | 20 min |
| [SERVICE-QUESTION-MAPPING.es.md](SERVICE-QUESTION-MAPPING.es.md) | Qué preguntas de práctica de cada módulo cubren cada servicio de AWS (borrador) | consulta |
| [TEST-RESULTS-TRACKER.es.md](TEST-RESULTS-TRACKER.es.md) | Plantilla para registrar las puntuaciones de los exámenes de práctica y las áreas débiles | continuo |

Cada módulo también tiene su propio `PRACTICE-QUESTIONS.md`, así que puedes practicar un tema cada vez.

---

## 3. Flujo de trabajo de práctica recomendado

1. **Termina primero los módulos** en los que eres más débil ([Módulos 1-13](../README.es.md)).
2. **Calienta** con [PRACTICE-QUESTIONS.es.md](PRACTICE-QUESTIONS.es.md) y los archivos de preguntas de cada módulo.
3. **Realiza un examen de práctica completo y cronometrado** (65 preguntas, 130 minutos, sin apuntes). Usa el [simulador de examen online](https://chathurangavkd.github.io/AWS-Certified-Solutions-Architect-Associate-SAA-C03/simulator/) o cualquier proveedor de exámenes de práctica que prefieras.
4. **Revisa cada pregunta**, incluidas las que acertaste por suposición. Anota *por qué* es incorrecta cada opción errónea.
5. **Registra el resultado** en el [seguimiento](TEST-RESULTS-TRACKER.es.md) y anota qué dominio o servicio te hizo perder puntos.
6. **Corrige las áreas débiles** con el FAST-LEARN del módulo y [STUDY-NOTES.es.md](STUDY-NOTES.es.md), y repite desde el paso 3.
7. **Última semana:** usa [FLASHCARDS.es.md](FLASHCARDS.es.md), la hoja [ULTRA-FAST-LEARN](ULTRA-FAST-LEARN.es.md) y la lista de comprobación de [FAST-LEARN.es.md](FAST-LEARN.es.md).

Un objetivo razonable de preparación es obtener **75-80 % o más en varios exámenes de práctica completos consecutivos** antes de presentarte al examen real.

---

## 4. Estrategia de eliminación (versión corta)

1. Lee la pregunta **dos veces** e identifica qué problema te pide resolver realmente.
2. Destaca las **restricciones**: MOST / LEAST, coste, disponibilidad, rendimiento, cumplimiento y «least operational overhead».
3. Elimina las opciones que **incumplen una restricción** o que usan el servicio equivocado para la tarea.
4. Entre las dos últimas, prefiere la opción **administrada, más sencilla y nativa de AWS**, salvo que la pregunta indique lo contrario.
5. Marca la pregunta y continúa si te atascas después de unos 2 minutos. Puedes volver a ella.

La versión completa, con ejemplos y trampas habituales, está en [FAST-LEARN.es.md](FAST-LEARN.es.md).

---

## 5. Material de repaso más profundo

- [Revisiones de exámenes de práctica](../exam-reviews/START-HERE.md): análisis detallados de intentos anteriores, con versiones resumidas y hojas de referencia rápida
- [Seguimiento del progreso de estudio](../exam-reviews/STUDY-PROGRESS-TRACKER.md): seguimiento a más largo plazo entre intentos
- [Guías de estudio](../docs/study-guides/STUDY-ROADMAP.md): hoja de ruta, flashcards y notas de estudio rápida

---

## Próximos pasos
- Realiza un examen de práctica cronometrado y registra tu puntuación en el [seguimiento](TEST-RESULTS-TRACKER.es.md)
- Vuelve al módulo de tu dominio con menor puntuación y después prueba de nuevo
- Volver a la [descripción general del curso](../README.es.md)
