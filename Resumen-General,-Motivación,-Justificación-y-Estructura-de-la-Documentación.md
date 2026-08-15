### **1.1 Resumen General (Executive Summary)**

El presente proyecto de ingeniería establece el diseño, modelado físico-matemático, arquitectura de software embebido y validación experimental de un **Nodo IoT Autónomo de Procesamiento en el Borde (*Edge Computing*)** concebido para mitigar la vulnerabilidad por sequía en los reservorios y acueductos veredales de la provincia de Sabana Centro, Cundinamarca.  
Bajo una estricta política de optimización económica y accesibilidad comunitaria, el sistema se dimensionó de tal forma que **ningún componente individual supera el costo del microcontrolador central ESP32-WROOM-32 ($4.50 USD)**, consolidando un costo total de materiales (**BOM**) de **$24.00 USD**.  
A través de su procesador Xtensa LX6 Dual-Core a 240 MHz con FPU por hardware, el nodo opera con **100\\% de autonomía local (cero dependencia de servidores en la nube, pasarelas de pago o redes de telefonía celular)**, ejecutando en tiempo real:

> 1. **Corrección física termo-acústica:** Compensación algorítmica de la velocidad del sonido en aire sobre el tiempo de vuelo del sensor ultrasónico HC-SR04 tropicalizado.  
> 2. **Integración hidráulica discreta:** Cuantificación volumétrica y caudal instantáneo mediante rutinas de interrupción por hardware (ISR) dedicadas en el Core 0\.  
> 3. **Cálculo astronómico de Evapotranspiración de Referencia (ET\_0):** Resolución matemática del modelo empírico de Hargreaves-Samani adaptado a la latitud de Sabana Centro (4.81^\\circ\\text{ N}).  
> 4. **Matriz de Fusión Multisensorial de Borde:** Motor de inferencia cuatrivariable (H\_{rel}, \\Delta H/\\Delta t, ET\_0, Q) que discrimina entre descargas programadas de agua y pérdidas anómalas por evaporación crítica o fugas.  
> 5. **Interfaz Humano-Máquina (HMI) y Alerta *In-Situ*:** Despliegue de telemetría en pantalla local LCD 1602 / OLED y activación de señales de emergencia visuales (LED RGB) y acústicas (85\\text{ dB}).

```mermaid
flowchart LR  
    subgraph PERCEPCION["🌊 1. Percepción de Bajo Costo (< $4.00 c/u)"]  
        US["💧 HC-SR04 Tropicalizado<br/>($2.20 USD)"]  
        FL["🌊 Mini Sensor Hall 1/2 pulg<br/>($3.50 USD)"]  
        BME["🌡️ BME280 Clima I2C<br/>($2.80 USD)"]  
        LUX["☀️ BH1750 Radiación I2C<br/>($1.80 USD)"]  
    end

    subgraph MCU_CORE["🧠 2. CEREBRO DEL SISTEMA (Componente Más Caro: $4.50 USD)"]  
        ESP["⚡ ESP32 DevKit v1 (240 MHz Dual-Core)<br/>• FPU Hardware: Hargreaves-Samani ETo<br/>• Corrección Acústica v(T)<br/>• Matriz de Fusión Multisensorial<br/>• Conteo ISR de Flujo en Core 0"]  
    end

    subgraph HMI_LOCAL["🚨 3. HMI y Notificación (< $3.00 c/u)"]  
        LCD["🖥️ Display LCD 1602 / OLED I2C<br/>($2.50 USD)"]  
        ALARM["🔊 Buzzer 85dB + LED RGB<br/>($1.20 USD)"]  
    end

    subgraph PWR_GRID["🔌 4. Alimentación y Envolvente (< $2.50 c/u)"]  
        PWR["🔌 Adaptador 5V 2A USB / Enchufe DC<br/>($2.00 USD)"]  
        BOX["📦 Caja de Paso Eléctrica IP65<br/>($2.00 USD)"]  
    end

    PERCEPCION --> MCU_CORE  
    MCU_CORE --> HMI_LOCAL  
    PWR --> MCU_CORE  
    PWR --> PERCEPCION  
    PWR --> HMI_LOCAL

    classDef sensNode fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B;  
    classDef mcuNode fill:#E8F5E9,stroke:#2E7D32,stroke-width:3px,color:#1B5E20;  
    classDef hmiNode fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100;  
    classDef pwrNode fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92;

    class US,FL,BME,LUX sensNode;  
    class ESP mcuNode;  
    class LCD,ALARM hmiNode;  
    class PWR,BOX pwrNode;
```


### **1.2 Motivación y Caracterización de la Crisis Hídrica en Sabana Centro**

La confirmación del inicio anticipado del **Fenómeno de El Niño 2026** por parte del [IDEAM](https://www.ideam.gov.co/) sitúa a la cuenca alta del río Bogotá y a la altiplanicie de Sabana Centro en un estado de vulnerabilidad climática sin precedentes [\[1\]](#bookmark=id.d7xvlsp7irln). La Corporación Autónoma Regional de Cundinamarca ([CAR](https://www.car.gov.co/)) ha declarado alerta roja por desabastecimiento hídrico e incendios en 20 municipios del departamento [\[2\]](#bookmark=id.d7xvlsp7irln).  
En los 11 municipios de Sabana Centro (**Chía, Cajicá, Zipaquirá, Sopó, Tocancipá, Gachancipá, Nemocón, Cogua, Tabio, Tenjo y Cota**), convergen distritos de riego intensivo (cultivos de flores y hortalizas), un parque industrial en expansión y una alta densidad poblacional que ejercen una presión extractiva desmedida sobre caudales ecológicos debilitados [\[2\]](#bookmark=id.d7xvlsp7irln).

| Parámetro Hidrometeorológico | Promedio Histórico Nominal (Sabana Centro) | Proyección Crítica El Niño 2026 | Impacto en la Cuenca Local |
| :---- | :---- | :---- | :---- |
| **Precipitación Mensual** | 60\\text{ mm} \- 110\\text{ mm} | \< 15\\text{ mm} | Pérdida de escorrentía y recarga nula de acuíferos [\[1\]](#bookmark=id.d7xvlsp7irln). |
| **Temperatura Máxima Diaria** | 18^\\circ\\text{C} \- 20^\\circ\\text{C} | 24^\\circ\\text{C} \- 27^\\circ\\text{C} | Incremento severo del déficit de presión de vapor [\[1\]](#bookmark=id.d7xvlsp7irln). |
| **Radiación Solar Global** | 14 \- 16\\text{ MJ/m}^2\\text{/día} | 20 \- 24\\text{ MJ/m}^2\\text{/día} | Aceleración de la evaporación en reservorios abiertos [\[1\]](#bookmark=id.d7xvlsp7irln). |
| **Evapotranspiración (ET\_0)** | 2.5 \- 3.2\\text{ mm/día} | \> 5.8\\text{ mm/día} | Agotamiento crítico de tanques veredales comunitarios [\[1\]](#bookmark=id.d7xvlsp7irln). |
| **Demanda Concurrente** | Base urbana y agrícola normal | Extracción máxima por estrés térmico | Colapso de reservas de agua potable [\[2\]](#bookmark=id.d7xvlsp7irln). |

### **1.3 Justificación Ingenieril y Social**

Las estaciones meteorológicas comerciales (\>\\$2,500\\text{ USD}) presentan barreras infranqueables para acueductos comunitarios rurales: alta latencia, dependencia de internet o señal celular (vulnerables durante emergencias climáticas) y costos operativos mensuales (*OPEX*).  
**Aportes Clave de la Solución Propuesta:**

> * **Democratización Tecnológica:** Reducir el costo del nodo a **$24.00 USD** permite a las **Juntas de Acción Comunal (JAC)** y comités municipales de gestión del riesgo desplegar redes densas de alerta temprana en decenas de reservorios veredales.  
> * **Inteligencia en Software para Compensar Hardware de Bajo Costo:** La precisión del nodo no proviene de sensores industriales costosos, sino de la compensación física matemática programada en el firmware del ESP32.  
> * **Alineación con los Objetivos de Desarrollo Sostenible (ODS):**  
  * **ODS 9 (Industria, Innovación e Infraestructura):**  
    * *Meta 9.4:* Modernización tecnológica de infraestructuras comunitarias para garantizar la sostenibilidad hídrica.  
    * *Meta 9.5:* Fomento de la investigación aplicada e innovación local accesible en países en desarrollo.

### **1.4 Estructura de la Documentación Técnica**

```mermaid
flowchart TD  
    DOC_MAP([📘 Mapa de Estructura Documental]) --> S1[1. Resumen, Motivación y Justificación]  
    DOC_MAP --> S2[2. Solución Propuesta y Desarrollo Teórico Modular]  
    DOC_MAP --> S3[3. Configuración Experimental, Resultados y Análisis]

    S1 --> S1_1[• Fenómeno El Niño 2026 en Sabana Centro<br/>• Premisa de Bajo Costo y Metas ODS 9]  
      
    S2 --> S2_1[• Matriz de Restricciones y Poda de Componentes<br/>• Arquitectura Global de 4 Capas<br/>• Modelado Matemático: Acústica, Caudal, Hargreaves<br/>• Diagramas UML Completos: Casos de Uso, Clases, Secuencia, FSM<br/>• Esquemáticos y Acondicionamiento Eléctrico Pasivo<br/>• BOM Reestructurado (ESP32 como ítem más costoso)<br/>• Business Model Canvas Comunitario]  
      
    S3 --> S3_1[• Configuración en Simulador Wokwi (diagram.json)<br/>• Protocolo Experimental de Validación en 3 Fases<br/>• Análisis Cuantitativo de Errores y Calibración<br/>• Discusión Crítica, Limitaciones y Roadmap]

    classDef main fill:#E8EAF6,stroke:#3F51B5,stroke-width:2px,color:#1A237E;  
    classDef sub fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92;  
    classDef leaf fill:#E0F2F1,stroke:#00897B,stroke-width:1px,color:#004D40;

    class DOC_MAP main;  
    class S1,S2,S3 sub;  
    class S1_1,S2_1,S3_1 leaf;
```