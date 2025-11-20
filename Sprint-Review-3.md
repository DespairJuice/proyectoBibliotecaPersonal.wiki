# Sprint Review - Sprint 3

## Información General

| Campo | Detalle |
|-------|---------|
| Fecha | 20 de Noviembre |
| Hora | 9:30 AM |
| Participantes | Developers: Ken Kagehira Kagehira, Juan José Nieto Rojas |

## Objetivo del Sprint

El objetivo fue completar el CRUD de la aplicación mediante la implementación de la eliminación segura de libros, fortalecer las validaciones en todos los formularios y desarrollar el sistema de búsqueda por criterios múltiples, incluyendo la visualización y selección de resultados. Este sprint permitió integrar completamente las funcionalidades principales y optimizar el flujo general de interacción entre el backend y el frontend.  

## Historias de Usuario Entregadas

| Código | Nombre de la Historia | Estado | Responsable |
|--------|----------------------|--------|-------------|
| [HU006](https://github.com/DespairJuice/proyectoBibliotecaPersonal/wiki/HU006-%E2%80%90-Eliminar-libro) | Eliminar libro | Completada | kkagehirak@ucentral.edu.co |
| [HU007](https://github.com/DespairJuice/proyectoBibliotecaPersonal/wiki/HU007-%E2%80%90-Confirmar-eliminaci%C3%B3n-de-un-libro) | Confirmar eliminación de un libro | Completada | jinetor4@ucentral.edu.co |
| [HU008](https://github.com/DespairJuice/proyectoBibliotecaPersonal/wiki/HU008-%E2%80%90-Validar-campos-al-registrar-o-editar-un-libro) | Validar campos al registrar o editar un libro | Completada | jinetor4@ucentral.edu.co |
| [HU009](https://github.com/DespairJuice/proyectoBibliotecaPersonal/wiki/HU009-%E2%80%90-Buscar-libros-por-diferentes-criterios) | Buscar libros por diferentes criterios | Completada | kkagehirak@ucentral.edu.co |
| [HU010](https://github.com/DespairJuice/proyectoBibliotecaPersonal/wiki/HU010-%E2%80%90-Mostrar-resultados-de-b%C3%BAsqueda-de-libros) | Mostrar resultados de búsqueda de libros | Completada | kkagehirak@ucentral.edu.co |
| [HU011](https://github.com/DespairJuice/proyectoBibliotecaPersonal/wiki/HU011-%E2%80%90-Seleccionar-resultados-de-b%C3%BAsqueda-de-libros) | Seleccionar resultados de búsqueda de libros | Completada | jinetor4@ucentral.edu.co |

## Requerimientos Funcionales Implementados

- **RQ-7:** Modificación del estado de lectura en edición  
- **RQ-8:** Actualización de calificación con estrellas interactivas  
- **RQ-9:** Edición de notas personales en campo de texto expandido  
- **RQ-11:** Confirmación de eliminación mediante ventana modal  
- **RQ-12:** Validación de formato ISBN-10 y ISBN-13  
- **RQ-13:** Verificación de ISBN duplicado  
- **RQ-14, RQ-15, RQ-16:** Búsqueda por título, autor e ISBN  
- **RQ-17, RQ-18:** Filtros por estado de lectura y calificación  
- **RQ-19:** Visualización estructurada de resultados de búsqueda  
- **RQ-20:** Selección de resultados para acceder a vista de detalles  

## Resumen de Avances Técnicos

### Backend
- Implementación completa de la lógica de eliminación con validación previa.  
- Servicios de búsqueda optimizados por múltiples criterios.  
- Validación robusta de campos (incluyendo ISBN-13).  
- Manejo mejorado de errores con mensajes claros y estructurados.  
- Ajuste de consultas y endpoints para optimizar rendimiento y tiempos de respuesta.  

### Frontend
- Modal de confirmación para eliminación con opciones “Aceptar” y “Cancelar”.  
- Sistema de búsqueda con filtros combinados (autor, título, ISBN, estado, calificación).  
- Vista dinámica de resultados de búsqueda con diseño responsivo.  
- Conexión fluida entre la lista de resultados y la vista de detalles.  
- Validaciones visuales en formularios de registro y edición.  
- Optimización visual y estructural del widget de lista principal.  

## Demostración
[Video de demostración](https://drive.google.com/file/d/1mMFEfQhGa0iApnb3HIqQBv1FgDU2hsNj/view?usp=sharing)

## Cumplimiento del Sprint

| Métrica | Resultado |
|---------|-----------|
| Historias planificadas | 6 |
| Historias completadas | 6 |
| PHU planificadas | 15 |
| PHU completadas | 15 |
| Porcentaje de cumplimiento | 100% |
