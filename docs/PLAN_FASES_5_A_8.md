# Plan de Diseño: Fases 5 a 8 (Cobertura Total de Requerimientos `RF-01` – `RF-11` y `RNF`)

Este documento diseña las fases complementarias para llevar el MVP funcional actual (Fases 1–4) al **100% de cobertura** de los requerimientos funcionales (`RF-01` a `RF-11`), reglas de negocio (`RN-*`) y requerimientos no funcionales (`RNF-01` a `RNF-05`) definidos en [`docs/PRD.md`](./PRD.md), [`docs/ARQUITECTURA.md`](./ARQUITECTURA.md) y [`docs/REGLAS_DE_NEGOCIO.md`](./REGLAS_DE_NEGOCIO.md).

---

## Matriz de Brechas Actuales vs. Fases Propuestas

| Fase | Nombre | Requerimientos Cubiertos |
| :--- | :--- | :--- |
| **Fase 5** | **Ingesta Masiva, Agronomía Completa y Estaciones Pluviales** | `RF-01.1–01.5`, `RF-03.1–03.10`, `RF-04.5–04.11` |
| **Fase 6** | **Pipeline Raster GeoTIFF/COG, MinIO/TiTiler y Workers Celery + SSE** | `RF-02.1–02.2`, `RF-05.3–05.10`, `RF-07.1–07.10`, `RF-08.5–08.10`, `RNF-02`, `RNF-03` |
| **Fase 7** | **Visor Dual Sincronizado, ECharts, Curvas de Nivel 3D y Cartografía Exportable** | `RF-02.6–02.10`, `RF-07.5`, `RF-07.10`, `RF-09.4–09.9`, `RF-10.7` |
| **Fase 8** | **Administración RBAC, Auditoría, Respaldos Automatizados y Hardening TLS** | `RF-11.1–11.7`, `RNF-04`, `RNF-05` |

---

## Fase 5: Ingesta Masiva, Agronomía Completa y Estaciones Pluviales

### Objetivo
Completar toda la captura e importación de datos de campo (puntos topográficos, zonificación edáfica/cultivos, estaciones meteorológicas y series históricas de lluvia) tanto en API como en pantallas dedicadas del frontend.

### Alcance Técnico
1. **Importación Masiva de Coordenadas Topográficas (`RF-01.3`, `RF-01.4`):**
   - Backend: Extender `POST /api/v1/parcels/{id}/points/import` para aceptar archivos multiparte (`CSV`, `.xlsx`, `GeoJSON`, `KML`, `Shapefile .zip`) usando `GeoPandas` / `Pandas` + validación `RN-GEO-01`.
   - Frontend: Modal/pestaña de carga de puntos con previsualización en tabla, reporte de filas rechazadas y capa de puntos (`circle` layer) en `MapViewer2D`.
2. **Edición de Polígonos y Búsqueda Espacial (`RF-01.5`, `RF-01.9`):**
   - Backend: `PATCH /api/v1/parcels/{id}` (recalculando área/perímetro UTM y validando `RN-GEO-02`) y `DELETE /api/v1/parcels/{id}`; filtros de búsqueda por nombre/código/productor en `GET /api/v1/parcels?q=...`.
   - Frontend: Barra de búsqueda en sidebar y edición/eliminación de vértices en `MapViewer2D`.
3. **Gestión Edáfica, Cultivos y Versionado Histórico (`RF-03.1` – `RF-03.10`):**
   - Backend: `GET /api/v1/parcels/{id}/land-units` y catálogo `GET /api/v1/agronomy/cn-catalog` (`RN-AGR-02` y `RN-AGR-03`). Validación de cobertura del 100% sin solapamientos (`RN-AGR-01`).
   - Frontend: Panel **Suelo y Cultivo** para definir textura, `HSG` (`A/B/C/D`), infiltración ($f_c$), cultivo, cobertura vegetal (%), práctica (`SURCO_RECTO`, `CONTORNO`, `TERRAZAS`, `LABRANZA_CONSERVACION`), cálculo automático de $CN_{II}$ y visor de historial inmutable `PARCEL_SNAPSHOTS`.
4. **Estaciones Meteorológicas e Ingesta Histórica de Lluvias (`RF-04.5` – `RF-04.11`):**
   - Backend: `POST/GET /api/v1/weather-stations` (con asociación espacial por cercanía a parcelas), `POST /api/v1/rainfall/import` (`CSV/XLSX` con detección de duplicados) y filtro `GET /api/v1/rainfall/events?station_id=&from=&to=`.
   - Frontend: Selector de estación meteorológica, importador CSV/Excel y cálculo automático de lluvia antecedente de 5 días ($P_5$) para sugerir `AMC` (`RN-PLU-02`).

---

## Fase 6: Pipeline Raster GeoTIFF/COG, MinIO/TiTiler y Workers Celery + SSE

### Objetivo
Habilitar el procesamiento geoespacial pesado de forma asíncrona no bloqueante (`RNF-03`), ingesta de DEM GeoTIFF de hasta 500 MB (`RNF-02`), almacenamiento en `MinIO (S3)` como `Cloud-Optimized GeoTIFF (COG)` y entrega de teselas dinámicas mediante `TiTiler`.

### Alcance Técnico
1. **Workers Asíncronos (`Celery` + `Redis` + `SSE`) (`RNF-03`):**
   - Nuevo servicio `worker` en `docker-compose.yml` ejecutando tareas pesadas (`process_terrain_dem`, `run_hydro_simulation`, `build_heavy_report`).
   - Endpoint `GET /api/v1/jobs/{job_id}/events` con `Server-Sent Events (SSE)` emitiendo progreso porcentual (`0% -> 100%`) y estado (`PENDING | PROCESSING | READY | FAILED`) consumido por barras de progreso en el frontend.
2. **Ingesta GeoTIFF y Buffer Hidrológico Vecino (`RF-02.1`, `RF-02.2`, `RN-DEM-02`, `RNF-02`):**
   - Subida multiparte presigned/directa a `MinIO` (`agrohydro-rasters`), validación `ST_Covers(dem_envelope, parcel_geom)` y conservación de buffer de hasta `200 m` para detectar **aportes externos de terrenos vecinos (`RF-08.9`, `RN-RSK-04`)**.
3. **Motor Hidrológico Avanzado (`D-Infinity`, Cauces Vectoriales y Umbrales Editables):**
   - Integración de `WhiteboxTools` / `pysheds` para `D-Infinity` (área específica de captación $a$ para `TWI` y `SPI`), extracción de red vectorial de cauces (`DRAINAGE_NETWORKS` en PostGIS, `RN-HID-04`), nodos de convergencia (`RF-05.7`) y puntos de ingreso/salida en linderos (`RF-05.8`, `RF-08.9`).
   - Endpoint `PATCH /api/v1/simulations/{id}/thresholds` o parámetros en `POST /api/v1/simulations` para que el Analista edite los 5 umbrales de susceptibilidad (`RF-08.6`).
4. **Conversión `COG` y Proxy Autenticado `TiTiler` (`RF-07.1` – `RF-07.8`):**
   - Exportación de todos los rasters (DEM, pendiente grados/%, dirección, acumulación, escurrimiento, TWI/ISI, SPI/RUSLE) a `COG` en `MinIO`.
   - Endpoint autenticado `GET /api/v1/tiles/cog/{layer_id}/{z}/{x}/{y}.png` validando JWT + `ParcelScopeGuard` antes de proxear a `TiTiler` con rampa de color y rango min/max.

---

## Fase 7: Visor Dual Sincronizado, ECharts, Curvas de Nivel 3D y Cartografía

### Objetivo
Completar todas las capacidades analíticas y visuales de primer nivel en el navegador: gráficas científicas (`Apache ECharts`), inspección de valor por coordenada, curvas de nivel y vectores animados en 3D, comparador *split-view* sincronizado y exportación cartográfica.

### Alcance Técnico
1. **Visor 2D Avanzado (`MapViewer2D`):**
   - Selector de capa base (Satelital / Topográfica / OSM), control de opacidad de capas raster `TiTiler`, leyenda numérica semántica e **inspector de valor exacto al pasar el cursor** (`RF-07.5` usando endpoint `/point` de `TiTiler` o grilla).
   - Capa vectorial de **cauces naturales y rutas de escurrimiento** con grosor proporcional al flujo acumulado y animación de dirección (`RF-05.9`).
   - Exportación de lámina cartográfica `PNG`/`PDF` con norte geográfico, escala gráfica, coordenadas y sello `RESULTADO ESTIMADO` (`RF-07.10`).
2. **Visor 3D Completo (`Terrain3DViewer`):**
   - Plano basal inferior con **curvas de nivel proyectadas** (`RF-02.6`) y ejes graduados con cotas máxima/mínima (`RF-02.7`).
   - Polilíneas 3D de rutas de escurrimiento sobre la malla con desplazamiento $+\epsilon$ y partículas animadas (`RF-05.10`).
   - Superposición de textura satelital/ortofoto e interpolación de profundidad/volumen de sumideros (`RF-02.9`).
3. **Gráficas Científicas (`Apache ECharts`) y Comparador *Split-View* (`RF-04.10`, `RF-09.4` – `RF-09.9`):**
   - Gráficas interactivas de **Hietograma de lluvia**, **Balance P vs. Infiltración vs. Escurrimiento**, **Hidrograma triangular/SCS** y comparativa multi-escenario (`RF-09.7`).
   - Vista comparativa **lado a lado (*split-view*) sincronizada** (cámaras 2D y 3D enlazadas vía `Zustand`) para contrastar dos simulaciones (ej. lluvia baja vs. alta o suelo desnudo vs. terrazas).
   - Incrustación de mapas renderizados (`Matplotlib`) y gráficas dentro de los reportes `PDF` (`RF-10.7`).

---

## Fase 8: Administración RBAC, Auditoría, Respaldos Automatizados y Hardening

### Objetivo
Completar las herramientas operativas de gobierno, seguridad y continuidad para el rol `ADMIN` (`RF-11`) y el endurecimiento de producción (`RNF-04`, `RNF-05`).

### Alcance Técnico
1. **Consola de Administración (`ADMIN`) en Frontend (`RF-11.2` – `RF-11.7`):**
   - Gestión completa de usuarios (crear, editar rol, activar/desactivar, restablecer contraseña).
   - Matriz de asignación **Usuario ↔ Parcelas** (`PATCH /api/v1/users/{id}/parcels` + revocación).
   - Visor de **Bitácora de Auditoría (`audit_logs`)** filtrable por usuario, acción y fecha (`RF-11.5`).
   - Panel de **Estado y Disparo Manual de Respaldos** (`RF-11.7`).
2. **Flujo Completo de Contraseña y Refresh Token (`RF-11.1`):**
   - Backend: `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`, `POST /api/v1/auth/change-password`.
   - Frontend: Renovación silenciosa de `access_token` y modal de cambio de contraseña.
3. **Automatización de Respaldos y Reverse Proxy TLS (`RNF-04`, `RNF-05`):**
   - Servicio de cron/backup en `docker-compose.yml` (`pg_dump` diario cifrado + replicación de buckets `MinIO`, retención 30 días).
   - Configuración `Nginx / Traefik` como *Reverse Proxy* único con TLS 1.3 para producción.
   - Suite de pruebas E2E (`Playwright` o `httpx` integración completa contra PostGIS + Redis + MinIO).
