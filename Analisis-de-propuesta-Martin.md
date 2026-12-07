# Análisis de propuesta / Martín

## Prompt 

quiero que hagamos "roasting" de la propuesta [propuesta](https://github.com/radiocutfm/vacamuertabuild/wiki/Propuesta-de-Mile) para el hackaton de vacamuertabuild.com . Hay un chat detallado en `chat_milena.md`

la propuesta se centra en HSE (Health, Safety, and Environment, o Salud, Seguridad y Medio Ambiente)) basado en el [análisis de ialab](
https://ialab.eneneuquen.com.ar/publicaciones/seguridad-higiene/ia-aplicada-en-hse-del-registro-reactivo-a-la-seguridad-predictiva.html)

Tengo dudas sobre la viabilidad técnica para un hackaton de 5 horas (aun usando agentes de frontera en paralelo). Somos 2 programadores seniors, un técnico en seguridad y un ingeniero electrónico que trabaja en otra área de oil/gas.

Entiendo que desde el punto de vista de negocio es más tentador proponer un "sistema agéntico IA a medida" que las interfaces MCP para enriquecer agentes comerciales. 

La propuesta habla de tener datos sintéticos pero no tenemos *know how* de la estructura de esos datos y como hacerlos verosimiles.

Para los fines del hackaton creo que queremos generar impacto, mostrar habilidades técnicas, que haya un "wow moment". La propuesta plantea que un esa momento es una sesion de una empresa B aprovechando conocimiento generado por la empresa A. ¿Es viable en terminos de competencia real? ¿Las empresas aceptan compartir su informacion o les genera problemas de compliance? ¿Como se termina hasta qué punto es informacion general y compartible? Siento que puede ser un punto vulnerable o complejo.

Por otro lado un momento "visual" podria generar repercusión. Por ejemplo en la UI generativa se podrian obtener planos GIS de la ubicación o modelos 3d (rotables, zoomeables) de la pieza que se va a cambiar.

Se dice que la app funciona "sin conexion" pero ¿como seria la UX en ese caso? se comparten carpetas con documentacion previamente descargada? si yo necesito reportar "algo" (ie completar datos de un form) la intefaz "offline" será sobre un widget en la UI del chat (misma experiencia) u otra? hay validacion de los campos?

Sobre la implementacion: hay ya desarrollo hecho de integracion como cliente ACP en fierro (ver `~/lambda/fierro`) con ui generativa que podriamos reutilizar. pero no tengo idea como funciona.

tenemos que hacer una planificacion tecnica, para que podamos trabajar con multiples agentes.

## Devolución de Codex

La propuesta tiene un buen caso de HSE enterrado bajo tres productos. Mi roast: están tratando de demostrar una plataforma empresarial, un portal de contratistas y una red sectorial antes de demostrar que el asistente encuentra **una omisión que valga la pena discutir antes de empezar un trabajo**.

El hackatón es todavía más corto de lo que asumía la propuesta. Hay **dos minutos de demo y dos de preguntas**. Entre la apertura a las 08:30 y el cierre a las 13:00 hay cuatro horas y media brutas. El jurado prioriza que la solución funcione y evalúa si la IA hace un trabajo central. Me inscribiría en **H06, revisión de ATS/JSA**. Es un desafío del catálogo y encaja con el problema de los ATS copiados que describe IA Lab. [Programa oficial](https://vacamuertabuild.com.ar/#programa) · [Desafíos y criterios](https://vacamuertabuild.com.ar/desafios#jurado) · [Informe HSE](https://ialab.eneneuquen.com.ar/publicaciones/seguridad-higiene/ia-aplicada-en-hse-del-registro-reactivo-a-la-seguridad-predictiva.html)

### El momento que mostraría

La cuadrilla va a cambiar la bomba P-12. Su ATS dice «usamos el croquis previo a la ampliación». El asistente relaciona esa frase con un registro de cambio que documenta un ramal agregado al mismo equipo. **En pantalla aparecen el ATS y el registro citados, el ramal se resalta en el esquema y queda una pregunta concreta para Operaciones.** Después abrís un ATS que ya contempla el cambio y el aviso desaparece. Ahí el jurado ve qué entendió la IA y puede comprobarlo.

- **Visual.** Haría un esquema 2D con las dos revisiones. Un modelo 3D rotando demuestra que lograron rotar un modelo. Suma si ayuda a ubicar el cambio que motivó la alerta y ya tienen un archivo utilizable. GIS lo reservaría para un caso donde la ubicación cambie la decisión.
- **Datos.** El ingeniero arma un ATS breve, dos revisiones de un esquema y un registro de cambio. También define qué debería pasar con el ATS corregido y con un cambio parecido que pertenece a otro equipo. Eso les da material verosímil y una prueba de falsos positivos. Hay un antecedente público muy cercano en IMCA, sobre un procedimiento escrito a partir de un plano desactualizado. [Alerta IMCA SF 19/23](https://www.imca-int.com/resources/safety/safety-flashes/1923-near-miss-with-high-pressure-gas-due-to-incorrect-procedures/)
- **Empresas.** El intercambio es plausible. IADC revisa aportes anónimos, IMCA pide autorización al originador y en Argentina RIDA reúne datos de incidentes de ductos. Conseguir que competidores locales aporten casos propios es una hipótesis comercial. Lo compartible sería una ficha revisada con el mecanismo de riesgo, cuándo aplica y qué pregunta conviene hacer. Fotos, ubicación, IDs y detalles del expediente quedan en el registro privado. Arrancaría con alertas ya públicas. Pasar de una sesión A a una B muestra distribución. La discrepancia con evidencia muestra valor. [IADC](https://safetyalerts.iadc.org/web/login) · [IMCA](https://www.imca-int.com/resources/technical-library/in-1020-safety-flashes-and-alerts-advice-for-members/) · [RIDA](https://www.iapg.org.ar/documentos/RIDA-2.pdf)
- **Offline.** La cuadrilla descarga el trabajo desde la app y sigue en la misma pantalla al perder conexión. Puede buscar en los fragmentos descargados y abrir **el mismo formulario** de observación desde un botón fijo. La app muestra la fecha y revisión de la copia, valida la descripción en el dispositivo y guarda el pendiente. Al reconectar, el servidor vuelve a validar y confirma el envío sin duplicarlo. Para H06, esta es la primera extensión si el recorrido online ya funciona.

### Cómo lo construiría

La propuesta comercial es **revisión de ATS con evidencia para el supervisor**. MCP puede facilitar integraciones futuras. Para el hackatón usaría una web, un endpoint HTTP y una respuesta estructurada del modelo que la app valida y renderiza en tarjetas.

Probé el cliente web de Fierro por separado. **Compiló y pasaron 202 tests del cliente y 2 del artefacto.** Reutilizaría el patrón de tarjetas y confirmaciones. La tarjeta incluida es simulada y la conexión ACP real depende del puente al host que ejecuta el agente. La prueba cubrió el build y los tests existentes. La conexión a un proveedor real queda por verificar. Referencias de Fierro: `acp_web_client/README.md` y `acp_web_client/src/proposal_card.jsx`.

Dejé el [plan técnico para repartir entre agentes](https://github.com/radiocutfm/vacamuertabuild/wiki/Plan-de-trabajo), con el caso sintético, el contrato de API y el guion de dos minutos. Un programador integra backend y modelo, el otro hace la pantalla y el esquema, y el ingeniero se hace cargo del caso y de juzgar las tres variantes. El corte del plan es **10:35 para tener el recorrido integrado y 12:00 para tener la entrega lista**. Si a las 10:35 todavía no se puede abrir la evidencia desde la tarjeta, todas las horas restantes van a esa escena.
