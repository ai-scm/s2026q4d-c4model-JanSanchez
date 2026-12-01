# Daily-Blend: seguimiento de dailies en Microsoft Teams

Daily-Blend es una propuesta para que los equipos Scrum de **Acme Corp** compartan su avance diario de forma asíncrona en Microsoft Teams. A la hora configurada para cada equipo, el bot envía a cada integrante una tarjeta con campos predefinidos: **¿Qué hice ayer?**, **¿Qué planeo hacer hoy?** y **¿Tengo algún impedimento?**. Al cierre, identifica quién no respondió y publica en el canal del equipo un resumen con las respuestas de cada integrante, la participación del día y los posibles bloqueos que conviene revisar. La dinámica se inspira en *Standup & Prosper*, pero el diseño se adapta a las necesidades del taller.

## Qué entendí del modelo C4

- **[C1 — Contexto](Niveles/s2026q4d-c4model-JanSanchez-C4%20Nivel%201.drawio.svg):** muestra quién usa el sistema, qué problema resuelve y con qué sistemas externos se comunica. En este caso, los integrantes de Acme Corp interactúan con Daily-Blend a través de Microsoft Teams.
- **[C2 — Contenedores](Niveles/s2026q4d-c4model-JanSanchez-C4%20Nivel%202%20-%20Contenedores.drawio.svg):** muestra las aplicaciones y los almacenes de datos que forman el sistema, y cómo se comunican. Daily-Blend tiene dos contenedores: el backend del bot y la base de datos PostgreSQL. Microsoft Teams y Microsoft Entra ID quedan fuera de ese límite.
- **[C3 — Componentes](Niveles/s2026q4d-c4model-JanSanchez-C4%20-%20Nivel%203%20-%20Componentes.drawio.svg):** amplía uno de los contenedores para mostrar cómo se reparten las responsabilidades en su interior. Aquí detalla los módulos del backend y sus relaciones, sin que cada módulo tenga que desplegarse como un servicio independiente.

Ya había usado C4 hasta el nivel de contenedores. Al llegar a C3, lo más retador fue decidir qué responsabilidad correspondía a cada componente y qué relaciones necesitaba mostrar. Separar esas vistas me ayudó a explicar el sistema sin mezclar lo que ve el usuario con detalles internos como el acceso a datos.

## Lógica del diseño

Elegí una aplicación de Teams con un bot porque los integrantes ya trabajan allí: pueden responder en el chat personal y consultar el resumen en el canal del equipo, sin abrir otra aplicación. El backend en **Python con FastAPI** recibe las interacciones por HTTP y concentra la lógica en un solo servicio. **Microsoft Entra ID** aporta la identidad de la aplicación. Elegí **PostgreSQL** porque permite relacionar equipos, integrantes, preguntas y respuestas, además de consultar el historial sin depender de los mensajes de Teams.

Dentro del backend, el **controlador del bot** recibe las interacciones y delega la edición de equipos, horarios y preguntas al módulo de **configuración**. El **programador de tareas** (APScheduler) activa los recordatorios y el cierre diario. El **servicio de dailies** registra las respuestas; el **servicio de seguimiento** identifica reportes faltantes y posibles estancamientos; y el **servicio de reportes** reúne los resultados y publica el resumen mediante el **adaptador de Teams**. El controlador y el adaptador utilizan **Teams SDK**, mientras que la capa de persistencia centraliza las consultas y escrituras con **SQLAlchemy**. Así, las reglas de la daily no quedan mezcladas con la mensajería ni con el acceso a la base de datos.

## Decisiones para la primera versión

- **Integración con Teams.** Registrar el bot, declarar en el manifiesto de la aplicación los ámbitos personal y de equipo, e instalarla donde deba operar. El backend guarda las referencias de conversación necesarias para enviar [mensajes programados sin esperar a que el usuario escriba primero](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/conversations/send-proactive-messages). No se necesita una pestaña propia ni Microsoft Graph para el flujo inicial si la instalación se hace manualmente.
- **Preguntas editables.** El responsable del equipo puede modificar el formulario desde el bot. El cambio crea una nueva versión en PostgreSQL para las próximas dailies. Cada reporte queda asociado a la versión que recibió el integrante, de modo que el historial conserva el texto original de las preguntas.
- **Seguimiento sin IA.** Pedir un identificador de tarea o tema y una breve descripción del avance. Si el mismo tema aparece en tres dailies consecutivas de un integrante, se marca para revisión. Si el avance cambia, se muestra como continuidad; si el texto también se repite, se señala como **posible estancamiento**, no como un bloqueo confirmado. Un día sin reporte interrumpe la racha. Los impedimentos que el integrante declara se muestran por separado.
- **Reporte y filtros.** Al cierre, publicar la fecha, cuántas personas respondieron del total esperado, las respuestas de cada integrante, quién quedó sin reporte y los impedimentos o alertas. El historial se podrá consultar desde el bot con filtros por rango de fechas, integrante y pregunta.

[Descargar el archivo editable de draw.io con los tres niveles](s2026q4d-c4model-JanSanchez.drawio).
