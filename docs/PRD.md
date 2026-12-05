# Product Requirements Document (PRD)
## Plataforma Web para el Análisis del Escurrimiento Superficial del Agua de Lluvia en Terrenos Agrícolas

* **Versión:** 1.0.0
* **Estado:** Base para Arquitectura e Implementación
* **Dominio:** AgTech / Sistemas de Información Geográfica (SIG) / Modelación Hidrológica Superficial

---

## 1. Planteamiento del Problema (Problem Statement)

Los productores agrícolas, técnicos de campo y planificadores rurales enfrentan pérdidas recurrentes de productividad y degradación de sus tierras debido al comportamiento no gestionado del agua de lluvia sobre la superficie agrícola:

1. **Inundaciones superficiales y anoxia radicular:** En lluvias moderadas o intensas, el agua converge hacia depresiones topográficas poco visibles a simple vista, generando encharcamientos prolongados que dañan los cultivos.
2. **Erosión hídrica y pérdida de suelo fértil:** Las corrientes concentradas sobre pendientes pronunciadas o suelos desnudos arrastran la capa arable y nutrientes esenciales, reduciendo la fertilidad a mediano plazo.
3. **Subaprovechamiento del recurso hídrico:** Sin conocer las rutas naturales de escurrimiento ni el volumen estimado de agua escurrida, resulta inviable planificar obras de captación pluvial, zanjas de infiltración, curvas a nivel, terrazas o canales de drenaje agrícola.
4. **Barrera tecnológica de las herramientas actuales:** El software especializado existente (QGIS, ArcGIS Pro, HEC-HMS, SWAT) exige hardware local pesado y conocimientos avanzados en geomática, careciendo de un entorno web unificado, tridimensional, colaborativo y adaptado al flujo de trabajo agrícola por parcela y temporada de cultivo.

---

## 2. Solución Propuesta (Solution)

Desarrollar una **plataforma web geoespacial e hidrológica interactiva (2D y 3D)** centrada en parcelas agrícolas que integre datos topográficos (puntos de elevación y Modelos Digitales de Elevación - DEM), propiedades físicas del suelo, cobertura agrícola y registros/escenarios de precipitación pluvial para:

* Reconstruir y explorar **modelos tridimensionales interactivos del terreno** con mapas hipsométricos, pendientes, curvas de nivel y depresiones naturales.
* Calcular automáticamente **direcciones y acumulaciones de flujo superficial**, extrayendo cauces naturales, nodos de convergencia y aportes hídricos provenientes de terrenos vecinos aguas arriba.
* Ejecutar **simulaciones hidrológicas (Método SCS-CN, Método Racional y Acumulación Espacial Ponderada)** bajo lluvias históricas medidas o escenarios sintéticos de baja, media y alta intensidad, distinguiendo con total transparencia entre **datos medidos** y **resultados estimados**.
* Clasificar y cuantificar áreas con **susceptibilidad a inundación y erosión hídrica** mediante umbrales configurables.
* Comparar visual y estadísticamente múltiples escenarios o ciclos agrícolas y exportar **reportes técnicos cartográficos en PDF y Excel** para fundamentar la toma de decisiones en campo.

---

## 3. Objetivos y Métricas de Éxito

| Objetivo | Indicador / Criterio Medible | Meta Inicial |
| :--- | :--- | :--- |
| **Precisión Geoespacial e Hidrológica** | Error relativo en cálculo de áreas geodésicas/UTM, ecuaciones SCS-CN y balance hídrico ($P = Q + I_a + F$). | $< 0.1\%$ respecto a soluciones analíticas de referencia y validación contra QGIS/WhiteboxTools. |
| **Fluidez en Visualización 3D** | Tasa de cuadros por segundo (FPS) al rotar/inclinar modelos 3D de parcelas de hasta $500 \times 500$ vértices en navegadores modernos. | $\ge 30\text{ FPS}$ (óptimo $60\text{ FPS}$) con WebGL2. |
| **Desempeño de Simulación** | Tiempo de ejecución extremo a extremo (acondicionamiento DEM + flujo + simulación SCS-CN + mapas de riesgo) para una parcela de $100\text{ ha}$ a resolución de $5\text{ m}$. | $< 15\text{ segundos}$ en procesamiento asíncrono. |
| **Transparencia Científica** | Etiquetado explícito entre *Dato Medido* vs. *Resultado Estimado* en vistas, gráficas, tooltips y reportes exportados. | $100\%$ de las pantallas de resultados y reportes PDF/Excel. |

---

## 4. Usuarios del Sistema y Matriz de Permisos (RBAC)

El sistema contempla cinco roles claramente diferenciados con aislamiento de acceso a nivel de organización/parcelas asignadas:

1. **Administrador (`ADMIN`):** Gestiona cuentas de usuario, roles, asignación de parcelas, catálogos maestros (tablas CN, coeficientes de escurrimiento, umbrales por defecto de susceptibilidad), auditoría global y respaldos del sistema.
2. **Técnico Agrícola (`AGRO_TECH`):** Levanta e importa coordenadas geográficas y elevaciones, delimita polígonos de parcelas, caracteriza suelos, cultivos, coberturas y prácticas de manejo, y registra eventos de precipitación y estaciones meteorológicas.
3. **Analista Hidrológico (`HYDRO_ANALYST`):** Importa y valida archivos DEM, ejecuta el procesamiento topográfico 3D, calibra parámetros hidrológicos, configura umbrales de susceptibilidad, ejecuta simulaciones, compara escenarios y emite reportes técnicos oficiales.
4. **Productor Agrícola (`PRODUCER`):** Consulta de manera intuitiva los modelos 2D/3D, indicadores de volumen escurrido/infiltrado, mapas de zonas críticas (inundación/erosión), comparativas entre ciclos agrícolas y descarga reportes exclusivamente de **sus propias parcelas asignadas**.
5. **Usuario de Consulta (`VIEWER`):** Acceso de solo lectura a mapas, modelos 3D, tableros de indicadores, historial de simulaciones publicadas y descarga de reportes sobre las parcelas autorizadas.

### Matriz Resumen de Capacidades por Rol

| Módulo / Acción | Administrador | Técnico Agrícola | Analista Hidrológico | Productor Agrícola | Usuario de Consulta |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Gestión de usuarios, roles y respaldos (`RF-11`) | CRUD | - | - | - | - |
| Catálogos hidrológicos y umbrales base (`RF-06`, `RF-08`) | CRUD | Lectura | Lectura / Ajuste por escenario | - | - |
| Delimitación de parcelas y coordenadas (`RF-01`) | CRUD | CRUD | Lectura / Edición técnica | Lectura (Propias) | Lectura |
| Suelos, cultivos y prácticas agrícolas (`RF-03`) | CRUD | CRUD | Lectura | Lectura (Propias) | Lectura |
| Registro/importación de precipitación (`RF-04`) | CRUD | CRUD | CRUD (Escenarios) | Lectura (Propias) | Lectura |
| Importación DEM y procesamiento topográfico 3D (`RF-02`, `RF-05`) | CRUD | Crear / Ver | CRUD / Reprocesar | Lectura 2D/3D (Propias) | Lectura 2D/3D |
| Ejecución de simulaciones y riesgo (`RF-06`, `RF-07`, `RF-08`) | CRUD | Lectura | Ejecutar / Calibrar / Guardar | Consultar (Propias) | Consultar |
| Comparación de escenarios (`RF-09`) | Sí | Sí | Crear / Guardar Vistas | Explorar (Propias) | Explorar |
| Generación y exportación de reportes PDF/Excel (`RF-10`) | Sí | Sí | Sí | Sí (Propias) | Sí |

---

## 5. Historias de Usuario Exhaustivas (Mapeadas a `RF-01` – `RF-11`)

### Módulo 1: Gestión de Información Geográfica (`RF-01` — Prioridad Alta)
1. Como **Técnico Agrícola**, quiero registrar manualmente puntos geográficos indicando latitud, longitud y elevación en $\text{m.s.n.m.}$ (`RF-01.1`, `RF-01.2`), para capturar levantamientos puntuales realizados con GPS en campo.
2. Como **Técnico Agrícola**, quiero importar lotes masivos de coordenadas y elevaciones desde archivos CSV, Excel (`.xlsx`), GeoJSON, KML o Shapefile comprimido (`RF-01.3`), para agilizar la carga de levantamientos topográficos sin captura manual.
3. Como **Técnico Agrícola**, quiero que el sistema valide automáticamente los rangos geográficos ($[-90^\circ, 90^\circ]$ latitud, $[-180^\circ, 180^\circ]$ longitud), valores razonables de elevación y topología del polígono sin auto-intersecciones (`RF-01.8`), para evitar errores geométricos antes de cualquier cálculo.
4. Como **Técnico Agrícola**, quiero visualizar todos los puntos topográficos importados sobre un mapa interactivo con capas base satelital y topográfica (`RF-01.4`), para verificar visualmente su distribución espacial sobre el terreno.
5. Como **Técnico Agrícola**, quiero dibujar, editar vértices y eliminar polígonos en el mapa interactivo para delimitar parcelas agrícolas (`RF-01.5`), registrando su nombre, clave, propietario/productor y descripción (`RF-01.6`).
6. Como **Técnico Agrícola**, quiero que el sistema calcule automáticamente la superficie exacta (en hectáreas y $\text{m}^2$) y el perímetro del polígono delimitado usando proyección métrica UTM / cálculo geodésico (`RF-01.7`), para obtener medidas reales libres de distorsión angular.
7. Como **Analista Hidrológico** o **Productor Agrícola**, quiero buscar, filtrar y seleccionar parcelas específicas desde un selector espacial o listado (`RF-01.9`), para ejecutar o consultar análisis independientes por terreno.

### Módulo 2: Modelos Tridimensionales del Terreno (`RF-02` — Prioridad Alta)
8. Como **Analista Hidrológico**, quiero importar Modelos Digitales de Elevación (DEM) en formato GeoTIFF (`.tif`) asociados a una parcela y su margen colindante (`RF-02.1`, `RF-02.2`), para contar con una superficie continua de alta fidelidad.
9. Como **Analista Hidrológico**, quiero generar automáticamente una superficie raster DEM interpolada (mediante triangulación Delaunay/TIN o IDW) a partir de los puntos de latitud, longitud y elevación registrados cuando no exista un GeoTIFF previo (`RF-02.3`), para construir el modelo del terreno desde levantamientos topográficos básicos.
10. Como **Usuario del sistema**, quiero visualizar el terreno de la parcela en un visor tridimensional interactivo (`RF-02.4`) que permita acercar, alejar, desplazar, rotar $360^\circ$, inclinar la cámara y ajustar el factor de exageración vertical (`RF-02.5`), para inspeccionar el relieve desde cualquier ángulo.
11. Como **Analista Hidrológico**, quiero visualizar sobre el terreno 2D y la malla 3D mapas de elevación con escalas hipsométricas de colores y proyección de curvas de nivel en el plano base (`RF-02.6`), identificando automáticamente las cotas máximas (crestas/partes altas) y mínimas (partes bajas) de la parcela (`RF-02.7`).
12. Como **Analista Hidrológico**, quiero generar y alternar mapas de pendientes expresados tanto en grados ($^\circ$) como en porcentaje ($\%$) (`RF-02.8`), para evaluar la inclinación de cada sector agrícola.
13. Como **Analista Hidrológico**, quiero que el sistema detecte y resalte las depresiones topográficas o sumideros cerrados (*sinks*) calculando su profundidad y volumen máximo de retención antes del desborde (`RF-02.9`), para anticipar zonas naturales de encharcamiento.
14. Como **Usuario del sistema**, quiero superponer dinámicamente cualquier capa hidrológica (flujo, acumulación, lámina escurrida, riesgo de inundación/erosión o imagen satelital) directamente sobre la malla tridimensional del terreno (`RF-02.10`), para correlacionar visualmente la forma del relieve con el comportamiento del agua.

### Módulo 3: Gestión Física y Agronómica de Parcelas (`RF-03` — Prioridad Alta)
15. Como **Técnico Agrícola**, quiero registrar y zonificar dentro de cada parcela el tipo de suelo, su textura edáfica (arenoso, franco-arenoso, franco, franco-limoso, limoso, franco-arcilloso, arcilloso), permeabilidad, Grupo Hidrológico de Suelo (`A`, `B`, `C`, `D`) y capacidad de infiltración en $\text{mm/h}$ (`RF-03.1`, `RF-03.2`, `RF-03.3`, `RF-03.4`), para alimentar con rigor los modelos de infiltración y escurrimiento.
16. Como **Técnico Agrícola**, quiero registrar el uso del suelo, tipo de cultivo establecido, porcentaje/densidad de cobertura vegetal y condición de la superficie (suelo desnudo/barbecho, vegetación, rastrojo, caminos rurales o infraestructura impermeable) (`RF-03.5`, `RF-03.6`, `RF-03.7`), para reflejar la interceptación y rugosidad superficial real del campo.
17. Como **Técnico Agrícola**, quiero registrar las prácticas de manejo y conservación presentes en la parcela (surcos a favor de pendiente, cultivo en contorno/curvas de nivel, terrazas, drenes o labranza de conservación) (`RF-03.8`), para que el sistema ajuste el Número de Curva ($CN$) y el factor de prácticas erosivas ($P$).
18. Como **Técnico Agrícola**, quiero consultar y actualizar las propiedades edáficas y agrícolas cuando cambie el ciclo de cultivo o el manejo del suelo (`RF-03.9`), manteniendo un **historial versionado inmutable** de todas las modificaciones con fecha, autor y valores previos (`RF-03.10`), para comparar distintos periodos agrícolas sin corromper simulaciones pasadas.

### Módulo 4: Registro de Información de Precipitación Pluvial (`RF-04` — Prioridad Alta)
19. Como **Técnico Agrícola**, quiero dar de alta estaciones meteorológicas o pluviómetros georreferenciados (latitud, longitud, altitud, nombre/código) (`RF-04.5`, `RF-04.6`), para vincular automáticamente cada parcela con las mediciones pluviales cercanas.
20. Como **Técnico Agrícola**, quiero registrar eventos de lluvia mediante formularios manuales (`RF-04.7`) capturando precipitación acumulada ($\text{mm}$), intensidad media o máxima ($\text{mm/h}$), duración y marcas de tiempo de inicio y fin (`RF-04.1` a `RF-04.4`), validando consistencia numérica, positividad y coherencia de unidades (`RF-04.11`).
21. Como **Técnico Agrícola**, quiero importar series históricas extensas de precipitación desde archivos CSV o Excel (`RF-04.8`, `RF-04.9`), detectando registros duplicados o fuera de rango antes de confirmar la ingesta.
22. Como **Analista Hidrológico** o **Técnico Agrícola**, quiero consultar y graficar eventos y acumulados de lluvia filtrando por estación, parcela asociada, día, mes, año o ciclo agrícola (`RF-04.10`), para seleccionar eventos históricos representativos o calcular la humedad antecedente de 5 días ($P_5$).

### Módulo 5: Análisis de Pendientes y Dirección del Flujo Superficial (`RF-05` — Prioridad Alta)
23. Como **Analista Hidrológico**, quiero procesar el DEM acondicionado de la parcela para obtener la pendiente local y el vector de máximo descenso topográfico en cada celda (`RF-05.1`, `RF-05.2`), calculando las matrices de dirección de flujo mediante los algoritmos `D8` y `D-Infinity` (`RF-05.3`).
24. Como **Analista Hidrológico**, quiero calcular la matriz de acumulación de flujo superficial (`RF-05.5`) y extraer automáticamente la red vectorial de rutas naturales de escurrimiento y cauces principales de drenaje según un umbral de área aportante configurable (`RF-05.4`, `RF-05.6`).
25. Como **Analista Hidrológico**, quiero que el sistema identifique y marque los nodos donde convergen múltiples rutas de flujo y los puntos críticos de concentración o salida de agua en los linderos de la parcela (`RF-05.7`, `RF-05.8`).
26. Como **Usuario del sistema**, quiero visualizar las rutas de escurrimiento mediante líneas vectoriales direccionadas (con grosor proporcional al flujo acumulado y animación opcional de sentido de avance) tanto sobre el mapa 2D (`RF-05.9`) como proyectadas en relieve sobre el modelo 3D (`RF-05.10`).

### Módulo 6: Simulación y Cálculo del Escurrimiento Superficial (`RF-06` — Funcionalidad Principal)
27. Como **Analista Hidrológico**, quiero configurar y ejecutar escenarios de simulación combinando una versión específica de parcela (topografía DEM + suelo + cobertura + práctica agrícola) con un evento de precipitación histórico medido o una tormenta sintética de intensidad y duración definidas (`RF-06.1` a `RF-06.5`, `RF-06.9`).
28. Como **Analista Hidrológico**, quiero que el motor hidrológico ejecute el **Método del Número de Curva (SCS-CN)** celda a celda y agregado por parcela para estimar la abstracción inicial ($I_a$), la lámina de agua infiltrada/retenida ($\text{mm}$) (`RF-06.6`) y la lámina y volumen total de escurrimiento superficial directo ($\text{mm}$ y $\text{m}^3$) (`RF-06.7`).
29. Como **Analista Hidrológico**, quiero que el sistema calcule el **caudal máximo instantáneo ($Q_p$ en $\text{m}^3/\text{s}$ y $\text{L/s}$)** mediante el **Método Racional** (o Hidrograma Unitario SCS cuando aplique), verificando automáticamente que la superficie y duración del evento cumplan las condiciones técnicas de validez del método (`RF-06`).
30. Como **Analista Hidrológico**, quiero que el sistema pondere la acumulación topográfica de flujo con la lluvia efectiva generada en cada celda para cuantificar la acumulación espacial de agua en las distintas zonas y depresiones del terreno (`RF-06.8`), renderizándola en mapas 2D y sobre el modelo 3D (`RF-06.11`, `RF-06.12`).
31. Como **Usuario del sistema**, quiero ver en toda tarjeta de indicadores, leyenda cartográfica y tabla numérica sellos visuales inequívocos que diferencien los **Datos Medidos** (ej. lluvia de estación, cotas GPS) de los **Resultados Estimados** por modelos matemáticos, incluyendo metadatos de resolución del DEM y supuestos del modelo (`RF-06` - Consideración importante).

### Módulo 7: Generación de Mapas de Escurrimiento Superficial (`RF-07` — Funcionalidad Principal)
32. Como **Usuario del sistema**, quiero conmutar en el selector de capas hidrológicas entre mapas temáticos de: dirección de flujo (`RF-07.1`), acumulación de flujo (`RF-07.2`), pendientes en grados/porcentaje (`RF-07.3`), lámina/concentración de escurrimiento (`RF-07.4`) y rutas principales de desplazamiento (`RF-07.6`) (`RF-07.7`).
33. Como **Usuario del sistema**, quiero visualizar cada variable hidrológica con paletas de colores semánticas graduadas, leyenda numérica interactiva, control de opacidad e inspección de valor exacto al pasar el cursor por cualquier coordenada (`RF-07.5`), sobre fondos satelitales, mapas topográficos 2D (`RF-07.8`) o sobre el modelo 3D (`RF-07.9`).
34. Como **Analista Hidrológico** o **Productor Agrícola**, quiero exportar la vista actual del mapa (con norte geográfico, barra de escala gráfica, coordenadas, leyenda, fecha y sello de estimación) como imagen de alta resolución (`PNG`) o lámina cartográfica `PDF` (`RF-07.10`).

### Módulo 8: Identificación de Zonas Susceptibles a Inundación y Erosión (`RF-08` — Prioridad Alta)
35. Como **Analista Hidrológico**, quiero que el sistema identifique espacialmente las áreas propensas a inundación/encharcamiento integrando zonas bajas/depresiones (`RF-08.1`), alta acumulación de flujo (`RF-08.2`), Índice Topográfico de Humedad (`TWI`) y baja capacidad de infiltración del suelo.
36. Como **Analista Hidrológico**, quiero que el sistema identifique las zonas potencialmente susceptibles a erosión hídrica combinando áreas de pendiente pronunciada (`RF-08.3`), concentración de flujo superficial (`SPI`) y factores edáficos/cobertura vegetal (`RUSLE`) (`RF-08.4`), así como posibles puntos críticos de desbordamiento (`RF-08.5`).
37. Como **Analista Hidrológico**, quiero ajustar los umbrales de clasificación en cinco niveles de susceptibilidad (`Muy Baja`, `Baja`, `Media`, `Alta`, `Muy Alta`) (`RF-08.6`), generando mapas semafóricos de riesgo potencial (`RF-08.7`) y tablas estadísticas automáticas de hectáreas y porcentaje de parcela afectado por nivel (`RF-08.8`).
38. Como **Analista Hidrológico** o **Productor Agrícola**, quiero identificar en el mapa los puntos del perímetro por donde ingresa escurrimiento superficial proveniente de terrenos colindantes aguas arriba (cuando el DEM abarque el área aportante circundante) (`RF-08.9`), y obtener un resumen focalizado de las sub-zonas prioritarias que requieren obras de drenaje o conservación de suelo (`RF-08.10`).

### Módulo 9: Análisis y Comparación de Escenarios de Precipitación (`RF-09`)
39. Como **Analista Hidrológico**, quiero ejecutar lotes comparativos sobre una misma parcela evaluando escenarios de lluvia de **baja, media y alta intensidad** (o distintos eventos históricos registrados) (`RF-09.1`, `RF-09.2`, `RF-09.3`), y también comparar un mismo escenario de lluvia entre distintos **periodos o manejos agrícolas** (ej. suelo desnudo vs. cultivo con terrazas) (`RF-09.9`).
40. Como **Usuario del sistema**, quiero visualizar una pantalla comparativa lado a lado (*split-view* sincronizado en 2D/3D) y tablas diferenciales ($\Delta$) que contrasten volúmenes escurridos e infiltrados (`RF-09.4`), extensión de áreas de acumulación/riesgo (`RF-09.5`), activación o cambios en rutas secundarias de escurrimiento (`RF-09.6`) y gráficas conjuntas de precipitación vs. escurrimiento (`RF-09.7`), pudiendo reabrir cualquier simulación desde el historial (`RF-09.8`).

### Módulo 10: Generación de Reportes Técnicos (`RF-10`)
41. Como **Usuario autorizado**, quiero configurar y generar reportes técnicos modulares que incluyan: ficha topográfica, elevaciones y pendientes (`RF-10.1`, `RF-10.2`), resumen de precipitación utilizada (`RF-10.3`), mapas y métricas de dirección/acumulación de flujo (`RF-10.4`), balance volumétrico de infiltración y escurrimiento (`RF-10.5`) y diagnóstico de zonas susceptibles a inundación y erosión con superficie afectada (`RF-10.6`).
42. Como **Usuario autorizado**, quiero descargar dichos reportes integrando mapas renderizados, gráficas estadísticas, tablas resumen y nota metodológica de estimación (`RF-10.7`) tanto en formato **PDF técnico listo para impresión** como en **libro Excel (`.xlsx`) estructurado por hojas** (`RF-10.8`).

### Módulo 11: Administración, Seguridad y Respaldos (`RF-11`)
43. Como **Usuario**, quiero iniciar y cerrar sesión de forma segura con credenciales cifradas y tokens de sesión con expiración controlada (`RF-11.1`), contando con flujo seguro de recuperación/actualización de contraseña.
44. Como **Administrador**, quiero crear, editar, desactivar cuentas de usuario, restablecer contraseñas, asignar roles (`RF-11.2`, `RF-11.3`) y vincular parcelas específicas a Productores, Técnicos y Usuarios de Consulta (`RF-11.4`), garantizando que ningún usuario acceda a información geográfica o hidrológica ajena a sus permisos (`RF-11.6`).
45. Como **Administrador**, quiero auditar la bitácora completa de simulaciones ejecutadas y cambios en parcelas (`RF-11.5`), así como monitorear y disparar respaldos periódicos automatizados de la base de datos espacial y de los archivos raster/reportes (`RF-11.7`).

---

## 6. Decisiones de Implementación y Módulos Profundos (Deep Modules)

Siguiendo el principio de **módulos profundos** (interfaces simples y estables que encapsulan lógica matemática y geoespacial compleja y aislable), el sistema se descompone en 7 módulos centrales:

1. **`GeoParcelModule` (Gestión Espacial y Parcelaria):** Encapsula validación geométrica OGC, reproyección automática WGS84 $\leftrightarrow$ UTM local, cálculo exacto de áreas/perímetros y versionado histórico inmutable (`ParcelSnapshot`) de suelos, cultivos y prácticas de manejo.
2. **`TerrainDEMEngine` (Motor Topográfico y Malla 3D):** Recibe ya sea un GeoTIFF o una nube de puntos validada; ejecuta interpolación (TIN/IDW), recorte con buffer hidrológico, detección de sumideros reales (*sink depth*), acondicionamiento hidrológico sin depresiones espurias, cálculo de pendientes (grados y $\%$) y exportación a Cloud-Optimized GeoTIFF (`COG`) + malla optimizada para renderizado 3D.
3. **`FlowRoutingEngine` (Motor de Flujo Superficial):** Recibe un DEM acondicionado y produce grillas de dirección de flujo (`D8` y `D-Infinity`), acumulación de área aportante, extracción vectorial de cauces naturales, nodos de convergencia, entradas de flujo externo en linderos y Tiempo de Concentración ($T_c$).
4. **`HydroSimulationEngine` (Motor de Simulación Hidrológica):** Función pura y determinista en su núcleo numérico que toma una instantánea de parcela + matrices topográficas + evento de lluvia, valida restricciones de método, calcula grillas de Número de Curva ($CN$ ajustado por $AMC$), lámina infiltrada, lámina escurrida ($Q$), acumulación ponderada de volumen ($V$) y caudal máximo ($Q_p$).
5. **`RiskAssessmentEngine` (Motor de Susceptibilidad):** Cruza las salidas topográficas (`TWI`, `SPI`, *sink depth*, pendiente) y edáficas/hidrológicas contra perfiles de umbrales configurables para generar rasters clasificados de riesgo de inundación y erosión hídrica, junto con la zonificación estadística de hectáreas afectadas.
6. **`ReportingAndExportService` (Motor de Reportes y Cartografía):** Compone documentos técnicos `PDF` (con renderizado cartográfico estático, leyendas, gráficas y sellos de trazabilidad *Medido vs. Estimado*) y libros `XLSX` multi-pestaña.
7. **`IdentityAndGovernanceModule` (Seguridad, RBAC y Respaldos):** Gestiona autenticación JWT/Refresh, autorización basada en roles y pertenencia de parcela (*Row/Resource-level authorization*), bitácora de auditoría y programación de respaldos.

---

## 7. Requerimientos No Funcionales (RNF)

* **RNF-01 (Precisión Numérica):** Cálculos internos de elevación, pendientes y láminas hidrológicas en punto flotante de 64 bits (`float64`) o `float32` con manejo explícito de valores `NoData` para evitar artefactos en los bordes del polígono.
* **RNF-02 (Escalabilidad de Archivos):** Soporte de carga de archivos DEM GeoTIFF de hasta $500\text{ MB}$ por parcela mediante subida multiparte directa a almacenamiento de objetos y renderizado progresivo por teselas (`COG` + `TiTiler`).
* **RNF-03 (Ejecución Asíncrona No Bloqueante):** Ningún procesamiento de DEM, simulación hidrológica ni generación de PDF deberá bloquear peticiones HTTP; todo proceso $> 2\text{ s}$ se encola en workers dedicados reportando estado (`PENDIENTE`, `PROCESANDO`, `COMPLETADO`, `ERROR`) en tiempo real.
* **RNF-04 (Seguridad de la Información):** Comunicaciones bajo TLS 1.3, contraseñas con hash `Argon2id`, validación estricta de permisos a nivel de parcela en cada endpoint y URLs pre-firmadas temporales para descarga de rasters y reportes.
* **RNF-05 (Respaldos y Recuperación):** Respaldo automático diario incremental y semanal completo de PostgreSQL/PostGIS y del bucket de objetos (rasters y reportes), con retención mínima de 30 días (`RF-11.7`).

---

## 8. Estrategia de Pruebas (Testing Decisions)

Un buen conjunto de pruebas valida **comportamiento externo y leyes físicas/matemáticas invariantes**, evitando acoplarse a detalles internos de implementación:

1. **Pruebas Unitarias Científicas Deterministas (`HydroSimulationEngine`, `RiskAssessmentEngine`):**
   * Verificación exacta contra casos publicados en el manual *USDA-NRCS TR-55* (tablas $CN$, conversiones $AMC\text{ I/III}$, umbral $P \le I_a \implies Q = 0$, conservación estricta de masa $P = Q + I_a + F$).
   * Validación de reglas de borde del Método Racional (rechazo o advertencia cuando $A > 200\text{ ha}$ o $D < T_c$).
2. **Pruebas Geométricas y Sintéticas de Terreno (`TerrainDEMEngine`, `FlowRoutingEngine`):**
   * Uso de **DEMs sintéticos matemáticos** cuya respuesta analítica se conoce de antemano:
     * *Plano inclinado uniforme* (ej. pendiente exacta del $5\%$ hacia el Sur): verificar que todas las celdas reporten $5\%$ de pendiente y dirección de flujo sur.
     * *Cuenca en V simétrica (V-Catchment)* con canal central: verificar convergencia exacta hacia el eje central y conteo exacto de celdas acumuladas en el punto de salida.
     * *Terreno con depresión cerrada conocida*: verificar cálculo exacto de profundidad y volumen del sumidero.
3. **Pruebas de Integración Espacial y RBAC (`GeoParcelModule`, `IdentityAndGovernanceModule`):**
   * Verificación en PostGIS real (vía contenedores de prueba) de cálculo de hectáreas en distintas latitudes, rechazo de polígonos auto-intersectantes y aislamiento estricto (un `PRODUCER` nunca puede leer ni simular parcelas de otro productor).
4. **Pruebas End-to-End (E2E):**
   * Flujo crítico completo: Crear parcela $\rightarrow$ Cargar DEM + Suelo + Lluvia $\rightarrow$ Ejecutar simulación $\rightarrow$ Verificar visualización de capas y etiquetas *Medido/Estimado* $\rightarrow$ Exportar PDF y Excel.

---

## 9. Fuera de Alcance Inicial (Out of Scope) y Hoja de Ruta

### Fuera de Alcance para v1.0
* Modelación hidráulica bidimensional dinámica de onda completa en tiempo real (ecuaciones completas de *Saint-Venant / Shallow Water Equations* paso a paso por segundo tipo HEC-RAS 2D), optando en v1.0 por los métodos solicitados (**SCS-CN distribuido, Método Racional y Acumulación Topográfica Ponderada**), dejando la modelación hidrodinámica temporal distribuida como ampliación modular para v2.0 (tal como prevé `RF-06`).
* Modelación de flujo de agua subterránea profunda / acuíferos freáticos regionales (el sistema modela infiltración superficial y retención edáfica, no hidrogeología profunda).
* Integración hardware directa IoT propietaria con sensores en tiempo real en v1.0 (cubierto en v1.0 vía registro e importación estándar CSV/Excel y preparado por API REST para futura ingesta automática).

### Fases Recomendadas de Construcción
* **Fase 1 (Cimientos GIS y Parcelas):** Autenticación/RBAC (`RF-11`), gestión de parcelas, coordenadas, polígonos, cálculo de áreas y versionado de suelos/cultivos (`RF-01`, `RF-03`).
* **Fase 2 (Motor Topográfico y Visor 3D):** Ingesta/interpolación de DEM, cálculo de pendientes, depresiones, dirección/acumulación de flujo (`D8`/`D-Infinity`) y Visor Web 2D/3D con superposición de capas (`RF-02`, `RF-05`).
* **Fase 3 (Motor Hidrológico y Riesgo):** Precipitación (`RF-04`), motor de simulación SCS-CN y Racional (`RF-06`), mapas de escurrimiento (`RF-07`) y susceptibilidad a inundación y erosión (`RF-08`).
* **Fase 4 (Análisis Comparativo y Reportes):** Comparador multi-escenario/multi-periodo (`RF-09`), motor de reportes PDF/Excel (`RF-10`) y automatización de respaldos (`RF-11.7`).
