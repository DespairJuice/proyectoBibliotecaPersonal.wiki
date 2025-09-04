**Product Backlog Priorizado**
|Código | Historia de Usuario | PHU | Sprint 1 | Sprint 2 | Sprint 3 | Responsable|
|-- | -- | -- | -- | -- | -- | -- |
|HU001 | Registrar nuevo libro | 8 | X |   |   | [kkagehirak@ucentral.edu.co](mailto:kkagehirak@ucentral.edu.co)|
|HU002 | Añadir información opcional al libro | 5 | X |   |   | [jnietor4@ucentral.edu.co](mailto:jnietor4@ucentral.edu.co)|
|HU003 | Ver detalles completos del libro | 5 | X |   |   | [kkagehirak@ucentral.edu.co](mailto:kkagehirak@ucentral.edu.co)|
|HU004 | Editar información del libro | 8 |   | X |   | [jnietor4@ucentral.edu.co](mailto:jnietor4@ucentral.edu.co)|
|HU005 | Validar ISBN único | 3 |   | X |   | [jnietor4@ucentral.edu.co](mailto:jnietor4@ucentral.edu.co)|
|HU006 | Buscar libros por diferentes criterios | 8 |   |   | X | [jnietor4@ucentral.edu.co](mailto:jnietor4@ucentral.edu.co)|
|HU007 | Filtrar libros por estado y rating | 5 |   |   | X | [kkagehirak@ucentral.edu.co](mailto:kkagehirak@ucentral.edu.co)|
|HU008 | Eliminar libro con confirmación | 3 |   | X |   | [kkagehirak@ucentral.edu.co](mailto:kkagehirak@ucentral.edu.co)|
|HU009 | Gestión de marca de tiempo | 2 |   | X |   | [jnietor4@ucentral.edu.co](mailto:jnietor4@ucentral.edu.co)|

**Sprint Backlog 1**
|Código | Historia de Usuario | PHU | Responsable|
|-- | -- | -- | --|
|HU001 | Registrar nuevo libro | 8 | [kkagehirak@ucentral.edu.co](mailto:kkagehirak@ucentral.edu.co)|
|HU002 | Añadir información opcional al libro | 5 |[jnietor4@ucentral.edu.co](mailto:jnietor4@ucentral.edu.co)|
|HU003 | Ver detalles completos del libro | 5 |[kkagehirak@ucentral.edu.co](mailto:kkagehirak@ucentral.edu.co)|
|Total PHU Sprint 1 |   | 18 |  

**Sprint Backlog 2**
|Código | Historia de Usuario | PHU | Responsable|
|-- | -- | -- | --|
|HU004 | Editar información del libro | 8 | [jnietor4@ucentral.edu.co](mailto:jnietor4@ucentral.edu.co)|
|HU005 | Validar ISBN único | 3 | [jnietor4@ucentral.edu.co](mailto:jnietor4@ucentral.edu.co)|
|HU008 | Eliminar libro con confirmación | 3 | [kkagehirak@ucentral.edu.co](mailto:kkagehirak@ucentral.edu.co)|
|HU009 | Gestión de marca de tiempo | 2 | [jnietor4@ucentral.edu.co](mailto:jnietor4@ucentral.edu.co)|
|Total PHU Sprint 2 |   | 16 |  

**Sprint Backlog 3**
|Código | Historia de Usuario | PHU | Responsable|
|-- | -- | -- | --|
|HU006 | Buscar libros por diferentes criterios | 8 | [jnietor4@ucentral.edu.co](mailto:jnietor4@ucentral.edu.co)|
|HU007 | Filtrar libros por estado y rating | 5 | [kkagehirak@ucentral.edu.co](mailto:kkagehirak@ucentral.edu.co)|
|Total PHU Sprint 3 |   | 13 |


**TAREAS**

HU001 - Registrar nuevo libro
|ID | Actividad | Horas Estimadas|
|-- | -- | --|
|1.1 | Diseñar interfaz del formulario modal | 3|
|1.2 | Implementar validación campos obligatorios | 4|
|1.3 | Programar lógica de guardado en base de datos | 5|
|1.4 | Desarrollar integración frontend-backend | 4|
|1.5 | Implementar cierre automático del modal | 1|
|1.6 | Realizar pruebas unitarias | 2|
|1.7 | Documentación técnica | 1|
|Subtotal HU001 |   | 20 horas|

HU002 - Añadir información opcional
|ID | Actividad | Horas Estimadas|
|-- | -- | --|
|2.1 | Diseñar componente lista desplegable para estado lectura | 2|
|2.2 | Implementar componente rating con estrellas | 3|
|2.3 | Crear área de texto para notas | 1|
|2.4 | Integrar campos opcionales con sistema guardado | 2|
|2.5 | Pruebas de validación campos opcionales | 1|
|Subtotal HU002 |   | 9 horas|

HU003 - Ver detalles completos
|ID | Actividad | Horas Estimadas|
|-- | -- | --|
|3.1 | Diseñar vista de detalles | 3|
|3.2 | Implementar navegación desde lista principal | 2|
|3.3 | Programar carga de datos completos | 3|
|3.4 | Implementar visualización de imagen de portada | 2|
|3.5 | Pruebas de visualización de datos | 1|
|Subtotal HU003 |   | 11 horas|

HU004 - Editar información del libro
|ID | Actividad | Horas Estimadas|
|-- | -- | --|
|4.1 | Implementar botón "Editar" en vista detalles | 1|
|4.2 | Crear modo edición con campos editables | 4|
|4.3 | Programar validación campos en edición | 3|
|4.4 | Desarrollar lógica de actualización | 4|
|4.5 | Sincronizar cambios en todas las vistas | 3|
|4.6 | Pruebas de funcionalidad de edición | 2|
|Subtotal HU004 |   | 17 horas|

HU005 - Validar ISBN único
|ID | Actividad | Horas Estimadas|
|-- | -- | --|
|5.1 | Implementar validación formato ISBN | 2|
|5.2 | Programar verificación de unicidad | 3|
|5.3 | Crear mensajes de error personalizados | 1|
|5.4 | Validar exclusión de ISBN actual en edición | 2|
|Subtotal HU005 |   | 8 horas|

HU006 - Buscar libros por criterios
|ID | Actividad | Horas Estimadas|
|-- | -- | --|
|6.1 | Diseñar interfaz de búsqueda | 3|
|6.2 | Implementar búsqueda por título (coincidencias parciales) | 4|
|6.3 | Implementar búsqueda por autor (coincidencias parciales) | 4|
|6.4 | Implementar búsqueda por ISBN (exacta) | 2|
|6.5 | Programar búsqueda case-insensitive | 2|
|6.6 | Crear vista de resultados de búsqueda | 3|
|6.7 | Pruebas de funcionalidad de búsqueda | 2|
|Subtotal HU006 |   | 20 horas|

HU007 - Filtrar libros por estado y rating
|ID | Actividad | Horas Estimadas|
|-- | -- | --|
|7.1 | Implementar filtro por estado de lectura | 3|
|7.2 | Implementar filtro por rating mínimo | 3|
|7.3 | Programar combinación de filtros con búsquedas | 4|
|7.4 | Diseñar indicadores de filtros activos | 2|
|7.5 | Pruebas de funcionalidad de filtrado | 2|
|Subtotal HU007 |   | 14 horas|

HU008 - Eliminar libro con confirmación
|ID | Actividad | Horas Estimadas|
|-- | -- | --|
|8.1 | Implementar modal de confirmación | 2|
|8.2 | Programar eliminación completa con datos asociados | 3|
|8.3 | Gestionar redirección post-eliminación | 1|
|8.4 | Pruebas de eliminación y validación | 1|
|Subtotal HU008 |   | 7 horas|

HU009 - Gestión de marca de tiempo
|ID | Actividad | Horas Estimadas|
|-- | -- | --|
|9.1 | Implementar registro automático de timestamp | 2|
|9.2 | Mostrar fecha/hora en formato legible | 1|
|9.3 | Actualizar en todas las operaciones de edición | 1|
|Subtotal HU009 |   | 4 horas|
