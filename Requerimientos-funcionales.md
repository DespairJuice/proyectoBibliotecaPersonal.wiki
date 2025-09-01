|Código|Descripción|Rol|Usuario funcional|
|-|-|-|-|
|RQ - 1|El sistema debe permitir registrar un nuevo libro en la biblioteca personal con la información mínima obligatoria: título, autor e ISBN en el formulario “Agregar libro” en la pantalla principal de la biblioteca.|Usuario|Cliente|
|RQ - 2|El sistema debe permitir añadir información adicional opcional al registrar un libro, como estado de lectura (ej. leído, leyendo, por leer), rating por estrellas de 1 a 5 y notas personales en la sección de campos opcionales dentro del formulario “Agregar libro”.|Usuario|Cliente|
|RQ - 3|El sistema debe validar que el ISBN ingresado sea único en la biblioteca del usuario, evitando duplicados mediante una validación en tiempo real en el formulario “Agregar libro”.|Sistema|Cliente|
|RQ - 4|El sistema debe permitir consultar los detalles completos de cualquier libro registrado por el usuario, en la vista “Detalles de libro” accesible al seleccionar un libro de la lista principal.|Usuario|Cliente|
|RQ - 5|El sistema debe permitir modificar el título de un libro registrado mediante la opción “Editar” en la vista “Detalles de libro”.|Usuario|Cliente|
|RQ - 6|El sistema debe permitir modificar el autor de un libro registrado en el formulario de edición en la vista “Detalles de libro”.|Usuario|Cliente|
|RQ - 7|El sistema debe permitir modificar el ISBN de un libro registrado, siempre validando que no exista duplicado en el formulario de edición en la vista “Detalles de libro”.|Usuario|Cliente|
|RQ - 8|El sistema debe permitir modificar el estado de lectura de un libro (Leído, Leyendo, Por leer) en el formulario de edición en la vista “Detalles de libro”.|Usuario|Cliente|
|RQ - 9|El sistema debe permitir modificar el rating de un libro (1 a 5 estrellas) en el formulario de edición en la vista “Detalles de libro”.|Usuario|Cliente|
|RQ - 10|El sistema debe permitir modificar las notas personales de un libro en el campo de texto en la vista “Detalles de libro”.|Usuario|Cliente|
|RQ - 11|El sistema debe registrar la fecha y hora de la última actualización realizada a un libro, mostrando una etiqueta “Última actualización” visible en la vista “Detalles de libro”.|Sistema|Cliente|
|RQ - 12|El sistema debe permitir eliminar un libro de la biblioteca personal por su ISBN, meduante un botón “Eliminar” en la lista principal (con búsqueda por título).|Usuario|Cliente|
|RQ - 14|El sistema debe solicitar confirmación antes de eliminar un libro de forma definitiva, mediante una ventana de diálogo modal de confirmación al presionar “Eliminar”.|Sistema|Cliente|
|RQ - 15|El sistema debe garantizar que la eliminación de un libro elimine también la información asociada (estado de lectura, rating y notas) mediante un proceso automático posterior a la confirmación de eliminación.|Sistema|Cliente|
|RQ - 16|El sistema debe mostrar un mensaje de error si el ISBN ingresado no es válido en su formato estándar, mediante un mensaje emergente en el formulario “Agregar libro” o “Editar libro”.|Sistema|Cliente|
|RQ - 17|El sistema debe mostrar un mensaje de error si se intenta registrar un ISBN que ya existe en la biblioteca personal del usuario, mediante un mensaje emergente en el formulario “Agregar libro” o “Editar libro”.|Usuario|Cliente|
|RQ - 18|El sistema debe mostrar un mensaje de error si se intenta eliminar un libro por título cuando existan múltiples libros con el mismo título, mediante un mensaje emergente en la lista principal al intentar eliminar.|Usuario|Cliente|
|RQ - 19|El sistema debe permitir al usuario ingresar el título completo o parcial de un libro en un campo de búsqueda y obtener como resultado una lista de coincidencias exactas o aproximadas en la vista "Buscar libros".|Usuario|Cliente|
|RQ - 20|El sistema debe permitir al usuario buscar libros escribiendo el nombre completo o parcial del autor, devolviendo todos los libros que coincidan con ese criterio en la vista "Buscar libros".|Usuario|Cliente|
|RQ - 21|El sistema debe permitir al usuario ingresar un número ISBN completo para localizar un libro específico de manera directa y única en la vista "Buscar libros".|Usuario|Cliente|
|RQ - 22|El sistema debe permitir al usuario filtrar los resultados de búsqueda seleccionando un estado de lectura (“Leído”, “Leyendo” o “Por leer”) en la vista "Buscar libros".|Usuario|Cliente|
|RQ - 23|El sistema debe permitir al usuario filtrar los resultados de búsqueda según la calificación (rating) asignada, ya sea por valor exacto (ej. 4 estrellas) o por rangos (ej. mayor o igual a 3 estrellas) en la vista "Buscar libros".|Usuario|Cliente|
|RQ - 24|El sistema debe mostrar los resultados de la búsqueda en formato de lista, incluyendo los datos principales de cada libro (título, autor, estado de lectura, rating y notas si existen), en la vista "Buscar libros".|Sistema|Cliente|
|RQ - 25|El usuario debe poder seleccionar un libro desde la lista de resultados para acceder a su ficha detallada.|Usuario|Cliente|