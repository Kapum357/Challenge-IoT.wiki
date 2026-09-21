# Sistema IoT Integrado de Borde para el Monitoreo Hidrometeorológico Local y Alerta Temprana de Desabastecimiento Hídrico en Sabana Centro

---

## Metadatos del Proyecto

| Parámetro | Detalle |
| :--- | :--- |
| **Institución** | Universidad de La Sabana — Facultad de Ingeniería |
| **Programa / Asignatura** | Internet de las Cosas (IoT) |
| **Autor** | Krish Aaron Purmessur Moros |
| **Ubicación de Referencia** | Provincia de Sabana Centro, Cundinamarca, Colombia (4.81° N, 74.03° W, 2,600 m.s.n.m.) |
| **Alineación ODS** | **ODS 9:** Industria, Innovación e Infraestructura (Metas 9.4 y 9.5) & **ODS 6:** Agua Limpia y Saneamiento |
| **Estándares Aplicados** | ISO/IEC 30141:2018 (IoT Reference Architecture), IEEE Std 1451, RFC 6265, IEC 60529 (IP65), RETIE |
| **Público Objetivo** | Comités Municipales de Gestión del Riesgo (CMGRD), Juntas de Acción Comunal (JAC), Acueductos Veredales |

---

## Estructura de Navegación de la Wiki

```mermaid
flowchart LR
    HOME(["Home"]) --> P1[" 1. Resumen, Motivación y Justificación"]
    HOME --> P2["2. Solución Propuesta y Desarrollo Modular"]
    HOME --> P3["3. Configuración Experimental y Análisis"]

    classDef main fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20;
    classDef sub fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B;
    class HOME main;
    class P1,P2,P3 sub;
```

* **[1. Resumen General, Motivación, Justificación y Estructura de la Documentación](1. Resumen General, Motivación, Justificación y Estructura de la Documentación.md)**: Crisis hídrica en Sabana Centro, fenómeno de El Niño 2026, justificación de ultra bajo costo y premisas de autonomía de borde.
* **[2. Solución Propuesta](2.-Solución-Propuesta.md)**: Arquitectura en 4 capas (ISO/IEC 30141), arquitectura concurrente dual-core FreeRTOS, modelado matemático, diagramas UML esenciales, esquemático con sensor BME280, BOM ($24.00 USD), Business Model Canvas y matriz de trazabilidad con el Challenge #2.
* **[3. Configuración Experimental, Resultados y Análisis](3.-Configuración-Experimental,-Resultados-y-Análisis.md)**: Simulación interactiva en Wokwi, suite de pruebas unitarias C++, auditoría técnica de firmware y hoja de ruta de despliegue.
* **[4. Autoevaluación del protocolo de pruebas, con base en el banco de pruebas anterior. ]()**## Evapotranspiración potencial: método de Hargreaves-Samani robusto

En el Challenge #1 se empleó una fórmula simplificada de evapotranspiración
potencial (ET₀), alimentada con entradas sintéticas: día juliano fijo
(J = 180) y temperaturas máxima/mínima estimadas como
$T_{inst} \pm 4\,^{\circ}\mathrm{C}$. Para el Challenge #2 se usa la ecuación
completa de Hargreaves-Samani, con todas sus entradas calculadas a partir de
datos reales del sitio y del instante, sin sensor de radiación dedicado.

### Radiación extraterrestre real ($R_a$)

La radiación extraterrestre se calcula con la ecuación astronómica de la
FAO-56, evaluada con la latitud real del punto crítico y el día juliano real
obtenido por RTC sincronizado con NTP:

$$
R_a = \frac{24 \cdot 60}{\pi} \, G_{sc} \, d_r \,
\Big[ \omega_s \sin(\varphi)\sin(\delta) + \cos(\varphi)\cos(\delta)\sin(\omega_s) \Big]
$$

donde:

$$
G_{sc} = 0.0820~\text{MJ}\,\text{m}^{-2}\,\text{min}^{-1} \quad \text{(constante solar)}
$$

$$
d_r = 1 + 0.033 \cos\!\left(\frac{2\pi J}{365}\right) \quad \text{(distancia relativa inversa Tierra-Sol)}
$$

$$
\delta = 0.409 \sin\!\left(\frac{2\pi J}{365} - 1.39\right) \quad \text{(declinación solar)}
$$

$$
\omega_s = \arccos\!\big(-\tan(\varphi)\tan(\delta)\big) \quad \text{(ángulo horario de salida del sol)}
$$

con $\varphi$ la latitud del punto crítico en radianes (parámetro de
configuración por nodo) y $J \in [1, 366]$ el día juliano real leído del RTC
— reemplazo directo del valor fijo $J = 180$ usado en el Ch1.

### Radiación solar estimada ($R_s$)

Sin sensor dedicado, $R_s$ se deriva de $R_a$ mediante la fórmula de radiación
de Hargreaves:

$$
R_s = k_{Rs} \, R_a \, \sqrt{T_{max} - T_{min}}
$$

donde el coeficiente empírico $k_{Rs}$ toma el valor:

| Tipo de sitio | $k_{Rs}$ |
|---|---|
| Interior (caso de Sabana Centro) | 0.16 |
| Costero | 0.19 |

Este coeficiente es el único valor no derivado directamente del sitio y se
documenta explícitamente aquí, con su referencia bibliográfica (ver abajo).

### Ecuación completa de Hargreaves-Samani

$$
ET_0 = 0.0023 \, (T_{mean} + 17.8) \, \sqrt{T_{max} - T_{min}} \; R_a
$$

con $R_a$ expresado en **mm/día equivalente**, convertido desde
$\text{MJ}\,\text{m}^{-2}\,\text{d}^{-1}$ mediante:

$$
R_a\,[\text{mm/día}] = 0.408 \; R_a\,[\text{MJ}\,\text{m}^{-2}\,\text{d}^{-1}]
$$

y

$$
T_{mean} = \frac{T_{max} + T_{min}}{2}
$$

El coeficiente 0.0023, el término de desplazamiento +17.8 y el factor de
conversión 0.408 son parte de la ecuación original y no deben sustituirse por
una proporción ad-hoc, ya que eso degradaría el método de nuevo a una fórmula
simplificada.

### Entradas obtenidas en firmware

- **$T_{max}$, $T_{min}$ reales**: calculadas sobre una ventana móvil de 24
  horas de lecturas del BME280 (muestreo cada 60 s), reiniciada a medianoche
  real (RTC). Reemplaza el valor sintético $T_{inst} \pm 4\,^{\circ}\mathrm{C}$
  del Ch1.
- **$J$ (día juliano)**: obtenido del RTC, sincronizado por NTP al conectarse
  a la WLAN.
- **$\varphi$ (latitud)**: constante de configuración por nodo, calculada una
  única vez a partir de las coordenadas GPS del punto crítico.

### Ejemplo numérico (Sabana Centro, $\varphi \approx 4.86^{\circ}$ N, 21 sept.)

$$
J = 265, \quad \varphi = 0.0848~\text{rad}
$$

$$
d_r \approx 0.995, \quad \delta \approx -0.0121~\text{rad}, \quad \omega_s \approx 1.5698~\text{rad}
$$

$$
R_a \approx 37.2~\text{MJ}\,\text{m}^{-2}\,\text{d}^{-1} \;\longrightarrow\; 15.17~\text{mm/día}
$$

Con $T_{max} = 24\,^{\circ}\mathrm{C}$, $T_{min} = 10\,^{\circ}\mathrm{C}$,
$T_{mean} = 17\,^{\circ}\mathrm{C}$:

$$
ET_0 = 0.0023 \times (17 + 17.8) \times \sqrt{24 - 10} \times 15.17 \approx 4.54~\text{mm/día}
$$

Valor coherente con la evapotranspiración de referencia esperada para un
altiplano tropical como Sabana Centro.

### Limitaciones declaradas

- $k_{Rs} = 0.16$ es un valor de literatura, no calibrado con datos propios
  del sitio.
- No se dispone de sensor de viento; ante una eventual migración a
  Penman-Monteith FAO-56, se asumiría $u_2 = 2~\text{m/s}$ según la
  recomendación estándar de la FAO-56 para datos faltantes.
- La validación de $ET_0$ en el banco de pruebas se realiza contra un dato
  público de referencia (estación IDEAM cercana), reportando la desviación
  como tal, no como error de un sensor propio.

* **[5.  Conclusiones, retos presentados durante el desarrollo del proyecto y trabajo futuro.](5.  Conclusiones, retos presentados durante el desarrollo del proyecto y trabajo futuro.)**: En conclusión, nuestra solución resulta siendo la más efectiva para sabana centro y los 20 municipios involucrados, no solo por sus bajos costos de implementación y mantenimiento, sino también por su facilidad de interpretación y rápida acción. Un punto que consideramos fundamental para evitar pérdidas por falsos positivos en el estado de alarma fue analizar varias variables en los distintos reservorios, tanques, etc. Que permiten determinar con mayor facilidad el estado de riesgo de cada nodo y actuar acordemente.
* **[6.  Mejoras respecto al Challenge #1](6. Mejoras respecto al Challenge #1: )** Para captar mejor los datos y evitar problemas con una sensibilidad muy alta se decidió cambiar el sensor BMP280 por un BME280 que resulta mucho más robusto y completo. 
Uno de los hallazgos más señalados en el Challenge #1 fue un caso concreto que el propio código clasificaba mal: un tanque al 80% descendiendo a 7 cm/h se reportaba como "normal" porque el estado de reposo nunca evaluaba la tasa de descenso. El banco de pruebas del Challenge #2 inyecta deliberadamente ese mismo caso —junto con las otras combinaciones límite de nivel, tasa de descenso, evapotranspiración estimada y caudal anómalo— para comprobar de forma explícita que ya clasifica correctamente. El criterio de aceptación es estricto: cero falsos negativos en los casos que deben generar alerta y cero falsos positivos en los casos normales.

---

## Referencias Bibliográficas (Normas IEEE)

[1] Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM), *Informe Técnico sobre la Evolución del Fenómeno de El Niño y su Impacto en el Balance Hídrico de la Región Andina*, Bogotá, Colombia, 2026. [En línea]. Disponible: https://www.ideam.gov.co/
[2] Corporación Autónoma Regional de Cundinamarca (CAR), *Resolución y Plan de Contingencia para el Abastecimiento de Agua en la Cuenca Alta del Río Bogotá ante Escenarios de Sequía Severa*, Bogotá, Colombia, 2026. [En línea]. Disponible: https://www.car.gov.co/
[3] J. Hargreaves and Z. Samani, "Reference crop evapotranspiration from temperature," *Applied Engineering in Agriculture*, vol. 1, no. 2, pp. 96–99, 1985. DOI: [10.13031/2013.26773](https://doi.org/10.13031/2013.26773).
[4] R. G. Allen, L. S. Pereira, D. Raes, and M. Smith, *Crop Evapotranspiration: Guidelines for Computing Crop Water Requirements*, FAO Irrigation and Drainage Paper 56, Food and Agriculture Organization of the United Nations, Rome, Italy, 1998.
[5] Smartele Electronic Co., *JSN-SR04T / HC-SR04 Ultrasonic Distance Measuring Transducer Technical Datasheet*, v2.0, 2022.
[6] Sea Co., Ltd., *YF-S201 Water Flow Sensor Specification & Hall Effect Pulse Calibration Guide*, 2022.
[7] Robu Technologies, *YF-S201 Water Flow Sensor 1-30 L/min Pulse Factor Characteristics*, 2023.
[8] Tinkered AI, *Interfacing YF-S201 Hall Flow Sensor with ESP32: Voltage Dividers and Interrupt Handlers*, 2024. [En línea]. Disponible: https://www.tinkered.ai/components/yf-s201-water-flow-sensor
[9] Flyrobo Electronics, *YF-S201 Technical Reference & Volumetric Conversion*, 2023.
[10] ICGram Semiconductor, *PS1951: Hall Effect Sensing Principles in Liquid Flow Meters*, 2021.
[11] Bosch Sensortec, *BME280 Combined Humidity and Pressure Sensor Technical Datasheet*, Rev. 1.8, 2022.
[12] ROHM Semiconductor, *BH1750FVI: Digital 16-bit Serial Output Type Light Sensor IC*, Datasheet Rev. 001, 2021.
[13] A. Singh and A. Haghverdi, "Development and evaluation of temperature-based models to estimate reference evapotranspiration," *Agricultural Water Management*, vol. 279, p. 108183, 2023. DOI: [10.1016/j.agwat.2023.108183](https://doi.org/10.1016/j.agwat.2023.108183).
[14] M. Santos, J. Fernandes, and R. Oliveira, "Methodology for Obtaining ETo Data for Climate Change Studies: Quality Analysis and Calibration of the Hargreaves–Samani Equation," *Climate*, vol. 12, no. 12, p. 205, 2024. DOI: [10.3390/cli12120205](https://doi.org/10.3390/cli12120205).
[15] ISO/IEC, *Information technology — Internet of Things (IoT) — Reference Architecture*, ISO/IEC Standard 30141:2018, Nov. 2018.
[16] IEEE, *IEEE Standard for a Smart Transducer Interface for Sensors, Actuators, and Mixed-Signal Devices*, IEEE Std 1451-2020.
[17] Claude AI by Anthropic, fue utilizado para guiar en el desarrollo, construcción, planteamiento de una solución y superación de dificultades/dudas que surgieron a la hora de completar el challenge.