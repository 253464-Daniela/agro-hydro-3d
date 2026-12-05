# Reglas de Negocio y Formulación Hidrológica
## Plataforma Web para el Análisis del Escurrimiento Superficial en Terrenos Agrícolas

Este documento establece las reglas deterministas, invariantes físicas, validaciones de datos y ecuaciones matemáticas que gobiernan el comportamiento del sistema. Cada regla posee un identificador único (`RN-*`) para su trazabilidad directa en código fuente y pruebas automatizadas.

---

## 1. Reglas Geoespaciales y de Delimitación de Parcelas (`RN-GEO`)

* **`RN-GEO-01` (Validez de Coordenadas Geográficas):**
  Todo punto geográfico ingresado manual o masivamente debe cumplir estrictamente:
  * Latitud $\phi \in [-90.0^\circ, +90.0^\circ]$.
  * Longitud $\lambda \in [-180.0^\circ, +180.0^\circ]$.
  * Elevación $Z \in [-430.0\text{ m.s.n.m.}, +6500.0\text{ m.s.n.m.}]$ (valores fuera de este rango terrestre agrícola serán rechazados como error de captura o unidades incorrectas).
* **`RN-GEO-02` (Topología Válida de Polígonos de Parcela):**
  Todo polígono de parcela debe cumplir el estándar *OGC Simple Features*:
  1. Tener al menos $4$ vértices (donde el primer y último vértice cierran el anillo).
  2. Ser un polígono simple sin auto-intersecciones (no se permiten figuras en "8" o lazos cruzados; `ST_IsValid(geom) = TRUE`).
  3. Tener una superficie mínima de $100\text{ m}^2$ ($0.01\text{ ha}$) y máxima configurable por organización (por defecto $10,000\text{ ha}$ para procesamiento raster síncrono/asíncrono estándar).
* **`RN-GEO-03` (Prohibición de Cálculos Métricos en Grados Geográficos):**
  Queda prohibido calcular superficies, distancias, longitudes de cauce o pendientes directamente en coordenadas angulares `EPSG:4326`. El sistema determinará automáticamente el código EPSG de la **zona UTM local** a partir de la longitud ($\lambda$) y latitud ($\phi$) del centroide de la parcela:
  $$\text{Zona UTM} = \lfloor \frac{\lambda + 180}{6} \rfloor + 1$$
  Asignando `EPSG:326XX` para el hemisferio norte ($\phi \ge 0$) o `EPSG:327XX` para el hemisferio sur ($\phi < 0$), donde se realizarán todos los cálculos métricos en metros ($\text{m}$), metros cuadrados ($\text{m}^2$) y hectáreas ($1\text{ ha} = 10,000\text{ m}^2$).

---

## 2. Reglas de Modelos Digitales de Elevación y Topografía 3D (`RN-DEM`)

* **`RN-DEM-01` (Densidad Mínima para Interpolación desde Puntos):**
  Cuando el usuario solicite construir un DEM a partir de puntos sueltos $(lat, lon, msnm)$ (`RF-02.3`):
  * Se exigen como mínimo matemático absoluto **$\ge 6$ puntos no colineales** distribuidos dentro o en el borde de la parcela.
  * Si la densidad es menor a $2\text{ puntos/ha}$, el sistema permitirá la generación pero registrará una **Advertencia de Baja Resolución Topográfica** visible en el visor y reportes.
* **`RN-DEM-02` (Cobertura Espacial y Buffer Hidrológico Vecino):**
  Al importar un archivo raster DEM (`GeoTIFF`), su extensión espacial (*bounding box*) debe cubrir al menos el $100\%$ del polígono de la parcela (`ST_Covers(dem_envelope, parcel_geom)`).
  * Si el DEM excede los límites de la parcela, el sistema **no recortará el DEM al ras del polígono antes de calcular la dirección de flujo**, sino que conservará un **buffer topográfico de hasta $200\text{ m}$** alrededor de la parcela (o toda la microcuenca aportante disponible en el DEM). Esto permite detectar escurrimientos externos entrantes desde terrenos cercanos aguas arriba (`RF-08.9`). El recorte visual exacto a la parcela se aplica únicamente en la etapa final de presentación y estadísticas intra-parcela.
* **`RN-DEM-03` (Cálculo Dual de Pendientes):**
  Para cada celda con derivadas parciales de elevación $\frac{\partial z}{\partial x}$ y $\frac{\partial z}{\partial y}$ (método de Horn de $3 \times 3$ vecinos):
  * **Pendiente en porcentaje:**
    $$S_{\%} = \sqrt{\left(\frac{\partial z}{\partial x}\right)^2 + \left(\frac{\partial z}{\partial y}\right)^2} \times 100$$
  * **Pendiente en grados:**
    $$S_{\text{grados}} = \arctan\left(\frac{S_{\%}}{100}\right) \times \frac{180}{\pi}$$
* **`RN-DEM-04` (Separación entre Detección de Depresiones y Acondicionamiento de Flujo):**
  El sistema debe conservar dos productos derivados del DEM:
  1. **Mapa de Depresiones Reales (`Sink Depth`):** Calculado como $\Delta Z = Z_{\text{relleno}} - Z_{\text{original}}$ antes de rutear el flujo. Toda depresión con $\Delta Z \ge 0.05\text{ m}$ (umbral configurable para filtrar ruido sub-centimétrico de sensor) se cataloga como zona potencial de acumulación/estancamiento (`RF-02.9`, `RF-08.1`).
  2. **DEM Hidrológicamente Acondicionado:** Con sumideros resueltos (algoritmo *Priority-Flood / Planchon-Darboux*) y gradiente infinitesimal impuesto en planos perfectos para garantizar que toda celda tenga dirección de flujo definida (`RF-05.3`).
* **`RN-DEM-05` (Integridad de la Exageración Vertical 3D):**
  El ajuste de exageración vertical en el visor 3D es estrictamente una transformación gráfica en el *vertex shader* del cliente; **jamás** modifica los valores de elevación ni las pendientes utilizadas en cálculos o reportes.

---

## 3. Reglas Edafológicas, Agronómicas y de Versionado (`RN-AGR`)

* **`RN-AGR-01` (Cobertura Edáfica Completa sin Solapamientos):**
  Las zonas de suelo/cobertura (`SOIL_COVER_ZONES`) definidas dentro de una parcela no pueden solaparse entre sí y su unión geométrica debe cubrir el $100\%$ de la superficie de la parcela. Si el Técnico Agrícola registra atributos a nivel global de parcela, el sistema crea automáticamente una zona única equivalente al polígono completo.
* **`RN-AGR-02` (Mapeo de Textura e Infiltración a Grupo Hidrológico de Suelo - `HSG`):**
  Si el usuario ingresa textura o tasa de infiltración básica ($f_c$), el sistema sugiere o valida coherencia con los cuatro Grupos Hidrológicos del USDA-NRCS:

| Grupo Hidrológico (`HSG`) | Texturas Típicas Asociadas | Tasa de Infiltración Mínima ($f_c$) | Permeabilidad | Potencial de Escurrimiento |
| :---: | :--- | :---: | :---: | :---: |
| **A** | Arenoso, Arenoso-franco | $> 7.6\text{ mm/h}$ | Alta | Bajo |
| **B** | Franco-limoso, Franco | $3.8 - 7.6\text{ mm/h}$ | Moderada | Moderado |
| **C** | Franco-arcilloso, Franco-arenoso-arcilloso | $1.3 - 3.8\text{ mm/h}$ | Baja | Moderadamente Alto |
| **D** | Arcilloso, Limo-arcilloso, Suelos someros | $< 1.3\text{ mm/h}$ | Muy Baja | Alto |

* **`RN-AGR-03` (Determinación Tabular de Número de Curva Base $CN_{II}$):**
  Cada combinación de `Uso/Cobertura` + `Práctica Agrícola` + `Condición Hidrológica` + `Grupo Hidrológico (A, B, C, D)` obtiene su $CN_{II}$ base del catálogo normativo (basado en USDA-NRCS TR-55 para terrenos agrícolas), restringido siempre al dominio $30 \le CN \le 100$:

| Cobertura / Uso Agrícola | Práctica de Manejo | Condición | HSG A | HSG B | HSG C | HSG D |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Suelo desnudo / Barbecho** | Surco recto | - | 77 | 86 | 91 | 94 |
| ** Suelo con rastrojo** | Labranza conservación | Buena | 74 | 83 | 88 | 90 |
| **Cultivos en hilera (ej. maíz, soya, hortalizas)** | Surco recto | Mala / Buena | 72 / 67 | 81 / 78 | 88 / 85 | 91 / 89 |
| **Cultivos en hilera** | En contorno (curvas a nivel) | Mala / Buena | 70 / 65 | 79 / 75 | 84 / 82 | 88 / 86 |
| **Cultivos en hilera** | En contorno + Terrazas | Mala / Buena | 66 / 62 | 74 / 71 | 80 / 78 | 82 / 81 |
| **Granos pequeños (ej. trigo, cebada, avena)** | Surco recto | Mala / Buena | 65 / 63 | 76 / 75 | 84 / 83 | 88 / 87 |
| **Granos pequeños** | En contorno + Terrazas | Mala / Buena | 61 / 59 | 72 / 70 | 79 / 78 | 82 / 81 |
| **Pastizal / Pradera** | Sin labranza | Mala / Buena | 68 / 39 | 79 / 61 | 86 / 74 | 89 / 80 |
| **Vegetación arbórea / Monte** | Natural | Buena | 30 | 55 | 70 | 77 |
| **Caminos rurales de tierra** | Compactado | - | 72 | 82 | 87 | 89 |
| **Caminos de grava / Superficie dura** | Impermeable parcial | - | 76 | 85 | 89 | 91 |

* **`RN-AGR-04` (Inmutabilidad Histórica de Parcelas - `RF-03.10`):**
  Cada vez que se modifique el suelo, cultivo, cobertura o práctica agrícola de una parcela, el sistema generará un nuevo registro incremental en `PARCEL_SNAPSHOTS` sin sobrescribir ni destruir los anteriores. Toda simulación guarda clave foránea hacia el `parcel_snapshot_id` vigente en el instante de su ejecución.

---

## 4. Reglas de Precipitación Pluvial (`RN-PLU`)

* **`RN-PLU-01` (Consistencia Física Precipitación-Duración-Intensidad):**
  Todo evento de precipitación debe cumplir:
  1. Precipitación total acumulada $P > 0\text{ mm}$ (límite superior de alerta de plausibilidad física en $1000\text{ mm/evento}$).
  2. Duración del evento $D > 0\text{ horas}$, coincidente con $(\text{FechaFin} - \text{FechaInicio})$ cuando se trate de un evento histórico fechado.
  3. Relación matemática obligatoria para intensidad media:
     $$I_{\text{media}}\text{ (mm/h)} = \frac{P\text{ (mm)}}{D\text{ (horas)}}$$
     Si el usuario captura $P$ y $D$, el sistema calcula $I_{\text{media}}$ automáticamente; si captura los tres con discrepancia $> 1\%$, rechaza el registro indicando inconsistencia dimensional (`RF-04.11`).
* **`RN-PLU-02` (Cálculo Automático de Condición de Humedad Antecedente - `AMC`):**
  Cuando una simulación utilice un evento histórico de una estación meteorológica con registros continuos, el sistema sumará la lluvia de los 5 días previos ($P_5$) para sugerir la condición $AMC$ según temporada agrícola:

| Condición `AMC` | Estado del Suelo | Temporada de Reposo / Seca ($P_5$) | Temporada de Crecimiento Cultivo ($P_5$) |
| :---: | :--- | :---: | :---: |
| **AMC I** | Seco (menor escurrimiento) | $< 12.7\text{ mm}$ | $< 35.6\text{ mm}$ |
| **AMC II** | Normal / Promedio | $12.7\text{ a }27.9\text{ mm}$ | $35.6\text{ a }53.3\text{ mm}$ |
| **AMC III** | Húmedo / Saturado (mayor escurrimiento) | $> 27.9\text{ mm}$ | $> 53.3\text{ mm}$ |

---

## 5. Reglas de Flujo Superficial y Simulación Hidrológica (`RN-HID`)

* **`RN-HID-01` (Ajuste de Número de Curva por Humedad Antecedente):**
  A partir del $CN_{II}$ base de cada celda o zona, el motor ajusta el valor operativo de $CN$ según la condición $AMC$ seleccionada (fórmulas de Chow / Hawkins):
  $$CN_I = \frac{4.2 \cdot CN_{II}}{10 - 0.058 \cdot CN_{II}} \qquad ; \qquad CN_{III} = \frac{23 \cdot CN_{II}}{10 + 0.13 \cdot CN_{II}}$$
* **`RN-HID-02` (Ecuaciones del Método SCS-CN y Umbral de Escurrimiento):**
  Para cada celda $i$ (en modo espacialmente distribuido) o unidad ponderada:
  1. **Retención potencial máxima ($S_i$ en $\text{mm}$):**
     $$S_i = \frac{25400}{CN_i} - 254$$
  2. **Abstracción inicial ($I_{a,i}$ en $\text{mm}$):**
     $$I_{a,i} = \lambda \cdot S_i \quad (\text{donde }\lambda = 0.20\text{ por defecto; configurable en }[0.05, 0.30]\text{ por Analista})$$
  3. **Lámina de escurrimiento directo / lluvia efectiva ($Q_i$ en $\text{mm}$):**
     $$Q_i = \begin{cases} 0 & \text{si } P \le I_{a,i} \\ \dfrac{(P - I_{a,i})^2}{P - I_{a,i} + S_i} & \text{si } P > I_{a,i} \end{cases}$$
  4. **Lámina retenida e infiltrada estimada ($F_{\text{total},i}$ en $\text{mm}$):**
     $$F_{\text{total},i} = P - Q_i$$
     Garantizando de forma invariante el cierre del balance hídrico: $P \equiv Q_i + F_{\text{total},i}$.
  5. **Volumen total de agua escurrida en la parcela ($V$ en $\text{m}^3$):**
     $$V = \sum_{i \in \text{Parcela}} Q_i\text{ (mm)} \times A_{\text{celda}}\text{ (m}^2\text{)} \times 10^{-3}$$
* **`RN-HID-03` (Condiciones Estrictas de Aplicabilidad del Método Racional - `RF-06`):**
  El caudal máximo instantáneo se estima mediante la ecuación del Método Racional en el Sistema Internacional:
  $$Q_p = \frac{C \cdot I \cdot A}{360}$$
  Donde $Q_p$ es el caudal pico ($\text{m}^3/\text{s}$), $C \in (0, 1]$ es el coeficiente de escurrimiento ponderado de la parcela, $I$ es la intensidad de lluvia ($\text{mm/h}$) y $A$ es el área aportante en hectáreas ($\text{ha}$).
  **Restricciones de validación obligatoria:**
  1. **Límite de Superficie:** Si $A > 200\text{ ha}$, el sistema **deshabilitará el Método Racional** (o lo marcará como fuera de rango normativo) indicando que excede el tamaño máximo de microcuenca donde la lluvia e hidrograma triangular son uniformes. Si $80\text{ ha} < A \le 200\text{ ha}$, adjuntará advertencia técnica de precaución.
  2. **Tiempo de Concentración ($T_c$):** Calculado mediante la ecuación de Kirpich sobre el cauce principal de longitud $L\text{ (m)}$ y pendiente media $S_0\text{ (m/m)}$:
     $$T_c\text{ (min)} = 0.01947 \cdot L^{0.77} \cdot S_0^{-0.385}$$
     Si la duración del evento $D < T_c$, no toda la parcela contribuye simultáneamente al punto de salida; el sistema emitirá una advertencia explícita y ajustará el caudal efectivo proporcionalmente o requerirá una duración $D \ge T_c$ para tormentas de diseño.
* **`RN-HID-04` (Extracción de Cauces y Acumulación Espacial Ponderada):**
  * Para trazar las **rutas principales de escurrimiento** (`RF-05.4`, `RF-07.6`), se extrae la red vectorial a partir de las celdas cuya área aportante acumulada supere el umbral configurable (por defecto $A_{\text{umbral}} = \max(0.25\text{ ha}, 1\% \text{ del área de la parcela})$).
  * Para el **mapa cuantitativo de acumulación de escurrimiento** (`RF-06.8`, `RF-07.2`), el algoritmo de acumulación de flujo pondera cada celda por su volumen generado $v_i = Q_i \cdot A_{\text{celda}} \cdot 10^{-3}$, obteniendo en cada píxel los metros cúbicos totales que transitan por él.

---

## 6. Reglas de Susceptibilidad a Inundación y Erosión (`RN-RSK`)

* **`RN-RSK-01` (Índice Compuesto de Susceptibilidad a Inundación - `RF-08.1`, `08.2`):**
  Para cada celda del terreno se calcula el **Índice Topográfico de Humedad (`TWI`)**:
  $$\text{TWI} = \ln\left(\frac{a}{\max(\tan\beta, 0.001)}\right)$$
  Donde $a$ es el área específica de captación por metro de ancho ortogonal ($\text{m}^2/\text{m}$) obtenida con `D-Infinity` y $\beta$ es la pendiente en radianes.
  El **Índice de Susceptibilidad a Inundación ($ISI \in [0, 100]$)** combina mediante normalización min-max ponderada:
  $$ISI = w_1 \cdot \widehat{\text{TWI}} + w_2 \cdot \widehat{\Delta Z}_{\text{depresión}} + w_3 \cdot \widehat{Q}_{\text{acumulado}} + w_4 \cdot \widehat{I}_{\text{impermeabilidad HSG}}$$
  Con pesos base configurables ($w_1 = 0.35$, $w_2 = 0.30$, $w_3 = 0.20$, $w_4 = 0.15$).
* **`RN-RSK-02` (Índice de Susceptibilidad a Erosión Hídrica - `RF-08.3`, `08.4`):**
  Combina el **Índice de Potencia de Flujo (`SPI`)**:
  $$\text{SPI} = a \cdot \tan\beta$$
  junto con la formulación adaptada **RUSLE** ($E_{\text{pot}} = R \cdot K \cdot LS \cdot C_{\text{cob}} \cdot P_{\text{prac}}$), donde el factor topográfico $LS$ se deriva directamente del DEM acondicionado:
  $$LS = \left(\frac{a}{22.13}\right)^{0.4} \cdot \left(\frac{\sin\beta}{0.0896}\right)^{1.3}$$
  Zonas con pendientes elevadas, suelos limosos/franco-limosos desprotegidos ($C_{\text{cob}}$ alto) y surcos a favor de pendiente ($P_{\text{prac}} = 1.0$) reciben los valores máximos de susceptibilidad erosiva.
* **`RN-RSK-03` (Niveles Configurables y Estadísticas de Superficie - `RF-08.6`, `08.8`):**
  Los índices normalizados ($0 - 100$) se clasifican por defecto en 5 niveles editables por el Analista Hidrológico:
  * `MUY_BAJA`: $[0, 20)$ — Verde oscuro
  * `BAJA`: $[20, 40)$ — Verde claro
  * `MEDIA`: $[40, 60)$ — Amarillo
  * `ALTA`: $[60, 80)$ — Naranja
  * `MUY_ALTA`: $[80, 100]$ — Rojo intenso
  La suma de superficies afectadas por los 5 niveles dentro de la parcela debe cuadrar exactamente al $100.0\%$ del área de la parcela.
* **`RN-RSK-04` (Detección de Afectación por Terrenos Vecinos - `RF-08.9`):**
  Si alguna ruta de flujo cruza desde el exterior hacia el interior del lindero de la parcela transportando un área aportante externa $> 0.1\text{ ha}$, el sistema marcará ese punto fronterizo como **Punto de Ingreso de Escurrimiento Externo** y activará una alerta preventiva en el diagnóstico de la parcela.

---

## 7. Reglas de Comparación, Trazabilidad y Seguridad (`RN-TRA` y `RN-SEC`)

* **`RN-TRA-01` (Distinción Obligatoria Dato Medido vs. Resultado Estimado - `RF-06`):**
  Ningún resultado proveniente de interpolación topográfica o simulación hidrológica podrá presentarse como medición directa. Todo indicador y capa en UI, API y reportes PDF/Excel llevará metadato explícito `origin_tag`:
  * **`DATO MEDIDO`:** Coordenadas GPS levantadas, DEM medido original, lluvia registrada en estación meteorológica, análisis físico de suelo ingresado.
  * **`RESULTADO ESTIMADO (MODELO MATEMÁTICO)`:** DEM interpolado, lámina infiltrada, lámina/volumen escurrido, caudal pico, rutas simuladas y mapas de susceptibilidad, acompañados siempre de una nota técnica automática indicando la resolución del DEM empleado (ej. $5\text{ m/píxel}$), método aplicado y condición $AMC$.
* **`RN-SIM-01` (Comparabilidad Válida de Escenarios - `RF-09`):**
  El comparador de escenarios solo permitirá contrastar simulaciones que pertenezcan a la **misma parcela geográfica**, habilitando dos modos analíticos claros:
  1. *Sensibilidad Pluvial:* Misma topografía y manejo agrícola frente a distintos eventos/intensidades de lluvia (Baja vs. Media vs. Alta).
  2. *Impacto de Manejo Agrícola / Temporal:* Misma lluvia de referencia aplicada a dos `ParcelSnapshots` distintos (ej. Suelo desnudo en surco recto vs. Cultivo con terrazas de conservación) para cuantificar cuánta escorrentía y erosión mitiga una intervención agrícola (`RF-09.9`).
* **`RN-SEC-01` (Aislamiento Estricto por Parcela y Rol - `RF-11.3`, `11.6`):**
  * Un usuario con rol `PRODUCER` o `VIEWER` jamás podrá consultar, listar, comparar ni exportar reportes de parcelas que no estén asociadas a su identificador en la tabla `PARCEL_ACCESS`.
  * Las simulaciones completadas son registros de auditoría técnica (`RF-11.5`): no se editan *in-place*; cualquier cambio de parámetros crea una nueva corrida de simulación conservando el historial íntegro.
