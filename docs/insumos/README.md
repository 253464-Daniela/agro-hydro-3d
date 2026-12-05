# Insumos de Ejemplo para Importación — AgroHydro 3D

Esta carpeta contiene archivos de ejemplo listos para probar los flujos de importación de la plataforma:

| Archivo | Formato | Módulo / Dónde se importa | Columnas / Estructura |
| :--- | :--- | :--- | :--- |
| `puntos_topograficos_ejemplo.csv` | CSV | **Puntos GPS** (`POST /parcels/{id}/points/import-file`) | `lat, lon, elevation_msnm` |
| `puntos_topograficos_ejemplo.xlsx` | Excel | **Puntos GPS** (`POST /parcels/{id}/points/import-file`) | `lat, lon, elevation_msnm` |
| `puntos_topograficos_ejemplo.geojson` | GeoJSON | **Puntos GPS** (`POST /parcels/{id}/points/import-file`) | `FeatureCollection` de `Point` 3D `[lon, lat, z]` |
| `lluvias_historicas_ejemplo.csv` | CSV | **Importar Lluvias** (`POST /rainfall/import`) | `event_name, total_depth_mm, duration_hours, antecedent_5d_rain_mm` |
| `lluvias_historicas_ejemplo.xlsx` | Excel | **Importar Lluvias** (`POST /rainfall/import`) | `event_name, total_depth_mm, duration_hours, antecedent_5d_rain_mm` |
| `parcela_ejemplo.geojson` | GeoJSON | **Referencia de Polígono** (`POST /parcels`) | `Polygon` cerrado en `EPSG:4326` |
| `dem_real_copernicus_30m.tif` | GeoTIFF | **Subir DEM GeoTIFF (.tif)** (`POST /parcels/{id}/terrain-models/geotiff`) | DEM satelital real **Copernicus GLO-30 (30 m)**, `108×108` px, cota `2222.9–2257.8 m.s.n.m.`, cubre `[-99.15, 19.42]` a `[-99.12, 19.45]` |

> **Nota:** Las coordenadas de ejemplo están ubicadas alrededor de `(-99.1348, 19.4325)` (Zona UTM `EPSG:32614`), compatibles con la parcela demo `PAR-001`.
