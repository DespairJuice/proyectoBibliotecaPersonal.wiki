Para el desarrollo de este proyecto se empleará la metodología SCRUM, un marco ágil de trabajo que permite gestionar proyectos de software de manera iterativa e incremental. SCRUM se basa en la colaboración constante entre los miembros del equipo, la definición de roles claros (Product Owner, Scrum Master y Equipo de Desarrollo) y la planificación en ciclos cortos llamados sprints, que facilitan la entrega continua de valor al cliente o usuario final.

La elección de SCRUM impacta de forma positiva en este proyecto, ya que permite adaptar los requerimientos de la API de gestión de biblioteca personal de acuerdo con las necesidades que puedan surgir durante el desarrollo. Además, fomenta la transparencia y la retroalimentación constante, asegurando que cada incremento del sistema cumpla con las funcionalidades esperadas, desde el registro y filtrado de libros hasta la gestión de notas y calificaciones. Gracias a este enfoque ágil, el proyecto podrá evolucionar de manera ordenada, priorizando siempre el valor entregado al usuario y reduciendo riesgos asociados a cambios o ajustes en los requerimientos.

Dentro de SCRUM, una de las prácticas clave es el Daily SCRUM, una reunión breve que se realiza todos los días con el equipo de desarrollo. Su objetivo es sincronizar el trabajo, identificar posibles obstáculos y planificar las actividades de las próximas 24 horas. En esta reunión, cada miembro responde tres preguntas fundamentales: ¿qué hice ayer?, ¿qué haré hoy?, ¿qué impedimentos tengo? De esta forma, se asegura la coordinación del equipo y se mantiene un flujo constante de avance hacia los objetivos del sprint.

Dicho esto, los sprints del proyecto y sus respectivas actividades son las siguientes:

**SPRINT 1: Creación y Gestión Básica de Libros**

Objetivo: Establecer la base del sistema con el CRUD completo de libros

Backlog del Sprint:
Configuración inicial del proyecto Spring Boot

 -Diseño del modelo de datos para libros

 -Implementación del repositorio JPA

 -Desarrollo de servicios para gestión de libros

 -Creación de endpoints CRUD básicos

 -Configuración de base de datos H2

**SPRINT 2: Búsqueda, Filtros y Estados de Lectura**
Objetivo: Implementar sistema de búsqueda y gestión de estados de lectura

Backlog del Sprint:
Implementar sistema de estados de lectura (QUIERO_LER, LEVENDO, LEÍDO)

 -Desarrollar búsqueda por título y autor (coincidencia parcial)

 -Crear filtros por estado de lectura

 -Implementar sistema de rating con estrellas (1-5)

 -Agregar filtro por rating mínimo

 -Mejorar manejo de excepciones y mensajes de error

**SPRINT 3: Notas Personales y Funcionalidades Avanzadas**
Objetivo: Completar funcionalidades avanzadas y preparar para producción

Backlog del Sprint:
Implementar sistema de notas personales por libro

 -Desarrollar edición de notas en tiempo real

 -Crear validación avanzada de ISBN

 -Implementar prevención de duplicados por ISBN

 -Agregar documentación Swagger/OpenAPI

 -Escribir tests unitarios y de integración

 -Optimizar consultas y rendimiento