## **Biblioteca Personal**
---

Este proyecto consiste en la realización de una aplicación móvil de gestión de una biblioteca personal, para organizar y administrar libros de manera sencilla y estructurada, con información detallada como título, autor, ISBN, estado de lectura, calificación con estrellas y notas personales.


|Integrantes|Correo|Rol|
|-|-|-|
|Giovanny Alexander Briceño|gbricenor@ucentral.edu.co|Supervisor|
|Juan José Nieto Rojas|jnietor4@ucentral.edu.co|Desarrollador|
|Ken Kagehira Kagehira|kkagehirak@ucentral.edu.co|Desarrollador| 

---

Video: [Demostración de aplicación](https://drive.google.com/file/d/1yxzpToYsQAuAq4r7wVSeIFZLMKvxiVnm/view?usp=drive_link)

---
### Detalle

El Backend se implementa con Spring Boot para crear un API RESTful escalable, mientras que el Frontend se desarrolla con Flutter para construir una aplicación móvil multiplataforma.

#### Backend

El backend queda desarrollado en Java con Spring Boot, actúa como el núcleo de la lógica de negocio y la persistencia de datos. Se emplea H2 como base de datos para el entorno de desarrollo y pruebas por su ligereza y PostgreSQL para el entorno de producción, garantizando la estabilidad y conectada por Render. La persistencia se gestiona mediante JPA (Java Persistence API) a través de repositorios. El desarrollo sigue la metodología SCRUM, enfocándose en la entrega continua de valor a través de ciclos cortos llamados Sprints.

La API expone endpoints RESTful para todas las operaciones de la biblioteca:

* Registro y Creación: Permite la recepción de peticiones POST para registrar un nuevo libro. Esta función incluye la validación estricta de campos obligatorios (título, autor) y del formato ISBN-10 o ISBN-13, además de verificar la unicidad del ISBN para evitar duplicados en la colección.

* Edición y Actualización: Utiliza peticiones PUT/PATCH para modificar cualquier dato del libro, incluyendo campos principales y opcionales como el estado de lectura, calificación con estrellas y notas personales. El sistema es responsable de registrar automáticamente la fecha y hora de la última modificación.

* Búsqueda y Filtrado: Proporciona funcionalidades complejas para buscar libros por título, autor o ISBN. Además, soporta la aplicación de filtros por estado de lectura ("Leído", "Leyendo", "Por leer") y por una calificación mínima de estrellas (1-5).

#### Frontend
El frontend es la interfaz de la aplicación móvil, desarrollada con Flutter, un framework que permite construir la aplicación para múltiples plataformas con un único código base escrito en Dart. Su función principal es interactuar con el backend mediante las llamadas a la API y presentar los datos al usuario de forma clara y organizada.

La aplicación presenta varias vistas para gestionar la colección:

* Formularios de Registro/Edición: Se presentan como ventanas modales donde el usuario introduce los datos. La aplicación maneja los componentes interactivos para campos opcionales, como el menú desplegable para el estado de lectura y el componente de selección de estrellas para la calificación.

* Vista de Detalles: Muestra toda la información del libro, desde los datos principales hasta los opcionales (notas, calificación) y la marca de tiempo de la última actualización. Desde esta vista, el usuario puede iniciar el proceso de edición o eliminación.

* Gestión de Errores y Confirmación: La aplicación muestra mensajes claros y contextuales en el frontend, tanto para los errores de validación (ej. ISBN duplicado) como para las alertas de flujo de trabajo, como la confirmación modal antes de eliminar un libro para prevenir eliminaciones accidentales.

* Visualización de Búsqueda: Los resultados de la búsqueda y los filtros se presentan en un formato de lista estructurada que incluye el título, autor, ISBN y estado de lectura para facilitar la identificación rápida de los ejemplares encontrados.

Enlace de Frontend: https://github.com/DespairJuice/proyectoBibliotecaPersonal_fronted.git
