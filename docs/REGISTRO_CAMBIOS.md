# Registro de Cambios, Desviaciones y Decisiones Técnicas

Este documento registra cualquier ajuste, desviación respecto a la documentación inicial (`docs/PRD.md`, `docs/ARQUITECTURA.md`, `docs/REGLAS_DE_NEGOCIO.md`), cambio arquitectónico o corrección de pantallas realizada durante la construcción de **AgroHydro 3D**.

---

## [Fase 1] — Cimientos GIS, Backend FastAPI y Frontend Next.js (2026-12-05)

### 1. Ajustes al Modelo de Datos (`docs/ARQUITECTURA.md` §7)
- **`soil_cover_zones.hydrologic_condition`:** Se agregó la columna `hydrologic_condition` (`BUENA | MALA`) en el modelo `SoilCoverZone` y su migración inicial (`0001_initial_phase1.py`).
  - *Motivo:* El diagrama ER de `ARQUITECTURA.md` omitía este campo, pero la regla `RN-AGR-03` de `REGLAS_DE_NEGOCIO.md` lo exige para determinar el $CN_{II}$ base en la tabla USDA-NRCS TR-55.
- **`audit_logs`:** Se formalizó la tabla `audit_logs` (`user_id`, `action`, `resource_type`, `resource_id`, `details`, `created_at`) en `auth_users/models.py`.
  - *Motivo:* Requerida por `RF-11` y `ARQUITECTURA.md` §4 (`auth_users`: "auditoría de accesos").

### 2. Ajustes de Reglas de Acceso (`ParcelScopeGuard`)
- **Acceso automático para `AGRO_TECH` al crear parcela:** Al ejecutar `POST /api/v1/parcels`, si el creador tiene rol `AGRO_TECH`, se inserta automáticamente su registro en `parcel_access`.
  - *Motivo:* Evitar que un Técnico Agrícola quede bloqueado por `ParcelScopeGuard` inmediatamente después de crear una parcela nueva sin intervención previa de un `ADMIN`.

### 3. Infraestructura y Configuración
- **Puertos y variables:** Se expuso `TiTiler` en el puerto `8081` del host (`8000` interno) para evitar colisión con el backend FastAPI (`8000`), y se añadió `DATABASE_URL_SYNC` para migraciones con `Alembic`.
- **Imagen de MinIO en `docker-compose.yml`:** Se cambió `minio/minio:latest` a `elestio/minio:latest` debido a que los registros `docker.io/minio/minio` y `quay.io/minio/minio` no están disponibles públicamente sin autenticación.

---

## [Fase 2 y Conexión Frontend] — Motor Topográfico y Visor 3D (2026-12-05)

### 1. Dibujo de Polígonos en Visor 2D (`MapViewer2D.tsx`)
- **Dibujo nativo con eventos `MapLibre` en lugar de `TerraDraw`:** Se implementó el trazado interactivo de vértices y cierre de polígonos directamente sobre capas GeoJSON (`draft-source`) de `MapLibre GL JS` para evitar conflictos de dependencias *peer* con `React 19` y mantener el visor ligero.

### 2. Visor Topográfico 3D (`Terrain3DViewer.tsx`)
- **Three.js directo en lugar de `@react-three/fiber`:** Se utilizó `three` + `OrbitControls` directamente dentro de un componente cliente de React para garantizar compatibilidad inmediata con `React 19` y `Next.js 15`, manteniendo el control de exageración vertical (`1.0x–5.0x`, `RN-DEM-05`), iluminación direccional (*hillshading*) y cambio de capas (Elevación, Pendiente, Acumulación D8 y Depresiones).

### 3. Persistencia de Grilla 3D en `terrain_models` (`0002_phase2_terrain_dem.py`)
- **`heightmap_cache` (JSONB) y `warnings` (JSONB):** Se añadieron estas columnas a `terrain_models` además de las claves S3 (`*_s3_key`) especificadas en `ARQUITECTURA.md` §7, permitiendo entrega inmediata del heightmap al visor 3D y almacenamiento de advertencias (`RN-DEM-01`) mientras se habilita el pipeline completo de exportación COG/MinIO.
- **Relieve sintético demostrativo (`generate_synthetic_if_empty`):** En `POST /api/v1/parcels/{id}/terrain-models` se habilitó la opción de generar una nube sintética de 25 puntos cuando la parcela aún no tiene puntos GPS cargados, facilitando pruebas visuales 3D inmediatas.
- **Correo semilla `ADMIN` (`seed_admin.py` y `AuthModal.tsx`):** Se cambió el correo por defecto de `admin@agrohydro.local` a `admin@agrohydro.org` porque `email-validator` (Pydantic `EmailStr`) rechaza el TLD reservado `.local`.

---

## [Fase 3] — Motor Hidrológico, Precipitación y Riesgo (2026-12-05)

### 1. Modelo `simulations` (`0003_phase3_hydrology_risk.py`)
- **`origin_tag` y `simulation_grids_cache` (JSONB):** Se añadió `origin_tag` (`RESULTADO ESTIMADO (MODELO MATEMÁTICO)`) para cumplir `RN-TRA-01` en base de datos y API, y `simulation_grids_cache` para servir las grillas de escurrimiento (`runoff_mm`), inundación (`flood_isi`) y erosión (`erosion_ies`) directamente al visor 3D mientras se integra el pipeline completo de COG/TiTiler.
- **Parámetros edáficos de respaldo:** Si una parcela aún no tiene zonas registradas en `soil_cover_zones`, `POST /api/v1/simulations` utiliza valores agrícolas de referencia (`HSG B`, $CN_{II}=78$, $C=0.45$) e incluye una advertencia explícita en `model_warnings`.
- **Volumen aislado `/app/.next` en `docker-compose.yml`:** Se añadió `/app/.next` como volumen anónimo en el servicio `frontend` para evitar colisiones de `ENOENT` entre el servidor `next dev` dentro de Docker (Linux) y compilaciones `npm run build` ejecutadas en el host (Windows).
- **`suppressHydrationWarning` en `layout.tsx`:** Se agregó `suppressHydrationWarning` en la etiqueta `<html>` para evitar falsos errores de hidratación provocados por extensiones del navegador que inyectan atributos en el DOM raíz (ej. `data-scribe-recorder-ready`).
- **Sincronización inicial de parcelas en `MapViewer2D.tsx`:** Se corrigió la condición de carrera donde `useEffect` salía temprano si `map.isStyleLoaded()` aún era `false` al montar el mapa; ahora `syncParcelsOnMap(map)` se invoca también en `style.load` y `load`, se fijó el contenedor con `absolute inset-0` y `map.resize()` para garantizar dimensiones reales del canvas sin esperar la descarga de teselas externas.

---

## [Fase 4] — Comparador Multi-Escenario y Reportes PDF/Excel (2026-12-05)

### 1. Motor de Reportes PDF (`fpdf2` en lugar de `WeasyPrint`)
- **Selección de `fpdf2`:** Se utilizó `fpdf2` + `OpenPyXL` en `report_generator.py` en lugar de `WeasyPrint`, evitando instalar librerías nativas de `Cairo/Pango/GTK` en la imagen `python:3.12-slim` y manteniendo generación síncrona/inmediata de `.pdf` y `.xlsx` descargables directamente desde `POST /api/v1/simulations/{id}/reports`.

---

## [Fase 5] — Ingesta Masiva, Agronomía Completa y Estaciones Pluviales (2026-12-05)

### 1. Endpoints y Parsers Agregados
- **Parcelas (`parcels_agro`):** Búsqueda `GET /api/v1/parcels?q=`, edición/eliminación `PATCH`/`DELETE /api/v1/parcels/{id}`, carga masiva `POST /api/v1/parcels/{id}/points/import-file` (`.csv`, `.xlsx`, `.geojson`), listado de puntos `GET /api/v1/parcels/{id}/points`, lectura de unidades edáficas `GET /api/v1/parcels/{id}/land-units` y catálogo TR-55 `GET /api/v1/parcels/agronomy/cn-catalog`.
- **Precipitación (`rainfall`):** Estaciones `POST/GET /api/v1/rainfall/stations` e importación masiva con detección de duplicados `POST /api/v1/rainfall/import`.
- **Validación espacial de puntos en `terrain_engine.py`:** Se agregó verificación de que los puntos GPS importados se encuentren dentro de la parcela (o a ≤ 500 m) antes de interpolar con `IDW`/`TIN`, evitando generar DEMs planos cuando se cargan puntos de otra ubicación geográfica.

---

## [Fase 6] — Pipeline Raster GeoTIFF/COG, MinIO/TiTiler y Workers Celery + SSE (2026-12-05)

### 1. Procesamiento Asíncrono y Almacenamiento
- **Servicio `worker` (`Celery` + `Redis`):** Añadido en `docker-compose.yml` para ejecutar `terrain_dem.process_geotiff` en segundo plano y emitir progreso porcentual vía `GET /api/v1/jobs/{job_id}/events` (`SSE`, `RNF-03`).
- **GeoTIFF / COG / TiTiler:** Implementada ingesta de `.tif` con recorte en UTM y buffer de `200 m` (`RN-DEM-02`), exportación a `COG` en `MinIO` (`agrohydro-rasters`), extracción vectorial de cauces `D8` (`GET /api/v1/parcels/{id}/drainage-network`) y proxy autenticado `GET /api/v1/tiles/cog/{terrain_model_id}/{layer}/{z}/{x}/{y}.png` hacia `TiTiler`.
- **Frontend:** Barra de búsqueda, eliminación de parcelas, visualización de puntos GPS en `MapViewer2D`, panel `AgronomyAndPointsPanel` (subida de archivos, edición de suelo/cultivo/prácticas y listado de snapshots) e importador CSV/Excel de lluvias en `SimulationPanel`.

---

## [Ajuste UI] — Ingreso Manual de Coordenadas en Parcelas y Puntos GPS (2026-12-05)

### 1. Cumplimiento `RF-01.1`, `RF-01.2` y `RF-01.5`
- **`frontend/src/components/CreateParcelPanel.tsx`:** Se agregó selector de modo `"Mapa"` vs `"Coordenadas"` para permitir registrar una parcela escribiendo o pegando pares `lat, lon` (un vértice por línea, mínimo 3 vértices, con validación de rangos geográficos `lat ∈ [-90, 90]`, `lon ∈ [-180, 180]`) además del trazo interactivo sobre el mapa 2D.
- **`frontend/src/components/AgronomyAndPointsPanel.tsx` y `frontend/src/lib/api.ts`:** Se agregó `importManualElevationPoints` (`POST /api/v1/parcels/{id}/points/import`) y un formulario manual de puntos GPS (`Lat`, `Lon`, `Cota (m)`) dentro de la sección `Puntos GPS` como complemento a la carga masiva `.csv`/`.xlsx`/`.geojson`.

---

## [Mejora Visual] — Leyenda Dinámica 3D e Infografía Hidrológica (2026-12-05)

### 1. Lectura de Colores y Gráficas
- **`frontend/src/components/Terrain3DViewer.tsx`:** Se normalizó la capa `Escurrimiento SCS-CN` contra el rango `[min, max]` real de la parcela con gradiente continuo y se añadió una **barra de leyenda dinámica** en la esquina inferior derecha que explica el significado de cada color y muestra sus valores reales según la capa activa (`Elevación`, `Pendiente`, `Flujo D8`, `Sumideros`, `Escurrimiento`, `Inundación`, `Erosión`).
- **`frontend/src/components/CompareAndReportsPanel.tsx`:** Se agregó la sección **Infografía Hidrológica Rápida** con barra proporcional de balance hídrico (`Escurrimiento` vs `Infiltración`), barras apiladas tipo semáforo para distribución de riesgo (`Inundación` y `Erosión`) y barras comparativas en la matriz diferencial.

---

## [Fase 7] — Visor 2D Cartográfico, Curvas/Flujo 3D, Apache ECharts y Split-View (2026-12-05)

### 1. Visor 2D Avanzado (`MapViewer2D.tsx`)
- Selector de mapa base (**Mapa OSM**, **Satelital Esri**, **Topográfico OpenTopoMap**), control de opacidad de superposición, brújula norte, **inspector bajo cursor (`RF-07.5`)** con coordenadas + elevación/pendiente/Q/ISI en vivo y botón **Lámina PNG (`RF-07.10`)** con título, centro geográfico, norte y sello `RESULTADO ESTIMADO (RN-TRA-01)`.

### 2. Visor 3D Completo (`Terrain3DViewer.tsx`)
- **Curvas de nivel proyectadas (`RF-02.6`)** sobre el plano basal mediante interpolación por isolíneas y **rutas de flujo D8 en 3D (`RF-05.10`)** con desplazamiento $+\epsilon$ y controles de visibilidad (`Curvas`, `Flujo 3D`).

### 3. Gráficas Científicas (`Apache ECharts`), Comparador *Split-View* y Reportes PDF (`RF-04.10`, `RF-09.7`, `RF-10.7`)
- **`frontend/src/components/HydroChartsAndSplitView.tsx` y `page.tsx`:** Pestaña **Gráficas & Split** con Hietograma + Balance Hídrico, Hidrograma Triangular SCS, comparativa multi-escenario en `Apache ECharts` y comparador *Split-View* lado a lado con cálculo $\Delta$.
- **`backend/src/modules/scenarios_reports/report_generator.py`:** Gráficas vectoriales nativas en `PDF` (barra proporcional de balance hídrico y barras semáforo de inundación/erosión).

---

## [Fase 8] — Consola ADMIN, RBAC Completo, Auditoría y Respaldos (2026-12-05)

### 1. Autenticación, RBAC y Respaldos en Backend (`auth_users`)
- **Flujo de sesión y contraseña (`RF-11.1`):** `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout` y `POST /api/v1/auth/change-password` con registro en `audit_logs`.
- **Gestión de usuarios, accesos y bitácora (`RF-11.2` – `RF-11.5`):** `GET /api/v1/users`, `PATCH /api/v1/users/{id}`, `DELETE /api/v1/users/{id}/parcels/{parcel_id}` y `GET /api/v1/audit-logs` protegidos para rol `ADMIN`.
- **Respaldos en MinIO (`RF-11.7`):** `GET /api/v1/admin/backups/status` y `POST /api/v1/admin/backups/trigger` generando snapshots en el bucket `agrohydro-backups`.

### 2. Consola de Administración en Frontend
- **`frontend/src/components/AdminConsoleModal.tsx` y `page.tsx`:** Botones **Admin** (solo `ADMIN`) y **Clave** (todos los usuarios) para gestión de usuarios, asignación de parcelas, visor de auditoría, disparo de respaldos y cambio de contraseña.

---

## [Cierre de Brechas] — Cumplimiento Total RF-01 a RF-11 (2026-12-05)

- **`RF-02.8` (Pendientes `% / °`):** Selector de unidad porcentaje/grados en `Terrain3DViewer.tsx` con conversión trigonométrica $\arctan(\%/100)$.
- **`RF-04.4` / `RF-04.10` (Fechas y filtro pluvial):** Filtros `year`, `month`, `day` en `GET /api/v1/rainfall/events` y selector de fecha + consulta por año/mes en `SimulationPanel.tsx`.
- **`RF-05.7` / `RF-05.8` (Puntos de concentración):** Extracción de hasta 5 nodos `pour_point` en `drainage.py` y marcadores dedicados en `MapViewer2D.tsx`.
- **`RF-08.6` / `RF-08.9` (Umbrales configurables y parcelas vecinas):** Parámetro `risk_thresholds` en `SimulationCreateRequest` / `hydro_engine.py` y detección PostGIS `ST_DWithin(..., 200 m)` de parcelas vecinas en `hydrology/router.py`.
- **`RF-11.7` (Respaldo periódico):** Servicio `backup_cron` en `docker-compose.yml` con `pg_dump` diario y retención de 30 días en volumen `backups_data`.
- **UI Limpia y Glosario (`frontend`):** Se eliminaron las etiquetas `(Fase 3)` / `(Fase 4)` en paneles y se agregó `GlossaryModal.tsx` accesible desde el encabezado (`Glosario`) para consultar todas las abreviaciones y términos técnicos (`DEM`, `COG`, `SCS-CN`, `AMC`, `TWI`, `SPI`, `RUSLE`, `HSG`, `TR-55`, etc.).
