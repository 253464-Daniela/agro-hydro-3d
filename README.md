# Plataforma Web para el Análisis del Escurrimiento Superficial del Agua de Lluvia en Terrenos Agrícolas

Repositorio del proyecto **AgroHydro 3D** (nombre clave técnico), plataforma web geoespacial e hidrológica diseñada para modelar la topografía tridimensional de parcelas agrícolas, simular el comportamiento del agua de lluvia en superficie e identificar rutas de flujo, zonas de acumulación, riesgo de inundación y susceptibilidad a erosión hídrica.

---

## Estructura de la Documentación Base

Toda la especificación funcional, arquitectónica y normativa para construir el sistema se encuentra estructurada en el directorio [`docs/`](./docs/):

| Documento | Propósito | Audiencia Principal |
| :--- | :--- | :--- |
| [**docs/PRD.md**](./docs/PRD.md) | **Documento de Requerimientos de Producto (PRD)**: Planteamiento del problema, visión, roles y matriz de permisos, historias de usuario exhaustivas (`RF-01` a `RF-11`), criterios de aceptación, diseño de módulos, requerimientos no funcionales, estrategia de pruebas y roadmap por fases. | Producto, Frontend, Backend, QA, Stakeholders |
| [**docs/ARQUITECTURA.md**](./docs/ARQUITECTURA.md) | **Arquitectura del Sistema**: Stack tecnológico justificado (Next.js + MapLibre/Three.js + FastAPI + PostGIS + Celery + TiTiler/COG), diseño de módulos profundos, diagramas de arquitectura y pipelines geoespaciales, modelo entidad-relación espacial, contratos API y estrategia de seguridad/respaldos. | Arquitectos, Backend, GIS/Hidrología, DevOps |
| [**docs/REGLAS_DE_NEGOCIO.md**](./docs/REGLAS_DE_NEGOCIO.md) | **Catálogo de Reglas de Negocio y Formulación Hidrológica**: Reglas codificadas (`RN-*`) sobre validaciones geográficas, reproyección métrica UTM, acondicionamiento de DEM, ecuaciones y tablas de SCS-CN y Método Racional, índices topográficos de inundación (`TWI`) y erosión (`SPI`/`RUSLE`), versionado de parcelas y distinción estricta entre *datos medidos* y *resultados estimados*. | Backend, Analistas Hidrológicos, QA |
| [**docs/GLOSARIO.md**](./docs/GLOSARIO.md) | **Glosario de Lenguaje Ubicuo**: Definiciones estandarizadas de conceptos topográficos, edafológicos, meteorológicos e hidrológicos empleados en el código, base de datos e interfaz de usuario. | Todo el equipo |

---

## Resumen del Stack Tecnológico Seleccionado

* **Frontend Web & Visor 2D/3D**: Next.js (React + TypeScript), Tailwind CSS, MapLibre GL JS + deck.gl (cartografía 2D/capas raster/dibujo de polígonos), Three.js / React Three Fiber (malla topográfica 3D interactiva con superposición hidrológica y exageración vertical), Apache ECharts (hietogramas, hidrogramas y comparativas).
* **Backend & Motor Científico**: Python 3.12 + FastAPI, Pydantic v2, SQLAlchemy 2.0 + GeoAlchemy2.
* **Motor Geoespacial e Hidrológico**: GDAL / Rasterio, WhiteboxTools / pysheds (relleno de depresiones, pendiente, D8, D-Infinity, TWI, SPI), GeoPandas, Shapely, PyProj, SciPy / NumPy.
* **Procesamiento Asíncrono**: Celery + Redis + Server-Sent Events (SSE) para seguimiento de progreso en tiempo real.
* **Datos y Almacenamiento Espacial**: PostgreSQL 16 + PostGIS (vectores, series temporales y relacional), MinIO / S3 (rasters Cloud-Optimized GeoTIFF `COG` y reportes PDF/Excel) y TiTiler (servidor dinámico de teselas raster coloreadas).

---

## Configuración y Ejecución Local

### 1. Prerrequisitos
* **Git**
* **Docker** y **Docker Compose** (Docker Desktop en Windows/macOS o Docker Engine en Linux)

### 2. Clonar el repositorio (con submódulos)
Este repositorio integra `frontend` y `backend` como submódulos Git:

```bash
git clone --recurse-submodules https://github.com/253464-Daniela/agro-hydro-3d.git
cd agro-hydro-3d
```

Si ya lo clonaste sin `--recurse-submodules`, inicialízalos con:

```bash
git submodule update --init --recursive
```

### 3. Variables de entorno
Crea el archivo `.env` a partir de la plantilla:

```bash
# Linux / macOS / Git Bash
cp .env.example .env
```

```powershell
# Windows PowerShell
Copy-Item .env.example .env
```

### 4. Levantar la plataforma con Docker Compose
```bash
docker compose up -d --build
```

Esto inicia los 7 servicios: `postgis`, `redis`, `minio`, `titiler`, `backend`, `worker` (Celery) y `frontend`.

### 5. Migraciones y usuario administrador inicial
```bash
docker exec agrohydro_backend alembic upgrade head
docker exec agrohydro_backend python -m src.scripts.seed_admin
```

Credenciales iniciales del administrador (`ADMIN`):
* **Correo:** `admin@agrohydro.org`
* **Contraseña:** `AdminAgro2026!`

### 6. Accesos locales y pruebas
* **Aplicación Web (Frontend):** `http://localhost:3000`
* **API & Swagger (Backend):** `http://localhost:8000/docs`
* **Consola MinIO:** `http://localhost:9001`
* **Pruebas automatizadas del backend:**
  ```bash
  docker exec agrohydro_backend pytest -v
  ```
* **Insumos y guía de prueba:** consulta [`docs/insumos/`](./docs/insumos/) y [`docs/ejemplos/prueba_dem_real_copernicus.md`](./docs/ejemplos/prueba_dem_real_copernicus.md).
