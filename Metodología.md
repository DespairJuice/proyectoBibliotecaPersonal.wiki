Para el desarrollo de este proyecto se empleará la metodología SCRUM, un marco ágil de trabajo que permite gestionar proyectos de software de manera iterativa e incremental. SCRUM se basa en la colaboración constante entre los miembros del equipo, la definición de roles claros (Product Owner, Scrum Master y Equipo de Desarrollo) y la planificación en ciclos cortos llamados sprints, que facilitan la entrega continua de valor al cliente o usuario final.

La elección de SCRUM impacta de forma positiva en este proyecto, ya que permite adaptar los requerimientos de la API de gestión de biblioteca personal de acuerdo con las necesidades que puedan surgir durante el desarrollo. Además, fomenta la transparencia y la retroalimentación constante, asegurando que cada incremento del sistema cumpla con las funcionalidades esperadas, desde el registro y filtrado de libros hasta la gestión de notas y calificaciones. Gracias a este enfoque ágil, el proyecto podrá evolucionar de manera ordenada, priorizando siempre el valor entregado al usuario y reduciendo riesgos asociados a cambios o ajustes en los requerimientos.

Dentro de SCRUM, una de las prácticas clave es el Daily SCRUM, una reunión breve que se realiza todos los días con el equipo de desarrollo. Su objetivo es sincronizar el trabajo, identificar posibles obstáculos y planificar las actividades de las próximas 24 horas. En esta reunión, cada miembro responde tres preguntas fundamentales: ¿qué hice ayer?, ¿qué haré hoy?, ¿qué impedimentos tengo? De esta forma, se asegura la coordinación del equipo y se mantiene un flujo constante de avance hacia los objetivos del sprint.

------------------------------------------
## Roles
|Rol|Encargado|
|-|-|
|Dueño Producto|Ken Kagehira Kagehira|
|Scrum Master|Juan José Nieto Rojas|
|Desarrollador|Juan José Nieto Rojas - Ken Kagehira Kagehira|

------------------------------------------
## Sprints
Dicho esto, los sprints del proyecto y sus respectivas actividades son las siguientes:

**SPRINT 1: Creación y Gestión Básica de Libros**

*Objetivo: Establecer la base del sistema con el CRUD completo de libros*

Backlog del Sprint:
Configuración inicial del proyecto Spring Boot

 -Diseño del modelo de datos para libros

 -Implementación del repositorio JPA

 -Desarrollo de servicios para gestión de libros

 -Creación de endpoints CRUD básicos

 -Configuración de base de datos H2

Al finalizar el primer sprint, se tendrá una API funcional con las operaciones CRUD básicas completamente implementadas, permitiendo crear, leer, actualizar y eliminar libros. Se dispondrá de un modelo de datos completo y normalizado para la gestión de libros, que incluirá todos los campos requeridos. Además, se entregará la base de datos H2 correctamente configurada y operativa, con la persistencia de datos asegurada.

**SPRINT 2: Búsqueda, Filtros y Estados de Lectura**

*Objetivo: Implementar sistema de búsqueda y gestión de estados de lectura*

Backlog del Sprint:
Implementar sistema de estados de lectura (QUIERO_LER, LEVENDO, LEÍDO)

 -Desarrollar búsqueda por título y autor (coincidencia parcial)

 -Crear filtros por estado de lectura

 -Implementar sistema de rating con estrellas (1-5)

 -Agregar filtro por rating mínimo

 -Mejorar manejo de excepciones y mensajes de error

Al concluir el segundo sprint, se habrá desarrollado e integrado un sistema de búsqueda y filtros avanzados que permite encontrar libros por título, autor y otros criterios con coincidencia parcial e insensible a mayúsculas. Se entregará la gestión completa de los estados de lectura (QUIERO_LER, LEVENDO, LEÍDO) y el sistema de calificación por estrellas de 1 a 5, junto con la capacidad de filtrar por rating mínimo. También se incluirá un manejo de errores mejorado con mensajes claros y personalizados para el usuario.

**SPRINT 3: Notas Personales y Funcionalidades Avanzadas**

*Objetivo: Completar funcionalidades avanzadas y preparar para producción*

Backlog del Sprint:
Implementar sistema de notas personales por libro

 -Desarrollar edición de notas en tiempo real

 -Crear validación avanzada de ISBN

 -Implementar prevención de duplicados por ISBN

 -Optimizar consultas y rendimiento

Al terminar el tercer sprint, estará implementado el sistema de notas personales para cada libro, con capacidad de edición. Se entregará la funcionalidad de prevención de duplicados de libros mediante la validación del ISBN.


--------------------------------------
## Herramientas y Tecnologías de Apoyo

Backend: Spring Boot

Frontend: Flutter

Base de Datos: H2 (desarrollo) y PostgreSQL (producción)

Entorno de Desarrollo: IntelliJ IDEA

Para el desarrollo del proyecto se utiliza Spring Boot en el backend, elegido por su robustez, facilidad de configuración y amplio soporte en la creación de APIs REST. El frontend se desarrolla con Flutter, ya que permite construir aplicaciones móviles multiplataforma con un solo código, optimizando tiempo y asegurando un buen rendimiento. En cuanto a la base de datos, se emplea H2 en la etapa de desarrollo por su ligereza y facilidad de pruebas, mientras que en producción se contempla PostgreSQL por su estabilidad y escalabilidad. Como entorno de trabajo, el equipo utiliza IntelliJ IDEA, que ofrece integración nativa con Spring Boot y herramientas avanzadas para mejorar la productividad.