# Plan de la entrega final (TF)

Startup Thropic · Producto Talki · 1ASI0728 Arquitecturas de Software Emergentes · NRC 16365 · Periodo 202620

Revisado el 29/11/2026. Fuentes: enunciado `Trabajo Final_1ASI0728_202620.pdf` (Blackboard, carpeta Final Project, 42 páginas), feedback de TB1, TP y EA en Blackboard, y la clase del viernes 27/11/2026 (minutos 118 a 122).

## 1. Fecha y forma de entrega

| Punto | Qué dice la fuente | Decisión del equipo |
| --- | --- | --- |
| Fecha | Enunciado (p. 3): TF hasta 24 h antes de la primera sesión de la semana 15. En clase del 27/11 (min 121): "lo van a poder entregar el día viernes, antes del inicio de la exposición, que va a ser el viernes de la próxima semana", salvo algún ajuste. | Cierre interno: **jueves 03/12, 23:00**. Entrega en Blackboard: **viernes 04/12, antes del inicio de la clase**. Confirmar hora con el delegado del curso. |
| Exposición | Viernes 04/12 en el horario de clase. Máximo 30 min de exposición y luego preguntas a cualquier integrante (p. 4). | Todos deben poder explicar cualquier parte; "en esa parte me ayudaron" no es válido (p. 2). |
| Examen final | El profesor indicó que sería el lunes 07/12 a las 19:00; pendiente de reconfirmar. | Fuera de este plan. |
| Quién sube | Un representante del grupo (p. 3). | Por definir (sugerido: Team Leader). |

### Archivos a subir (p. 3 y 4)

| Archivo | Nombre exigido | Formatos | Responsable |
| --- | --- | --- | --- |
| Informe del proyecto | `TF_1ASI0728_202620_TF` | .docx (obligatorio) y .pdf | Integración: Alejandro; cada integrante sus secciones |
| Keynote | `TF_1ASI0728_202620_KEYNOTE` | .pptx y .pdf | Por asignar |
| Informe de participación (Anexo B) | `TF_1ASI0728_202620_PERFORMANCE` | .docx y .pdf | Team Leader |
| Video de exposición | `TF_1ASI0728_202620_VIDEO` | .mp4 y URL privada en Microsoft Stream | Por asignar (edición) |
| Artefactos y proyectos | .zip | .zip | Por asignar |

## 2. Pedido nuevo de coordinación (clase del 27/11)

El profesor anunció un requerimiento del coordinador del curso para la certificación ABET. Compartirá un párrafo de ejemplo y las secciones donde colocarlo, por medio del delegado o por correo. **Todavía no lo tenemos.**

1. **Párrafo sobre n8n.** Explicar qué problema del proyecto resolveríamos automatizando un proceso con n8n. No se implementa; es un párrafo explicativo de "yo haría esto si tuviera que usar n8n".
2. **Párrafo sobre las tecnologías emergentes.** Detallar específicamente cómo las tecnologías que usamos ayudaron a resolver el problema planteado al inicio.

Estado: ambos párrafos tienen un borrador en "Conclusiones y recomendaciones" del README. Cuando llegue el ejemplo, ajustar redacción y moverlos a las secciones que indique el profesor.

## 3. Lo que exige el TF y en qué estado está

Leyenda: ✅ listo · 🟡 existe pero hay que actualizarlo · ❌ falta.

### 3.1. Informe

| Sección | Estado | Qué falta |
| --- | --- | --- |
| Carátula | 🟡 | Cambiar el mes a "Diciembre, 2026" el día de la entrega. |
| Registro de versiones | 🟡 | Cada integrante registra **sus propias** versiones del TF. Feedback del TP: de la 1.12 a la 1.39 todo estaba a nombre de un solo integrante. |
| Project Report Collaboration Insights | 🟡 | Párrafo y captura de analíticos del TF. |
| Contenido | 🟡 | Agregar 7.2.2 y revisar enlaces al final. |
| Student Outcome | 🟡 | Agregar el bloque **TF** de cada integrante en ambos criterios (oral y escrito) y ampliar las conclusiones grupales (son acumulativas, Anexo A). |
| Capítulos I a VI | 🟡 | Versión corregida de artefactos previos. Quitar avisos de "avance", "pendiente" o "propuesta" que ya no apliquen. |
| 7.2.2 Sprint 2 (8 subsecciones) | ❌ | Esqueleto agregado al README; se llena con evidencia real durante el sprint. |
| 7.3 Validation Interviews | ❌ | 3 a 5 entrevistas **por segmento**, grabadas, con Stream, timing, resumen y evaluación heurística (Anexo D). Hoy no hay ninguna. |
| 7.4 Video About-the-Product | 🟡 | Debe incluir al menos una opinión por segmento de usuarios de validación (Anexo C). Hoy no la tiene. |
| Conclusiones y recomendaciones | 🟡 | Versión final: resultados frente a Problem Statements, Assumptions, Hypotheses y criterios de éxito de Lean UX; roadmap; papel de las tecnologías emergentes; párrafo de n8n. |
| Video About-the-Team | ❌ | El actual solo tiene presentaciones. Falta: escenas de trabajo real, voz en off, retrospectiva (~5 min) y testimonio de cada integrante (~1 min) sobre actividades y competencias. Publicar en Stream y YouTube, incrustar en la landing y documentar pauta con timing hh:mm:ss. |
| Bibliografía | 🟡 | Revisar APA. Las referencias del código apuntan a la organización 202601; añadir los repositorios de 202620. |
| Anexos | 🟡 | Anexo de Videos de Exposiciones con el video del TF; enlace al informe de participación TF. |

### 3.2. Producto ("debe estar desplegada la versión final", p. 35)

| Requisito del enunciado | Estado | Detalle |
| --- | --- | --- |
| Productos desplegados | 🟡 | Railway y Vercel existen; los 8 servicios están apagados por costo. Encender con `scripts/talki-cloud.sh up` para la exposición. |
| Términos y condiciones en el footer de landing y app (p. 31) | ❌ | No hay términos en `talki-frontend`. Deben citar el código de ética ACM/IEEE y el del CIP. |
| i18n en landing, web app y web services, con **inglés por defecto** y es_419 (p. 31) | ❌ | El cliente no tiene i18n y declara `lang="es"`. Revisar también los mensajes de error de los servicios. |
| a11y y atributos ARIA (p. 31) | 🟡 | Hay `aria-invalid`, `aria-expanded` y pocos `aria-label`. Falta revisión sistemática. |
| CTA de la landing por segmento hacia la app (p. 2) | 🟡 | Verificar que cada CTA lleve a la vista correcta. |
| Servicio externo de terceros (p. 2) | ✅ | Gemini Live. |
| Video About-the-Product y About-the-Team incrustados en la landing (Anexo C) | 🟡 | About-the-Product sí; About-the-Team no. |
| Pendientes del Sprint 1 | ❌ | Racha de gamificación en 0 (SB1-05-B); reportes y progreso piden `userId` al cliente en vez de tomarlo del token; SB1-01-B, SB1-01-C, SB1-02-C, SB1-03-D y SB1-06-A/B/C sin commit verificable. |
| Sharing & Retention (exportación y borrado, BG-05) | ❌ | Contexto diseñado y no implementado. Decidir si entra o se declara en el roadmap. |
| Todos los integrantes implementan (p. 29 y 31) | ⚠️ | "Todos los miembros deben tener participación en la implementación". Cada uno necesita commits propios en el Sprint 2. |

### 3.3. Exposición y video (feedback del TP)

- Lámina del equipo con foto, nombre, apellido y **carrera** de cada integrante. En el TP no estaba.
- Mostrar los artefactos **en sus herramientas** (UXPressia, Miro/LucidChart, Structurizr, Figma, GitHub, Swagger, Railway, Vercel), no solo en láminas. En el TP solo se mostró uno.
- Cada integrante se presenta a cámara al inicio y todos exponen. Máximo 25 min.
- Explicar en el video cómo las tecnologías emergentes ayudan a resolver el problema (p. 3, obligatorio).

## 4. Sprint 2 propuesto (a confirmar por el Team Leader)

Ventana real disponible: **lunes 30/11 al jueves 03/12** (4 días). No hubo commits en los repositorios de implementación entre el 15/11 y el 29/11, así que el Sprint 2 no se fecha antes del 30/11.

**Sprint Goal propuesto.** Cerrar la versión final de Talki cumpliendo los requisitos transversales del enunciado (términos, i18n, accesibilidad), corregir los pendientes del Sprint 1 y validar el producto desplegado con usuarios de ambos segmentos. Métrica: los 8 PBIs en Done con evidencia, y al menos 3 entrevistas de validación por segmento registradas.

| PBI | Título | Historias | Responsable sugerido | SP | Horas |
| --- | --- | --- | --- | ---: | ---: |
| SB2-01 | Términos y condiciones en landing y app | US01–US04 | Eduardo | 2 | 4 h |
| SB2-02 | i18n en_US/es_419 y ARIA en landing y web app | US01–US04, US09 | Eduardo y Kevin | 5 | 8 h |
| SB2-03 | Mensajes de los web services en inglés con `Accept-Language` | TS01–TS04 | Kevin | 3 | 5 h |
| SB2-04 | Identidad desde el token en reportes y progreso | US20, US21, TS04 | Alejandro | 3 | 5 h |
| SB2-05 | Racha de gamificación por sesión válida | US35, TS05 | Werner | 3 | 5 h |
| SB2-06 | Pruebas y OpenAPI de los cambios del sprint | TS01–TS05 | Manuel | 3 | 5 h |
| SB2-07 | Despliegue final y evidencias | TS01–TS04 | Kevin y Alejandro | 2 | 4 h |
| SB2-08 | Entrevistas de validación y heurísticas | US01, US09, US15, US20, US29, US33 | Eduardo (seg. 1), Werner (seg. 2), Manuel (heurísticas); todos reclutan | 5 | 10 h |
| | **Total** | | | **26** | **46 h** |

Opcional si sobra capacidad: exportación personal de Sharing & Retention (US27). Si no entra, se declara en el roadmap de las conclusiones.

### Documentación y entregables (en paralelo)

| Trabajo | Responsable sugerido | Para cuándo |
| --- | --- | --- |
| 7.2.2.1 a 7.2.2.8 con commits, pruebas, capturas y OpenAPI | Cada responsable de PBI escribe su evidencia; Alejandro integra | 03/12 |
| 7.3 Validation Interviews y video consolidado de validación | Eduardo y Werner | 02/12 |
| 7.4 About-the-Product con opiniones de validación | Alejandro | 03/12 |
| Video About-the-Team (retrospectiva y testimonios) | Todos graban; edición por asignar | 03/12 |
| Student Outcome: bloque TF de cada integrante | Cada integrante, en primera persona | 03/12 |
| Conclusiones finales, n8n y tecnologías emergentes | Alejandro, con revisión de todos | 03/12 |
| Keynote con lámina del equipo | Por asignar | 03/12 |
| Informe de participación TF | Team Leader | 03/12 |
| Exportar README a Word y PDF con la nomenclatura exigida | Alejandro | 03/12 |
| Grabación y edición del video de exposición (≤ 25 min) | Todos | 04/12 antes de clase |

## 5. Calendario

| Día | Qué |
| --- | --- |
| Dom 29/11 | Plan, esqueleto de 7.2.2 y borradores de n8n y tecnologías emergentes (este cambio). |
| Lun 30/11 | Clase a las 16:00. Planning del Sprint 2 después de clase; confirmar responsables, horas y fecha exacta de entrega. Pedir el ejemplo de n8n al delegado del curso. Agendar entrevistas de validación. |
| Mar 01/12 y mié 02/12 | Implementación y pruebas. Encender el ambiente y hacer las entrevistas sobre el producto desplegado. |
| Jue 03/12 | Despliegue final, evidencias, informe completo, Word/PDF, keynote, participación, video About-the-Team. Cierre interno 23:00. |
| Vie 04/12 | Grabar y editar el video de exposición si no estuviera listo; subir todo antes de la clase; exponer. |

## 6. Reglas para no perder puntos

- Ninguna entrevista, testimonio, resultado o commit se registra sin que haya ocurrido. Las secciones sin evidencia quedan como pendientes, no se rellenan.
- Cada integrante hace commits con su propia cuenta en los repositorios de implementación y en el informe.
- Los User Stories, backlogs y tablas van como texto en el informe, no como capturas (p. 5).
- Encender Railway solo para entrevistas, grabaciones y la exposición; apagar después (`scripts/talki-cloud.sh down`).
