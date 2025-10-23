# Sprint Review - Sprint 2

## Información General

| Campo | Detalle |
|-------|---------|
| Fecha | 22 de Octubre |
| Hora | 8:30 PM |
| Participantes | Developers: Ken Kagehira Kagehira, Juan Jose Nieto Rojas|

## Objetivo del Sprint

El objetivo fue implementar la funcionalidad completa de edición de libros y el registro automático de actualizaciones, permitiendo a los usuarios modificar toda la información de sus libros.

## Historias de Usuario Entregadas

| Código | Nombre de la Historia | Estado | Responsable |
|--------|----------------------|--------|-------------|
| [HU004](https://github.com/DespairJuice/proyectoBibliotecaPersonal/wiki/HU004-%E2%80%90-Editar-informaci%C3%B3n-del-libro)| Editar información del libro | Completada | jinetor4@ucentral.edu.co |
| [HU005](https://github.com/DespairJuice/proyectoBibliotecaPersonal/wiki/HU005-%E2%80%90-Registro-autom%C3%A1tico-de-la-fecha-y-hora-de-actualizaci%C3%B3n)| Registro automático de fecha/hora | Completada | kkagehirak@ucentral.edu.co |

## Requerimientos Funcionales Implementados

- **RQ-4:** Edición de título existente con validaciones
- **RQ-5:** Modificación del autor con validaciones
- **RQ-6:** Actualización de ISBN con validación de formato y unicidad
- **RQ-10:** Registro automático de fecha y hora de última actualización
- **RQ-12:** Validación de formato ISBN en modo edición
- **RQ-13:** Validación de ISBN único excluyendo el libro actual

## Resumen de Avances Técnicos

### Backend
- Servicios de actualización para todos los campos del libro
- Sistema de timestamps automático
- Validaciones mejoradas de formato ISBN y unicidad
- Endpoints para modificación parcial y completa

### Frontend
- Modo edición en vista de detalles con campos editables
- Componente de estrellas interactivo para calificación
- Menú desplegable para estado de lectura
- Área de texto editable para notas personales
- Visualización de "Última actualización"

## Demostración
[Video de demostración](https://drive.google.com/file/d/11ZPMquurS6PCbsOcnm1tzHHPtrcNQ_CB/view?usp=sharing)

## Cumplimiento del Sprint

| Métrica | Resultado |
|---------|-----------|
| Historias planificadas | 2 |
| Historias completadas | 2 |
| PHU planificadas | 11 |
| PHU completadas | 11 |
| Porcentaje de cumplimiento | 100% |

## Acciones para el Próximo Sprint
- Implementar eliminación de libros con confirmación (HU006, HU007)
- Desarrollar sistema de búsqueda por criterios (HU009)
- Completar validaciones de campos (HU008)

---
