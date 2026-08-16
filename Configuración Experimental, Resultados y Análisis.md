### **3.1 Entorno de Simulación Wokwi y Banco de Pruebas Físico**

```mermaid
flowchart LR  
    subgraph WOKWI_LOWCOST  
        W_JSON["diagram.json<br/>ESP32 + HC-SR04 + BME280 + LCD1602"]  
        W_CODE["sketch.ino<br/>Firmware C++ FreeRTOS"]  
        W_STIM["Inyeccion de Escenarios El Nino 2026:<br/>Perfiles termicos andinos (12C a 28C)<br/>Caudales y vaciado acelerado"]  
        W_JSON <--> W_CODE  
        W_STIM --> W_CODE  
    end

    subgraph LAB_TESTS  
        L_GRAD["Tanque Graduado de Calibracion"]  
        L_CHAMBER["Camara Termica Controlada (5C a 40C)"]  
        L_FLOW["Circuito Hidraulico con Valvula de Caudal"]  
    end

    WOKWI_LOWCOST -->|Validacion Previa en Simulador| LAB_TESTS

    classDef wok fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#BF360C;  
    classDef lab fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B;

    class W_JSON,W_CODE,W_STIM wok;  
    class L_GRAD,L_CHAMBER,L_FLOW lab;
```

#### **Archivo de Configuración Wokwi (diagram.json)**

```json
{  
  "version": 1,  
  "author": "Krish Aaron Purmessur Moros",  
  "editor": "wokwi",  
  "parts": [  
    { "type": "wokwi-esp32-devkit-v1", "id": "esp", "top": 0, "left": 0, "attrs": {} },  
    { "type": "wokwi-hc-sr04", "id": "ultrasonic", "top": -120, "left": 150, "attrs": {} },  
    { "type": "wokwi-lcd1602", "id": "lcd", "top": 200, "left": 100, "attrs": { "pins": "i2c" } },  
    { "type": "wokwi-bme280", "id": "bme", "top": -80, "left": -120, "attrs": {} },  
    { "type": "wokwi-buzzer", "id": "buzzer", "top": 150, "left": -120, "attrs": {} },  
    { "type": "wokwi-led", "id": "led_red", "top": 20, "left": 250, "attrs": { "color": "red" } },  
    { "type": "wokwi-led", "id": "led_green", "top": 60, "left": 250, "attrs": { "color": "green" } },  
    { "type": "wokwi-led", "id": "led_blue", "top": 100, "left": 250, "attrs": { "color": "blue" } }  
  ],  
  "connections": [  
    [ "esp:TX", "$serialMonitor:RX", "", [] ],  
    [ "esp:RX", "$serialMonitor:TX", "", [] ],  
    [ "esp:GND.1", "ultrasonic:GND", "black", [ "v0" ] ],  
    [ "esp:5V", "ultrasonic:VCC", "red", [ "v0" ] ],  
    [ "esp:D18", "ultrasonic:TRIG", "blue", [ "v0" ] ],  
    [ "esp:D19", "ultrasonic:ECHO", "green", [ "v0" ] ],  
    [ "esp:D21", "lcd:SDA", "orange", [ "v0" ] ],  
    [ "esp:D22", "lcd:SCL", "yellow", [ "v0" ] ],  
    [ "esp:D21", "bme:SDA", "orange", [ "v0" ] ],  
    [ "esp:D22", "bme:SCL", "yellow", [ "v0" ] ],  
    [ "esp:D27", "buzzer:2", "purple", [ "v0" ] ],  
    [ "esp:GND.2", "buzzer:1", "black", [ "v0" ] ],  
    [ "esp:D25", "led_red:A", "red", [ "v0" ] ],  
    [ "esp:D26", "led_green:A", "green", [ "v0" ] ],  
    [ "esp:D33", "led_blue:A", "blue", [ "v0" ] ],  
    [ "esp:GND.3", "led_red:C", "black", [ "v0" ] ],  
    [ "esp:GND.3", "led_green:C", "black", [ "v0" ] ],  
    [ "esp:GND.3", "led_blue:C", "black", [ "v0" ] ]  
  ]  
}
```

### **3.2 Protocolo de Validación Experimental en Tres Fases**

```mermaid
flowchart TD  
    FASE1["FASE 1: CALIBRACION EN LABORATORIO<br/>Ajuste empirico de constante K del mini caudalimetro<br/>Compensacion termo-acustica del sensor HC-SR04 en camara termica (5C a 40C)"]  
      
    FASE2["FASE 2: SIMULACION DE ESCENARIOS EXTREMOS EL NINO 2026<br/>Inyeccion de curvas de calor andino y desecacion acelerada en Wokwi<br/>Medicion de tiempos de respuesta de la Matriz de Fusion Multisensorial"]  
      
    FASE3["FASE 3: PILOTO EXPERIMENTAL EN RESERVORIO VEREDAL<br/>Despliegue en caseta de acueducto veredal en Sabana Centro<br/>Cotejo de ETo calculada en el ESP32 frente a evaporimetro de tanque Clase A"]

    FASE1 --> FASE2 --> FASE3

    classDef phaseNode fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92;  
    class FASE1,FASE2,FASE3 phaseNode;
```
