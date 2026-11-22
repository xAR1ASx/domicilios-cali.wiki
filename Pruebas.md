# Pruebas

## Colección de Postman

Archivo: `postman/Domicilios.postman_collection.json`. Tiene **88 peticiones con 196 verificaciones**, organizadas en 7 carpetas que se corren en orden:

| Carpeta | Qué prueba |
|---|---|
| 1. Catálogos y resumen | Los catálogos y las cifras de inicio |
| 2. Clientes | Listar, crear, agregar y consultar direcciones, editar la referencia de la dirección, editar el cliente, crear y eliminar un cliente temporal sin solicitudes, y el procedimiento de resumen |
| 3. Domiciliarios | Crear, inactivar, cambiar transporte, eliminar, el reporte con cursor, que no se elimine uno con solicitudes y la generalización inclusiva (misma persona como cliente y domiciliario) |
| 4. Establecimientos | Crear sin correo (es opcional), editar, consultar por código, tipo inexistente, eliminar y que no se elimine uno con solicitudes |
| 5. Ciclo completo de una solicitud | Crear -> asignar -> en curso -> registrar dos incidentes -> finalizar -> historial de 4 estados -> resumen del cliente |
| 6. Reglas que deben fallar y peticiones de apoyo | Recogida doble o vacía, dirección de otro cliente, domiciliario inactivo, saltos y retrocesos de estado, cambiar asignación en curso, reasignar el mismo domiciliario, inactivar domiciliario con solicitud abierta, editar o registrar incidente en solicitud cerrada, incidente con fecha imposible o sin hora, cambiar ubicación de dirección usada, 405 al borrar solicitud, identificación con otro nombre, 404, 400 y 409 |
| 7. Consultas de la Entrega 2 | Las 8 consultas, una que no existe, listado general de incidentes y eliminación de un incidente |

Las identificaciones de los clientes y domiciliarios nuevos se generan al azar en cada corrida, y los códigos que devuelve la API se guardan en variables de la colección. Por eso la colección se puede correr muchas veces seguidas.

## Resultados

Corrida con Newman (la versión de línea de comandos de Postman) sobre una base recién creada con los scripts 1, 2 y 4:

| Corrida | Peticiones | Verificaciones | Fallas | Tiempo promedio |
|---|---|---|---|---|
| Primera | 88 | 196 | 0 | 6 ms |
| Segunda (sin reiniciar la base) | 88 | 196 | 0 | 3 ms |

Para repetirla en Postman: *Import* -> el archivo -> *Run collection*. Desde la terminal:

```
npx newman run postman/Domicilios.postman_collection.json
```

## Pruebas de la base de datos

`sql/5_PRUEBAS_PROCEDIMENTALES.sql` lleva la solicitud 5009 por todo su ciclo y al final trae 14 casos de error comentados. Se comprobó que:

- el historial queda con creada -> asignada -> en curso -> finalizada;
- los 14 errores salen con su mensaje y no modifican nada;
- los archivos 4 y 5 se pueden ejecutar varias veces sin error y sin duplicar el historial.
