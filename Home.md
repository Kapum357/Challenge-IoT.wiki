# Sistema IoT Integrado de Borde para el Monitoreo Hidrometeorológico Local y Alerta Temprana de Desabastecimiento Hídrico en Sabana Centro

---

## Metadatos del Proyecto

| Parámetro | Detalle |
| :--- | :--- |
| **Institución** | Universidad de La Sabana — Facultad de Ingeniería |
| **Programa / Asignatura** | Internet de las Cosas (IoT) — Challenge 1 |
| **Autor** | Krish Aaron Purmessur Moros |
| **Ubicación de Referencia** | Provincia de Sabana Centro, Cundinamarca, Colombia (4.81° N, 74.03° W, 2,600 m.s.n.m.) |
| **Alineación ODS** | **ODS 9:** Industria, Innovación e Infraestructura (Metas 9.4 y 9.5) & **ODS 6:** Agua Limpia y Saneamiento |
| **Estándares Aplicados** | ISO/IEC 30141:2018 (IoT Reference Architecture), IEEE Std 1451, IEC 60529 (IP65), RETIE |
| **Público Objetivo** | Comités Municipales de Gestión del Riesgo (CMGRD), Juntas de Acción Comunal (JAC), Acueductos Veredales |

---

## Estructura de Navegación de la Wiki

```mermaid
flowchart LR
    HOME(["🏠 Home"]) --> P1["📘 1. Resumen, Motivación y Justificación"]
    HOME --> P2["⚙️ 2. Solución Propuesta y Desarrollo Modular"]
    HOME --> P3["🔬 3. Configuración Experimental y Análisis"]
    HOME --> P4["🌐 4. Actividad 2.3: Conectividad en IoT"]

    classDef main fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20;
    classDef sub fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B;
    class HOME main;
    class P1,P2,P3,P4 sub;
```

* **[1. Resumen General, Motivación, Justificación y Estructura de la Documentación](1. Resumen-General,-Motivación,-Justificación-y-Estructura-de-la-Documentación.md)**: Crisis hídrica en Sabana Centro, fenómeno de El Niño 2026, justificación de ultra bajo costo ($22.70 USD BOM) y premisas de autonomía de borde.
* **[2. Solución Propuesta](2.-Solución-Propuesta.md)**: Arquitectura en 4 capas (ISO/IEC 30141), modelado matemático (termo-acústica, caudal Hall, Hargreaves-Samani ETo), diagramas UML esenciales (Clases, Secuencia, FSM), esquemático de interconexión con acondicionamiento pasivo, BOM, estándares aplicados y Business Model Canvas B2G/KISS (con unit economics, TCO a 3 años y alianza metrológica con UniSabana).
* **[3. Configuración Experimental, Resultados y Análisis](3. Configuración-Experimental,-Resultados-y-Análisis.md)**: Simulación interactiva en Wokwi, protocolo de pruebas en 3 fases, suite de pruebas unitarias C++, análisis de propagación de errores y discusión crítica.
* **[4. Actividad de Refuerzo #2.3 — Conectividad en IoT](Actividad-2.3-Conectividad-IoT.md)**: Extensión a WSN distribuida en Sabana Centro, diseño de ecosistema IoT en 5 capas, arquitectura MQTT (broker, tópicos agrupados y QoS), validación experimental en Cisco Packet Tracer con archivo oficial `RA2.3.pkt` (topología minimalista de 1 cable), troubleshooting y guion de video de 5 minutos.

---

## 📚 Referencias Bibliográficas (Normas IEEE)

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
[11] Bosch Sensortec, *BMP280 Digital Pressure Sensor Technical Datasheet*, Rev. 1.8, 2022.
[12] ROHM Semiconductor, *BH1750FVI: Digital 16-bit Serial Output Type Light Sensor IC*, Datasheet Rev. 001, 2021.
[13] A. Singh and A. Haghverdi, "Development and evaluation of temperature-based models to estimate reference evapotranspiration," *Agricultural Water Management*, vol. 279, p. 108183, 2023. DOI: [10.1016/j.agwat.2023.108183](https://doi.org/10.1016/j.agwat.2023.108183).
[14] M. Santos, J. Fernandes, and R. Oliveira, "Methodology for Obtaining ETo Data for Climate Change Studies: Quality Analysis and Calibration of the Hargreaves–Samani Equation," *Climate*, vol. 12, no. 12, p. 205, 2024. DOI: [10.3390/cli12120205](https://doi.org/10.3390/cli12120205).
[15] ISO/IEC, *Information technology — Internet of Things (IoT) — Reference Architecture*, ISO/IEC Standard 30141:2018, Nov. 2018.
[16] IEEE, *IEEE Standard for a Smart Transducer Interface for Sensors, Actuators, and Mixed-Signal Devices*, IEEE Std 1451-2020.