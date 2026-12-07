# Plan técnico HSE para Vaca Muerta Build

Construir una revisión pre-tarea para una cuadrilla de mantenimiento. El supervisor abre el ATS de un trabajo, la IA cruza el análisis con la documentación de ese equipo y muestra una discrepancia con sus fuentes. La cuadrilla registra una observación y queda visible qué hay que confirmar con Operaciones.

El programa del 9 de diciembre pone la apertura a las 08:30, el aviso de entrega a las 12:00 y el cierre de entregas y las demos a las 13:00. Planificamos 270 minutos desde la apertura, con el proyecto listo para subir a las 12:00. El jurado da **dos minutos de demo y dos de preguntas**. La solución funcionando es el criterio de mayor peso y el uso de IA debe ser central. Al arrancar, confirmar materiales disponibles y condiciones de reutilización. [Programa oficial](https://vacamuertabuild.com.ar/#programa) · [Criterios del jurado](https://vacamuertabuild.com.ar/desafios#jurado)

## Alcance y propuesta de valor

Inscribir el proyecto en **H06, Análisis de trabajo seguro (ATS/JSA)**. La [propuesta original](https://github.com/radiocutfm/vacamuertabuild/wiki/Propuesta-de-Mile) reúne gestión HSE, coordinación contractual, publicación sectorial, chat y trabajo offline. Cada parte agrega una dependencia al recorrido. Para H06 la demo se sostiene en una sola pregunta. **¿Puede un supervisor descubrir a tiempo que su ATS describe una instalación distinta de la que figura en el registro técnico?** H07, documentación en campo, es el complemento más cercano. H02, reportes con conectividad limitada, exigiría que el recorrido offline sea central. [Catálogo oficial HSE](https://vacamuertabuild.com.ar/desafios#hse)

El informe de IA Lab aporta tres dolores directamente relacionados con esa escena. Cita ATS copiados con poco contexto, antecedentes que quedan archivados y procedimientos difíciles de encontrar en campo. El primer comprador hipotético es una operadora con cuadrillas propias y contratistas, a través de HSE u Operaciones. El piloto tendría valor con sus propios documentos y con alertas públicas. Podría medirse por discrepancias confirmadas, alertas descartadas y tiempo agregado a la revisión. [Informe HSE de IA Lab](https://ialab.eneneuquen.com.ar/publicaciones/seguridad-higiene/ia-aplicada-en-hse-del-registro-reactivo-a-la-seguridad-predictiva.html)

**Entrega principal.** Un trabajo precargado, revisión online, tarjeta con fuentes y comparación visual, y una observación guardada. La app recibe texto editable del ATS. El visual obligatorio es un esquema 2D con las dos revisiones y el mismo componente resaltado en la tarjeta y el esquema. GIS tendría sentido para rutas, accesos o interferencias geográficas. Un modelo 3D rotado y ampliable aporta si ubica el cambio citado. Se incorpora solo si el equipo ya tiene un GLB utilizable, con permiso de uso, y puede resaltar el cambio en 20 minutos. El esquema 2D también permite conservar la escena con la red cortada. [Visor web de modelos 3D](https://modelviewer.dev/)

## Caso y datos

El ingeniero revisa la escena durante los primeros 20 minutos. Le corresponde fijar el vocabulario, el rol que detecta la discrepancia, el documento donde se registra el cambio y quién responde. El equipo redacta unos pocos fragmentos sintéticos con estructura creíble y conserva un ejemplo de alerta pública como referencia. El contexto se puede inspirar en el caso de la bomba del chat con Milena. IMCA publicó un caso de un procedimiento escrito a partir de un plano desactualizado de otro tipo de instalación. [Alerta IMCA SF 19/23](https://www.imca-int.com/resources/safety/safety-flashes/1923-near-miss-with-high-pressure-gas-due-to-incorrect-procedures/)

| Pieza | Contenido mínimo de la escena |
| --- | --- |
| Trabajo `T-12` | Cambio de bomba `P-12` en la instalación ficticia Norte. Identifica equipo, ubicación y responsable de la revisión. |
| ATS `ATS-12`, rev. 1 | Encabezado con trabajo y equipo. Una fila de preparación con paso, riesgo, control y responsable. La nota de la cuadrilla remite al plano `PL-12` rev. 03 para la configuración. |
| Plano `PL-12`, rev. 03 | Esquema anterior de la bomba. El fragmento se puede abrir desde la tarjeta. |
| Cambio `MOC-07`, rev. 1 | Registro aprobado de un cambio ficticio que identifica un ramal `R-7` en el mismo equipo y remite a `PL-12` rev. 04 para esa instalación. El rol de Operaciones verifica la aplicabilidad en el trabajo. |
| Plano `PL-12`, rev. 04 | Mismo esquema, con `R-7` marcado. Se identifica como esquema ilustrativo del caso. |
| Antecedente público | Alerta IMCA resumida y enlazada. La tarjeta la muestra como experiencia de otra instalación y conserva su fuente. |

**Pregunta esperada.** «El ATS cita la rev. 03. El cambio MOC-07 vincula la bomba P-12 con un ramal que aparece en la rev. 04. ¿Operaciones confirmó qué revisión aplica a este trabajo?». La tarjeta abre exactamente los dos fragmentos que sustentan la pregunta y muestra el punto del esquema. La app registra la respuesta como observación para revisión humana.

Preparar tres variantes y acordar el resultado esperado antes de probar el modelo.

1. El ATS cita rev. 03 y la evidencia de cambio corresponde al equipo. La revisión señala la discrepancia y cita ATS y MOC o plano aplicable.
2. El ATS cita rev. 04 y documenta que el cambio fue revisado. La advertencia específica desaparece.
3. El cambio del ramal pertenece a otro equipo o falta el documento que lo vincula a P-12. La app indica qué evidencia falta si corresponde y evita atribuir el cambio a P-12.

## Arquitectura y contrato entre agentes

Una web responsive, un servidor pequeño en el stack que ambos programadores puedan ejecutar y una llamada al modelo por revisión. El servidor selecciona fragmentos por identidad del trabajo y activo. Compara determinísticamente las revisiones cuando están disponibles como metadatos. La IA interpreta el relato libre del ATS, relaciona lo que la cuadrilla da por supuesto con el cambio registrado y formula una pregunta específica. Probar también un ATS que diga «usamos el croquis previo a la ampliación» sin nombrar la revisión. El modelo debe relacionar esa referencia con el ramal descrito en el registro de cambio y señalar la incertidumbre si el vínculo es ambiguo. Esa variante permite mostrar el aporte de la IA más allá de comparar dos números.

| Contrato acordado al iniciar | Campos y comportamiento |
| --- | --- |
| `GET /api/work/T-12` | `work_id`, `asset_id`, `site`, `task`, `ats_text`, `sources[]` y `observations[]`. Cada fuente trae `id`, `title`, `revision`, `excerpt` y `kind`. El campo `kind` distingue ATS, plano, registro de cambio y alerta pública. |
| `POST /api/reviews` | Recibe `work_id` y `ats_text`. Devuelve `status` (`discrepancy`, `insufficient_evidence` o `no_discrepancy_found`), `summary`, `question` y `sources[]` con referencias validadas y fragmentos de esa revisión. El fragmento del ATS sale del texto enviado, incluida cualquier edición. La UI utiliza el esquema correspondiente a los IDs validados. `no_discrepancy_found` se refiere a lo revisado. |
| `POST /api/observations` | Recibe `id` generado en el dispositivo, `work_id` y `description`. Devuelve el ID guardado. El ID es único en SQLite y reintentar el mismo registro devuelve la misma confirmación. Un contenido distinto con el mismo ID recibe un conflicto. Validar trabajo conocido y descripción de 1 a 500 caracteres después de eliminar espacios de los extremos. |

La UI usa componentes React conocidos. El modelo devuelve datos estructurados y el servidor valida los estados y los IDs contra las fuentes entregadas en esa revisión. La tarjeta de discrepancia exige dos referencias válidas y distintas. La acción de guardar es un envío normal del formulario. Ante error del modelo o referencias inválidas, la app conserva el ATS editable y permite consultar las fuentes. Una revisión grabada y rotulada sirve como respaldo de presentación.

**Fierro.** El frontend ACP de React/assistant-ui se puede compilar por separado. El `demo.html` usa un agente falso y su tarjeta de propuesta opera con confirmaciones simuladas. La entrada real espera `window.acp.postMessage`, y el host wx ejecuta el agente por stdio. Usar como referencia la composición del hilo con tarjetas y el diseño de confirmación. Para esta demo, enviar la revisión al servidor por HTTP. ACP serviría para integrar una experiencia con varios agentes instalados. MCP serviría más adelante para exponer búsqueda o acceso a otros sistemas a un asistente existente. La venta inicial es una revisión de trabajo que entrega evidencia a un supervisor. Referencias de Fierro: `acp_web_client/README.md`, `docs/guias/desarrollo/asistente-acp.md` y `acp_web_client/src/proposal_card.jsx`.

## Experiencia sin conexión

Elegir **Descargar trabajo** antes de ir al sitio. La app guarda los fragmentos, sus revisiones, la fecha de descarga y el esquema del trabajo. Al perder red, permanece la pantalla del trabajo. El estado visible dice «Sin conexión · copia del [fecha/hora]». Quedan a mano **Buscar en documentos descargados** y **Reportar observación**. La búsqueda es textual, dentro del contenido descargado. Si la consulta requiere IA, la interfaz indica que estará disponible al reconectar.

El botón de reporte abre el mismo componente de formulario en ambos modos. Con conexión, el usuario puede llegar desde una tarjeta sugerida por el asistente. Sin conexión, llega desde el botón fijo del trabajo. El formulario precompleta el trabajo, valida la descripción localmente y conserva el texto al recargar. Los estados de envío son «Guardada en este dispositivo», «Enviada» y «Error · reintentar». Si el servidor rechaza el envío, conservar la observación con el motivo. Un fallo de red también deja el registro pendiente, aunque el navegador todavía diga que está conectado.

Si se implementa, el service worker precachea la app y el esquema local, e IndexedDB guarda el paquete y la cola. Reintentar con la app abierta al restablecer la conexión o con el botón de envío. El backend repite la validación al recibir la observación. La prueba consiste en cortar red, recargar, abrir la copia, guardar, recargar de nuevo y reconectar. Si falla la persistencia de ese recorrido, el alcance del día queda en la demo online. [Service Worker](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) · [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)

## Intercambio entre empresas

El primer uso puede incorporar aprendizajes públicos con URL, procedencia y contexto. IADC recibe aportes de miembros que quedan anónimos en la alerta y los somete a revisión. IMCA documenta un paso de aprobación por el originador. En Argentina, RIDA ofrece un precedente acotado a incidentes de ductos. Estos mecanismos hacen plausible un catálogo curado. La disposición de competidores locales a publicar casos propios en esta plataforma sigue siendo una hipótesis comercial. [IADC Safety Alert System](https://safetyalerts.iadc.org/web/login) · [Proceso de publicación de IMCA](https://www.imca-int.com/resources/technical-library/in-1020-safety-flashes-and-alerts-advice-for-members/) · [Informe RIDA](https://www.iapg.org.ar/documentos/RIDA-2.pdf)

Una futura alerta de red tendría un mecanismo de riesgo, condiciones de aplicación, una pregunta transferible, fecha y responsable de revisión. El texto se redacta para ese destino y se autoriza expresamente. El expediente privado conserva fotos, coordenadas, fechas de la operación, IDs de equipos, declaraciones y detalles contractuales. En una cuenca chica, la combinación de particularidades puede identificar a la empresa aunque se borre el nombre. El revisor necesita poder generalizar el caso o decidir que queda interno.

Si el desafío exige dos empresas, usar dos roles demo preconfigurados, publicar una ficha sintética mediante un clic humano y hacer que B la recupere al revisar su propio trabajo. Al construir el contexto para B, el servidor selecciona sus documentos y la ficha publicada antes de llamar al modelo. El control de aceptación muestra el resultado antes y después de publicar y verifica que ni el contexto del modelo ni las fuentes de B tengan el expediente de A. Con el alcance base, alcanza abrir una alerta sectorial ya pública como antecedente de la pregunta.

## Reparto de trabajo y horarios

El contrato, dos respuestas de ejemplo y los IDs son la primera entrega. Una persona integra, y cada agente trabaja en archivos de su carril. La UI puede arrancar desde el JSON acordado mientras el backend conecta el modelo. El ingeniero es dueño de los resultados esperados y puede cambiar el texto del caso sin renombrar IDs compartidos.

| Responsable | Encargo para su agente y entrega |
| --- | --- |
| Programador 1, servidor e integración | `server/`. Servir el caso, conectar el proveedor, validar el JSON y sus referencias, persistir observaciones. Entregar los tres endpoints. Si el proveedor no responde en la primera hora, mantener el contrato con una respuesta de ejemplo rotulada hasta recuperarlo. Integra en la rama principal. |
| Programador 2, interfaz y visual | `web/`. Construir una pantalla de trabajo con ATS editable, comparación 2D, tarjetas de fuentes y formulario. Probar primero con la respuesta de ejemplo. Si luego entra offline, misma persona integra el módulo de almacenamiento de un agente asignado a `web/offline/`. |
| Ingeniero de oil & gas, caso y demo | `fixtures/`. Escribir los fragmentos, dibujar o anotar las dos revisiones, fijar la pregunta y el comportamiento de las tres variantes. Un agente puede pasar el material a JSON y preparar el guion. El ingeniero aprueba contenido y juzga las salidas del modelo. |

| Hora | Entrega y criterio para avanzar |
| --- | --- |
| 08:30–08:50 | Cargar H06 en la pestaña Proyecto, acordar el caso, IDs, contrato, esquema y resultados esperados. |
| 08:50–09:45 | Trabajar en paralelo. Hacer una llamada real al proveedor, renderizar la tarjeta con el ejemplo y terminar las fuentes y el esquema. |
| 09:45–10:35 | Integrar. Revisar el caso desde la pantalla y guardar una observación. Correr las tres variantes. A las 10:35 tiene que existir un recorrido presentable. |
| 10:35–11:30 | Primero corregir el recorrido. Si está estable, elegir una extensión. Dar prioridad a offline, salvo que la consigna pida dos empresas o que el visor 3D ya esté disponible y permita ver mejor la discrepancia. Cortar esa extensión si no pasa su prueba a las 11:30. |
| 11:30–12:00 | Ensayar, cronometrar, probar con red cortada y preparar la captura de respaldo. Dejar la entrega lista a las 12:00. |
| 12:00–13:00 | Subir y verificar lo entregado. Reservar tiempo para repetir el relato y corregir fallas que impidan presentarlo. |

## Guion y aceptación

| Tiempo de demo | Qué se ve |
| --- | --- |
| 0:00–0:15 | El ingeniero presenta la tarea, abre el ATS con el que llegó la cuadrilla y dispara la revisión. |
| 0:15–0:55 | La tarjeta apunta a la diferencia, abre las dos fuentes y marca el ramal en el esquema. El ingeniero explica qué debe confirmar Operaciones. |
| 0:55–1:25 | Se guarda la observación y se muestra qué quedó pendiente. Si offline está listo, este mismo paso se hace con la red cortada y se muestra el reenvío al reconectar. |
| 1:25–1:50 | Mostrar el ATS corregido y cómo desaparece el aviso. |
| 1:50–2:00 | Cerrar con el primer uso en una operadora y la revisión que validaría un piloto. |

Reservar para las preguntas cómo se construyeron los datos, qué corresponde al modelo, qué se valida en código y cómo podría entrar un aprendizaje externo.

La demo queda lista cuando arranca desde una URL en la máquina de presentación, la discrepancia abre sus dos fuentes, la variante corregida quita el aviso, el cambio ajeno queda fuera y la observación reaparece tras recargar. Para la extensión offline, dos reintentos después de reconectar deben dejar una sola observación en el servidor. Si la red o el proveedor se caen durante el pitch, usar la captura rotulada del recorrido y explicar qué parte está corriendo en ese momento.
