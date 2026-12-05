# Glosario del Dominio (Lenguaje Ubicuo)

Este documento define el vocabulario técnico y de negocio estandarizado que debe emplearse de forma consistente en la interfaz de usuario, esquemas de base de datos, contratos de API y código fuente del proyecto.

---

## 1. Conceptos Geoespaciales y Topográficos

* **Parcela (`Parcel`)**: Unidad espacial agrícola delimitada por un polígono cerrado simple sobre la superficie terrestre, perteneciente o asignada a un productor y sujeta a análisis topográfico e hidrológico independiente.
* **Modelo Digital de Elevación (`DEM` - Digital Elevation Model)**: Representación raster matricial continua de la elevación de la superficie del terreno desnudo en metros sobre el nivel del mar ($\text{m.s.n.m.}$), donde cada celda (píxel) posee una resolución espacial definida (ej. $1\text{ m} \times 1\text{ m}$ o $5\text{ m} \times 5\text{ m}$).
* **DEM Acondicionado (`ConditionedDEM`)**: Versión procesada del DEM original en la cual las micro-depresiones espurias han sido rellenadas o drenadas matemáticamente para garantizar la continuidad del flujo superficial hacia los bordes de salida.
* **Buffer Hidrológico (`CatchmentBuffer`)**: Margen espacial adicional alrededor del polígono de la parcela que se incluye durante el procesamiento del DEM para captar escurrimientos entrantes provenientes de terrenos vecinos aguas arriba (`RF-08.9`).
* **Depresión / Sumidero (`Sink` / `Depression`)**: Zona topográfica baja rodeada por celdas de mayor elevación donde el agua tiende a estancarse o acumularse antes de desbordar (`RF-02.9`, `RF-08.1`).
* **Pendiente (`Slope`)**: Inclinación local de la superficie del terreno respecto a la horizontal, expresada tanto en grados sexagesimales ($0^\circ\text{ a }90^\circ$) como en porcentaje ($0\%\text{ a }\infty\%$).
* **Exageración Vertical (`VerticalExaggeration`)**: Factor multiplicador visual aplicado únicamente al eje $Z$ en el visor 3D (ej. $1.5\times$, $3\times$) para facilitar la apreciación humana de micro-relieves en campos agrícolas planos o suaves, sin alterar los cálculos matemáticos subyacentes.
* **COG (`Cloud-Optimized GeoTIFF`)**: Formato de archivo raster georreferenciado optimizado con pirámides internas y fragmentación (*tiling*) que permite lectura parcial por HTTP y renderizado web instantáneo a distintas escalas de zoom.

---

## 2. Conceptos Edafológicos y Agronómicos

* **Unidad de Suelo y Cobertura (`LandUnit` / `SoilZone`)**: Subdivisión espacial (o totalidad) de una parcela caracterizada por una combinación específica de textura de suelo, uso/cobertura vegetal y práctica de manejo agrícola.
* **Textura del Suelo (`SoilTexture`)**: Proporción relativa de partículas de arena, limo y arcilla en el suelo (arenoso, franco-arenoso, franco, franco-limoso, limoso, franco-arcilloso, arcilloso), determinante de la permeabilidad y erodabilidad.
* **Grupo Hidrológico de Suelo (`HSG` - Hydrologic Soil Group)**: Clasificación estandarizada por el USDA-NRCS en cuatro categorías (`A`, `B`, `C`, `D`) según su tasa mínima de infiltración y potencial de generación de escurrimiento superficial (siendo `A` el más permeable y `D` el más impermeable).
* **Capacidad de Infiltración (`InfiltrationCapacity`)**: Velocidad máxima a la cual el suelo puede absorber agua de lluvia en un estado dado, medida en milímetros por hora ($\text{mm/h}$).
* **Práctica de Conservación (`ConservationPractice`)**: Intervención física o agronómica sobre el terreno (surcos rectos, cultivo en contorno/curvas de nivel, terrazas agrícolas, labranza mínima/cobertura de rastrojo) que modifica la velocidad del flujo, la retención superficial y la erosión.
* **Instantánea de Parcela (`ParcelSnapshot`)**: Registro histórico inmutable del estado físico y agronómico de una parcela en una fecha determinada (`RF-03.10`), vinculado a cada simulación ejecutada para garantizar reproducibilidad exacta.

---

## 3. Conceptos Meteorológicos e Hidrológicos

* **Evento de Precipitación (`RainfallEvent`)**: Episodio de lluvia definido por una lámina acumulada ($P$ en $\text{mm}$), duración ($D$ en horas/minutos), intensidad media o serie temporal ($I$ en $\text{mm/h}$), fecha/hora de inicio-fin y origen (`MEDIDO` por estación/pluviómetro vs. `SINTETICO` para escenarios de diseño).
* **Condición de Humedad Antecedente (`AMC` - Antecedent Moisture Condition)**: Estado de saturación previa del suelo antes del evento de lluvia (`AMC I` seco, `AMC II` normal/promedio, `AMC III` húmedo/saturado), estimado a partir de la lluvia acumulada de los 5 días anteriores ($P_5$).
* **Número de Curva (`CN` - Curve Number)**: Parámetro hidrológico adimensional ($30 \le CN \le 100$) del método SCS-CN que sintetiza la respuesta combinada de Grupo Hidrológico de Suelo, cobertura vegetal, práctica agrícola y condición de humedad antecedente.
* **Abstracción Inicial (`Ia` - Initial Abstraction)**: Cantidad de lluvia en milímetros retenida antes de que comience el escurrimiento superficial (intercepción del follaje, almacenamiento en micro-depresiones e infiltración inicial).
* **Lámina de Escurrimiento Directo / Lluvia Efectiva (`RunoffDepth`, $Q$)**: Fracción de la precipitación total (expresada en $\text{mm}$) que no se infiltra ni queda retenida superficialmente y fluye sobre el terreno.
* **Volumen Escurrido (`RunoffVolume`, $V$)**: Cantidad total estimada de agua que escurre superficialmente en una parcela o zona durante un evento, expresada en metros cúbicos ($\text{m}^3$) o litros.
* **Dirección de Flujo (`FlowDirection`)**: Vector o codificación matricial (`D8` unidireccional o `D-Infinity` continua) que indica hacia qué celda(s) vecina(s) desciende el agua por gravedad.
* **Acumulación de Flujo (`FlowAccumulation`)**: Medida en cada celda del terreno de la superficie total aguas arriba (o volumen ponderado de lluvia efectiva) que drena a través de dicha celda.
* **Ruta Natural de Escurrimiento / Cauce (`DrainagePath`)**: Línea vectorial continua extraída a partir de las celdas cuya acumulación de flujo supera un umbral crítico de formación de canal superficial.
* **Punto de Concentración / Desbordamiento (`PourPoint` / `ConvergenceNode`)**: Ubicación geográfica donde confluyen múltiples rutas de escurrimiento o por donde el flujo acumulado abandona los límites de la parcela.
* **Tiempo de Concentración (`Tc`)**: Tiempo requerido para que una gota de agua caída en el punto hidrológicamente más lejano de la parcela o microcuenca llegue al punto de salida.
* **Caudal Máximo / Pico (`PeakDischarge`, $Q_p$)**: Tasa volumétrica máxima de flujo superficial durante un evento de lluvia, expresada en metros cúbicos por segundo ($\text{m}^3/\text{s}$) o litros por segundo ($\text{L/s}$).

---

## 4. Índices de Susceptibilidad y Trazabilidad

* **Índice Topográfico de Humedad (`TWI` - Topographic Wetness Index)**: Indicador físico ($\ln(a / \tan\beta)$) que cuantifica la propensión de una celda a acumular agua en función de su área aportante específica ($a$) y su pendiente local ($\beta$).
* **Índice de Potencia de Flujo (`SPI` - Stream Power Index)**: Indicador físico ($a \cdot \tan\beta$) que mide el poder erosivo potencial del flujo superficial concentrado.
* **Susceptibilidad (`SusceptibilityLevel`)**: Clasificación categórica configurable del riesgo potencial de inundación o erosión hídrica en una zona (`MUY_BAJA`, `BAJA`, `MEDIA`, `ALTA`, `MUY_ALTA`).
* **Naturaleza del Dato (`DataOriginTag`)**: Distinción obligatoria y visible en toda la plataforma (`RF-06`) entre **Dato Medido** (observación directa en campo: topografía levantada, pluviómetro, muestreo edáfico) y **Resultado Estimado** (salida matemática derivada por interpolación o modelos hidrológicos).
