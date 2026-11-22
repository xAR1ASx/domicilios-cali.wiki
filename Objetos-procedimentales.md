# Objetos procedimentales (Entrega 3)

Archivo: `sql/4_OBJETOS_PROCEDIMENTALES.sql`. La demostración completa y los casos de error están en `sql/5_PRUEBAS_PROCEDIMENTALES.sql`.

## Funciones

| Función | Recibe | Devuelve | Para qué |
|---|---|---|---|
| `fn_id_estado_solicitud` | nombre del estado | su código | Los triggers y procedimientos buscan los estados por nombre ('en curso') y no por número |
| `fn_nombre_completo` | identificación | nombre y apellidos (NULL si la identificación es NULL) | Mostrar el nombre de un cliente o domiciliario |
| `fn_minutos_hasta_asignacion` | número de solicitud | minutos entre creación y asignación (NULL si no está asignada) | Medir qué tan rápido se atiende |

Las tres son `READS SQL DATA` porque leen tablas (así se evita el error 1418).

## Vista `vw_solicitudes_detalle`

Cada solicitud con nombres en vez de códigos: cliente, lugar de recogida (establecimiento o dirección externa), dirección de entrega, método de pago, domiciliario, minutos hasta la asignación y cantidad de incidentes. El backend la usa para todas las lecturas de solicitudes.

## Triggers

| Trigger | Cuándo | Qué hace |
|---|---|---|
| `trg_solicitud_validar_insert` | BEFORE INSERT en solicitud | Exige cliente, dirección de entrega, método de pago, estado, fecha, hora y descripción (impide saltarse la llave foránea compuesta con un NULL), y verifica que toda solicitud nueva empiece en estado «creada» y sin domiciliario |
| `trg_solicitud_validar_cambio` | BEFORE UPDATE en solicitud | Una solicitud finalizada o cancelada no se modifica; obliga a seguir las transiciones estrictas creada -> asignada -> en curso -> finalizada (o cancelada desde un estado abierto); nunca vuelve a «creada»; exige domiciliario para estar asignada, en curso o finalizada |
| `trg_solicitud_domiciliario_activo` | BEFORE UPDATE (después del anterior) | Impide cambiar el domiciliario, la fecha o la hora de asignación cuando la solicitud está en curso; verifica que el domiciliario exista y esté activo cuando cambia el domiciliario, cambia la fecha u hora de asignación o la solicitud pasa a «en curso» |
| `trg_solicitud_marcar_asignada` | BEFORE UPDATE (después del anterior) | Al asignar por primera vez completa fecha y hora si faltan, y pasa la solicitud de creada a asignada |
| `trg_solicitud_historial_insert` | AFTER INSERT en solicitud | Guarda el estado inicial en el historial con `TIMESTAMP(fecha_creacion, hora_creacion)` |
| `trg_solicitud_historial_update` | AFTER UPDATE en solicitud | Guarda cada cambio de estado con `OLD` y `NEW` |
| `trg_incidente_validar` | BEFORE INSERT en incidente | Rechaza incidentes en solicitudes finalizadas o canceladas; exige que la fecha y la hora vengan juntas o ambas vacías (si ambas vienen vacías, pone el momento actual); rechaza un incidente anterior a la creación de la solicitud |

Los tres BEFORE UPDATE se ejecutan en ese orden gracias a `FOLLOWS`. Un trigger BEFORE puede cambiar `NEW` antes de que se guarde la fila: así el trigger de asignación completa la fecha de asignación antes de que MySQL revise el CHECK.

## Procedimientos

| Procedimiento | Parámetros | Qué hace |
|---|---|---|
| `sp_asignar_domiciliario` | número, código del domiciliario | Rechaza si ya tiene ese mismo domiciliario; asigna y registra la fecha y hora. Los triggers validan y cambian el estado |
| `sp_cambiar_estado_solicitud` | número, nombre del estado | Cambia el estado. El trigger de validación revisa la transición |
| `sp_resumen_cliente` | id del cliente | Contacto, direcciones, solicitudes abiertas, finalizadas y canceladas, dinero de las finalizadas e incidentes |
| `sp_reporte_domiciliarios` | ninguno | **Cursor**: recorre los domiciliarios uno por uno y calcula solicitudes asignadas, finalizadas, incidentes y promedio de minutos hasta la asignación |

## Errores que produce la base de datos

| Situación | Mensaje |
|---|---|
| Faltan datos obligatorios al crear una solicitud | Cliente, dirección de entrega, método de pago, estado, fecha, hora y descripción son obligatorios |
| Solicitud nueva en otro estado o con domiciliario | Toda solicitud nueva empieza en estado creada y sin domiciliario |
| Asignar o pasar a en curso con un domiciliario inactivo | El domiciliario no existe o está inactivo |
| Reasignar el mismo domiciliario | La solicitud ya está asignada a ese domiciliario |
| Modificar una solicitud cerrada | La solicitud ya está finalizada o cancelada y no se puede modificar |
| Volver al estado creada | Una solicitud no puede volver al estado creada |
| Pasar a asignada desde un estado distinto de creada | Solo una solicitud creada puede pasar a asignada |
| Pasar a en curso desde un estado distinto de asignada | Solo una solicitud asignada puede pasar a en curso |
| Finalizar sin pasar por en curso | Solo se puede finalizar una solicitud que está en curso |
| Estar asignada, en curso o finalizada sin domiciliario | La solicitud necesita un domiciliario para estar asignada, en curso o finalizada |
| Cambiar la asignación de una solicitud en curso | No se puede cambiar la asignación de una solicitud en curso |
| Estado inexistente | Estado no válido: use creada, asignada, en curso, finalizada o cancelada |
| Incidente en una solicitud cerrada | No se pueden registrar incidentes en una solicitud finalizada o cancelada |
| Incidente con solo fecha o solo hora | Indique la fecha y la hora juntas, o deje ambas vacías |
| Incidente con fecha imposible | El incidente no puede ser anterior a la creación de la solicitud |

Todos se lanzan con `SIGNAL SQLSTATE '45000'`. El backend los devuelve con código HTTP 422 y el mismo texto.
