## PROPUESTA DE PROYECTO · HSE + IA

# La seguridad de tu empresa. La experiencia de toda una industria.

Una plataforma HSE con inteligencia artificial que permite **gestionar la seguridad de cada empresa,** **coordinar trabajos entre organizaciones y convertir experiencias compartidas en conocimiento útil para el campo.**

Está pensada para la operación de oil & gas: múltiples contratistas, sitios remotos, conectividad intermitente e información distribuida entre documentos, sistemas y personas. El objetivo es que esa información llegue al momento de decidir: antes de una tarea, durante una inspección o al investigar un incidente.

## Tres espacios conectados

| Espacio | Qué permite |
| --- | --- |
| Mi empresa | Gestionar incidentes, near-misses, inspecciones, procedimientos, ATS/JSA y acciones correctivas, con información privada y permisos por rol. |
| Nuestros trabajos | Compartir contexto, documentos, riesgos, cambios y responsabilidades entre operadora, contratistas y subcontratistas que participan de una tarea. |
| La red | Publicar y consultar aprendizajes revisados, alertas técnicas y experiencias que puedan ayudar a otras empresas. |

Plataforma HSE colaborativa · Propuesta conceptual

## Una experiencia simple para quien está en campo

El **chat textual es la entrada principal**. El usuario describe lo que necesita, consulta una duda o reporta una situación. Puede complementar con fotos y audios. **“Vamos a cambiar la bomba P-12. Este es el ATS. ¿Hay antecedentes que debamos revisar?”**

El asistente recupera procedimientos y experiencias pertinentes, señala sus fuentes y plantea preguntas sobre posibles omisiones. La conversación se acompaña de **interfaces generadas según la tarea (generative UI)**: tarjetas de antecedentes, comparaciones de documentos, preguntas con opciones, evidencias y listas de pendientes. El usuario puede revisar y corregir lo interpretado sin completar otro formulario extenso.

## Conocimiento disponible sin conexión

Antes de ir al sitio, el equipo puede descargar un **paquete de conocimiento para su trabajo**: procedimientos y documentación aplicables; antecedentes internos y aprendizajes compartidos pertinentes; contenido e índices para buscar localmente; preguntas y verificaciones ya preparadas. Sin conexión puede consultar ese material y registrar respuestas, fotos y novedades. Al recuperar conectividad, sincroniza lo realizado y comprueba actualizaciones. La aplicación muestra la versión y fecha de descarga. **La búsqueda offline no depende de tener IA** **generativa local**: la generación de respuestas sin conexión se incorporaría según las capacidades del dispositivo.

## Cómo circula el aprendizaje

Un contratista detecta que un plano no refleja una modificación. Registra el hallazgo y lo comparte con la operadora dentro del trabajo. Ambas coordinan la corrección y verifican el resultado. Después pueden autorizar una lección anonimizada. Cuando otra empresa prepara una intervención sobre una instalación modificada, el asistente recupera esa experiencia y pregunta: **“¿La documentación que están utilizando contempla la configuración actual?”** Así, **el registro de una empresa puede mejorar la preparación de otra**, sin exponer el expediente privado ni tratar una experiencia ajena como un procedimiento obligatorio.

## Cómo aborda los pains del informe

| Pain | Respuesta de la propuesta |
| --- | --- |
| Incidentes y near-misses sin aprendizaje sistémico | Reporte sencillo, seguimiento y devolución al trabajador. Los aprendizajes validados se recuperan en tareas posteriores, dentro y entre empresas. |
| Capacitación sin verificación real | Casos y preguntas vinculados al puesto y al trabajo concreto, para explorar comprensión y reforzar conocimientos. |
| Inspecciones sin valor analítico | Hallazgos asociados a equipos y trabajos, responsables identificados, seguimiento de acciones y verificación del cierre, incluso entre empresas. |
| Procedimientos inaccesibles en campo | Consulta conversacional con fuentes y versiones, más paquetes descargables para búsqueda offline. |
| ATS/JSA como formalismo | Revisión contextual del análisis del equipo, antecedentes pertinentes y preguntas sobre omisiones, interferencias o responsabilidades pendientes. |

La IA asiste: propone, relaciona y explica. **Las verificaciones, autorizaciones y decisiones** **permanecen en las personas responsables.**

## Primer prototipo

Mostraría las tres partes mediante un circuito completo: **Preparar una tarea** fi **consultar antecedentes** fi **detectar un hallazgo** fi **resolverlo entre** **empresas** fi **compartir un aprendizaje** fi **recuperarlo en otro trabajo.** Incluiría chat, componentes visuales contextuales y descarga de un paquete pequeño para consulta offline. Evaluaríamos si encuentra información pertinente, detecta omisiones relevantes, facilita la coordinación y exige poco trabajo adicional. También mediríamos advertencias incorrectas y la utilidad de los aprendizajes compartidos.

## Cada empresa gestiona. Los equipos se coordinan.

## Toda la red aprende.

## Qué construimos en el hackathon

Una demo de cinco minutos, con datos ficticios, que permita recorrer las tres partes del proyecto a través de dos empresas y dos trabajos.

| Paso | Qué mostramos |
| --- | --- |
| 1. Mi empresa | Un supervisor carga un ATS y escribe: “Vamos a cambiar esta bomba”. La IA consulta un procedimiento y plantea una pregunta fundamentada. |
| 2. Nuestros trabajos | El contratista reporta una diferencia por foto o texto. La operadora la recibe, responde y registra la resolución y su verificación. |
| 3. La red | Un responsable revisa y autoriza un aprendizaje anonimizado, sin exponer el expediente privado. |
| 4. Otra empresa aprende | Al preparar otro trabajo, el asistente recupera esa experiencia y formula una pregunta pertinente. |
| 5. Offline | Sin conexión, el usuario busca en el paquete descargado y guarda una observación. Al reconectar, sincroniza. |

**Paso Qué mostramos**

1. Mi empresa Un supervisor carga un ATS y escribe: “Vamos a cambiar esta bomba”. La IA consulta un
procedimiento y plantea una pregunta fundamentada.

2. Nuestros trabajos El contratista reporta una diferencia por foto o texto. La operadora la recibe, responde y
registra la resolución y su verificación.

3. La red Un responsable revisa y autoriza un aprendizaje anonimizado, sin exponer el expediente
privado.

4. Otra empresa Al preparar otro trabajo, el asistente recupera esa experiencia y formula una pregunta aprende pertinente.
5. Offline Sin conexión, el usuario busca en el paquete descargado y guarda una observación. Al
reconectar, sincroniza.

**Generative UI durante todo el recorrido:** el chat muestra tarjetas de antecedentes, preguntas, acciones y confirmaciones, según lo que se necesita hacer.

## Material de partida y alcance

Preparar dos empresas, dos trabajos, un procedimiento, dos ATS y algunos antecedentes ficticios claramente identificados. La colaboración se demuestra con dos sesiones de usuario y permisos diferentes. La generación de IA será online. Offline se demostrarán la búsqueda local sobre contenido descargado, la consulta de fuentes y el registro pendiente de sincronización. El prototipo cubre este recorrido completo. La gestión HSE integral, las integraciones con sistemas empresariales y la generación de IA local quedan para etapas posteriores.

## El momento fuerte de la presentación

**Mostrar cómo algo que una empresa acaba de aprender aparece en la preparación del trabajo de otra.**

El objetivo de la demo es hacer visible el circuito de colaboración y aprendizaje. No demostrar reducción de accidentes ni validar técnicamente las recomendaciones con casos ficticios.
