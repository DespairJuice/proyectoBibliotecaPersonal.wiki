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

**Entregable:** Proyecto con la base configurada y funcionalidad para registrar libros de manera básica y visualizarlos en la lista principal.

------------------------------------------
**SPRINT 2: Gestión completa de libros (CRUD básico)**

*Objetivo: Completar todas las operaciones principales sobre los libros registrados*

Backlog del Sprint:

- Implementación de consulta de detalles completos de un libro (RQ-3).

- Desarrollo de la funcionalidad para editar información de los libros: título, autor e ISBN (RQ-4, RQ-5, RQ-6).

- Validación de unicidad y formato correcto del ISBN (RQ-12, RQ-13).

- Eliminación de libros con confirmación de acción (RQ-11).

- Registro automático de la fecha y hora de la última actualización (RQ-10).

**Entregable:** API completa con operaciones CRUD totalmente funcionales y validadas, con control de ISBN y marca de tiempo implementada.

------------------------------------------
**SPRINT 3: Estados de lectura y calificaciones**

*Objetivo: Incorporar características de organización y valoración de libros*

Backlog del Sprint:

- Implementación de sistema de estados de lectura (Por leer, Leyendo, Leído) (RQ-7).

- Creación de sistema de calificación de libros con estrellas (1 a 5) (RQ-8).

- Mostrar estado de lectura y rating en la lista principal y vista de detalles.

- Validación de consistencia de datos al modificar información de los libros.

**Entregable:** Gestión de estados de lectura y calificación integrada al modelo, con visualización clara en la lista de libros y en la vista de detalles.

------------------------------------------
**SPRINT 4: Búsqueda y filtros avanzados**

*Objetivo: Facilitar la localización de libros dentro de la biblioteca*

Backlog del Sprint:

- Implementar búsqueda por título (RQ-14).

- Implementar búsqueda por autor (RQ-15).

- Implementar búsqueda por ISBN (RQ-16).

- Mostrar resultados de búsqueda en formato de lista con los datos principales (RQ-19).

- Posibilidad de seleccionar un resultado para ver sus detalles completos (RQ-20).

- Implementar filtro por estado de lectura (RQ-17).

- Implementar filtro por calificación mínima (RQ-18).

**Entregable:** Sistema de búsqueda y filtrado con visualización clara de resultados, insensible a mayúsculas y con coincidencias parciales, que permite localizar libros de forma precisa y acceder a su información completa.

------------------------------------------
**SPRINT 5: Notas personales y optimización del sistema**

*Objetivo: Agregar funcionalidades de personalización y preparar el sistema para producción*

Backlog del Sprint:

- Implementar sistema de notas personales para cada libro (RQ-9).

- Edición de notas en tiempo real.

- Validación avanzada de ISBN en todos los procesos.

- Prevención definitiva de duplicados en la base de datos.

- Optimización de consultas y rendimiento.

- Manejo mejorado de errores con mensajes claros y orientados al usuario.

**Entregable:** Sistema enriquecido con notas personales, optimizado en validaciones y rendimiento, con una experiencia de uso confiable y lista para despliegue en un entorno productivo.

--------------------------------------
## Herramientas y Tecnologías de Apoyo

Backend: Spring Boot

Frontend: Flutter

Base de Datos: H2 (desarrollo) y PostgreSQL (producción)

Entorno de Desarrollo: IntelliJ IDEA

Para el desarrollo del proyecto se utiliza Spring Boot en el backend, elegido por su robustez, facilidad de configuración y amplio soporte en la creación de APIs REST. El frontend se desarrolla con Flutter, ya que permite construir aplicaciones móviles multiplataforma con un solo código, optimizando tiempo y asegurando un buen rendimiento. En cuanto a la base de datos, se emplea H2 en la etapa de desarrollo por su ligereza y facilidad de pruebas, mientras que en producción se contempla PostgreSQL por su estabilidad y escalabilidad. Como entorno de trabajo, el equipo utiliza IntelliJ IDEA, que ofrece integración nativa con Spring Boot y herramientas avanzadas para mejorar la productividad.