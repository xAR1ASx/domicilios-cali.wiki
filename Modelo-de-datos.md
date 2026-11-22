# Modelo de datos

Base de datos `proyecto_final_Domicilio` en MySQL 8. Son **14 tablas**: las 13 del modelo lógico de la Entrega 2 y `historial_estado_solicitud`, que se agregó en la Entrega 3 para guardar los cambios de estado.

![Modelo lógico](modelo_logico.png)

## Tablas

| Grupo | Tabla | Llave primaria | Llaves foráneas | Para qué sirve |
|---|---|---|---|---|
| Personas | `usuario` | `identificacion` | | Datos personales comunes a clientes y domiciliarios |
| Personas | `cliente` | `id_cliente` | `identificacion` → usuario (UNIQUE) | Persona que pide domicilios |
| Personas | `direccion_entrega` | `id_direccion` | `id_cliente` → cliente | Una o varias direcciones por cliente |
| Personas | `domiciliario` | `codigo` | `identificacion` → usuario (UNIQUE), `medio_Transporte`, `estado` | Persona que entrega |
| Operación | `establecimiento` | `codigo_establecimiento` | `tipo_establecimiento` | Aliado donde se recoge |
| Operación | `solicitud` | `numero` | cliente, dirección (compuesta), método de pago, estado, establecimiento, domiciliario | El domicilio en sí |
| Operación | `incidente` | `codigo_incidente` | `tipoIncidente`, `numero_solicitud` | Algo que salió mal en una solicitud |
| Operación | `historial_estado_solicitud` | `id` (AUTO_INCREMENT) | `numero_solicitud`, `estado_anterior`, `estado_nuevo` | Bitácora que llenan los triggers |
| Catálogos | `medio_Transporte`, `estado_domiciliario`, `tipo_establecimiento`, `metodoPago`, `estado_solicitud`, `tipo_incidente` | `id_...` | | Valores permitidos de cada lista |

## Restricciones que cuidan las reglas del enunciado

- **FK compuesta** `solicitud(id_direccion_entrega, id_cliente)` → `direccion_entrega(id_direccion, id_cliente)`: la dirección de entrega tiene que ser del mismo cliente que hace la solicitud. Para que esa FK exista, `direccion_entrega` tiene `UNIQUE (id_direccion, id_cliente)`.
- **CHECK `chk_solicitud_recogida`**: o hay `codigo_establecimiento` o hay `direccion_recogida_externa`, nunca los dos y nunca ninguno.
- **CHECK `chk_solicitud_asignacion`**: `id_domiciliario`, `fecha_asignacion` y `hora_asignacion` se llenan juntos o quedan los tres vacíos.
- **UNIQUE** en `cliente.identificacion` y `domiciliario.identificacion`: una persona es cliente una sola vez y domiciliario una sola vez, pero puede ser ambas cosas (generalización inclusiva).

## Normalización

Todas las tablas tienen llave primaria simple, valores atómicos (el nombre está separado en `nombre`, `a_paterno` y `a_materno`; las direcciones del cliente están en su propia tabla) y ningún atributo depende de otro que no sea la llave. Por eso el modelo está en **3FN**. El detalle está en la presentación de la Entrega 2.

## Por qué los códigos no son AUTO_INCREMENT

Las tablas de la Entrega 2 usan llaves `INT` sin `AUTO_INCREMENT`. Para no cambiar el modelo ya entregado, el backend calcula el siguiente código como el mayor + 1 (por ejemplo, `select coalesce(max(s.numero), 5000) + 1`). Las identificaciones de las personas sí las escribe el usuario, porque son su cédula.
