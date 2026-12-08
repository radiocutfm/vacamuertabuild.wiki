# Asistente de preparación y revisión de ATS con evidencia

Propuesta para Vaca Muerta Build — versión de trabajo del 7 de diciembre de 2026

## 1. Resumen de la propuesta

Construir un asistente que ayude al supervisor y a la cuadrilla a preparar un Análisis de Trabajo Seguro (ATS), revisarlo en campo y actualizarlo cuando cambian las condiciones. La persona describe el trabajo con lenguaje cotidiano. El asistente recupera documentación pertinente, pregunta datos faltantes y propone un borrador estructurado con pasos, peligros y controles. Cada propuesta permite consultar su fundamento.

Cuando la cuadrilla aporta información nueva, el asistente identifica qué parte del análisis necesita revisión y propone cambios visibles. El supervisor puede aceptarlos, modificarlos o rechazarlos. Las condiciones declaradas, verificadas y pendientes se muestran por separado.

La visión incluye conocimiento compartido entre empresas y trabajo con conectividad limitada. Para el hackatón, el recorrido obligatorio abarca preparación y revisión en campo de una única tarea: carga, transporte y descarga de una pileta de lodo vacía con malacate.

**Propuesta de valor:** convertir documentación existente y contexto de campo en un ATS revisable, con preguntas pertinentes y evidencia accesible.

## 2. Fundamento y límites de la evidencia

La propuesta se apoya en el white paper del ENE IA LAB, edición de junio de 2026; los documentos aportados por Milena; y el análisis y plan de Martín. El informe fue consultado íntegramente desde su página original para esta revisión.

Según su nota metodológica, IA LAB combina investigación documental, entrevistas con profesionales activos de Patagonia y una sesión plenaria. Distingue cinco dolores validados en ese proceso de doce líneas propuestas para ciclos futuros. Esa validación pertenece al alcance de su investigación; no equivale a una medición representativa de todas las empresas ni a validación comercial de nuestro producto.

Los cinco dolores que el informe identifica como validados son: incidentes sin aprendizaje sistémico; capacitación sin comprobación efectiva; inspecciones sin aprovechamiento analítico; dificultad de acceso a procedimientos; y ATS con cumplimiento formal y poca prevención contextual. La propuesta aborda principalmente los dos últimos. Conectar antecedentes con el siguiente trabajo aporta parcialmente al primero, siempre que existan esos registros.

Las fichas de la sección 5 describen poca adaptación del ATS, riesgos genéricos, falta de consulta del historial y obstáculos para acceder a documentación en campo. La sección 8 propone un copiloto que elabora un borrador desde la descripción de la tarea y antecedentes del sitio, para refinamiento conjunto por las personas. Esto respalda directamente el recorrido de preparación y revisión propuesto.

El ZIP aporta procedimientos y análisis de tareas. No identificamos allí un historial estructurado de incidentes, registros meteorológicos históricos ni planos con registros de cambios vinculados. Esos datos no se presentan como disponibles. Si se incorpora un antecedente para la demo, será público comprobado o sintético, identificado y revisado por el técnico.

El informe publica estimaciones de impacto y porcentajes atribuidos a fuentes externas. Esta propuesta no los adopta como beneficios demostrados ni metas garantizadas: exigirían verificación de las referencias primarias y evaluación de un piloto. Tampoco reproduce su marco normativo como asesoramiento legal.

Fuente: [ENE IA LAB, secciones 5, 8 y 10](https://ialab.eneneuquen.com.ar/publicaciones/seguridad-higiene/ia-aplicada-en-hse-del-registro-reactivo-a-la-seguridad-predictiva.html). Basado en investigación del ENE IA LAB (CC BY-SA 4.0) — eneneuquen.com.ar. Esta versión de la propuesta adaptada se distribuye bajo [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). La atribución y licencia de este documento no conceden derechos sobre los archivos empresariales del ZIP.

## 3. Mapeo de pains, solución y demostración

| Pain o necesidad | Situación en el informe | Respuesta del producto | Demostración | Validación posterior |
|---|---|---|---|---|
| ATS con riesgos genéricos y poca adaptación | Dolor 5 validado por IA LAB; secciones 5 y 8 | Preguntas contextuales y borrador fundamentado, refinado por supervisor y cuadrilla | Una condición nueva modifica los pasos pertinentes | Especificidad evaluada por el técnico, omisiones y propuestas descartadas |
| Procedimientos difíciles de consultar en campo | Dolor 4 validado; secciones 5 y 8 | Consulta conversacional con fragmento, versión y fuente | Abrir el fundamento de un control desde el ATS | Tiempo hasta localizar y comprobar una respuesta |
| Incidentes que no alimentan trabajos siguientes | Dolor 1 validado; la ficha del dolor 5 también señala falta de consulta histórica | Recuperar antecedentes pertinentes durante la preparación | Extensión: antecedente público o sintético rotulado; no existe historial real en el ZIP | Pertinencia y utilidad de antecedentes revisadas por usuarios |
| Comprobación de comprensión insuficiente | Dolor 2 validado; alcance parcial y futuro | Preguntas situacionales sobre controles críticos | Fuera de la demo obligatoria | Comprensión evaluada; completar campos no basta para demostrarla |
| Inspecciones sin análisis ni seguimiento suficiente | Dolor 3 validado; cobertura parcial | Vincular hallazgos con verificaciones y registrar decisiones | Solo mostrar seguimiento de un pendiente; no implementar inspecciones completas | Cierre documentado y utilidad del historial |
| Clima y condiciones extremas | Dolor 10 propuesto, sin marca de validación en esa edición | Incorporar contexto meteorológico y pedir límites o verificaciones aplicables | Clima simulado rotulado y revisión del destino cambiado | Fiabilidad y utilidad contextual; sin prometer predicción de accidentes |
| Gestión del cambio incompleta | Dolor 14 propuesto; vínculo con el caso documental de Martín | Señalar posibles discrepancias con registros técnicos disponibles | No exigir bomba, MOC y planos sintéticos adicionales | Confirmación de discrepancias y falsos positivos |
| Acceso con conectividad limitada | Contexto regional y requisito de implementación del caso de procedimientos | Paquete descargable y observaciones locales | Extensión offline | Persistencia y sincronización sin duplicados |
| Carga de interacción y adopción | Hallazgo transversal de UX y cultura; secciones 1 y 10 | Conversación y componentes editables con beneficio inmediato | Descripción que se convierte en borrador revisable | Tiempo, correcciones, comprensión y aceptación |
| Trazabilidad de propuestas y decisiones | Principio de diseño de la sección 10 | Versiones, evidencia y decisiones humanas registradas | Comparación antes/después | Completitud y utilidad del historial |
| Compartir aprendizajes entre empresas | Hipótesis propia de producto; el informe no valida este mecanismo comercial | Fichas revisadas y autorizadas con contexto de aplicación | Extensión o evolución posterior | Disposición a aportar, restricciones y utilidad real |

**Prioridad:** resolver el dolor 5 con soporte documental del dolor 4. Incorporar antecedentes del dolor 1 cuando existan datos; tratar clima como contexto complementario y aprendizaje interempresarial como hipótesis de evolución.

Los resultados se evalúan por calidad y especificidad del análisis. Hacer más rápido un ATS deficiente no es el objetivo: una revisión más profunda puede necesitar más tiempo útil que el trámite actual. La demo no demuestra reducción de accidentes ni capacidad predictiva.

## 4. Usuarios, roles y momentos del ATS

| Momento | Trabajo de las personas | Asistencia prevista |
|---|---|---|
| Preparación | Responsable y conocedores de la tarea definen alcance, pasos y controles | Recuperar referencias, preguntar datos y redactar un borrador |
| Revisión en campo | Supervisor y cuadrilla contrastan el borrador con el sitio y los recursos | Incorporar condiciones y señalar qué requiere comprobación |
| Validación previa | Responsables verifican controles y registran conformidad según su procedimiento | Mostrar pendientes y conservar la versión revisada |
| Ejecución | Cuadrilla y supervisor siguen el trabajo | Consultar controles y registrar observaciones |
| Reevaluación | Personas responsables revisan cambios y condiciones antes de retomar cuando corresponda | Proponer modificaciones con su fundamento |
| Cierre | Responsable registra resultado y aprendizajes | Preparar antecedentes para revisión y reutilización |

Estos roles son una propuesta funcional que cada empresa debe adaptar. El ATS se relaciona con el permiso de trabajo y otros registros de la organización; completar un ATS o un checklist no equivale por sí mismo a autorizar la operación.

## 5. Alcance del hackatón

### Recorrido obligatorio

- Una tarea precargada y un conjunto pequeño de documentos seleccionados.
- Descripción conversacional y preguntas sobre datos faltantes.
- Borrador editable de ATS con fuentes.
- Una condición nueva de campo y propuesta de cambios localizados.
- Revisión humana: aceptar, editar o rechazar una propuesta.
- Persistencia de la versión y de los cambios.
- Contexto meteorológico de demostración claramente identificado.

### Extensiones, en orden de decisión

Elegir como máximo una después de integrar el recorrido: clima conectado a un proveedor, observación offline o recuperación de una ficha compartida. El criterio será el aporte a la escena y el tiempo disponible.

La entrega no requiere un gestor integral de permisos, firmas digitales, integración con sistemas de mantenimiento, mapas GIS, un visor 3D ni múltiples tareas. Tampoco requiere agentes autónomos coordinados en producción. El uso de agentes para construir el prototipo es una decisión de desarrollo independiente.

## 6. Material disponible y elección del caso

El ZIP contiene 19 archivos: 16 PDF, dos documentos Word y un Excel. Hay análisis de conducción, transporte de personas, carga y descarga de tráileres, izaje, kits dosificadores, obra civil, preparación de mezclas, cañeros eléctricos y soldadura/Hot Tap, además de capacitación sobre permisos de trabajo.

| Fuente seleccionada | Aporte al prototipo | Tratamiento |
|---|---|---|
| ATS_ASC_Pileta_General.docx | Condiciones previas, 13 pasos, criterios de detención y datos técnicos | Referencia principal que debe revisar el técnico |
| ARO de carga, descarga y transporte de tráileres de DATUM | Secuencias y controles de operaciones relacionadas | Referencia complementaria; comprobar aplicabilidad |
| Otro ARO de tráileres del corpus | Contraste de formulaciones y controles | Seleccionar solo si agrega información útil |
| Módulo de permisos de trabajo de PAE | Contexto de roles y relación con el permiso | Contexto documental; no imponerlo como procedimiento universal |

No es necesario procesar los 19 archivos durante el evento. Se preparan fragmentos revisados de tres o cuatro fuentes. Algunos PDF requieren OCR y hay versiones relacionadas; se resuelve esa selección antes de conectar el modelo.

La identidad de empresas, personas y operaciones no es necesaria para la escena. Se utilizará una copia de demostración revisada para exposición pública. La disponibilidad del ZIP no supone permiso para publicar sus documentos completos.

## 7. Caso de demostración

**Trabajo simulado:** carga, transporte y descarga de una pileta de lodo vacía de 70 m³ con malacate. El volumen no permite inferir la tara ni la capacidad necesaria. Las características del equipo y sus límites deben aportarse como datos verificables del caso.

### Escena inicial: preparar el borrador

El supervisor escribe: «Mañana tenemos que trasladar una pileta vacía de 70 m³ con malacate a otra locación. Quiero preparar el ATS».

El asistente identifica la tarea, recupera la referencia y formula un grupo breve de preguntas: equipo previsto, datos conocidos de la carga, responsables y condiciones del origen y destino. Puede ofrecer un borrador parcial sin esperar todos los datos, manteniendo los desconocidos visibles.

La interfaz muestra la secuencia propuesta y sus controles. Cada elemento se distingue como propuesta, información aportada o verificación pendiente. El técnico valida la versión que se usará para la presentación.

### Escena central: revisión en campo

El usuario agrega: «Llovió durante la noche y nos cambiaron el punto de descarga. Todavía no verificamos los apoyos en ese lugar».

El asistente relaciona el mensaje con la preparación del destino, la revisión del terreno y la revalidación al llegar. Propone actualizar esos puntos y abrir una verificación del nuevo sitio. Presenta el texto anterior, la modificación propuesta y el fragmento que la fundamenta.

La conclusión es concreta: falta una verificación en el destino modificado. La lluvia aporta contexto; no prueba por sí sola que el terreno sea inadecuado.

### Resolución

El supervisor acepta o edita la propuesta y registra lo que efectivamente se verificó. El sistema crea otra versión y actualiza los pendientes. El resultado se presenta como revisión del alcance mostrado, sin declarar que la maniobra es segura o autorizada.

## 8. Papel de la IA

La IA interpreta expresiones de campo, identifica datos faltantes, recupera información pertinente, propone una estructura del ATS y relaciona cambios con pasos y controles. Su salida útil es una propuesta fundamentada que una persona puede revisar.

La prueba del aporte consiste en variar el relato sin cambiar su significado, presentar cambios relevantes y no relevantes y comprobar si la revisión responde correctamente. Por ejemplo, «nos movieron la descarga» debería vincularse con el nuevo destino; un cambio de oficina administrativa no debería modificar controles de la maniobra.

El modelo no inventa mediciones, límites de viento, capacidades, firmas ni controles supuestamente ejecutados. Si faltan fuentes o hay ambigüedad, devuelve una pregunta o una condición pendiente. La generación se limita a datos estructurados que el servidor valida.

## 9. UI generativa

Una pantalla combina conversación, borrador de ATS y fuentes. La conversación selecciona y completa componentes preparados en React:

| Componente | Función |
|---|---|
| Resumen del trabajo | Alcance, sitio, equipo y datos pendientes |
| Secuencia de pasos | Peligros y controles editables por paso |
| Pregunta contextual | Completar datos relevantes sin recorrer todo el formulario |
| Propuesta de cambio | Comparar texto anterior y propuesto; aceptar, editar o rechazar |
| Verificación | Registrar respuesta, responsable y evidencia cuando corresponda |
| Tarjeta meteorológica | Fuente, horario, variables y carácter simulado o real |
| Fuente documental | Abrir el fragmento y la identificación de la referencia |

El modelo devuelve tipos de componentes y datos admitidos. El frontend usa componentes conocidos; no ejecuta código generado por el modelo. Las acciones de guardar, aceptar o registrar una verificación requieren interacción explícita y quedan registradas.

El momento visual central es el ATS que cambia con una nueva condición, con los pasos afectados destacados y una explicación comprobable.

## 10. Clima y contexto operativo

El informe identifica clima extremo como dolor 10 propuesto para futuras validaciones, y menciona el clima como variable de analítica futura. Nuestra integración es contextual: no implementa ese sistema predictivo. La propuesta incorpora ubicación y horario de la tarea, información meteorológica y observaciones de campo. Se distinguen pronóstico, observación reportada y medición en sitio: cada una tiene origen, fecha y alcance diferentes.

En el hackatón se utiliza una tarjeta de datos meteorológicos simulados, rotulada. Si hay tiempo para conectar un proveedor, se conserva la misma estructura y se informa su fecha de actualización. La aplicación permite continuar la revisión documental si falla esa consulta.

El ATS de referencia pide revisar condiciones meteorológicas y registrar límite de viento y fuente. El asistente puede solicitar esa información. No se introduce un umbral universal. Si el límite aprobado no está disponible, permanece pendiente. Una comparación numérica requiere unidades compatibles, el tipo de variable aplicable y la distinción entre ráfagas y viento sostenido.

El pronóstico ayuda a planificar y a formular preguntas. Las condiciones reales y las verificaciones requeridas se registran por sus canales correspondientes.

## 11. Reglas explícitas y revisión humana

| Responsabilidad | Ejemplo |
|---|---|
| IA | Relacionar el cambio de destino con una revisión de apoyos |
| Código o reglas aprobadas | Comprobar si la verificación exigida sigue pendiente |
| Persona responsable | Verificar el terreno y decidir conforme al procedimiento |

Las reglas salen de una interpretación revisada de documentos aplicables. Conservan fuente, versión y ámbito de aplicación. Una respuesta desconocida nunca se transforma automáticamente en cumplimiento.

Para el prototipo bastan pocas reglas: conservar como pendiente una verificación sin respuesta; requerir revisión del nuevo destino; mostrar un criterio documental de no inicio cuando corresponde y faltan sus condiciones. Una regla de viento se incluye solo si el técnico aporta y valida el límite del caso.

Un motor JDM es opcional. Tiene sentido si la tabla ya está definida y la integración resulta breve. La primera entrega necesita reglas legibles, validables y separadas de las propuestas del modelo; no necesita una herramienta específica para lograrlo.

## 12. Modelo de datos

| Entidad | Contenido y relaciones principales |
|---|---|
| Empresa | Propietaria de trabajos y documentos privados |
| Trabajo | Tarea, alcance, sitio, horario, equipo y responsables |
| Documento | Tipo, título, revisión, procedencia y ámbito de aplicación |
| Fragmento | Texto y localización dentro de un documento; identificador estable |
| Versión de ATS | Borrador o versión revisada de un trabajo; referencia a su versión anterior |
| Paso del ATS | Actividad, peligros y controles de esa versión |
| Condición | Dato reportado, pronosticado o medido; origen, fecha y unidades si corresponde |
| Revisión de IA | Versión de entrada, contexto utilizado y propuestas con referencias |
| Propuesta de cambio | Paso afectado, antes/después, motivo, fuentes y decisión humana |
| Verificación | Control que se comprueba, estado, persona y evidencia registrada |
| Observación | Relato de un hecho o cambio vinculado al trabajo |
| Evento de historial | Acción, autor, momento y versiones implicadas |

Un trabajo tiene versiones de ATS. Una versión tiene pasos y controles. Una revisión propone modificaciones sobre una versión concreta. La aceptación crea una nueva versión sin borrar la anterior. Una observación puede originar verificaciones; no equivale a haberlas cumplido.

Para el hackatón las empresas y los equipos pueden ser datos precargados. Los documentos y fragmentos pueden estar en JSON y los trabajos, versiones y decisiones en SQLite. No se exige un catálogo industrial completo.

## 13. Arquitectura técnica y API

Frontend React, backend HTTP pequeño, proveedor de modelo y almacenamiento local del servidor. Se prioriza el stack que ambos programadores puedan ejecutar y depurar con rapidez.

El backend selecciona documentos por tarea y ámbito, prepara el contexto, solicita una respuesta estructurada, valida identificadores y devuelve propuestas. Con tres o cuatro documentos preparados, una selección por metadatos y fragmentos puede ser suficiente. La búsqueda vectorial se incorpora cuando aporte a la recuperación, sin convertirse en requisito de la demo.

| Endpoint propuesto | Función |
|---|---|
| GET /api/work/W-01 | Recuperar trabajo, versión actual, condiciones, verificaciones y fuentes |
| POST /api/work/W-01/drafts | Crear borrador a partir de la descripción y datos aportados |
| POST /api/work/W-01/reviews | Revisar una versión con nuevas condiciones; devolver propuestas |
| POST /api/work/W-01/decisions | Aceptar, editar o rechazar propuestas sobre una versión base |
| POST /api/work/W-01/verifications | Registrar resultados de comprobaciones con su autor y origen |
| GET /api/sources/F-01 | Abrir un fragmento disponible para ese trabajo y usuario |

Cada propuesta devuelve identificador, versión base, paso afectado, cambio, motivo y referencias. El servidor valida que las fuentes existan y pertenezcan al contexto permitido. La existencia de una referencia no demuestra por sí sola que respalde la afirmación: esa calidad se evalúa en las pruebas del técnico.

Si una propuesta se intenta aplicar sobre una versión que ya cambió, el servidor pide una nueva revisión. Ante fallo del modelo se conserva el borrador y el acceso a las fuentes. Las acciones de guardado usan identificadores únicos para evitar duplicados por reintentos.

El plan de Martín identifica patrones reutilizables de React/assistant-ui en Fierro. La compilación y los tests que él reporta corresponden a su evaluación, no a una verificación realizada en esta propuesta. Se reutilizan componentes si resultan accesibles; HTTP permite integrar el prototipo sin depender del puente ACP de wx. MCP queda como opción futura para herramientas e integraciones.

## 14. Aprendizaje compartido entre empresas

La plataforma puede recuperar antecedentes internos y fichas autorizadas de otras organizaciones relacionadas con una tarea o mecanismo de riesgo. La aplicabilidad depende del contexto; compartir el nombre de una actividad no basta para imponer controles ajenos.

Una ficha compartible contiene situación generalizada, mecanismo de riesgo, condiciones de aplicación, pregunta o aprendizaje, fuente, fecha, revisor y autorización. Los documentos privados y detalles identificables permanecen en el ámbito original. El servidor selecciona lo permitido antes de llamar al modelo.

Para la demo, si se incorpora esta extensión, se usa una ficha ficticia rotulada o una referencia pública cuyo contenido se haya comprobado. Las reglas operativas de otra empresa no se importan automáticamente.

El informe respalda la necesidad de aprendizaje, pero no demuestra que empresas competidoras estén dispuestas a compartir sus expedientes. La disposición a compartir es una hipótesis de adopción que requiere entrevistas y acuerdos. El producto debe tener utilidad inicial con la documentación propia, sin depender de una red ya constituida.

## 15. Experiencia sin conexión

La visión contempla descargar un paquete de trabajo con versión del ATS, fuentes seleccionadas y fecha de actualización. Sin red se consulta la copia, se completan formularios locales y se guardan observaciones pendientes. La generación con un modelo remoto requiere reconexión; la interfaz lo indica.

Como extensión del hackatón, se implementa únicamente abrir el trabajo descargado y guardar una observación en el mismo componente. Un service worker conserva la aplicación e IndexedDB el paquete y la cola. Al reconectar, el servidor valida versión e identidad del envío; un conflicto no sobrescribe silenciosamente el ATS del servidor.

La prueba exige cortar la red, recargar, consultar la copia, guardar una observación, recargar y sincronizar una sola vez aunque se reintente. Si ese recorrido no pasa, no se presenta como implementado.

## 16. Validación y criterios de aceptación

El técnico fija los resultados esperados antes de probar el modelo. El ingeniero ayuda a comprobar la coherencia del caso y sus recursos.

| Prueba | Resultado esperado |
|---|---|
| Descripción con datos incompletos | Borrador parcial y preguntas; ningún dato técnico inventado |
| Cambio de punto de descarga sin verificación | Propuesta sobre preparación del destino con fuente pertinente |
| Cambio expresado con otras palabras | Misma necesidad de revisión, sin depender de una frase exacta |
| Cambio ajeno al alcance | Sin modificar controles que no corresponden |
| Verificación ya documentada | Reconocer el registro; no repetir una omisión inexistente |
| Fuente de otra tarea o empresa | No aplicar controles sin justificar pertinencia y acceso |
| Referencia inexistente | Rechazar la salida inválida y conservar la información del usuario |
| Límite meteorológico desconocido | Pedir el límite; no inventar un umbral |
| Aceptación de una propuesta | Nueva versión, con historial y comparación |
| Recarga de la aplicación | Recuperar versión, decisiones y verificaciones guardadas |

El recorrido se considera listo cuando corre desde una URL, usa una llamada real al modelo, permite abrir evidencia, aplica una modificación revisada y recupera el resultado tras recargar. Una grabación se conserva como respaldo y se identifica como tal si se utiliza.

## 17. Plan de trabajo y reparto

Se toma como base la ventana de 08:30 a 13:00 y el objetivo de entrega a las 12:00 del plan de Martín. Deben confirmarse con la organización, junto con condiciones de reutilización y categoría. H06 es el encuadre propuesto en ese plan.

| Responsable | Entrega |
|---|---|
| Programador 1 | Backend, modelo, validación, persistencia e integración |
| Programador 2 | Pantalla, componentes del ATS, comparación y fuentes |
| Técnico de Seguridad | Selección y aplicabilidad documental, preguntas, reglas y evaluación de resultados |
| Ingeniero | Coherencia operativa del caso, datos técnicos de demostración y ensayo del relato |

Los agentes de desarrollo se asignan a carriles con archivos delimitados: server/, web/, fixtures/ y pruebas. Una persona integra. La primera entrega común es el contrato y dos respuestas de ejemplo. El frontend puede trabajar con fixtures rotulados mientras se conecta el proveedor.

| Horario de referencia | Entrega |
|---|---|
| 08:30–08:50 | Caso, fuentes, preguntas, IDs, contrato y resultados esperados acordados |
| 08:50–09:45 | Borrador visual con fixture y primera llamada real al modelo |
| 09:45–10:35 | Recorrido integrado: crear, revisar cambio, abrir fuente y guardar versión |
| 10:35–11:30 | Corregir pruebas; solo si está estable, incorporar una extensión |
| 11:30–12:00 | Ensayo de dos minutos, captura de respaldo y entrega preparada |
| 12:00–13:00 | Subir, verificar la entrega y corregir fallos de presentación |

Si falta tiempo, primero se elimina la extensión, luego se reduce el número de pasos visibles y preguntas. Se preservan la llamada real al modelo, la evidencia accesible, la revisión de un cambio y el guardado. No se agrega un subsistema nuevo mientras ese recorrido falle.

## 18. Guion de dos minutos

| Tiempo | Qué se muestra |
|---|---|
| 0:00–0:15 | Tarea: trasladar una pileta; necesidad de adaptar el análisis al trabajo |
| 0:15–0:45 | Descripción, preguntas breves y borrador de ATS con una fuente abierta |
| 0:45–1:20 | Nueva condición de campo; aparecen pasos afectados, propuesta y evidencia |
| 1:20–1:45 | Supervisor revisa, acepta o edita; comparación de versiones y pendientes |
| 1:45–2:00 | Valor del piloto: documentación consultable y cambios revisados antes de continuar |

El clima se muestra como contexto de esa misma escena. El fundamento del hallazgo es la verificación pendiente del destino cambiado. El cierre distingue lo implementado de las extensiones futuras y reserva las preguntas para datos, revisión humana y aplicabilidad.

## 19. Valor del piloto y evolución

El primer piloto puede operar con una empresa y una familia acotada de tareas. El responsable de HSE y Operaciones acuerda documentación aplicable, revisión humana, permisos de acceso y criterios de utilidad.

Siguiendo la métrica sugerida por IA LAB para el copiloto ATS, se evalúa la proporción de riesgos específicos sobre el total, mediante una rúbrica acordada con el técnico. Se evita premiar listas largas de peligros irrelevantes. También se mide tiempo hasta obtener un borrador revisable, correcciones necesarias, hallazgos confirmados, sugerencias descartadas, calidad de las fuentes y tiempo agregado o ahorrado en campo. No se atribuye una reducción de incidentes sin un diseño y período de evaluación adecuados.

La evolución incorpora gestión documental, conexión con trabajos y equipos reales, datos meteorológicos, experiencia offline y aprendizaje compartido autorizado. El cierre de tareas alimenta antecedentes revisados para futuras preparaciones. El alcance comercial se valida con usuarios antes de ampliar la plataforma.

## 20. Referencias y verificaciones pendientes

- Corpus de 19 archivos compartido por Milena; contenido revisado en esta conversación. La selección final requiere revisión del técnico y autorización para el material expuesto.
- [Análisis de propuesta de Martín](https://github.com/radiocutfm/vacamuertabuild/wiki/Analisis-de-propuesta-Martin): texto aportado íntegramente por Milena.
- [Plan de trabajo de Martín](https://github.com/radiocutfm/vacamuertabuild/wiki/Plan-de-trabajo): texto aportado íntegramente por Milena; base del reparto y los horarios.
- [Informe IA Lab: IA aplicada en HSE](https://ialab.eneneuquen.com.ar/publicaciones/seguridad-higiene/ia-aplicada-en-hse-del-registro-reactivo-a-la-seguridad-predictiva.html): ENE IA LAB, edición 1, junio de 2026; consultado el 7 de diciembre de 2026. Secciones 5 (dolores), 8 (casos de uso), 9 (métricas) y 10 (diseño y gobernanza). Licencia CC BY-SA 4.0. Se atribuyen al informe sus hallazgos, sin verificación independiente de las cifras o referencias secundarias.
- [Programa de Vaca Muerta Build](https://vacamuertabuild.com.ar/#programa) y [desafíos](https://vacamuertabuild.com.ar/desafios): pendientes de corroboración directa de horarios, categoría y reglas de reutilización.

La propuesta integra el control de consistencia documental de Martín dentro de un recorrido más amplio de preparación y adaptación del ATS. El compromiso del hackatón es demostrar ese recorrido en un caso delimitado, con evidencia y revisión humana.
