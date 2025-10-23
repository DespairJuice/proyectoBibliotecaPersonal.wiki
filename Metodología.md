Para el desarrollo de este proyecto se empleará la metodología SCRUM, un marco ágil de trabajo que permite gestionar proyectos de software de manera iterativa e incremental. SCRUM se basa en la colaboración constante entre los miembros del equipo, la definición de roles claros (Product Owner, Scrum Master y Equipo de Desarrollo) y la planificación en ciclos cortos llamados sprints, que facilitan la entrega continua de valor al cliente o usuario final.

La elección de SCRUM impacta de forma positiva en este proyecto, ya que permite adaptar los requerimientos de la API de gestión de biblioteca personal de acuerdo con las necesidades que puedan surgir durante el desarrollo. Además, fomenta la transparencia y la retroalimentación constante, asegurando que cada incremento del sistema cumpla con las funcionalidades esperadas, desde el registro y filtrado de libros hasta la gestión de notas y calificaciones. Gracias a este enfoque ágil, el proyecto podrá evolucionar de manera ordenada, priorizando siempre el valor entregado al usuario y reduciendo riesgos asociados a cambios o ajustes en los requerimientos.

Dentro de SCRUM, una de las prácticas clave es el Daily SCRUM, una reunión breve que se realiza todos los días con el equipo de desarrollo. Su objetivo es sincronizar el trabajo, identificar posibles obstáculos y planificar las actividades de las próximas 24 horas. En esta reunión, cada miembro responde tres preguntas fundamentales: ¿qué hice ayer?, ¿qué haré hoy?, ¿qué impedimentos tengo? De esta forma, se asegura la coordinación del equipo y se mantiene un flujo constante de avance hacia los objetivos del sprint.


------------------------------------------
# Sprints

Dicho esto, los sprints del proyecto y sus respectivas actividades son las siguientes:

------------------------------------------
**SPRINT 1: Configuración inicial y registro básico de libros**

*Objetivo: Preparar la base técnica del proyecto y permitir el registro de libros con campos obligatorios*

Backlog del Sprint:

- Configuración inicial del proyecto con Spring Boot.

- Diseño del modelo de datos para libros.

- Configuración de la base de datos H2.

- Implementación del repositorio JPA.

- Desarrollo del servicio para registrar libros con campos obligatorios (Título, Autor, ISBN).

- Endpoint para creación y visualización inicial de libros.

Historias de Usuario: HU001, HU002, HU003

Requerimientos Funcionales (RQs): RQ-1, RQ-2, RQ-3

**Entregable:** Proyecto con la base configurada y funcionalidad para registrar libros de manera básica y visualizarlos en la lista principal.

------------------------------------------
**SPRINT 2: Edición de libros y registro de actualizaciones**

*Objetivo: Implementar la funcionalidad completa de edición de libros y el registro automático de cambios.*

Backlog del Sprint:

- Desarrollo de la funcionalidad para editar información de los libros: título, autor e ISBN.

- Registro automático de la fecha y hora de la última actualización.

- Validación de unicidad y formato correcto del ISBN durante la edición.

- Actualización de la vista de detalles y lista principal con los cambios realizados.

Historias de Usuario: HU004, HU005

Requerimientos Funcionales (RQs): RQ-4, RQ-5, RQ-6, RQ-10, RQ-12, RQ-13

**Entregable:** API con capacidad para editar la información de los libros y que registra automáticamente la fecha y hora de cada actualización.

------------------------------------------
**SPRINT 3: Eliminación, validación y sistema de búsqueda**

*Objetivo: Completar el CRUD con eliminación segura, robustecer las validaciones e implementar el sistema de búsqueda básico.*

Backlog del Sprint:

- Implementación de la eliminación de libros con confirmación de acción.

- Validación completa de campos en todos los formularios.

- Desarrollo del sistema de búsqueda por diferentes criterios (título, autor, ISBN).

- Implementación de filtros por estado de lectura y calificación.

- Implementación de sistema de estados de lectura y calificación con estrellas.

Historias de Usuario: HU006, HU007, HU008, HU009

Requerimientos Funcionales (RQs): RQ-7, RQ-8, RQ-11, RQ-14, RQ-15, RQ-16, RQ-17, RQ-18

**Entregable:** Sistema con eliminación de libros (con confirmación), validación de campos robustecida, gestión de estados y calificaciones, y funcionalidad de búsqueda y filtrado básico.

------------------------------------------
**SPRINT 4: Visualización de resultados y funcionalidades para complementar**

*Objetivo: Completar el sistema de búsqueda e implementar las funcionalidades finales de visualización y personalización.*

Backlog del Sprint:

- Implementación de la visualización de resultados de búsqueda en formato de lista.

- Desarrollo de la funcionalidad para seleccionar resultados y ver detalles completos.

- Implementación del sistema de notas personales para cada libro.

- Optimización final de consultas y rendimiento.

- Manejo mejorado de errores con mensajes claros.

Historias de Usuario: HU010, HU011

Requerimientos Funcionales (RQs): RQ-9, RQ-19, RQ-20

**Entregable:** Sistema de búsqueda completo que muestra resultados en lista y permite acceso a detalles, con funcionalidades de notas personales y optimizado para rendimiento.

--------------------------------------
# Herramientas y Tecnologías de Apoyo

Backend: Spring Boot

Frontend: Flutter

Base de Datos: H2 (desarrollo) y PostgreSQL (producción) con Render

Entorno de Desarrollo: Visual Studio Code

Para el desarrollo del proyecto se utiliza Spring Boot en el backend, elegido por su robustez, facilidad de configuración y amplio soporte en la creación de APIs REST. El frontend se desarrolla con Flutter, ya que permite construir aplicaciones móviles multiplataforma con un solo código, optimizando tiempo y asegurando un buen rendimiento. En cuanto a la base de datos, se emplea H2 en la etapa de desarrollo por su ligereza y facilidad de pruebas, mientras que en producción se contempla PostgreSQL por su estabilidad y escalabilidad. Como entorno de trabajo, el equipo utiliza Visual Srudio Code, que ofrece integración nativa con Spring Boot y herramientas avanzadas para mejorar la productividad.