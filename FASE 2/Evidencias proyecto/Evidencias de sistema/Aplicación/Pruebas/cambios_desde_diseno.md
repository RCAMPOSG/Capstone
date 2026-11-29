# Cambios entre el diseño de Fase 2 (octubre) y lo implementado (noviembre de 2026)

| Documento | Diseño v1.0 | Implementado | Motivo |
|---|---|---|---|
| ERS · alcance | App móvil nativa fuera de alcance; pagos simulados | App móvil (React Native + Expo) dentro de alcance; Webpay Plus en ambiente de integración | Decisión del equipo (13-11) y pedido de una pasarela real (20-11) |
| ERS · RF-02 | Marca y modelo como texto | Tipo → marca → modelo desde el catálogo del SII, con «Otro» por revisar; patente según el tipo (autos y motos) | Cobertura de motocicletas y datos limpios |
| ERS · RF-03/RF-05/RF-06 | Búsqueda por comuna o ubicación | Además: por región, tipo de vehículo y marca; talleres multimarca, exclusivos de una marca o solo motos; ubicación en vivo | Pedido del equipo (27-11) |
| ERS · RF-14 | Contratar, renovar y cancelar | Además: recordatorios a los 7, 3 y 1 día y al vencer (panel, app y correo) | Pedido del equipo (27-11) |
| ERS · RF-15 | Pasarela simulada | Webpay Plus (SDK oficial, integración); la simulada queda solo para pruebas | Pedido del equipo (20-11) |
| ERS · RNF | — | Validación de tipo de dato en todos los formularios (servidor y cliente) | Hallazgo en la revisión del 27-11 |
| Arquitectura | Aplicación web única | Servicio principal (Django) + servicio geográfico (FastAPI, con caché de 15 s) + web + app móvil | Separar el cálculo geográfico; respaldo si cae |
| Modelo de BD | 15 tablas | 24 tablas: nuevas `region`, `tipo_vehiculo`, `marca`, `modelo`, `marca_tipo_vehiculo`, `sucursal_tipo_vehiculo`, `sucursal_marca`, `foto_taller`, `recordatorio_suscripcion`, `auditoria_admin`; cambios en `comuna` (FK a región, CUT, latitud, longitud), `sucursal` (ubicación referencial), `vehiculo` (FK a tipo, marca y modelo; «otro»; por revisar), `pago` (campos de Webpay), `usuario` (teléfono) | Etapas 3 a 5 |
| Casos de uso | 21 | Se agregan: buscar por región/tipo/marca, seguir ubicación en vivo, pagar con Webpay (web y app), recibir recordatorio y renovar, revisar vehículos «Otro», gestionar fotos | Nuevas funciones |
| Diagrama de clases | — | `Region`, `TipoVehiculo`, `Marca`, `Modelo`, `FotoTaller`, `RecordatorioSuscripcion`; `Pago` con estados de Webpay | Nuevas tablas |
| Mockups | 7 pantallas sin mapa | Mapa enlazado a la lista, filtros de vehículo, resumen y comprobante de pago, recordatorio, autocompletado de marcas | Ver capturas en `capturas/` |
| Plan de pruebas | 34 casos | 50 casos (16 nuevos): pagos Webpay, motos, región, ubicación en vivo, recordatorios, validaciones, app móvil, respaldo y cobertura | Nuevas funciones |
