# API del backend

Base: `http://localhost:8080/api`. Todo se envía y se recibe en JSON.

## Rutas

| Método | Ruta | Qué hace | Respuestas |
|---|---|---|---|
| GET | `/catalogos` | Las 6 listas de catálogos | 200 |
| GET | `/clientes` | Todos los clientes con sus direcciones | 200 |
| GET | `/clientes/{id}` | Un cliente | 200, 404 |
| POST | `/clientes` | Registra un cliente | 201, 400, 409 |
| PUT | `/clientes/{id}` | Edita sus datos (la identificación no cambia) | 200, 400, 404, 422 |
| DELETE | `/clientes/{id}` | Elimina un cliente sin solicitudes | 204, 404, 409 |
| GET | `/clientes/{id}/resumen` | Llama `sp_resumen_cliente` | 200, 404 |
| GET, POST | `/clientes/{id}/direcciones` | Lista o agrega direcciones | 200, 201, 400, 404 |
| PUT, DELETE | `/clientes/{id}/direcciones/{idDireccion}` | Edita o quita una dirección (si se usó en solicitudes, solo se cambia la referencia y no se elimina) | 200, 204, 400, 404, 409 |
| GET | `/domiciliarios?soloActivos=true` | Lista (el filtro es opcional) | 200 |
| GET | `/domiciliarios/{codigo}` | Un domiciliario | 200, 404 |
| POST | `/domiciliarios` | Registra un domiciliario | 201, 400, 409, 422 |
| PUT | `/domiciliarios/{codigo}` | Edita sus datos | 200, 400, 404, 422 |
| PATCH | `/domiciliarios/{codigo}/estado` | Activa (`{"idEstado":1}`) o inactiva (`{"idEstado":2}`) | 200, 400, 404, 422 |
| DELETE | `/domiciliarios/{codigo}` | Elimina uno sin solicitudes | 204, 404, 409 |
| GET, POST | `/establecimientos` | Lista o registra | 200, 201, 400, 422 |
| GET, PUT, DELETE | `/establecimientos/{codigo}` | Consulta, edita o elimina (no si tiene solicitudes) | 200, 204, 400, 404, 409, 422 |
| GET | `/solicitudes?estado=&idCliente=&idDomiciliario=` | Lista desde la vista, con filtros opcionales | 200 |
| GET | `/solicitudes/{numero}` | Solicitud con incidentes e historial | 200, 404 |
| POST | `/solicitudes` | Crea una solicitud (queda en «creada») | 201, 400, 422 |
| PUT | `/solicitudes/{numero}` | Edita los datos de una solicitud en estado creada o asignada | 200, 400, 404, 422 |
| POST | `/solicitudes/{numero}/asignacion` | Llama `sp_asignar_domiciliario` | 200, 400, 404, 422 |
| PATCH | `/solicitudes/{numero}/estado` | Llama `sp_cambiar_estado_solicitud` | 200, 400, 404, 422 |
| GET, POST | `/solicitudes/{numero}/incidentes` | Lista o registra incidentes | 200, 201, 400, 404, 422 |
| GET | `/incidentes` | Todos los incidentes | 200 |
| DELETE | `/incidentes/{codigo}` | Elimina un incidente | 204, 404 |
| GET | `/reportes/resumen` | Cifras de la pantalla de inicio | 200 |
| GET | `/reportes/domiciliarios` | Llama el cursor `sp_reporte_domiciliarios` | 200 |
| GET | `/reportes/consultas` y `/reportes/consultas/{1..8}` | Las 8 consultas de la Entrega 2 con su SQL y sus filas | 200, 404 |

Las solicitudes **no se eliminan** (`DELETE /solicitudes/{numero}` responde 405): si ya no van, se cancelan, y el cambio queda en el historial.

## Ejemplos

Crear una solicitud que se recoge en un establecimiento:

```json
POST /api/solicitudes
{
  "idCliente": 1,
  "idDireccionEntrega": 2,
  "codigoEstablecimiento": 4,
  "descripcion": "pedido #4801",
  "idMetodoPago": 2,
  "montoTotal": 38500
}
```

Para recoger en una dirección externa se envía `"direccionRecogidaExterna": "Carrera 15 # 9-40, Centro"` y se omite `codigoEstablecimiento`.

Asignar y avanzar:

```json
POST  /api/solicitudes/5009/asignacion   {"codigoDomiciliario": 102}
PATCH /api/solicitudes/5009/estado       {"estado": "en curso"}
PATCH /api/solicitudes/5009/estado       {"estado": "finalizada"}
```

## Formato de los errores

```json
{
  "status": 422,
  "error": "Unprocessable Content",
  "mensaje": "El domiciliario no existe o está inactivo",
  "ruta": "/api/solicitudes/5006/asignacion",
  "fecha": "2026-11-20T16:26:39",
  "campos": null
}
```

| Código | Cuándo |
|---|---|
| 400 | Datos con formato inválido o JSON mal escrito; `campos` dice qué campo falló |
| 404 | El registro o la ruta no existe |
| 405 | El método HTTP no está permitido en esa ruta (por ejemplo, `DELETE` en `/api/solicitudes/{numero}`) |
| 409 | Choca con datos existentes: identificación repetida o registro con dependencias |
| 415 | Tipo de contenido no soportado; se debe enviar `application/json` |
| 422 | Rompe una regla del negocio: la valida Java o la rechaza un trigger, un CHECK o una llave foránea |
