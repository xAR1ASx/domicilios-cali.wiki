# Interfaz

Es una aplicación web dentro del mismo proyecto de Spring Boot (`backend/src/main/resources/static`), hecha con HTML, CSS y JavaScript sin librerías. Se abre en <http://localhost:8080> cuando el backend está corriendo, así que no hay que levantar dos programas.

El diseño se hizo primero en Figma: <https://www.figma.com/design/cUdyZaDk7dMGGWHJnPjNOX>. Los colores son los mismos de la presentación del proyecto: verde azulado para las personas y naranja para la operación.

## Pantallas

| Pantalla | Qué muestra | Rutas de la API que usa |
|---|---|---|
| Inicio | Dinero de solicitudes finalizadas, domiciliarios activos, incidentes, solicitudes por estado y las más recientes | `/reportes/resumen`, `/solicitudes` |
| Solicitudes | Lista con filtro por estado y panel de detalle con historial, incidentes y acciones (asignar, avanzar, finalizar, cancelar, registrar incidente) | `/solicitudes`, `/solicitudes/{n}`, `/asignacion`, `/estado`, `/incidentes` |
| Nueva solicitud | Formulario: cliente, sus direcciones, recogida en establecimiento o dirección externa, descripción, método de pago y monto | `/clientes`, `/establecimientos`, `/catalogos`, `POST /solicitudes` |
| Clientes | Lista, resumen del procedimiento `sp_resumen_cliente`, direcciones y edición | `/clientes`, `/clientes/{id}/resumen`, `/clientes/{id}/direcciones` |
| Domiciliarios | Lista con activar o inactivar, edición y el reporte del cursor | `/domiciliarios`, `/reportes/domiciliarios` |
| Establecimientos | Lista, creación, edición y eliminación | `/establecimientos` |
| Reportes | Las 8 consultas de la Entrega 2 con su SQL y su resultado, y todos los incidentes | `/reportes/consultas/{n}`, `/incidentes` |

## Para la sustentación

Al asignar un domiciliario se listan también los inactivos, marcados como «(inactivo)». Si se elige uno, la base de datos lo rechaza con el trigger y el mensaje aparece en la ventana. Así se puede mostrar una regla de la Entrega 3 en vivo desde la interfaz.
