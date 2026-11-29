# Informe de pruebas · APT

**Fecha de ejecución:** 28-11-2026 · **Versión:** v6 (etapa 5 completa) · **Ejecutó:** equipo APT

## 1. Pruebas automatizadas

| Parte | Comando | Resultado |
|---|---|---|
| Servicio principal (Django + DRF) | `cd backend` → `python manage.py test` | **148 de 148 aprobadas**, en PostgreSQL 16 y en SQLite |
| Servicio geográfico (FastAPI) | `cd servicio_geo` → `python -m pytest` | **25 de 25 aprobadas** |
| App móvil (Expo + TypeScript) | `cd movil` → `npx tsc --noEmit` | Sin errores de tipos |
| **Total** | | **173 pruebas, 0 fallidas** |

Salidas completas: `salida_pruebas_backend.txt`, `salida_pruebas_servicio_geo.txt` y `salida_tsc_movil.txt`.

**Cobertura (RNF-06, meta ≥ 60 %):**
- 93 % del código del servicio principal (`coverage run`, sin migraciones, pruebas ni scripts de datos);
- 94 % de la lógica de negocio (`servicios`, `pagos`, `recordatorios`, `validadores`, `vehiculos`, `filtros` y
  `models`).

El detalle está en `cobertura_backend.txt`.

## 2. Pruebas no funcionales

### RNF-01 · Rendimiento: aprobada

**Datos:** base PostgreSQL con 521 talleres y 5.053 evaluaciones. Se generaron con
`python manage.py generar_carga` en una base aparte, no en la de demostración.

**Carga:** 50 usuarios concurrentes, 20 búsquedas cada uno (1.000 en total). Cada búsqueda llevaba filtros
aleatorios de ubicación, radio, especialidad, valoración y orden.

| Ruta | Servidor | p50 | p95 | Máx. | Errores |
|---|---|---|---|---|---|
| Servicio geográfico (lo que usan la web y la app) | uvicorn con 2 procesos + Django con gunicorn de 4 procesos | 0,05 s | **1,79 s** | 2,68 s | 0 |
| Respaldo en Django (`/api/sucursales/`) | gunicorn con 4 procesos | 1,57 s | **1,78 s** | 2,18 s | 0 |

Las dos rutas cumplen la meta de que el 95 % de las respuestas tarde 2 s o menos. Se midió en un equipo de 2 núcleos.

**Hallazgos de esta prueba** (todos corregidos y cubiertos con pruebas nuevas):
1. **El servicio geográfico reenviaba la valoración mínima como «4.0» y Django esperaba «4».** Django respondía 400,
   por lo que filtrar por valoración caía siempre al respaldo.
2. **El servicio geográfico pedía la lista completa a Django en cada búsqueda.** Se agregó una caché de 15 s por
   combinación de filtros (`APT_GEO_CACHE_S`).
3. **Con el servidor de desarrollo (`runserver`), el p95 llegó a 3,9 s.** Para producción se usa gunicorn
   (agregado a `requirements.txt`).
4. **El límite de 120 búsquedas por minuto por IP rechazaba la carga simulada, que sale de una sola IP.** Se volvió
   configurable (`APT_LIMITE_ANONIMO`) solo para la prueba.

### RNF-02 · Seguridad: aprobada con observación
- Claves guardadas con hash PBKDF2-SHA256 de 1.000.000 iteraciones (verificado en la tabla `usuario`).
- Bloqueo de 15 minutos tras 5 intentos fallidos (prueba automatizada).
- Las inyecciones en la búsqueda se rechazan sin llegar a la base de datos:
  - `especialidad=1 OR 1=1` responde 400 en la API y 422 en el servicio geográfico;
  - `comuna=1;DROP TABLE usuario` responde 400.
- Los textos con HTML o script se rechazan en el servidor: comentarios, reportes, descripciones y nombres.
- Encabezados presentes: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`,
  `Cross-Origin-Opener-Policy` y protección CSRF.
- **Observación:** HTTPS depende del servidor de producción. En desarrollo se usa HTTP local.

### RNF-04 · Accesibilidad y compatibilidad: aprobada en Chromium
- Se revisaron 5 vistas a **360 px** de ancho: inicio, búsqueda, ficha, registro e ingreso. Ninguna tiene desborde
  horizontal.
- La revisión automática con **axe-core 4.10** (reglas WCAG 2.1 A y AA) encontró **0 infracciones** en las 5 vistas.
- Capturas en `capturas/360px/`.
- **Pendiente:** revisión manual en Firefox, Edge y Safari.

### RNF-05 · Datos: aprobada
- Respaldo con `pg_dump -Fc` y restauración en una base nueva con `pg_restore`.
- Los conteos coinciden en las 7 tablas revisadas: 21 talleres, 22 sucursales, 53 evaluaciones, 25 pagos,
  28 usuarios, 346 comunas y 2.773 modelos.

### RNF-03 · Usabilidad: pendiente
Requiere 5 o más personas reales: encontrar un taller de frenos cercano y abrir su ficha en 2 minutos o menos, sin
ayuda. Queda a cargo de Álvaro Calquín.

## 3. Pagos reales en el ambiente de integración de Transbank

- **27-11-2026:** se hicieron pagos reales contra Webpay Plus en integración: uno rechazado (Mastercard de prueba) y
  uno aprobado (VISA de prueba). El equipo verificó en el navegador la inscripción y la suscripción.
- **Pasos para repetirlo:** `docs/PRUEBA_MANUAL.md`.
- **Respuestas de Transbank simuladas:** las pruebas automatizadas reproducen los flujos de pago aprobado,
  rechazado, anulado, tiempo agotado, token repetido, monto alterado y caída de la conexión.

## 4. Lo que no se pudo probar
- **App móvil en un teléfono real:** compila (`tsc`) y sus pruebas de integración con la API pasan, pero falta
  probarla en Expo Go o en un APK.
- **Docker Compose:** está escrito, pero no se ha probado en un equipo con Docker.
- **Correo real (SMTP):** está configurado por variables de entorno. En desarrollo los correos se muestran en la
  consola.
