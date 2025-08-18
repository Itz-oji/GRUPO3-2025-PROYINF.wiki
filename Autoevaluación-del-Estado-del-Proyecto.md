Durante el desarrollo del proyecto, se logró implementar el núcleo del sistema, incluyendo funcionalidades esenciales como el registro e inicio de sesión con validación institucional, la realización de ensayos cronometrados para estudiantes, el acceso para profesores y la creación de preguntas básicas. Estas implementaciones permitieron contar con un entorno funcional y consistente mediante Docker, garantizando la operatividad del prototipo. Sin embargo, algunas funcionalidades avanzadas, como la revisión completa de ensayos por parte de los profesores y la creación y gestión integral de ensayos, no se completaron debido a dificultades técnicas, integración de APIs, limitaciones de tiempo y coordinación del equipo. Como principales lecciones aprendidas, se identificó la necesidad de priorizar historias de usuario más simples, planificar adecuadamente las pruebas de integración, dividir tareas en pasos más pequeños y mantener una comunicación constante y clara entre los integrantes del grupo.

**Estado de las Historias de Usuario:** 

* HU1 (Lograda): Los estudiantes pueden registrarse e iniciar sesión con su correo institucional en la plataforma.
* HU2 (Parcialmente lograda): Los estudiantes pueden acceder a la sección "Realizar ensayos" y rendir evaluaciones cronometradas de diferentes áreas.
* HU3 (Incompleta): Solo se implementó el acceso a la plataforma como profesor mediante inicio de sesión; la funcionalidad de revisión de ensayos aún no está disponible.
* HU4 (Incompleta): Se implementó el ingreso a la sección "Crear ensayo" desde el perfil del profesor, pero la funcionalidad completa de creación y guardado de ensayos no está lista.
* HU8 (Lograda): Los profesores pueden crear preguntas correctamente, incluyendo materia, dificultad, nombre de la pregunta, enunciado y alternativas.

Estados SEMAT:

> Stakeholders: Involucrados – Se identificaron claramente los actores principales (profesores y estudiantes) y sus necesidades, pero se requiere mantener retroalimentación constante para asegurar que el desarrollo continúe alineado con sus expectativas.

> Opportunity: Identificada – La necesidad de una plataforma de ensayos PAES personalizada es evidente, y representa una oportunidad para mejorar la preparación de los estudiantes; aún falta evaluar el impacto real en términos de uso y satisfacción.

> Requirements: Concebidos – Los objetivos y criterios de éxito están definidos y sirven como guía para el desarrollo, pero todavía no han sido priorizados ni validados completamente con los stakeholders.

> Software System: Demostrado – El prototipo funcional incluye backend, frontend y base de datos desplegados mediante Docker, pero aún no cuenta con todas las funcionalidades avanzadas ni con la robustez necesaria para producción.

> Work: Iniciado – El equipo ha avanzado en tareas críticas, pero faltan métricas claras de progreso y organización más sistemática de actividades.

> Team: Formado – El equipo está comprometido y con roles definidos, aunque se identifican áreas de mejora en comunicación y coordinación interna.

> Way of Working: Principiante – Se utilizan tecnologías modernas (React, Node, PostgreSQL, Docker), pero aún no se han consolidado buenas prácticas de control de versiones, integración continua, documentación y planificación de pruebas.