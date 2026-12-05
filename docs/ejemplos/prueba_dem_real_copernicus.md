# Ejemplo de Prueba: Parcela por Coordenadas + DEM Real Copernicus (30 m)

Esta guía muestra cómo crear una parcela ingresando sus vértices por coordenadas y procesarla con el DEM satelital real [`dem_real_copernicus_30m.tif`](../insumos/dem_real_copernicus_30m.tif) (**Copernicus GLO-30**, resolución de `30 m`, cobertura `[-99.15, 19.42]` a `[-99.12, 19.45]`, elevación `2222.9–2257.8 m.s.n.m.`).

## 1. Crear la parcela por coordenadas

1. Abre la plataforma en `http://localhost:3000` e inicia sesión.
2. En el panel izquierdo **Nueva Parcela**, cambia el selector de **Mapa** a **Coordenadas**.
3. Completa los campos:
   - **Código:** `PAR-COP-01`
   - **Nombre de parcela:** `Parcela Copernicus 30m`
   - **Descripción (opcional):** `Prueba con DEM satelital Copernicus GLO-30`
4. En el cuadro de texto de coordenadas, pega los siguientes 4 vértices (`lat, lon`, uno por línea; el formulario cierra el anillo del polígono automáticamente):

```text
19.4280, -99.1400
19.4280, -99.1340
19.4340, -99.1340
19.4340, -99.1400
```

> Estas coordenadas delimitan ~42 ha centradas dentro de `dem_real_copernicus_30m.tif`, dejando margen suficiente para el buffer topográfico de `200 m` exigido por `RN-DEM-02`.

5. Haz clic en **Guardar Parcela (UTM)**.

## 2. Cargar el DEM GeoTIFF real y visualizar en 3D

1. Selecciona la parcela `PAR-COP-01` en la lista.
2. En la sección de terreno/DEM, selecciona **Subir DEM GeoTIFF (`.tif`)** y carga el archivo:
   - `docs/insumos/dem_real_copernicus_30m.tif`
3. Espera a que finalice el procesamiento asíncrono (`Celery` + `SSE`) que recorta el raster en UTM, genera el `COG` en `MinIO` y extrae la red de drenaje `D8`.
4. Cambia a la pestaña **3D** para inspeccionar el relieve real, las curvas de nivel y los cauces principales.

## 3. (Opcional) Completar el flujo hidrológico

- **Suelo / Cultivo:** configura los parámetros agronómicos en el panel **Suelo / Cultivo** para calcular el Número de Curva (`CN`) y el coeficiente `C`.
- **Lluvias y Simulación:** importa [`lluvias_historicas_ejemplo.csv`](../insumos/lluvias_historicas_ejemplo.csv) (o `.xlsx`) y ejecuta una simulación para obtener lámina de escurrimiento, volumen, caudal pico y mapas de riesgo.
