# Matriz de trazabilidad · APT

Historia de usuario → requerimiento → caso de prueba → cómo se verificó → estado. Generada el 28-11-2026 desde el plan de pruebas v2 (los casos marcados con ★ son nuevos respecto de la versión 1.0 de octubre).

| Caso | Origen | Requerimiento | Qué se prueba | Verificación | Estado |
|---|---|---|---|---|---|
| **RF-01 · Registro e inicio de sesión** | | | | | |
| CP-01-01 | HU-01 | RF-01 | Registrarse con un correo nuevo, datos válidos y rol Cliente. | CuentasTests.test_registro_crea_cuenta_e_inicia_sesion | Aprobado |
| CP-01-02 | HU-01 | RF-01 | Registrarse con un correo que ya existe. | CuentasTests.test_correo_repetido_no_crea_cuenta_duplicada; AuthApiTests (app) | Aprobado |
| CP-01-03 | HU-01 | RF-01 | Iniciar sesión como cliente, propietario y administrador. | CuentasTests.test_control_de_acceso_por_rol; AuthApiTests.test_la_misma_cuenta_sirve_en_web_y_movil | Aprobado |
| CP-01-04 | RNF-02 | RF-01 | Fallar la contraseña 5 veces seguidas. | SeguridadWebTests.test_bloqueo_tras_5_intentos_fallidos; AuthApiTests | Aprobado |
| CP-01-05 ★ | HU-01 | RF-01 | Registrarse con un nombre con números o símbolos, o un teléfono inválido. | ValidacionesTests (8 pruebas) | Aprobado |
| **RF-02 · Vehículos** | | | | | |
| CP-02-01 | HU-02 | RF-02 | Guardar un vehículo con año o patente inválidos. | VehiculosTests.test_anio_o_patente_invalidos_se_rechazan_con_el_formato | Aprobado |
| CP-02-02 ★ | HU-02 | RF-02 | Registrar una moto con patente de moto (AB123) y un auto con patente de moto. | VehiculosTests.test_la_patente_se_valida_segun_el_tipo_de_vehiculo | Aprobado |
| CP-02-03 ★ | HU-02 | RF-02 | Elegir tipo → marca → modelo escribiendo «chev»; registrar uno con «Otro». | CatalogoTests (3); VehiculosTests.test_modelo_de_otra_marca...; captura 10 | Aprobado |
| **RF-05 y RF-06 · Búsqueda y filtros** | | | | | |
| CP-05-01 | HU-03 | RF-05 | Buscar por comuna con radio de 5 km. | BusquedaTests.test_comuna_y_5_km_solo_cercanos_ordenados; pytest | Aprobado |
| CP-05-02 | HU-03 | RF-05 | Buscar en una zona sin talleres. | BusquedaApiTests.test_filtros_y_mensaje_sin_resultados; pytest | Aprobado |
| CP-05-03 ★ | HU-03 | RF-05 | Buscar en toda una región y luego en una comuna de otra región. | BusquedaApiTests.test_busqueda_por_region_tipo_y_marca | Aprobado |
| CP-05-04 ★ | HU-03 | RF-05 | Activar «Usar mi ubicación» y moverse más de 100 m. | Navegador automatizado con ubicación simulada (capturas 04 y 05) | Aprobado |
| CP-05-05 ★ | HU-03 | RF-05 | Detener el servicio geográfico y buscar. | BusquedaTests.test_respaldo...; pytest 503 | Aprobado |
| CP-06-01 | HU-03 | RF-06 | Filtrar por la especialidad Frenos. | BusquedaTests.test_filtros_combinados | Aprobado |
| CP-06-02 ★ | HU-03 | RF-06 | Filtrar por motos y por la marca Toyota. | CoberturaTests (5) | Aprobado |
| **RF-07, RF-08 y RF-12 · Ficha, comparación y precio promedio** | | | | | |
| CP-07-01 | HU-04 | RF-07 | Abrir la ficha de un taller. | FichaYComparacionTests.test_ficha_muestra_datos... | Aprobado |
| CP-08-01 | HU-04 | RF-08 | Seleccionar 3 talleres y comparar. | FichaYComparacionTests.test_comparar_hasta_3...; captura 08 | Aprobado |
| CP-08-02 | HU-04 | RF-08 | Intentar agregar un cuarto taller. | FichaYComparacionTests.test_comparar_hasta_3_y_no_admite_un_cuarto | Aprobado |
| CP-12-01 | HU-04 | RF-12 | Ver el precio promedio con 3 o más talleres de datos conocidos. | FichaYComparacionTests.test_precio_promedio_con_3_talleres... | Aprobado |
| CP-12-02 | HU-04 | RF-12 | Ver el precio promedio con solo 2 talleres. | FichaYComparacionTests.test_precio_promedio_con_3_talleres... | Aprobado |
| **RF-09 · Atenciones** | | | | | |
| CP-09-01 | HU-05 | RF-09 | El cliente declara una atención. | AtencionesYEvaluacionesWebTests.test_cliente_declara_y_queda_pendiente | Aprobado |
| CP-09-02 | HU-05 | RF-09 | El propietario confirma una atención pendiente. | AtencionesYEvaluacionesWebTests.test_no_se_evalua_sin_confirmacion... | Aprobado |
| CP-09-03 | HU-05 | RF-09 | El propietario rechaza una atención pendiente. | CasosDelPlanTests.test_cp_09_03... | Aprobado |
| **RF-10 y RF-11 · Evaluaciones y puntaje** | | | | | |
| CP-10-01 | HU-06 | RF-10 | Evaluar una atención confirmada con los 4 criterios. | VehiculosYAtencionesApiTests.test_flujo_declarar_confirmar_evaluar | Aprobado |
| CP-10-02 | HU-06 | RF-10 | Evaluar de nuevo una atención ya evaluada. | FichaYComparacionTests.test_una_sola_evaluacion_por_atencion | Aprobado |
| CP-10-03 | HU-06 | RF-10 | Evaluar una atención pendiente o rechazada. | test_no_se_evalua_sin_confirmacion...; test_cp_09_03 | Aprobado |
| CP-10-04 | HU-06 | RF-10 | Enviar una nota de 0 o de 6. | FichaYComparacionTests.test_notas_fuera_de_1_a_5... | Aprobado |
| CP-11-01 | HU-06 | RF-11 | Evaluar con notas 5, 4, 5 y 4. | FichaYComparacionTests.test_puntaje_global_es_promedio_simple... | Aprobado |
| **RF-03 y RF-04 · Perfil, sucursales y servicios** | | | | | |
| CP-03-01 | HU-07 | RF-03 | Eliminar la única sucursal. | PanelPropietarioWebTests.test_no_se_elimina_la_unica_sucursal | Aprobado |
| CP-03-02 ★ | HU-07 | RF-03 | Marcar tipos de vehículo y «solo estas marcas» (varias) en una sucursal. | MarcasDeLaSucursalTests (2); captura 14 | Aprobado |
| CP-04-01 | HU-07 | RF-04 | Guardar un servicio con precio mínimo mayor al máximo. | FichaYComparacionTests.test_precio_min_no_puede_superar_al_max | Aprobado |
| **RF-13 a RF-15 · Inscripción, suscripción y pagos (Webpay Plus)** | | | | | |
| CP-13-01 | HU-08 | RF-13 | Pagar la inscripción con la VISA de prueba. | PagosWebpayTests.test_pago_aprobado...; pago real en integración 27-11 | Aprobado |
| CP-13-02 | HU-08 | RF-13 | Pagar la inscripción con la Mastercard de prueba. | PagosWebpayTests.test_pago_rechazado...; pago real en integración 27-11 | Aprobado |
| CP-13-03 ★ | HU-08 | RF-15 | Anular en Webpay o dejar que se agote el tiempo. | PagosWebpayTests (anulación, tiempo agotado); ResumenYResultadoTests | Aprobado |
| CP-13-04 ★ | HU-08 | RF-15 | Recargar la página de retorno o alterar el monto. | PagosWebpayTests.test_un_token_no_se_confirma_dos_veces; ...monto_o_la_orden... | Aprobado |
| CP-14-01 | HU-08 | RF-14 | Contratar la suscripción con pago aprobado. | PagosWebpayTests.test_suscripcion_exige_inscripcion_y_luego_suma_30_dias | Aprobado |
| CP-14-02 | HU-08 | RF-14 | Pasan los 30 días de una suscripción. | BusquedaTests.test_suscripcion_vencida_pierde_el_destacado... | Aprobado |
| CP-14-03 ★ | HU-08 | RF-14 | La suscripción vence en 7, 3 y 1 día, y vence. | RecordatoriosTests (8); captura 13 | Aprobado |
| CP-15-01 ★ | HU-08 | RF-15 | Ver el comprobante de un pago. | ResumenYResultadoTests; PermisosPagosTests | Aprobado |
| **RF-16 y RF-17 · Administración** | | | | | |
| CP-16-01 | HU-09 | RF-16 | Ocultar una evaluación reportada. | FichaYComparacionTests.test_evaluacion_oculta...; test_reportar_evaluacion_y_moderarla | Aprobado |
| CP-16-02 | HU-09 | RF-16 | Suspender un taller. | CasosDelPlanTests.test_cp_16_02... | Aprobado |
| CP-17-01 | HU-10 | RF-17 | Cambiar el periodo en los indicadores. | CasosDelPlanTests.test_cp_17_01... | Aprobado |
| **App móvil e integración** | | | | | |
| CP-MOV-01 ★ | HU-03 | RF-05 | Lo creado o pagado en la web aparece igual en la API de la app, y al revés. | IntegracionWebMovilTests (4) | Aprobado |
| CP-MOV-02 ★ | HU-03/08 | RF-05, RF-13 | Usar la app en un teléfono con Expo Go: buscar en vivo y pagar. | Compila (tsc); falta probar en un teléfono real | Pendiente |
| **Requerimientos no funcionales** | | | | | |
| CP-RNF-01 | RNF-01 | — | Buscar con 500 talleres y 5.000 evaluaciones, 50 usuarios a la vez. | generar_carga + script de carga: p95 1,79 s, 0 errores (gunicorn) | Aprobado |
| CP-RNF-02 | RNF-02 | — | Inyección SQL y script en búsqueda y comentarios; revisar claves. | 400/422 ante inyección; PBKDF2; HTTPS depende de producción | Aprobado con observación |
| CP-RNF-03 | RNF-03 | — | 5 o más personas buscan un taller de frenos y abren su ficha. | Requiere personas reales | Pendiente |
| CP-RNF-04 | RNF-04 | — | Vistas a 360 px y en navegadores definidos; WCAG 2.1 AA. | Chromium: 0 infracciones axe-core, sin desborde; faltan Firefox, Edge y Safari | Aprobado con observación |
| CP-RNF-05 ★ | RNF-05 | — | Respaldar y restaurar la base. | pg_dump / pg_restore: conteos idénticos | Aprobado |
| CP-RNF-06 ★ | RNF-06 | — | Medir la cobertura de las pruebas automatizadas. | coverage: 94 % lógica de negocio, 93 % total | Aprobado |
