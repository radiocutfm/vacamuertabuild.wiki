# Glosario

Términos discutidos en el chat de Milena y usados en la propuesta y el plan del hackatón. Las definiciones están resumidas para facilitar la lectura del caso de revisión de ATS.

## Seguridad y operación

| Término | Definición |
| --- | --- |
| **HSE** | *Health, Safety & Environment*. Salud, seguridad y medio ambiente. Abarca la gestión de riesgos para las personas y el entorno de trabajo. |
| **HSEQ** | *Health, Safety, Environment & Quality*. Agrega la gestión de calidad a HSE. Un sistema de gestión incluye procesos, controles, responsabilidades y registros. El software puede apoyar esos procesos. |
| **ATS / JSA** | Análisis de Trabajo Seguro, o *Job Safety Analysis*. Antes de una tarea, la cuadrilla identifica sus pasos, peligros y controles. En la demo, es el análisis preparado por el equipo que el asistente ayuda a revisar. |
| **Permiso de trabajo / PTW** | Autorización documentada para realizar una actividad bajo condiciones definidas. Identifica el alcance, las condiciones y los responsables de autorizarla. |
| **EPP / PPE** | Equipo de Protección Personal, o *Personal Protective Equipment*. Elementos que protegen a la persona ante exposiciones de una tarea, como casco, guantes o protección auditiva. |
| **MOC** | *Management of Change*, o gestión del cambio. Proceso para evaluar, autorizar y documentar cambios de equipos, instalaciones, procedimientos u otras condiciones que puedan modificar el riesgo. |
| **Near miss** | Casi incidente. Ocurrió un evento con potencial de causar daño, aunque ese daño no se materializó. Un hallazgo también puede documentar una condición observada antes de que ocurra un evento. |
| **Barrera o control** | Medida que busca prevenir un evento o limitar sus consecuencias. Puede ser una protección física, un sistema de detección o una verificación operativa. |
| **Seguridad de procesos** | Gestión de los riesgos de eventos graves de proceso, como pérdidas de contención, incendios y explosiones. |
| **Indicadores lagging** | Indicadores de resultados ya ocurridos, como lesiones registrables o derrames. TRIR, *Total Recordable Incident Rate*, expresa la tasa de lesiones o enfermedades laborales registrables. |
| **Indicadores leading** | Indicadores preventivos, como verificaciones de controles o seguimiento de acciones correctivas. |
| **Curva de Bradley** | Modelo de conversación sobre cultura de seguridad con las etapas reactiva, dependiente, independiente e interdependiente. IA Lab añade una etapa proactiva o predictiva en su propia presentación. [Informe HSE de IA Lab](https://ialab.eneneuquen.com.ar/publicaciones/seguridad-higiene/ia-aplicada-en-hse-del-registro-reactivo-a-la-seguridad-predictiva.html) |

## Documentos y seguimiento

| Término | Definición |
| --- | --- |
| **Orden de trabajo** | Registro de una intervención prevista. Identifica tarea, equipo y alcance. |
| **P&ID** | *Piping and Instrumentation Diagram*. Diagrama de cañerías e instrumentación que representa equipos, conexiones e instrumentos de una instalación. |
| **Plano as-built** | Plano que documenta cómo quedó construida o modificada una instalación. Su identificación, revisión y aprobación ayudan a saber cuál corresponde al trabajo. |
| **Revisión, vigencia y alcance** | La revisión identifica una versión. La vigencia indica desde cuándo y hasta cuándo se considera aplicable. El alcance identifica los sitios, activos o tareas a los que corresponde. |
| **Hallazgo, evidencia y verificación** | El hallazgo describe qué se observó. La evidencia aporta respaldo, como un fragmento de un plano o una foto. La verificación registra qué pudo confirmar la persona responsable. |
| **Acción correctiva** | Medida para corregir una condición detectada. El registro puede mostrar ejecución y verificación de eficacia por separado. |
| **Aprendizaje o alerta de seguridad** | Síntesis revisada de una experiencia que otra cuadrilla puede considerar. Incluye el contexto y las condiciones de aplicación. Su autoridad depende de su origen y propósito. |

## Investigación de incidentes

| Término | Definición |
| --- | --- |
| **Árbol de causas** | Reconstruye cómo se combinaron hechos y condiciones para producir un incidente. Permite representar varias causas relacionadas. |
| **Cinco porqués** | Técnica para profundizar en un problema preguntando sucesivamente por qué ocurrió. Las respuestas se contrastan con evidencia. |
| **Diagrama de Ishikawa** | Diagrama de causa y efecto, también llamado espina de pescado. Organiza posibles causas por categorías para orientar la investigación. |
| **Análisis de barreras** | Investiga qué controles debían prevenir o mitigar el evento y cómo se degradaron, faltaron o fallaron. |
| **STAMP / CAST** | STAMP, *Systems-Theoretic Accident Model and Processes*, es un modelo sistémico de accidentes. CAST, *Causal Analysis based on System Theory*, lo aplica a la investigación de incidentes y considera los controles, las decisiones y la comunicación en el sistema completo. |
| **FRAM** | *Functional Resonance Analysis Method*. Examina cómo se realiza el trabajo en condiciones reales y cómo las variaciones de funciones relacionadas pueden combinarse. |

## Datos e interfaces

| Término | Definición |
| --- | --- |
| **Chatbot NLP** | Interfaz conversacional que interpreta lenguaje cotidiano. NLP significa *Natural Language Processing*, o procesamiento del lenguaje natural. Puede usar reglas, modelos generativos o ambos. |
| **RAG** | *Retrieval-Augmented Generation*, o generación aumentada por recuperación. La aplicación recupera fuentes pertinentes y las entrega al modelo como contexto para responder. |
| **OCR** | *Optical Character Recognition*, o reconocimiento óptico de caracteres. Convierte el texto visible en imágenes o escaneos a texto que se puede buscar y procesar. |
| **Embedding** | Representación numérica de un texto que ayuda a buscar por similitud de significado. En el diseño del chat, se combina con búsqueda textual y filtros por equipo, sitio, vigencia y acceso. |
| **Grafo de conocimiento** | Representa entidades y relaciones, por ejemplo una tarea asociada a un equipo, un peligro y un control. |
| **Generative UI** | Interfaz que presenta componentes según la tarea y la respuesta del modelo. Para esta propuesta, la aplicación controla las tarjetas, comparaciones y formularios, y valida los datos con los que se muestran. |
| **Paquete offline** | Copia descargada de las fuentes y otros datos de un trabajo, con su versión y fecha de descarga. Permite consultar el contenido local y registrar pendientes para sincronizarlos al reconectar. |
| **RPA** | *Robotic Process Automation*. Automatiza operaciones repetitivas sobre otros programas, como copiar campos de un sistema a otro. |
| **Wearable IoT** | Dispositivo que se lleva puesto e intercambia datos con otros sistemas. En campo puede ser, por ejemplo, un detector personal que transmite alertas. |
| **ACP** | *Agent Client Protocol*. En el análisis de Fierro, conecta el cliente de conversación con el agente para intercambiar mensajes, estados y eventos de sesión. |
| **MCP** | *Model Context Protocol*. Permite que una aplicación con IA acceda a herramientas, recursos y otras capacidades ofrecidas por un servidor. |
| **GIS / SIG** | Sistema de información geográfica. Relaciona información con su ubicación para consultar, comparar o visualizar activos y condiciones sobre un mapa. |

## Instituciones y publicación

| Término | Definición |
| --- | --- |
| **IOGP** | *International Association of Oil & Gas Producers*. Publica buenas prácticas, reglas de seguridad e indicadores para el sector. |
| **IADC** | *International Association of Drilling Contractors*. Publica alertas de seguridad revisadas a partir de experiencias aportadas por empresas miembro. [Safety Alert System](https://safetyalerts.iadc.org/web/login) |
| **IMCA** | *International Marine Contractors Association*. Sus *Safety Flashes* difunden incidentes y aprendizajes para la industria. [Safety Flashes](https://www.imca-int.com/resources/safety/safety-flashes/) |
| **RIDA** | Registro de Incidentes en Ductos de la Argentina. Iniciativa del Instituto Argentino del Petróleo y del Gas para reunir información sectorial sobre incidentes de ductos. [Segundo informe](https://www.iapg.org.ar/documentos/RIDA-2.pdf) |
| **CC BY-SA** | Licencia Creative Commons de Atribución–CompartirIgual. Permite reutilizar y adaptar la obra con atribución y exige conservar la licencia indicada, o una compatible, al distribuir adaptaciones. |
