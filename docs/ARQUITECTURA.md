# Arquitectura del Sistema
## Plataforma Web para el Análisis del Escurrimiento Superficial en Terrenos Agrícolas

---

## 1. Estilo Arquitectónico y Decisiones Fundamentales (ADRs)

La plataforma adopta una arquitectura de **Monolito Modular Orientado al Dominio con Workers Geoespaciales Asíncronos y Servidor Dinámico de Teselas Raster**. Esta arquitectura equilibra simplicidad operativa con alto desempeño computacional para cargas científicas pesadas.

### Decisiones Arquitectónicas Clave

1. **ADR-01 — Backend en Python (FastAPI) unificado con el Motor Científico:**
   * *Contexto:* El núcleo del sistema requiere álgebra de mapas raster, interpolación topográfica, algoritmos de dirección/acumulación de flujo (`D8`, `D-Infinity`), reproyecciones geodésicas y cálculo matricial.
   * *Decisión:* Utilizar **Python 3.12 + FastAPI** tanto para la API de negocio como para los workers de cálculo (`GDAL/Rasterio`, `WhiteboxTools`, `pysheds`, `GeoPandas`, `Shapely`, `PyProj`, `NumPy`, `SciPy`), evitando serializaciones costosas entre lenguajes distintos.
2. **ADR-02 —Separación de Almacenamiento Vectorial (PostGIS) vs. Raster (S3/MinIO en formato COG):**
   * *Contexto:* Guardar decenas de capas raster generadas por cada escenario (DEM, pendiente, dirección, acumulación, escurrimiento, TWI, riesgo) como BLOBs dentro de la base de datos degrada severamente las consultas y los respaldos.
   * *Decisión:* **PostgreSQL + PostGIS** almacena entidades transaccionales, usuarios, series de lluvia, polígonos de parcelas, redes vectoriales de cauces y estadísticas resumen. Todos los rasters se guardan como **Cloud-Optimized GeoTIFF (`COG`)** en almacenamiento de objetos (**MinIO / AWS S3**) y son servidos dinámicamente por **TiTiler** como teselas XYZ coloreadas al vuelo.
3. **ADR-03 — Procesamiento Pesado Asíncrono (Celery + Redis + SSE):**
   * *Contexto:* Interpolar miles de puntos, acondicionar un DEM de alta resolución, ejecutar simulaciones espaciales y renderizar reportes PDF puede tardar entre 3 y 45 segundos.
   * *Decisión:* Delegar estas tareas a colas especializadas en **Celery** respaldadas por **Redis**, notificando al navegador el porcentaje de avance mediante **Server-Sent Events (SSE)**.
4. **ADR-04 — Visor Dual Sincronizado 2D (MapLibre + deck.gl) y 3D (Three.js / WebGL2):**
   * *Contexto:* Se requiere delimitar parcelas sobre mapas satelitales (`RF-01.5`) y también inspeccionar bloques tridimensionales del terreno con escalas de elevación, curvas de nivel basales y superposición hidrológica (`RF-02`, `RF-07.9`).
   * *Decisión:* Integrar **MapLibre GL JS + deck.gl** para operaciones SIG 2D/2.5D y un lienzo **Three.js (React Three Fiber)** dedicado para el bloque topográfico 3D interactivo (con control de exageración vertical $Z$, iluminación de relieve *hillshade*, plano inferior de curvas de nivel y *texture draping* de cualquier capa hidrológica).

---

## 2. Diagrama General de Arquitectura de Contenedores

```mermaid
flowchart TD
    subgraph Cliente["Capa de Presentación (Navegador Web)"]
        UI["Aplicación Web Next.js (React + TypeScript)"]
        Map2D["Visor SIG 2D (MapLibre GL + deck.gl)"]
        View3D["Visor Topográfico 3D (Three.js / WebGL2)"]
        Charts["Gráficas y Comparador (Apache ECharts)"]
        UI --> Map2D
        UI --> View3D
        UI --> Charts
    end

    subgraph Gateway["Capa de Entrada y Entrega Espacial"]
        Proxy["Reverse Proxy / TLS (Nginx / Traefik)"]
        TiTiler["Servidor de Teselas Raster (TiTiler)"]
    end

    subgraph Backend["Núcleo de Aplicación y Procesamiento (Python)"]
        API["API Principal (FastAPI)"]
        Broker["Cola y Caché (Redis)"]
        WorkerGIS["Workers Geoespaciales e Hidrológicos (Celery)"]
        WorkerRep["Workers de Reportes PDF / Excel (Celery)"]
    end

    subgraph Persistencia["Capa de Datos y Almacenamiento"]
        PostGIS[("PostgreSQL 16 + PostGIS (Vectores, Series, RBAC)")]
        ObjStore[("Almacenamiento de Objetos MinIO / S3 (COGs, Mallas 3D, PDFs)")]
    end

    UI -->|"HTTPS REST + SSE"| Proxy
    Map2D -->|"Teselas XYZ / Estadísticas Raster"| Proxy
    View3D -->|"Heightmap + Texturas Hidrológicas"| Proxy

    Proxy --> API
    Proxy --> TiTiler

    API --> PostGIS
    API --> ObjStore
    API -->|"Encola Tareas"| Broker
    Broker --> WorkerGIS
    Broker --> WorkerRep

    WorkerGIS -->|"GDAL, WhiteboxTools, NumPy"| ObjStore
    WorkerGIS -->|"Vectores de Cauces y Métricas"| PostGIS
    WorkerRep -->|"WeasyPrint / Matplotlib / OpenPyXL"| ObjStore
    WorkerRep --> PostGIS

    TiTiler -->|"Lectura HTTP Range (COG)"| ObjStore
```

---

## 3. Matriz Consolidada de Tecnologías por Capa

| Capa | Tecnología | Propósito Específico en la Plataforma |
| :--- | :--- | :--- |
| **Frontend Base** | `Next.js 15` + `React 19` + `TypeScript` | Aplicación web modular, rutas protegidas por rol y gestión de vistas analíticas. |
| **Estilos y Estado** | `Tailwind CSS` + `Zustand` + `TanStack Query` | Interfaz adaptable, sincronización de cámaras 2D/3D en el comparador y caché de API. |
| **Cartografía SIG 2D** | `MapLibre GL JS` + `deck.gl` + `TerraDraw` | Dibujo/edición de polígonos de parcelas (`RF-01`), capas satelitales/topográficas y vectores de flujo. |
| **Modelado Terreno 3D** | `Three.js` (`React Three Fiber` / `WebGL2`) | Malla topográfica 3D interactiva, exageración vertical $Z$, curvas de nivel basales y superposición hidrológica (`RF-02`). |
| **Visualización de Datos** | `Apache ECharts` | Hietogramas de lluvia, curvas de infiltración/escurrimiento y gráficas comparativas de escenarios (`RF-09.7`). |
| **Gateway & Raster Tiles** | `Nginx / Traefik` + `TiTiler` | Proxy inverso TLS 1.3 y servidor dinámico de teselas XYZ coloreadas al vuelo sobre archivos `COG` (`RF-07`). |
| **API Backend** | `Python 3.12` + `FastAPI` + `Pydantic v2` | Contratos REST tipados, validación de reglas de negocio, seguridad JWT (`Argon2id`) y streaming `SSE`. |
| **ORM Geoespacial** | `SQLAlchemy 2.0` + `GeoAlchemy2` + `Alembic` | Mapeo relacional-espacial hacia PostGIS y control versionado de migraciones de esquema. |
| **Motor Topográfico e Hidro** | `GDAL / Rasterio` + `WhiteboxTools` + `pysheds` | Interpolación `TIN/IDW`, relleno de depresiones, pendientes, flujo `D8`/`D-Infinity`, cauces, `TWI` y `SPI`. |
| **Geometría y Cálculo** | `GeoPandas` + `Shapely` + `PyProj` + `NumPy / SciPy` | Reproyección métrica UTM, validación topológica OGC y álgebra matricial `SCS-CN` / `RUSLE` / `Racional`. |
| **Colas Asíncronas** | `Celery` + `Redis 7` | Procesamiento en segundo plano de DEMs, simulaciones hidrológicas y generación de reportes pesados. |
| **Motor de Reportes** | `WeasyPrint` + `Matplotlib` + `OpenPyXL` | Exportación de reportes técnicos cartográficos en `PDF` y libros tabulares en `Excel (.xlsx)` (`RF-10`). |
| **Persistencia y Objetos** | `PostgreSQL 16 + PostGIS 3.4` + `MinIO (S3)` | Geometrías vectoriales/metadatos con índices `GiST`, almacenamiento privado de `COG` y respaldos `pgBackRest`. |
| **Infraestructura** | `Docker` + `Docker Compose` | Empaquetado reproducible de entornos con librerías nativas `C/C++` de `GDAL` y `PROJ`. |

---

## 4. Diseño de Módulos del Backend

El backend se estructura como un monolito modular estricto bajo `src/modules/`, donde la comunicación entre módulos ocurre únicamente mediante servicios de aplicación y objetos de dominio tipados:

| Módulo | Responsabilidad Técnica | Librerías Clave |
| :--- | :--- | :--- |
| **`auth_users`** | Autenticación JWT (`Access` + `Refresh`), hashing `Argon2id`, RBAC de los 5 roles, asignación Usuario-Parcela y auditoría de accesos (`RF-11`). | `FastAPI Security`, `pwdlib`, `PyJWT` |
| **`parcels_agro`** | CRUD de parcelas, validación OGC de polígonos, cálculo geodésico/UTM de superficie, puntos GPS (`CSV/XLSX/GeoJSON/KML`), zonificación edáfica, cultivos, prácticas y *snapshots* históricos (`RF-01`, `RF-03`). | `GeoAlchemy2`, `Shapely`, `PyProj`, `GeoPandas` |
| **`rainfall`** | Gestión de estaciones meteorológicas, captura manual e ingesta masiva CSV/Excel de eventos pluviales, cálculo de lluvia antecedente ($P_5$) y catálogo de tormentas de diseño (`RF-04`). | `Pandas`, `OpenPyXL`, `Pydantic` |
| **`terrain_dem`** | Ingesta de GeoTIFF, interpolación `TIN`/`IDW` desde puntos $(x, y, z)$, reproyección UTM local, generación de malla 3D y curvas de nivel, detección de depresiones (*sinks*), pendientes ($^\circ$ y $\%$) y conversión a `COG` (`RF-02`). | `Rasterio`, `GDAL`, `SciPy`, `WhiteboxTools` |
| **`hydrology`** | Dirección de flujo (`D8`, `D-Infinity`), acumulación de flujo, extracción vectorial de cauces y nodos de convergencia, detección de aportes vecinos, cálculo `SCS-CN` espacial, `Método Racional` y Tiempo de Concentración (`RF-05`, `RF-06`, `RF-07`). | `pysheds`, `WhiteboxTools`, `NumPy` |
| **`susceptibility`** | Cálculo matricial de `TWI` (inundación) y `SPI` + factores `RUSLE` (erosión), reclasificación según umbrales configurables y cuantificación de superficie afectada por nivel (`RF-08`). | `NumPy`, `Rasterio`, `Shapely` |
| **`scenarios_reports`** | Comparación diferencial ($\Delta$) multi-escenario y multi-periodo (`RF-09`), generación de cartografía estática y exportación de reportes técnicos en `PDF` y `Excel` (`RF-10`). | `WeasyPrint`, `Matplotlib`, `OpenPyXL` |

---

## 5. Pipeline Geoespacial e Hidrológico

Todo análisis topográfico e hidrológico sigue una tubería determinista de dos grandes fases: **Fase Topográfica Base** (se ejecuta una vez por cada DEM cargado en la parcela) y **Fase de Simulación de Escenario** (se ejecuta en segundos cada vez que cambia la lluvia, la humedad antecedente o el manejo agrícola).

```mermaid
flowchart LR
    subgraph Ingesta["1. Entrada Geográfica"]
        Pts["Puntos Lat/Lon/MSNM (CSV, Excel, GPS)"]
        RawDEM["Archivo DEM (GeoTIFF)"]
        Poly["Polígono de Parcela + Buffer"]
    end

    subgraph FaseTopo["2. Pipeline Topográfico Base (Por DEM)"]
        UTM["Reproyección a Zona UTM Local"]
        Interp["Interpolación TIN / IDW (Si origen = Puntos)"]
        Sinks["Cálculo de Depresiones Reales (Sink Depth)"]
        Cond["Acondicionamiento Hidrológico (Breach / Fill)"]
        Slope["Mapas de Pendiente (Grados y Porcentaje)"]
        FlowDir["Dirección y Acumulación de Flujo (D8 y D-Inf)"]
        Streams["Red Vectorial de Cauces, Nodos y Curvas de Nivel"]
        Mesh3D["Heightmap 3D y Rasters COG"]
    end

    subgraph FaseSim["3. Pipeline de Simulación (Por Escenario)"]
        Snap["Snapshot Edáfico y Cobertura (HSG, Cultivo, Práctica)"]
        Rain["Evento de Precipitación + Humedad Antecedente (AMC)"]
        CNGrid["Grilla Espacial de Número de Curva (CN)"]
        Runoff["Cálculo SCS-CN (Infiltración, Ia, Escurrimiento Q) y Caudal Pico (Racional)"]
        WAcc["Acumulación Ponderada de Volumen Escurrido (m3)"]
        Risk["Mapas Clasificados de Susceptibilidad (Inundación TWI y Erosión SPI/RUSLE)"]
    end

    Pts --> UTM
    RawDEM --> UTM
    Poly --> UTM
    UTM --> Interp
    Interp --> Sinks
    UTM --> Sinks
    Sinks --> Cond
    Cond --> Slope
    Cond --> FlowDir
    FlowDir --> Streams
    Slope --> Mesh3D
    FlowDir --> Mesh3D

    Mesh3D --> Runoff
    Snap --> CNGrid
    Rain --> CNGrid
    CNGrid --> Runoff
    Runoff --> WAcc
    WAcc --> Risk
    Slope --> Risk
```

---

## 6. Flujo de Secuencia: Ejecución de Simulación Hidrológica

```mermaid
sequenceDiagram
    actor Analista as Analista Hidrológico
    participant Web as Frontend (Next.js)
    participant API as FastAPI Backend
    participant Redis as Redis Broker
    participant Worker as Worker Hidrológico
    participant DB as PostGIS
    participant S3 as MinIO / S3 (COG)
    participant Tile as TiTiler

    Analista->>Web: Configura escenario (Parcela, Lluvia, AMC, Método) y pulsa "Simular"
    Web->>API: POST /api/v1/simulations (payload validado)
    API->>DB: Verifica permisos RBAC, congela ParcelSnapshot y crea Simulation (PENDING)
    API->>Redis: Encola tarea run_hydrological_simulation(simulation_id)
    API-->>Web: 202 Accepted { simulation_id, status: "PENDING" }
    Web->>API: Suscripción SSE GET /api/v1/simulations/{id}/events

    Redis->>Worker: Consume tarea
    Worker->>DB: Obtiene metadatos de DEM acondicionado, Snapshot edáfico y Lluvia
    Worker->>S3: Lee COGs base (DEM acondicionado, Pendiente, Flow Dir, Sink Depth)
    Worker-->>API: Publica progreso (35% - Calculando grilla CN e infiltración)
    API-->>Web: Evento SSE { progress: 35, stage: "SCS_CN" }

    Worker->>Worker: Calcula Infiltración, Lámina Q, Caudal Pico, Flujo Ponderado y Riesgo
    Worker->>S3: Guarda nuevos COGs (runoff_depth.tif, flood_risk.tif, erosion_risk.tif)
    Worker->>DB: Persiste métricas globales, áreas por riesgo y estado COMPLETED
    Worker-->>API: Publica progreso (100% - Completado)
    API-->>Web: Evento SSE { progress: 100, status: "COMPLETED" }

    Web->>API: GET /api/v1/simulations/{id}/results
    API-->>Web: JSON con KPIs (marcados ESTIMADO), estadísticas y URLs de capas
    Web->>Tile: Solicita teselas coloreadas de escurrimiento y riesgo para Visor 2D/3D
    Tile->>S3: Lee bloques COG
    Tile-->>Web: Teselas PNG renderizadas sobre Mapa 2D y Malla 3D
```

---

## 7. Modelo de Datos Espacial y Relacional (PostGIS)

Todas las geometrías vectoriales se persisten en `SRID 4326` (WGS84) con índices espaciales `GiST`, manteniendo columnas calculadas en unidades métricas internacionales ($\text{m}^2$, $\text{ha}$, $\text{m}$, $\text{m}^3$).

```mermaid
erDiagram
    USERS ||--o{ PARCEL_ACCESS : "tiene acceso"
    PARCELS ||--o{ PARCEL_ACCESS : "autoriza"
    PARCELS ||--o{ ELEVATION_POINTS : "contiene"
    PARCELS ||--o{ TERRAIN_MODELS : "posee DEMs"
    PARCELS ||--o{ SOIL_COVER_ZONES : "zonifica"
    PARCELS ||--o{ PARCEL_SNAPSHOTS : "historial inmutable"
    WEATHER_STATIONS ||--o{ RAINFALL_EVENTS : "registra"
    PARCELS }o--o{ WEATHER_STATIONS : "asocia cercanas"
    TERRAIN_MODELS ||--o{ DRAINAGE_NETWORKS : "extrae cauces"
    PARCEL_SNAPSHOTS ||--o{ SIMULATIONS : "alimenta"
    TERRAIN_MODELS ||--o{ SIMULATIONS : "base topográfica"
    RAINFALL_EVENTS ||--o{ SIMULATIONS : "escenario pluvial"
    SIMULATIONS ||--o{ RISK_ZONES_SUMMARY : "clasifica riesgo"
    SIMULATIONS ||--o{ GENERATED_REPORTS : "documenta"

    USERS {
        uuid id PK
        string email UK
        string password_hash
        string full_name
        string role "ADMIN | AGRO_TECH | HYDRO_ANALYST | PRODUCER | VIEWER"
        boolean is_active
        timestamp created_at
    }

    PARCELS {
        uuid id PK
        string code UK
        string name
        text description
        geometry boundary_geom "Polygon SRID 4326"
        int utm_epsg "Zona UTM calculada ej 32614"
        float area_m2
        float area_ha
        float perimeter_m
        uuid created_by FK
        timestamp updated_at
    }

    ELEVATION_POINTS {
        uuid id PK
        uuid parcel_id FK
        geometry point_geom "PointZ SRID 4326"
        float elevation_msnm
        string source "GPS_MANUAL | CSV_IMPORT | LIDAR"
    }

    TERRAIN_MODELS {
        uuid id PK
        uuid parcel_id FK
        string source_type "GEOTIFF_UPLOAD | INTERPOLATED_TIN | INTERPOLATED_IDW"
        float resolution_m
        float min_elevation_msnm
        float max_elevation_msnm
        float mean_slope_pct
        string raw_dem_s3_key
        string conditioned_dem_s3_key
        string slope_deg_s3_key
        string slope_pct_s3_key
        string flow_dir_s3_key
        string flow_acc_s3_key
        string sink_depth_s3_key
        string mesh_3d_s3_key
        string status "PENDING | PROCESSING | READY | FAILED"
        boolean is_active
        timestamp created_at
    }

    SOIL_COVER_ZONES {
        uuid id PK
        uuid parcel_id FK
        geometry zone_geom "Polygon SRID 4326"
        string soil_type_name
        string texture "ARENOSO | FRANCO_ARENOSO | FRANCO | LIMOSO | ARCILLOSO"
        string hydrologic_group "A | B | C | D"
        float infiltration_rate_mm_h
        string permeability_class
        string land_use_type "CULTIVO | VEGETACION | CAMINO | SUELO_DESNUDO"
        string crop_name
        float vegetal_cover_pct
        string practice "SURCO_RECTO | CONTORNO | TERRAZAS | LABRANZA_CONSERVACION"
        int base_cn_ii
        float rational_c_coeff
        float rusle_k_factor
        float rusle_c_factor
        float rusle_p_factor
    }

    PARCEL_SNAPSHOTS {
        uuid id PK
        uuid parcel_id FK
        int version_number
        string agricultural_period "Ej Primavera-Verano 2026"
        jsonb frozen_zones_geojson "Copia exacta de suelo, cultivo y prácticas"
        uuid modified_by FK
        string change_reason
        timestamp created_at
    }

    WEATHER_STATIONS {
        uuid id PK
        string code UK
        string name
        geometry location_geom "Point SRID 4326"
        float elevation_msnm
        boolean is_active
    }

    RAINFALL_EVENTS {
        uuid id PK
        uuid station_id FK "Nullable si es escenario sintético"
        uuid parcel_id FK "Nullable si pertenece a estación regional"
        string event_name
        string data_origin "MEASURED | SYNTHETIC_SCENARIO"
        string intensity_category "BAJA | MEDIA | ALTA | HISTORICO"
        float total_depth_mm
        float duration_hours
        float mean_intensity_mm_h
        float antecedent_5d_rain_mm
        jsonb hyetograph_series "Serie temporal opcional min/h"
        timestamp started_at
        timestamp ended_at
    }

    SIMULATIONS {
        uuid id PK
        uuid parcel_id FK
        uuid terrain_model_id FK
        uuid parcel_snapshot_id FK
        uuid rainfall_event_id FK
        string name
        string hydro_method "SCS_CN | RATIONAL | SCS_CN_AND_RATIONAL"
        string amc_condition "AMC_I | AMC_II | AMC_III"
        float ia_lambda_ratio "Default 0.20"
        float weighted_cn
        float estimated_infiltration_mm
        float estimated_runoff_depth_mm
        float estimated_runoff_volume_m3
        float estimated_peak_flow_m3_s
        float time_of_concentration_min
        boolean has_external_inflow
        string runoff_map_s3_key
        string flood_risk_s3_key
        string erosion_risk_s3_key
        jsonb susceptibility_thresholds "Umbrales usados en la corrida"
        jsonb model_warnings "Advertencias técnicas de aplicabilidad"
        string status "PENDING | RUNNING | COMPLETED | FAILED"
        uuid executed_by FK
        timestamp executed_at
    }

    RISK_ZONES_SUMMARY {
        uuid id PK
        uuid simulation_id FK
        string risk_type "INUNDACION | EROSION"
        string level "MUY_BAJA | BAJA | MEDIA | ALTA | MUY_ALTA"
        float affected_area_ha
        float affected_area_pct
        geometry critical_polygons "MultiPolygon SRID 4326"
    }
```

---

## 8. Arquitectura del Visor 3D del Terreno (`RF-02` y `RF-07.9`)

Para reproducir en la web modelos tridimensionales interactivos de grado científico (superficie 3D con malla hipsométrica, curvas de nivel proyectadas en la base y superposición de escurrimiento), el componente `Terrain3DViewer` opera del siguiente modo:

1. **Generación de Geometría Optimizada (`Heightmap` / `TIN`):**
   * Al finalizar el procesamiento del DEM en el backend, se genera una grilla normalizada de elevaciones (hasta $512 \times 512$ vértices para vista interactiva rápida, con submuestreo adaptativo si el raster original es mayor) junto con su caja delimitadora métrica en coordenadas locales centradas en $(0,0,0)$.
2. **Desplazamiento de Vértices y Sombras en GPU:**
   * En **Three.js**, un `PlaneGeometry` subdividido desplaza sus coordenadas $Z$ según la elevación real en $\text{m.s.n.m.}$ multiplicada por el control deslizante de **Exageración Vertical** ($1.0\times \text{ a } 5.0\times$), calculando normales por vértice para iluminación direccional (*hillshading* en tiempo real).
3. **Superposición Dinámica de Capas (*Texture Draping*):**
   * El material del terreno recibe como textura UV cualquiera de las salidas generadas por `TiTiler`:
     * Gradiente hipsométrico de elevación (azul $\rightarrow$ cian $\rightarrow$ verde $\rightarrow$ amarillo $\rightarrow$ rojo).
     * Mapa de pendientes ($^\circ$ o $\%$).
     * Ortofoto / imagen satelital.
     * Lámina de escurrimiento o acumulación de flujo.
     * Mapa de susceptibilidad a inundación o erosión.
4. ** Vectores 3D y Plano Basal de Contorno:**
   * Las **rutas principales de escurrimiento** se dibujan como polilíneas 3D sobre la superficie con un desplazamiento vertical positivo mínimo ($+\epsilon$) para evitar parpadeo (*z-fighting*) y partículas animadas opcionales indicando la dirección de descenso.
   * Debajo del bloque 3D se renderiza opcionalmente un plano horizontal con las **curvas de nivel proyectadas** y ejes graduados con cotas máxima y mínima (`RF-02.6`, `RF-02.7`).

---

## 9. Principales Contratos de API REST (`/api/v1`)

| Dominio | Método y Ruta | Descripción | Roles Permitidos |
| :--- | :--- | :--- | :--- |
| **Auth** | `POST /auth/login` | Inicio de sesión, emite `access_token` y cookie `HttpOnly` de refresco. | Público |
| **Usuarios** | `POST /users` / `PATCH /users/{id}/parcels` | Gestión de usuarios, roles y asignación de parcelas (`RF-11.2` - `11.4`). | `ADMIN` |
| **Parcelas** | `POST /parcels` | Crea parcela validando polígono y calculando área UTM automáticamente (`RF-01.5` - `01.8`). | `ADMIN`, `AGRO_TECH` |
| **Coordenadas** | `POST /parcels/{id}/points/import` | Importa CSV, Excel, GeoJSON o KML de puntos $(lat, lon, msnm)$ (`RF-01.3`). | `ADMIN`, `AGRO_TECH`, `HYDRO_ANALYST` |
| **Suelos/Agro** | `PUT /parcels/{id}/land-units` | Actualiza suelo, textura, cultivo y prácticas generando nueva versión en `PARCEL_SNAPSHOTS` (`RF-03`). | `ADMIN`, `AGRO_TECH` |
| **Lluvias** | `POST /rainfall/events` / `POST /rainfall/import` | Registro manual o masivo CSV/Excel de precipitación (`RF-04`). | `ADMIN`, `AGRO_TECH`, `HYDRO_ANALYST` |
| **DEM y 3D** | `POST /parcels/{id}/terrain-models` | Sube DEM GeoTIFF o dispara interpolación desde puntos; calcula pendientes, sumideros y flujo (`RF-02`, `RF-05`). | `ADMIN`, `HYDRO_ANALYST`, `AGRO_TECH` |
| **Simulación** | `POST /simulations` | Ejecuta simulación `SCS-CN` / `Racional` y análisis de susceptibilidad (`RF-06`, `RF-08`). | `ADMIN`, `HYDRO_ANALYST` |
| **Streaming** | `GET /simulations/{id}/events` | Canal SSE con estado y avance porcentual de tareas asíncronas. | Todos (Con acceso a parcela) |
| **Comparador** | `POST /simulations/compare` | Calcula matriz diferencial ($\Delta$ volumen, $\Delta$ áreas críticas, gráficas) entre $2..N$ simulaciones (`RF-09`). | Todos (Con acceso a parcela) |
| **Reportes** | `POST /simulations/{id}/reports` | Genera y devuelve enlace firmado al reporte técnico en `PDF` o `XLSX` (`RF-10`). | Todos (Con acceso a parcela) |
| **Teselas GIS** | `GET /tiles/cog/{layer_id}/{z}/{x}/{y}.png` | Endpoint autenticado hacia `TiTiler` con rampa de color seleccionada (`RF-07`). | Todos (Con acceso a parcela) |

---

## 10. Seguridad, Protección de Datos y Respaldos (`RF-11.6`, `RF-11.7`)

1. **Autorización de Doble Capa (Rol + Pertenencia de Recurso):**
   * Un middleware valida primero el rol del usuario (`RBAC`) y posteriormente un filtro de repositorio (`ParcelScopeGuard`) intercepta toda consulta SQL asegurando que `PRODUCER`, `AGRO_TECH` y `VIEWER` solo accedan a registros cuyo `parcel_id` esté explícitamente autorizado en `PARCEL_ACCESS`.
2. **Protección de Capas Geoespaciales:**
   * Los buckets de MinIO/S3 son estrictamente privados. El acceso a teselas en `TiTiler` valida el token JWT antes de renderizar cualquier recorte raster, impidiendo filtración de cartografía privada mediante URLs adivinables.
3. **Política Automatizada de Respaldos (`RF-11.7`):**
   * **Base de datos PostGIS:** `pgBackRest` / `pg_dump` automatizado cada 24 horas (y archivado continuo WAL) almacenado en almacenamiento secundario cifrado (`AES-256`).
   * **Almacenamiento de Objetos (DEMs y Reportes):** Versionado de bucket activo y replicación programada diaria hacia volumen/región de respaldo, con panel de verificación de estado visible para el rol `ADMIN`.
