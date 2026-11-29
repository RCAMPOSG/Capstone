# Diccionario de datos · APT

Generado desde los modelos de Django (`backend/core/models.py`) el 28-11-2026. Motor: PostgreSQL 16 (en desarrollo también SQLite). Esquema completo: `esquema_postgresql.sql`.

## `usuario` · Usuario
Clientes, propietarios y administradores en una sola tabla, distinguidos por rol.

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `password` | varchar | no | máx. 128; contraseña |
| `last_login` | timestamp | sí | último inicio de sesión |
| `is_superuser` | bool | no | por defecto `False`; estado de superusuario |
| `is_staff` | bool | no | por defecto `False`; es staff |
| `is_active` | bool | no | por defecto `True`; activo |
| `date_joined` | timestamp | no | fecha de alta |
| `email` | varchar | no | único; máx. 254; correo |
| `nombre` | varchar | no | máx. 120; nombre |
| `telefono` | varchar | no | máx. 20; teléfono |
| `rol` | varchar | no | máx. 12; valores: cliente, propietario, admin; por defecto `cliente`; rol |
| `estado` | varchar | no | máx. 10; valores: activa, suspendida; por defecto `activa`; estado |
| _groups_ | relación N:M | — | tabla intermedia `usuario_groups` → `auth_group` |
| _user_permissions_ | relación N:M | — | tabla intermedia `usuario_user_permissions` → `auth_permission` |

## `region` · Región
Las 16 regiones de Chile con su código único territorial (CUT).

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `cut` | varchar | no | único; máx. 2; código CUT |
| `nombre` | varchar | no | único; máx. 80; nombre |
| `orden` | smallint | no | único; orden |

## `comuna` · Comuna

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `nombre` | varchar | no | máx. 80; nombre |
| `region_id` | bigint | no | FK → `region`; región |
| `cut` | varchar | sí | único; máx. 5; código CUT |
| `latitud` | float | sí | latitud |
| `longitud` | float | sí | longitud |
| _restricción_ | — | — | `comuna_unica_por_region` |

## `especialidad` · Especialidad

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `nombre` | varchar | no | único; máx. 80; nombre |
| `activa` | bool | no | por defecto `True`; activa |

## `tipo_servicio` · Tipo de servicio

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `nombre` | varchar | no | único; máx. 80; nombre |
| `activo` | bool | no | por defecto `True`; activo |

## `tipo_vehiculo` · Tipo de vehículo
Automóvil, camioneta/SUV, motocicleta, comercial liviano… Lo administra el administrador.

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `codigo` | varchar | no | único; máx. 30; código |
| `nombre` | varchar | no | único; máx. 60; nombre |
| `dos_o_tres_ruedas` | bool | no | por defecto `False`; de dos o tres ruedas |
| `orden` | smallint | no | por defecto `0`; orden |
| `activo` | bool | no | por defecto `True`; activo |

## `marca` · Marca

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `nombre` | varchar | no | único; máx. 60; nombre |
| `activa` | bool | no | por defecto `True`; activa |
| _tipos_ | relación N:M | — | tabla intermedia `marca_tipo_vehiculo` → `tipo_vehiculo` |

## `modelo` · Modelo

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `marca_id` | bigint | no | FK → `marca`; marca |
| `nombre` | varchar | no | máx. 80; nombre |
| `tipo_id` | bigint | no | FK → `tipo_vehiculo`; tipo de vehículo |
| `activo` | bool | no | por defecto `True`; activo |
| _restricción_ | — | — | `modelo_unico_por_marca` |

## `taller` · Taller

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `propietario_id` | bigint | no | FK → `usuario`; propietario |
| `nombre_comercial` | varchar | no | máx. 120; nombre comercial |
| `rut` | varchar | no | único; máx. 12; RUT |
| `descripcion` | text | no | descripción |
| `telefono` | varchar | no | máx. 20; teléfono |
| `correo` | varchar | no | máx. 254; correo |
| `estado` | varchar | no | máx. 15; valores: pendiente_pago, activo, suspendido; por defecto `pendiente_pago`; estado |
| `foto_principal` | varchar | no | máx. 100; fotografía principal |
| `foto_alt` | varchar | no | máx. 140; descripción de la fotografía |

## `sucursal` · Sucursal

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `taller_id` | bigint | no | FK → `taller`; taller |
| `comuna_id` | bigint | no | FK → `comuna`; comuna |
| `direccion` | varchar | no | máx. 160; dirección |
| `latitud` | float | no | latitud |
| `longitud` | float | no | longitud |
| `telefono` | varchar | no | máx. 20; teléfono |
| `horario` | varchar | no | máx. 120; horario |
| `ubicacion_referencial` | bool | no | por defecto `False`; ubicación referencial |
| _especialidades_ | relación N:M | — | tabla intermedia `sucursal_especialidad` → `especialidad` |
| _tipos_vehiculo_ | relación N:M | — | tabla intermedia `sucursal_tipo_vehiculo` → `tipo_vehiculo` |
| _marcas_ | relación N:M | — | tabla intermedia `sucursal_marca` → `marca` |
| _restricción_ | — | — | `sucursal_latitud_valida` |
| _restricción_ | — | — | `sucursal_longitud_valida` |

## `foto_taller` · Foto de taller
Galería opcional del taller (además de la fotografía principal).

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `taller_id` | bigint | no | FK → `taller`; taller |
| `imagen` | varchar | no | máx. 100; imagen |
| `texto_alternativo` | varchar | no | máx. 140; texto alternativo |
| `orden` | smallint | no | por defecto `0`; orden |

## `servicio_taller` · Servicio del taller
Precio de referencia (mínimo y máximo, en CLP) que un taller publica para un servicio.

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `taller_id` | bigint | no | FK → `taller`; taller |
| `tipo_servicio_id` | bigint | no | FK → `tipo_servicio`; tipo servicio |
| `precio_min` | int | no | precio mínimo (CLP) |
| `precio_max` | int | no | precio máximo (CLP) |
| _restricción_ | — | — | `un_precio_por_servicio_y_taller` |
| _restricción_ | — | — | `precio_min_menor_o_igual` |

## `suscripcion` · Suscripción

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `taller_id` | bigint | no | FK → `taller`; taller |
| `fecha_inicio` | date | no | fecha inicio |
| `fecha_vencimiento` | date | no | fecha vencimiento |
| `estado` | varchar | no | máx. 10; valores: activa, cancelada, vencida; por defecto `activa`; estado |

## `recordatorio_suscripcion` · Recordatorio de suscripción
Registro de los recordatorios de vencimiento enviados por correo, para no repetirlos (core/recordatorios.py).

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `suscripcion_id` | bigint | no | FK → `suscripcion`; suscripcion |
| `hito` | varchar | no | máx. 10; valores: 7, 3, 1, vencida; hito |
| `vencimiento_avisado` | date | no | vencimiento avisado |
| `fecha_envio` | timestamp | no | fecha envio |
| _restricción_ | — | — | `recordatorio_unico` |

## `pago` · Pago

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `taller_id` | bigint | no | FK → `taller`; taller |
| `suscripcion_id` | bigint | sí | FK → `suscripcion`; suscripcion |
| `concepto` | varchar | no | máx. 12; valores: inscripcion, suscripcion; concepto |
| `monto_clp` | int | no | monto (CLP) |
| `estado` | varchar | no | máx. 10; valores: pendiente, aprobado, rechazado, anulado, expirado, error; estado |
| `medio` | varchar | no | máx. 10; valores: webpay, simulado; por defecto `webpay`; medio |
| `origen` | varchar | no | máx. 4; valores: web, app; por defecto `web`; origen |
| `orden_compra` | varchar | sí | único; máx. 26; orden de compra |
| `sesion` | varchar | no | máx. 61; sesión |
| `token` | varchar | sí | único; máx. 64; token |
| `url_webpay` | varchar | no | máx. 255; formulario de Webpay |
| `codigo_autorizacion` | varchar | no | máx. 6; código de autorización |
| `ultimos_digitos` | varchar | no | máx. 4; últimos 4 dígitos |
| `tipo_pago` | varchar | no | máx. 2; tipo de pago |
| `cuotas` | smallint | sí | cuotas |
| `codigo_respuesta` | smallint | sí | código de respuesta |
| `fecha_transaccion` | timestamp | sí | fecha de la transacción |
| `detalle` | varchar | no | máx. 200; detalle |
| `fecha` | timestamp | no | fecha |
| `actualizado` | timestamp | no | actualizado |

## `vehiculo` · Vehículo

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `usuario_id` | bigint | no | FK → `usuario`; usuario |
| `tipo_id` | bigint | no | FK → `tipo_vehiculo`; tipo de vehículo |
| `marca_id` | bigint | sí | FK → `marca`; marca |
| `modelo_id` | bigint | sí | FK → `modelo`; modelo |
| `marca_otra` | varchar | no | máx. 60; otra marca |
| `modelo_otro` | varchar | no | máx. 80; otro modelo |
| `por_revisar` | bool | no | por defecto `False`; por revisar |
| `anio` | smallint | no | año |
| `patente` | varchar | no | máx. 8; patente |
| `activo` | bool | no | por defecto `True`; activo |
| _restricción_ | — | — | `patente_unica_por_cliente` |

## `atencion` · Atención

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `vehiculo_id` | bigint | no | FK → `vehiculo`; vehiculo |
| `sucursal_id` | bigint | no | FK → `sucursal`; sucursal |
| `tipo_servicio_id` | bigint | no | FK → `tipo_servicio`; tipo servicio |
| `fecha` | date | no | fecha |
| `estado` | varchar | no | máx. 10; valores: pendiente, confirmada, rechazada; por defecto `pendiente`; estado |

## `evaluacion` · Evaluación

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `atencion_id` | bigint | no | FK → `atencion`; único; atencion |
| `orden_limpieza` | smallint | no | orden y limpieza |
| `seguridad` | smallint | no | seguridad |
| `atencion_cliente` | smallint | no | atención al cliente |
| `cuidado_vehiculo` | smallint | no | cuidado del vehículo |
| `comentario` | varchar | no | máx. 500; comentario |
| `estado` | varchar | no | máx. 10; valores: publicada, oculta; por defecto `publicada`; estado |
| `motivo_moderacion` | varchar | no | máx. 200; motivo de moderación |
| `fecha` | timestamp | no | fecha |
| _restricción_ | — | — | `notas_entre_1_y_5` |

## `reporte_evaluacion` · Reporte de evaluación

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `evaluacion_id` | bigint | no | FK → `evaluacion`; evaluacion |
| `usuario_id` | bigint | no | FK → `usuario`; usuario |
| `motivo` | varchar | no | máx. 200; motivo |
| `estado` | varchar | no | máx. 10; valores: pendiente, resuelto; por defecto `pendiente`; estado |
| `fecha` | timestamp | no | fecha |

## `auditoria_admin` · Registro de auditoría

| Campo | Tipo | Nulo | Restricciones / descripción |
|---|---|---|---|
| `id` | bigint | no | PK; ID |
| `admin_id` | bigint | no | FK → `usuario`; admin |
| `accion` | varchar | no | máx. 60; acción |
| `entidad` | varchar | no | máx. 40; entidad |
| `entidad_id` | bigint | no | entidad id |
| `fecha` | timestamp | no | fecha |
